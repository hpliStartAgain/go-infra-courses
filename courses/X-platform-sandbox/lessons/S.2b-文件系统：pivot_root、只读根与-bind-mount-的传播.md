# S.2b 文件系统：pivot_root、只读根与 bind mount 的传播

> 必修 ｜ 建议 90 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

### 

---

# 补充阶段 S · P0 必修：文件系统隔离 —— Rootfs 换根、pivot_root 与防逃逸加固

---

## 🎯 今天学什么

- **核心目标**：把沙箱的根目录切换为一个完全独立的 rootfs，并保证**换根完成之后，沙箱内部物理上找不到任何返回宿主机文件系统的路径**。
- **关键技术点**：
    1. 为什么挂载隔离的第一条指令永远必须是 `MS_REC | MS_PRIVATE`？
    2. 为什么工业级容器（runc、containerd）一律强制使用 `pivot_root` 而坚决摒弃 `chroot`？
    3. 切换根目录的严密生命周期：新根 Bind 自挂载 → 预先挂载 `/proc`、`/dev`、`/tmp` → 原子执行 `pivot_root` → 剥离并彻底删除旧根残留。
    4. Linux 内核的经典怪癖：为什么 Bind 挂载设置为只读（`MS_RDONLY`）**必须分步执行两次 remount**？

---

## 0. 为什么要有这一课（深度背景与架构定位）

在各大厂商的安全攻防演练与 CVE 漏洞库中，**文件系统层面的容器逃逸**是最经典、频次最高的一类：

- *旧根目录未卸载，攻击者通过 `/proc/1/cwd` 或残留目录直接摸回宿主机物理磁盘；*
- *使用脆弱的 `chroot`，攻击者利用未剥离的 `CAP_SYS_CHROOT` 轻易实现「二次 chroot 逃逸」；*
- *忽略了 Linux 的挂载传播（Mount Propagation），容器内部新建的测试挂载点被反向同步到了宿主机的全局挂载表，导致宿主机被污染甚至服务崩溃。*

你所维护的代码执行平台、评测沙箱或 Serverless 容器，用户代码究竟运行在什么文件系统上？是可读可写还是严格只读？是否残留着能够穿越到宿主 `/etc/shadow` 或 Docker Socket 的路径？

学完这一课，你将彻底掌握现代容器运行时如何在 Linux VFS（虚拟文件系统）层面构筑绝对防逃逸的文件隔离边界。

---

## 1. 第一步永远是 `MS_PRIVATE`：掐断宿主挂载传播

### 1.1 什么是挂载传播（Mount Propagation）？

在早期 Linux 中，Mount Namespace 彼此之间是完全孤立的。但为了支持某些复杂功能（例如在插入移动硬盘时让所有容器自动看到新分区），Linux 引入了**挂载传播机制（Shared Subtrees）**，定义了挂载事件在命名空间之间的传播规则：

- **`shared`（共享）**：任何一个命名空间在这一挂载点下的 `mount` / `umount`，都会自动克隆传播给同属该共享组的所有命名空间。
- **`private`（私有）**：挂载事件完全局限在自身命名空间内，不向外广播，也不接收外部广播。
- **`slave`（从属）**：单向接收外部共享组的挂载事件，但自身的操作不反向传播。

### 1.2 现代 Linux 系统的隐形陷阱

在绝大多数主流 Linux 发行版中，**systemd 在系统初始化引导时，默认将宿主机根目录 `/` 标记为 `shared` 传播！**

这意味着：即使你在上一课通过 `CLONE_NEWNS` 创建了全新的 Mount Namespace，内核依然会忠实地**继承宿主机挂载点的 `shared` 属性**！
如果你不进行任何主动防护，接下来在沙箱内执行的每一次 `mount`（比如挂载私有 `/proc`、`/dev`、绑定目录），**都会被内核反向广播回宿主机的全局挂载树！**

### 1.3 铁律：初始化第一件事切断传播

进入沙箱的 init 阶段，在动用任何具体挂载之前，必须无条件执行递归私有化：

```go
// 递归（MS_REC）将整棵挂载树标记为 private，斩断与宿主共享组的传播关联
syscall.Mount("", "/", "", syscall.MS_REC|syscall.MS_PRIVATE, "")
```

只有执行了这一步，沙箱内后续的所有换根、挂载、卸载动作，才真正被收敛在一个绝对私有的沙盒沙盘中，绝不泄漏污染宿主。

---

## 2. 深度推演：为什么是 pivot_root 而不是 chroot？

### 2.1 经典漏洞还原：脆弱的 `chroot` 与二次逃逸

`chroot`（Change Root）是 Unix 早期最悠久的隔离系统调用，但**它从来都不是一个安全隔离边界**。

在 Linux 内核的任务描述符中：

```c
struct task_struct {
    ...
    struct fs_struct *fs; // 包含 root（根目录指针）和 pwd（当前工作目录指针）
    ...
};
```

`chroot(new_root)` 做的事情极其轻量：它仅仅是把当前进程结构体里的 `fs->root` 这个指针，修改为指向指定的目录。**原先的整个宿主挂载树依然完整挂在内核内存中，毫发无损！**

只要沙箱内的进程拥有 root 权限（或者保留了 `CAP_SYS_CHROOT` 能力），它就可以通过教科书级的**「二次 chroot 漏洞」**轻易穿透防线：

```
攻击者利用二次 chroot 逃逸的经典步骤：
1. 在当前 chroot 根内新建一个子目录 /tmp/esc；
2. 执行 chroot("/tmp/esc")：内核将当前进程的 fs->root 缩小到了 /tmp/esc；
3. 【关键缺陷】：此时进程的工作目录（pwd）并没有变，依然停留在 /tmp/esc 外面！
4. 进程连续调用 chdir("..")：内核向上回溯目录时，会判断当前目录是否等于 fs->root。
   由于 pwd 已经在 fs->root 之上，判断条件永远无法命中！
   进程一路向上直通宿主机物理根目录；
5. 最后调用 chroot(".")：成功将 fs->root 重新锚定回宿主机的物理根目录！
   逃逸成功！沙箱被完全攻破。
```

### 2.2 `pivot_root` 的物理级挂载树置换

与 `chroot` 截然不同，`pivot_root(new_root, put_old)` 是**对 VFS 挂载拓扑的真正物理重构**：

1. **前提要求**：`pivot_root` 要求 `new_root` 自身必须是一个**挂载点（Mount Point）**。因此在操作前，必须先把 `rootfs` 绑定到自身（`MS_BIND`）。
2. **挂载置换**：它把当前 Mount Namespace 的根挂载点切换为 `new_root`，同时将原先宿主机的旧根挂载点移动并挂载到指定的临时子目录（例如 `/.pivot`）。
3. **彻底物理卸载**：切换完成后，沙箱代码立即执行 `umount("/.pivot", MNT_DETACH)`，将旧宿主挂载树从当前命名空间彻底剥离，并调用 `os.Remove("/.pivot")` 删除挂载目录。

```
执行 pivot_root 并卸载旧根后：
当前 Mount Namespace 内部只剩下新 rootfs 这一棵孤立的树，
宿主机的物理挂载树在当前命名空间中已经被物理销毁！
此时即便攻击者拥有 root 权限执行 chdir("..") 或二次 chroot，
其上方也不存在任何宿主机路径，彻底封死逃逸可能！
```

---

## 3. 核心机制细节与 Linux 内核怪癖

### 3.1 预先装配三大核心虚拟文件系统

在原子触发 `pivot_root` 之前，必须在尚未换根的宿主上下文视角中，把沙箱内部必备的骨架目录准备就绪：

1. **`/proc`**：
挂载选项指定为 `MS_NOSUID | MS_NODEV | MS_NOEXEC`。
在 S.2a 中我们发现，如果不重挂 `/proc`，沙箱里看到的还是宿主进程。在此处进入新 rootfs 的预备阶段重新挂载 `procfs`，它就会自动绑定当前专属的 PID Namespace！换根后沙箱内执行 `ls /proc` 将只能看到自己的 `1` 号进程。
2. **`/dev`（最小化白名单）**：
宿主机物理 `/dev` 包含大量直接访问硬盘与总线的危险设备节点（如 `/dev/sda`、`/dev/mem`）。沙箱绝不能直接挂载宿主 `/dev`！
正确做法：新挂一个干净的 `tmpfs`，然后只从宿主机定向绑定引入 **4 个最基本的安全字符设备**：
    - `/dev/null`（黑洞丢弃）
    - `/dev/zero`（无限零字节读取）
    - `/dev/random` 与 `/dev/urandom`（系统熵池与随机数源）
3. **`/tmp`**：
挂载为独立的 `tmpfs`，设置严格大小上限（例如 `size=16m`）并打上 `MS_NOSUID | MS_NODEV` 标签，防止恶意程序塞满宿主机物理磁盘。

### 3.2 Linux 内核的经典怪癖：Bind 挂载变只读必须「二次 remount」

在配置只读绑定挂载（Read-only Bind Mount）时，无数系统工程师都曾踩过这个大坑：

```go
// ❌ 错误做法：直接带上 MS_BIND 和 MS_RDONLY
syscall.Mount(src, dst, "", syscall.MS_BIND | syscall.MS_RDONLY, "")
```

**为什么会失效？**
在 Linux VFS 的系统调用实现中，`MS_BIND` 的语义是「克隆已有的挂载节点」。在最初解析该命令时，**内核会直接忽略传入的 `MS_RDONLY` 标志位**！挂载完成后，目标目录在底层依然是可读可写的！

**正确做法（两步法）**：

```go
// 第一步：先建立绑定挂载关系
syscall.Mount(src, dst, "", syscall.MS_BIND, "")

// 第二步：紧接着发起 remount，单独修改属性为只读
syscall.Mount("", dst, "", syscall.MS_BIND | syscall.MS_REMOUNT | syscall.MS_RDONLY, "")
```

同理，对于读写绑定目录（`RWBinds`），为了防止宿主机目录里的可执行文件带有 SUID 提权位或包含设备节点，也必须在第二步 remount 时强制刷上 `MS_NOSUID | MS_NODEV`。

---

## 4. 代码先行：实测输出与漏洞对照

实测环境（Go 1.24.7，Linux 6.18，root 运行测试）：

```
[chroot 对比]
chroot + 保留 root/CAP_SYS_CHROOT → chroot(.) 之后 / 里是宿主目录：[bin boot etc home lib ... opt proc root run sbin srv sys tmp usr var]   ← 逃逸成功
pivot_root + 保留 root/CAP_SYS_CHROOT → chroot(.) 之后 / 里仍是 [bin dev etc proc tmp]                     ← 无处可逃
chroot + 丢能力 + seccomp → chroot: operation not permitted                                      ← 靠能力裁剪才挡住

[忘了卸载旧根]
故障 keep-old-root: ls /.pivot → 列出宿主全部目录
正确版本:           ls /.pivot → open /.pivot: no such file or directory
正确版本 ls / → [bin dev etc proc tmp]
读 /etc/passwd（宿主有、rootfs 里没有）→ no such file or directory

[只读]
ReadOnly=false: write /x → 成功
ReadOnly=true : write /x → open /x: read-only file system
ReadOnly=true : write /tmp/x → 成功（/tmp 是单独的 tmpfs）

[bind 只读需要二次 remount]
一步 bind+RDONLY 后写入 → err=nil（只读标志被忽略了）
remount 之后写入 → open ...: read-only file system；mountinfo 显示 ro

[挂载传播泄漏]  在 `unshare -m` + `mount --make-rshared /` 里运行：
faults=[]            : 运行前后，外层挂载命名空间里含 rootfs 的挂载条目 0 → 0
faults=[no-private]  : 运行前后 0 → 16     ← 16 个挂载泄漏回了"宿主"
```

---

## 5. 常见陷阱与防御清单

| 陷阱场景 | 严重后果 | 防御措施 |
| --- | --- | --- |
| 使用 `chroot` 代替 `pivot_root` | 攻击者利用二次 chroot 经典手法直通宿主物理根目录 | 始终采用 `pivot_root` 实现真正的挂载点拓扑重构 |
| `pivot_root` 之后忘记卸载旧根挂载点 | 沙箱内只需访问 `/.pivot` 即可完整读取宿主系统全部文件 | 换根后立即执行 `umount("/.pivot", MNT_DETACH)` 并删除该目录 |
| 换根前未执行 `MS_REC | MS_PRIVATE` | systemd 系统的 shared 属性将沙箱内的大量 mount 反向广播到宿主机挂载表 | 进入沙箱 init 阶段的第一条系统调用必须是将根挂载树设为 private |
| 新根目录不是一个挂载点就直接 `pivot_root` | 内核直接返回系统调用错误 `EINVAL` | 必须先通过 `mount(root, root, "", MS_BIND |
| 绑定挂载试图一步到位传 `MS_RDONLY` | 内核静默忽略该标志，外部本该被保护的目录在沙箱内被恶意篡改 | 先执行 `MS_BIND`，随后必须再执行一次 `MS_REMOUNT | MS_RDONLY` |
| rootfs 根目录权限设为 0700 | 后续课程降权到普通用户（nobody）后无法进入 `/` 目录 | rootfs 顶层根目录权限必须开放为 `0755` |
| 尝试在 `pivot_root` 之后才去挂载 `/proc` 和 `/dev` | 此时沙箱已与外部宿主切断联系，很多基础挂载源已经无法访问 | 必须在 `pivot_root` 发生之前将内部的骨干挂载就绪 |

---

## 6. 思考题深度解析

1. **（原理）为什么 `chroot` 之后保留 `CAP_SYS_CHROOT` 就能逃逸，而 `pivot_root` 之后不能？**
    - `chroot` 仅仅改变了进程的 `fs->root` 内存指针，底层的宿主机挂载树依然完整挂接在当前 Mount Namespace 内，向上 `chdir("..")` 即可跳过检查越界。
    - `pivot_root` 是 VFS 挂载点交换，旧根挂载点被移动到了临时子目录并被显式 `umount` 卸载销毁。在当前命名空间中，已经没有任何指向宿主文件系统的 mount 条目与 dentry，物理上无路可逃。
2. **（变形）如果你不卸载 `/.pivot`，但把它的权限改成 000，能挡住沙箱里的 root 用户吗？**
    - **完全挡不住。** 沙箱内的用户只要是 root，在没有裁剪 Capabilities 的情况下天然拥有 `CAP_DAC_OVERRIDE`（绕过一切文件读写执行权限检查）以及 `CAP_FOWNER`（任意 chmod 修改权限），直接 `chmod 755 /.pivot` 即可长驱直入。必须进行内核级卸载（`umount`），而不是依赖文件权限。
3. **（场景）宿主上 `findmnt -o TARGET,PROPAGATION /` 显示 shared，你的 runner 没有设 private，会发生什么？**
    - 沙箱在构建自己的文件系统时挂载的 `/proc`、`/dev`、`tmpfs` 以及各个目录绑定，会被内核判定为共享子树事件，**自动同步复制到宿主机的全局挂载表中**。这会导致宿主机产生大量悬挂孤儿挂载点，污染系统，甚至引发宿主机服务挂载冲突。
4. **（设计）`/tmp` 为什么用单独的 tmpfs 并限制大小，而不是让根可写？**
    - 若根目录可写，沙箱内部恶意程序可以直接向镜像文件写入临时大文件，导致基础 rootfs 脏化，甚至填满整个物理磁盘影响同机其他沙箱；
    - 独立的 `tmpfs` 运行在内存中，具备自动隔离性，沙箱销毁时内存瞬间释放归还，且通过 `size=16m` 实现了天然的存储配额硬限制。

---

## 7. 跟敲：把 minibox 一课一课敲出来

接着上一课的 minibox 项目往下敲（规则同 S.1a：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `06-s2b`。

**第 1 步：`Config` 加三个字段，故障开关多四个名字。**

**修改 `box/config.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
// 已有：no-pidns（不创建 PID 命名空间）。
```

新：

```go
// 已有：no-pidns（不创建 PID 命名空间）、no-private（不把挂载树设为 private）、
// no-proc（换根后不挂 /proc）、keep-old-root（不卸载旧根）、chroot（用 chroot 代替 pivot_root）。
```

**修改 `box/config.go`**：在下面这行之后插入新代码

锚点行：

```go
Faults []string
```

插入的代码：

```go
// 宿主上的目录，会成为沙箱里的 "/"；空表示不换根。
Rootfs string
// 根文件系统只读。
ReadOnly bool
// 宿主路径 → 沙箱路径：把宿主上的目录以只读方式绑定进沙箱。
Binds map[string]string
// 宿主路径 → 沙箱路径：把宿主上的目录以读写方式绑定进沙箱（比如让沙箱里的程序修改工作区）。
// 小心：沙箱里的进程对它拥有宿主文件的写权限，所以只绑定你愿意让它改的目录。
RWBinds map[string]string
// 沙箱里的工作目录；空表示保持换根后的 "/"。
Cwd string
```

**第 2 步：换根。** 这是整门课最重要的一个函数，每一步的顺序都有原因，注释里都写了。要点：`pivot_root` 要求新根是一个**挂载点**，所以先把它 bind 到自己身上；`/proc`、`/dev`、`/tmp` 必须在 pivot **之前**挂好；pivot 之后要把旧根卸载并删除，否则沙箱里还能从 `/.pivot` 摸到宿主；绑定挂载要变成只读，必须在绑定之后**再 remount 一次**；读写绑定则相反，要显式加上 `nosuid`/`nodev`。

**新建 `box/rootfs.go`**

```go
package box

import (
	"os"
	"path/filepath"
	"syscall"
)

func setupRoot(c Config) error {
	root := c.Rootfs
	// pivot_root 要求新根是一个挂载点：把它 bind 到自己身上。
	if err := syscall.Mount(root, root, "", syscall.MS_BIND|syscall.MS_REC, ""); err != nil {
		return stage("bind rootfs", err)
	}
	// 必须在 pivot 之前挂好 /proc（它需要属于新的 PID 命名空间）、/dev、/tmp，并建好放旧根的 .pivot。
	for _, d := range []string{"proc", "dev", "tmp", ".pivot"} {
		if err := os.MkdirAll(filepath.Join(root, d), 0o755); err != nil {
			return stage("mkdir "+d, err)
		}
	}
	if !c.fault("no-proc") {
		if err := syscall.Mount("proc", filepath.Join(root, "proc"), "proc", syscall.MS_NOSUID|syscall.MS_NODEV|syscall.MS_NOEXEC, ""); err != nil {
			return stage("mount proc", err)
		}
	}
	if err := syscall.Mount("tmpfs", filepath.Join(root, "dev"), "tmpfs", syscall.MS_NOSUID|syscall.MS_NOEXEC, "mode=755,size=64k"); err != nil {
		return stage("mount dev", err)
	}
	// 只放 4 个最基本的设备：从宿主 /dev 里 bind 过来。
	for _, n := range []string{"null", "zero", "urandom", "random"} {
		dst := filepath.Join(root, "dev", n)
		f, err := os.OpenFile(dst, os.O_CREATE|os.O_WRONLY, 0o666)
		if err != nil {
			return stage("create /dev/"+n, err)
		}
		f.Close()
		if err := syscall.Mount("/dev/"+n, dst, "", syscall.MS_BIND, ""); err != nil {
			return stage("bind /dev/"+n, err)
		}
	}
	if err := syscall.Mount("tmpfs", filepath.Join(root, "tmp"), "tmpfs", syscall.MS_NOSUID|syscall.MS_NODEV, "mode=1777,size=16m"); err != nil {
		return stage("mount tmp", err)
	}
	for src, dst := range c.Binds {
		target := filepath.Join(root, dst)
		if err := os.MkdirAll(target, 0o755); err != nil {
			return stage("mkdir "+dst, err)
		}
		if err := syscall.Mount(src, target, "", syscall.MS_BIND, ""); err != nil {
			return stage("bind "+src, err)
		}
		// 绑定挂载变成只读需要二次 remount 才生效：第一次的 RDONLY 标志会被内核忽略。
		if err := syscall.Mount("", target, "", syscall.MS_BIND|syscall.MS_REMOUNT|syscall.MS_RDONLY, ""); err != nil {
			return stage("remount ro "+dst, err)
		}
	}
	for src, dst := range c.RWBinds {
		target := filepath.Join(root, dst)
		if err := os.MkdirAll(target, 0o755); err != nil {
			return stage("mkdir "+dst, err)
		}
		if err := syscall.Mount(src, target, "", syscall.MS_BIND, ""); err != nil {
			return stage("bind "+src, err)
		}
		// 读写绑定也要 remount 一次，加上 nosuid 和 nodev：里面的 setuid 文件和设备节点不能生效。
		if err := syscall.Mount("", target, "", syscall.MS_BIND|syscall.MS_REMOUNT|syscall.MS_NOSUID|syscall.MS_NODEV, ""); err != nil {
			return stage("remount rw "+dst, err)
		}
	}
	if c.fault("chroot") {
		// 故障版本：只改"根目录指针"，不换挂载树。
		if err := syscall.Chroot(root); err != nil {
			return stage("chroot", err)
		}
		if err := syscall.Chdir("/"); err != nil {
			return stage("chdir", err)
		}
	} else {
		if err := syscall.PivotRoot(root, filepath.Join(root, ".pivot")); err != nil {
			return stage("pivot_root", err)
		}
		if err := syscall.Chdir("/"); err != nil {
			return stage("chdir", err)
		}
		// 旧根必须卸载并删除，否则沙箱里还能通过 /.pivot 摸到宿主文件系统。
		if !c.fault("keep-old-root") {
			if err := syscall.Unmount("/.pivot", syscall.MNT_DETACH); err != nil {
				return stage("umount old root", err)
			}
			_ = os.Remove("/.pivot")
		}
	}
	if c.ReadOnly {
		if err := syscall.Mount("", "/", "", syscall.MS_BIND|syscall.MS_REMOUNT|syscall.MS_RDONLY, ""); err != nil {
			return stage("remount / ro", err)
		}
	}
	return nil
}
```

**第 3 步：在 init 阶段调用它。** 先把整棵挂载树设为 private——否则在 systemd 那样「根是 shared」的宿主上，我们接下来的所有 mount 都会泄漏回宿主。

**修改 `box/init.go`**：在下面这行之前插入新代码

锚点行：

```go
// （后面的课会在这里依次插入各种隔离步骤）
```

插入的代码：

```go
// 关键：把整棵挂载树设为 private，否则在 shared 传播的宿主上，下面的 mount 会泄漏回宿主。
if !c.fault("no-private") {
	if err := syscall.Mount("", "/", "", syscall.MS_REC|syscall.MS_PRIVATE, ""); err != nil {
		return stage("make-rprivate", err)
	}
}
if c.Rootfs != "" {
	if err := setupRoot(c); err != nil {
		return err
	}
}
if c.Cwd != "" {
	if err := syscall.Chdir(c.Cwd); err != nil {
		return stage("chdir", err)
	}
}
```

**第 4 步：往 payload 里加五个「沙箱里的人会做的事」。**

**修改 `payload/main.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
"os/exec"
"strconv"
```

新：

```go
"os/exec"
"sort"
"strconv"
```

**修改 `payload/main.go`**：在下面这行之前插入新代码

锚点行：

```go
default:
	fmt.Println("unknown", args)
```

插入的代码：

```go
case "ls":
	ents, err := os.ReadDir(arg(1, "/"))
	var names []string
	for _, e := range ents {
		names = append(names, e.Name())
	}
	sort.Strings(names)
	fmt.Println(err, names)
case "write":
	err := os.WriteFile(arg(1, "/x"), []byte("hi"), 0o644)
	fmt.Printf("写 %s → %v\n", arg(1, "/x"), err)
case "cat":
	b, err := os.ReadFile(arg(1, "/etc/passwd"))
	fmt.Printf("读 %s → %d 字节 err=%v\n", arg(1, ""), len(b), err)
case "proc1root":
	ents, err := os.ReadDir("/proc/1/root/")
	fmt.Printf("读 /proc/1/root/ → %d 项 err=%v\n", len(ents), err)
case "chroot-escape":
	// 经典逃逸：在 chroot 里再 chroot 到子目录，然后 chdir("..") 走回真实根。
	_ = os.MkdirAll("/tmp/esc", 0o755)
	if err := syscall.Chroot("/tmp/esc"); err != nil {
		fmt.Println("chroot →", err)
		return
	}
	for i := 0; i < 8; i++ {
		_ = syscall.Chdir("..")
	}
	err := syscall.Chroot(".")
	ents, _ := os.ReadDir("/")
	var names []string
	for _, e := range ents {
		names = append(names, e.Name())
	}
	fmt.Printf("chroot(.) → %v；现在看到的 / = %v\n", err, names)
```

**第 5 步：测试辅助。** 给 rootfs 里放一个 `/etc/hostname`；`P` 在换根后要用沙箱里的路径 `/bin/payload`。

**修改 `box/main_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
_ = os.MkdirAll(filepath.Join(dir, "bin"), 0o755)
```

新：

```go
_ = os.MkdirAll(filepath.Join(dir, "bin"), 0o755)
_ = os.MkdirAll(filepath.Join(dir, "etc"), 0o755)
_ = os.WriteFile(filepath.Join(dir, "etc", "hostname"), []byte("box\n"), 0o644)
```

**修改 `box/support_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
cfg.Argv = append([]string{payload}, args...)
```

新：

```go
exe := payload
if cfg.Rootfs != "" {
	exe = "/bin/payload" // 换根之后，payload 在沙箱里的路径
}
cfg.Argv = append([]string{exe}, args...)
```

**第 6 步：测试。** 每个测试都是「一个故障版本 + 一个正确版本」的对照，断言的是差别。

**新建 `box/root_test.go`**

```go
package box_test

import (
	"context"
	"os"
	"path/filepath"
	"runtime"
	"strings"
	"syscall"
	"testing"

	"example.com/minibox/box"
)

func rootBase() box.Config {
	c := base()
	c.Rootfs = rootfs
	c.ReadOnly = true
	return c
}

// freshRoot 造一个只属于当前测试的 rootfs：会往里写东西的测试用它，免得弄脏共享的那个。
func freshRoot(t *testing.T) string {
	t.Helper()
	dir := t.TempDir()
	_ = os.Chmod(dir, 0o755)
	for _, d := range []string{"bin", "etc"} {
		_ = os.MkdirAll(filepath.Join(dir, d), 0o755)
	}
	if err := os.Link(payload, filepath.Join(dir, "bin", "payload")); err != nil {
		b, _ := os.ReadFile(payload)
		if err := os.WriteFile(filepath.Join(dir, "bin", "payload"), b, 0o755); err != nil {
			t.Fatal(err)
		}
	}
	return dir
}

func TestRootfsIsolation(t *testing.T) {
	if got := txt(P(t, rootBase(), "ls", "/")); got != "<nil> [bin dev etc proc tmp]" {
		t.Fatalf("ls / = %s", got)
	}
	// /etc/passwd 在宿主上存在，在 rootfs 里没有。
	r := P(t, rootBase(), "cat", "/etc/passwd")
	if !strings.Contains(txt(r), "no such file") {
		t.Fatalf("沙箱里读到了宿主的 /etc/passwd: %s", txt(r))
	}
	m := kv(string(P(t, rootBase(), "info").Stdout))
	if m["pid"] != "1" || m["procs"] != "1" || m["cwd"] != "/" {
		t.Fatalf("info=%v", m)
	}
	// 沙箱里的 /proc/1/root 就是沙箱自己的根，里面没有宿主文件。
	r1 := P(t, rootBase(), "proc1root")
	if !strings.Contains(txt(r1), "5 项") {
		t.Fatalf("proc1root: %s", txt(r1))
	}
	t.Logf("ls / → [bin dev etc proc tmp]；cat /etc/passwd → %s", txt(r))
	t.Logf("换根 + 新 /proc 之后：pid=%s procs=%s（上一课是 %s 个宿主进程）；%s", m["pid"], m["procs"], "70 左右", txt(r1))
}

func TestForgottenProcMount(t *testing.T) {
	c := rootBase()
	c.Faults = []string{"no-proc"}
	m := kv(string(P(t, c, "info").Stdout))
	if m["procs"] != "0" {
		t.Fatalf("忘了挂 /proc 时 procs=%s，期望 0（空目录）", m["procs"])
	}
	t.Logf("故障 no-proc：/proc 是个空目录，procs=%s；很多程序（ps、Go 的 os.Executable 等）会因此出问题", m["procs"])
}

func TestOldRootMustBeUnmounted(t *testing.T) {
	c := rootBase()
	c.Faults = []string{"keep-old-root"}
	bad := txt(P(t, c, "ls", "/.pivot"))
	if !strings.Contains(bad, "etc") || !strings.Contains(bad, "usr") {
		t.Fatalf("故障版本应该能从 /.pivot 看到宿主文件系统: %s", bad)
	}
	good := txt(P(t, rootBase(), "ls", "/.pivot"))
	if !strings.Contains(good, "no such file") {
		t.Fatalf("正确版本不该有 /.pivot: %s", good)
	}
	t.Logf("故障 keep-old-root：ls /.pivot → %s", bad)
	t.Logf("正确版本：          ls /.pivot → %s", good)
}

func TestReadOnlyRoot(t *testing.T) {
	c := rootBase()
	c.Rootfs, c.ReadOnly = freshRoot(t), false
	if w := txt(P(t, c, "write", "/x")); !strings.HasSuffix(w, "→ <nil>") {
		t.Fatalf("ReadOnly=false 时应该能写: %s", w)
	}
	ro := txt(P(t, rootBase(), "write", "/x"))
	if !strings.Contains(ro, "read-only file system") {
		t.Fatalf("ReadOnly=true 时应该写失败: %s", ro)
	}
	tmp := txt(P(t, rootBase(), "write", "/tmp/x"))
	if !strings.HasSuffix(tmp, "→ <nil>") {
		t.Fatalf("/tmp 是单独的 tmpfs，应该能写: %s", tmp)
	}
	t.Logf("ReadOnly=true  写 /x   → %s", ro)
	t.Logf("ReadOnly=true  写 /tmp/x → %s（/tmp 是单独的 tmpfs）", tmp)
}

func TestBinds(t *testing.T) {
	dir := t.TempDir()
	_ = os.Chmod(dir, 0o755)
	_ = os.WriteFile(filepath.Join(dir, "hello"), []byte("hello"), 0o644)
	c := rootBase()
	c.Rootfs = freshRoot(t)
	c.Binds = map[string]string{dir: "/data"}
	if r := txt(P(t, c, "cat", "/data/hello")); !strings.Contains(r, "5 字节") {
		t.Fatalf("读绑定目录: %s", r)
	}
	w := txt(P(t, c, "write", "/data/pwn"))
	if !strings.Contains(w, "read-only file system") {
		t.Fatalf("绑定目录应该只读: %s", w)
	}
	if _, err := os.Stat(filepath.Join(dir, "pwn")); err == nil {
		t.Fatal("宿主目录里出现了沙箱写入的文件")
	}
	t.Logf("读 /data/hello → 5 字节；写 /data/pwn → %s", w)
}

func TestRWBinds(t *testing.T) {
	dir := t.TempDir()
	_ = os.Chmod(dir, 0o755)
	c := rootBase()
	c.Rootfs = freshRoot(t)
	c.RWBinds = map[string]string{dir: "/work"}
	if w := txt(P(t, c, "write", "/work/out")); !strings.HasSuffix(w, "→ <nil>") {
		t.Fatalf("读写绑定应该能写: %s", w)
	}
	b, err := os.ReadFile(filepath.Join(dir, "out"))
	if err != nil || string(b) != "hi" {
		t.Fatalf("宿主上应该看到沙箱写的文件: %q %v", b, err)
	}
	t.Logf("沙箱写 /work/out → 宿主 %s/out 的内容是 %q", dir, b)
}

// 绑定挂载的只读：一步 MS_BIND|MS_RDONLY 不生效，必须再 remount 一次。
func TestBindReadonlyNeedsRemount(t *testing.T) {
	type out struct {
		oneStep, remountErr, twoStep error
		skip                         string
	}
	ch := make(chan out, 1)
	go func() {
		runtime.LockOSThread() // 不 Unlock：线程随 goroutine 一起销毁，不会污染其他测试
		var o out
		defer func() { ch <- o }()
		if err := syscall.Unshare(syscall.CLONE_NEWNS); err != nil {
			o.skip = err.Error()
			return
		}
		_ = syscall.Mount("", "/", "", syscall.MS_REC|syscall.MS_PRIVATE, "")
		a, b := t.TempDir(), t.TempDir()
		if err := syscall.Mount(a, b, "", syscall.MS_BIND|syscall.MS_RDONLY, ""); err != nil {
			o.skip = err.Error()
			return
		}
		f1, e1 := os.Create(filepath.Join(b, "one-step"))
		if f1 != nil {
			f1.Close() // 否则 remount 只读会因"有以写方式打开的文件"返回 EBUSY
		}
		o.oneStep = e1
		o.remountErr = syscall.Mount("", b, "", syscall.MS_BIND|syscall.MS_REMOUNT|syscall.MS_RDONLY, "")
		f2, e2 := os.Create(filepath.Join(b, "two-step"))
		if f2 != nil {
			f2.Close()
		}
		o.twoStep = e2
	}()
	o := <-ch
	if o.skip != "" {
		t.Skip(o.skip)
	}
	if o.oneStep != nil || o.remountErr != nil || o.twoStep == nil {
		t.Fatalf("一步 bind+RDONLY 后写入 err=%v（期望 nil：没生效）；remount err=%v；之后写入 err=%v（期望 EROFS）", o.oneStep, o.remountErr, o.twoStep)
	}
	t.Logf("一步 bind+RDONLY 后仍可写（err=%v）；remount 之后写入 → %v", o.oneStep, o.twoStep)
}

// 挂载传播：宿主的根是 shared 时，没有 make-rprivate 就换根会失败，而且失败前的 mount 已经泄漏出去了。
// 为了不碰真实宿主，我们在测试线程自己的挂载命名空间里复现"根是 shared"的情形。
func TestPropagationLeak(t *testing.T) {
	type out struct {
		before, after int
		err           error
	}
	res := map[bool]out{}
	done := make(chan string, 1)
	go func() {
		runtime.LockOSThread() // 不 Unlock：线程随 goroutine 一起销毁
		if err := syscall.Unshare(syscall.CLONE_NEWNS); err != nil {
			done <- err.Error()
			return
		}
		// 先脱离宿主的 peer group（rprivate），再把本命名空间自己的根设为 shared（rshared）：
		// 这样泄漏最多泄漏到这个线程自己的命名空间，不会碰到真实宿主。
		_ = syscall.Mount("", "/", "", syscall.MS_REC|syscall.MS_PRIVATE, "")
		if err := syscall.Mount("", "/", "", syscall.MS_REC|syscall.MS_SHARED, ""); err != nil {
			done <- err.Error()
			return
		}
		count := func() int {
			b, _ := os.ReadFile("/proc/thread-self/mountinfo")
			return strings.Count(string(b), rootfs)
		}
		for _, noPrivate := range []bool{false, true} {
			before := count()
			c := rootBase()
			if noPrivate {
				c.Faults = []string{"no-private"}
			}
			c.Argv = []string{"/bin/payload", "info"}
			_, err := box.Run(context.Background(), c)
			res[noPrivate] = out{before, count(), err}
		}
		done <- ""
	}()
	if msg := <-done; msg != "" {
		t.Skip(msg)
	}
	good, bad := res[false], res[true]
	if good.err != nil || good.after != good.before {
		t.Fatalf("正常版本应该成功且不留挂载: %+v", good)
	}
	if bad.err == nil || !strings.Contains(bad.err.Error(), "pivot_root") || bad.after <= bad.before {
		t.Fatalf("no-private 版本应该 pivot_root 失败并泄漏挂载: %+v", bad)
	}
	t.Logf("正常（make-rprivate）：成功；含 rootfs 的挂载条目 %d → %d", good.before, good.after)
	t.Logf("故障 no-private：Run 报错 %q；挂载条目 %d → %d（已经泄漏到宿主的命名空间）", bad.err, bad.before, bad.after)
}

func TestChrootIsNotPivotRoot(t *testing.T) {
	// 沙箱里的进程是 root 且保留 CAP_SYS_CHROOT（S.2c 才会丢能力）。
	c := rootBase()
	c.Faults = []string{"chroot"}
	bad := txt(P(t, c, "chroot-escape"))
	if !strings.Contains(bad, "usr") {
		t.Fatalf("chroot 版本应该能逃逸到宿主根: %s", bad)
	}
	c.Faults = nil
	good := txt(P(t, c, "chroot-escape"))
	if !strings.Contains(good, "[bin dev etc proc tmp]") {
		t.Fatalf("pivot_root 版本不该逃逸: %s", good)
	}
	t.Logf("chroot：   %s", bad)
	t.Logf("pivot_root：%s", good)
}
```

**第 7 步：运行。**

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./box -v -count=1 -run 'Rootfs|Forgotten|OldRoot|ReadOnly|Binds|Bind|Propagation|Chroot'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestRootfsIsolation
    root_test.go:57: ls / → [bin dev etc proc tmp]；cat /etc/passwd → 读 /etc/passwd → 0 字节 err=open /etc/passwd: no such file or directory
    root_test.go:58: 换根 + 新 /proc 之后：pid=1 procs=1（上一课是 70 左右 个宿主进程）；读 /proc/1/root/ → 5 项 err=<nil>
--- PASS: TestRootfsIsolation (0.03s)
=== RUN   TestForgottenProcMount
    root_test.go:68: 故障 no-proc：/proc 是个空目录，procs=0；很多程序（ps、Go 的 os.Executable 等）会因此出问题
--- PASS: TestForgottenProcMount (0.01s)
=== RUN   TestOldRootMustBeUnmounted
    root_test.go:82: 故障 keep-old-root：ls /.pivot → <nil> [bin bin.usr-is-merged boot container_info.json dev etc home lib lib.usr-is-merged lib64 lost+found media mnt nix old_root opt proc root run sbin sbin.usr-is-merged srv sys tmp usr var]
    root_test.go:83: 正确版本：          ls /.pivot → open /.pivot: no such file or directory []
--- PASS: TestOldRootMustBeUnmounted (0.01s)
=== RUN   TestReadOnlyRoot
    root_test.go:100: ReadOnly=true  写 /x   → 写 /x → open /x: read-only file system
    root_test.go:101: ReadOnly=true  写 /tmp/x → 写 /tmp/x → <nil>（/tmp 是单独的 tmpfs）
--- PASS: TestReadOnlyRoot (0.02s)
=== RUN   TestBinds
    root_test.go:121: 读 /data/hello → 5 字节；写 /data/pwn → 写 /data/pwn → open /data/pwn: read-only file system
--- PASS: TestBinds (0.02s)
=== RUN   TestRWBinds
    root_test.go:137: 沙箱写 /work/out → 宿主 /tmp/TestRWBinds4064668797/001/out 的内容是 "hi"
--- PASS: TestRWBinds (0.01s)
=== RUN   TestBindReadonlyNeedsRemount
    root_test.go:180: 一步 bind+RDONLY 后仍可写（err=<nil>）；remount 之后写入 → open /tmp/TestBindReadonlyNeedsRemount1627114419/002/two-step: read-only file system
--- PASS: TestBindReadonlyNeedsRemount (0.00s)
=== RUN   TestPropagationLeak
    root_test.go:231: 正常（make-rprivate）：成功；含 rootfs 的挂载条目 0 → 0
    root_test.go:232: 故障 no-private：Run 报错 "pivot_root: invalid argument"；挂载条目 0 → 16（已经泄漏到宿主的命名空间）
--- PASS: TestPropagationLeak (0.01s)
=== RUN   TestChrootIsNotPivotRoot
    root_test.go:248: chroot：   chroot(.) → <nil>；现在看到的 / = [bin bin.usr-is-merged boot container_info.json dev etc home lib lib.usr-is-merged lib64 lost+found media mnt nix old_root opt proc root run sbin sbin.usr-is-merged srv sys tmp usr var]
    root_test.go:249: pivot_root：chroot(.) → <nil>；现在看到的 / = [bin dev etc proc tmp]
--- PASS: TestChrootIsNotPivotRoot (0.01s)
PASS
ok  	example.com/minibox/box	0.491s
```

运行：

```bash
go test ./box -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/minibox/box	4.869s
```

---

## 8. 巩固实验（选做，跟敲完成后再做；60–90 分钟）

1. **实现标准 `setupRoot`**：完整推演 `bind` 新根 → 挂载专用 `/proc` 与精简 `/dev`（仅包含 `null`/`zero`/`urandom`/`random`）→ 挂载隔离 `/tmp` tmpfs → `pivot_root` 换根 → 物理 `umount` 卸载并删除旧根残留。
2. **编写深度防逃逸测试组**：
    - ① 在沙箱内执行 `chroot(.)`，断言看到的根目录列表依然是沙箱内部视图；
    - ② 读取宿主机绝对路径 `/etc/passwd`，断言返回 `ENOENT`（文件不存在）；
    - ③ 列举 `/.pivot` 目录，断言返回 `ENOENT`，证明旧根已被物理拔除；
    - ④ 遍历 `/proc/1/root/`，断言符号链接指向的是沙箱自身的根。
3. **注入双重高危故障**：
    - 注入 `keep-old-root`，断言旧根残留能让沙箱直接遍历宿主全局文件；
    - 注入 `chroot`，断言沙箱能利用经典二次逃逸跳出围栏。
4. **验证只读文件系统与二次 Remount 陷阱**：
    - 断言根目录只读时写 `/x` 失败，但写 `/tmp/x` 成功；
    - 编写专项测试证明单步 `MS_BIND | MS_RDONLY` 无法阻止写入，唯有经过二次 `MS_REMOUNT` 后写入才会报错 `EROFS`。
5. **挂载传播泄漏复现**：
    - 在 `rshared` 根环境下对比 `no-private` 故障注入与正常版本的挂载条目变化，确认 16 条挂载点泄漏回宿主的实况与防护效果。

---

## 9. 艾宾浩斯复习区

- **次日复习点**：
    - 用自己的话描述沙箱初始化阶段处理挂载树的严格顺序是什么？每一步分别封堵了什么安全漏洞？
    - 为什么单步执行 `mount(src, dst, "", MS_BIND | MS_RDONLY, "")` 会失效？内核在第二步做了什么？
- **第 4 天复习点**：
    - 默写出 `setupRoot` 内部换根的全套步骤，并画图向同事解释为什么仅凭 `chroot` 无法阻挡 root 权限逃逸。
- 答案要点（先自己做，再看答案）
    1. chroot 只改根目录指针，旧挂载树仍在，保留能力可以再 chroot 到上层；pivot_root 交换挂载树并卸载旧根后，没有路径指回宿主。
    2. 不可靠：root 可以直接 chmod 回来、或通过其他路径访问；应卸载而不是靠权限。
    3. 沙箱里的 mount/umount 会传播回宿主，污染宿主的挂载表（本课实测 0 → 16 条泄漏）。
    4. 根可写会让沙箱写入 rootfs 的共享副本，影响其他沙箱或下次运行；tmpfs 随沙箱销毁，大小上限也避免占满磁盘。

> ⚠️
>
> **需核对**：以上在 Linux 6.18 / Go 1.24.7 / root 下实测，课程基线 Go 1.27.1 未验证。本机没有 SELinux/AppArmor，加固系统上 mount 行为可能不同。overlayfs、rootfs 镜像分发、符号链接/路径穿越（TOCTOU）等生产话题本课没有覆盖。minibox 不是生产隔离方案。

---

上一篇：[S.2a 隔离：namespace、PID 1 与用户命名空间](S.2a-%E9%9A%94%E7%A6%BB%EF%BC%9Anamespace%E3%80%81PID-1-%E4%B8%8E%E7%94%A8%E6%88%B7%E5%91%BD%E5%90%8D%E7%A9%BA%E9%97%B4.md)　｜　下一篇：[S.2c 能力裁剪、no_new_privs 与 seccomp BPF 拒绝清单](S.2c-%E8%83%BD%E5%8A%9B%E8%A3%81%E5%89%AA%E3%80%81no_new_privs-%E4%B8%8E-seccomp-BPF-%E6%8B%92%E7%BB%9D%E6%B8%85%E5%8D%95.md)
