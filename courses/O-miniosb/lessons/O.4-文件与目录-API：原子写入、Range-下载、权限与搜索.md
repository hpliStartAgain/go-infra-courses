# O.4 文件与目录 API：原子写入、Range 下载、权限与搜索

> 必修 ｜ 建议 90 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 90 分钟｜前置：O.1｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

execd 的 `/files` 与 `/directories` 接口：批量查元信息、multipart 上传、支持 `Range` 的下载、删除、移动、改权限、按文件名搜索、批量替换、建/删目录。重点不是接口数量，而是写文件时的工程细节：**同目录临时文件 + rename 的原子写入**、流式 multipart、权限位的 JSON 表示（`755` 当八进制）、统一的错误映射。

## 为什么要有这一课（和你的工作的联系）

“写到一半崩了留下半截文件”和“上传把内存吃光”是文件类服务最常见的两个线上事故。原子写入、流式处理、错误映射这三招，同样适用于你写任何配置下发、制品上传、日志落盘的代码。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `04-o4`。
**这一课做什么。** agent 在沙箱里不只是跑命令，还要**读写文件**：把代码上传进去、把产物下载出来、改一处配置、找一个文件。OpenSandbox 的 execd 为此提供一组 `/files` 和 `/directories` 接口，这一课全部复刻：

| 接口 | 作用 |
| --- | --- |
| `GET /files/info?path=a&path=b` | 批量查文件元信息（大小、权限、属主、修改时间） |
| `POST /files/upload` | multipart 上传，每个文件前面带一个 `metadata` JSON（路径、权限、属主） |
| `GET /files/download?path=` | 下载，支持 `Range`（断点续传、只取一段） |
| `DELETE /files?path=` | 删文件（幂等） |
| `POST /files/mv` | 批量移动/重命名 |
| `POST /files/permissions` | 批量 chmod/chown |
| `GET /files/search?path=&pattern=` | 在目录下按文件名通配符搜索 |
| `POST /files/replace` | 批量字符串替换 |
| `POST /directories` / `DELETE /directories` | 建目录（含父级）/ 递归删目录 |

这里最值得学的不是接口数量，而是几个**写文件时的工程细节**：

1. **原子写入**：先写同目录下的临时文件，成功后再 `rename` 覆盖。写到一半断网/崩溃，目标文件要么是旧的、要么是新的，**绝不会是半截**。
2. **流式处理 multipart**：用 `r.MultipartReader()` 一块一块读，不把整个上传读进内存；
3. **权限位的 JSON 表示**：用户习惯写 `"mode": 755`（八进制数字写成十进制数字），内部要转成 `os.FileMode(0o755)`；
4. **错误映射**：把 `fs.ErrNotExist`、`fs.ErrPermission` 统一翻译成 404/403，而不是到处写 `if os.IsNotExist`。

**第 1 步：基础工具——错误映射、路径校验、权限位转换、文件信息。**

`apiError` 是一个自带 HTTP 状态码的 `error`；`writeErr` 一个函数收口所有错误响应：认识 `apiError` 就用它的状态码，认识 `fs.ErrNotExist` / `fs.ErrPermission` 就翻成 404 / 403，其余才是 500。这样每个 handler 里只要 `if err != nil { writeErr(w, err); return }`。

`cleanPath` 要求**绝对路径**。注意 execd 不是 chroot——它能访问整个沙箱文件系统。安全边界是"沙箱本身"（容器/microVM）和访问令牌，而不是在 execd 里过滤 `..`。要求绝对路径只是为了避免"相对于哪个目录"的歧义。

**新建 `execd/fsutil.go`**

```go
package execd

import (
	"errors"
	"io/fs"
	"net/http"
	"os"
	"os/user"
	"path/filepath"
	"strconv"
	"syscall"
	"time"

	"example.com/miniosb/internal/httpx"
)

// apiError 是自带 HTTP 状态码的错误。
type apiError struct {
	Status int
	Code   string
	Msg    string
}

func (e *apiError) Error() string { return e.Msg }

func badRequest(code, msg string) error { return &apiError{http.StatusBadRequest, code, msg} }

// writeErr 把任意 error 翻译成统一格式的 HTTP 响应。
func writeErr(w http.ResponseWriter, err error) {
	var ae *apiError
	switch {
	case errors.As(err, &ae):
		httpx.WriteError(w, ae.Status, ae.Code, ae.Msg)
	case errors.Is(err, fs.ErrNotExist):
		httpx.WriteError(w, http.StatusNotFound, "FILE_NOT_FOUND", err.Error())
	case errors.Is(err, fs.ErrPermission):
		httpx.WriteError(w, http.StatusForbidden, "PERMISSION_DENIED", err.Error())
	default:
		httpx.WriteError(w, http.StatusInternalServerError, "RUNTIME_ERROR", err.Error())
	}
}

// cleanPath 要求绝对路径并规范化。
func cleanPath(p string) (string, error) {
	if p == "" {
		return "", badRequest("MISSING_QUERY_PARAMETER", "path is required")
	}
	if !filepath.IsAbs(p) {
		return "", badRequest("INVALID_FILE_PATH", "path must be absolute: "+p)
	}
	return filepath.Clean(p), nil
}

// queryPaths 取出所有 path= 参数（可重复），逐个校验。
func queryPaths(r *http.Request) ([]string, error) {
	raw := r.URL.Query()["path"]
	if len(raw) == 0 {
		return nil, badRequest("MISSING_QUERY_PARAMETER", "path is required")
	}
	out := make([]string, 0, len(raw))
	for _, p := range raw {
		c, err := cleanPath(p)
		if err != nil {
			return nil, err
		}
		out = append(out, c)
	}
	return out, nil
}

// 权限位在 JSON 里写成 755 这样的十进制数字（其实是八进制的数位），内部是 os.FileMode(0o755)。

func modeToInt(m fs.FileMode) int {
	n, _ := strconv.Atoi(strconv.FormatUint(uint64(m.Perm()), 8))
	return n
}

func intToMode(n int) (fs.FileMode, error) {
	u, err := strconv.ParseUint(strconv.Itoa(n), 8, 32)
	if err != nil || u > 0o777 {
		return 0, badRequest("INVALID_REQUEST_BODY", "mode must look like 644 or 755, got "+strconv.Itoa(n))
	}
	return fs.FileMode(u), nil
}

// FileInfo 是文件元信息。
type FileInfo struct {
	Path       string    `json:"path"`
	Size       int64     `json:"size"`
	Mode       int       `json:"mode"`
	Owner      string    `json:"owner"`
	Group      string    `json:"group"`
	ModifiedAt time.Time `json:"modified_at"`
	IsDir      bool      `json:"is_dir"`
}

func infoFor(path string, fi fs.FileInfo) FileInfo {
	out := FileInfo{Path: path, Size: fi.Size(), Mode: modeToInt(fi.Mode()), ModifiedAt: fi.ModTime().UTC(), IsDir: fi.IsDir()}
	if st, ok := fi.Sys().(*syscall.Stat_t); ok {
		out.Owner, out.Group = strconv.Itoa(int(st.Uid)), strconv.Itoa(int(st.Gid))
		if u, err := user.LookupId(out.Owner); err == nil {
			out.Owner = u.Username
		}
		if g, err := user.LookupGroupId(out.Group); err == nil {
			out.Group = g.Name
		}
	}
	return out
}

func statInfo(path string) (FileInfo, error) {
	fi, err := os.Stat(path)
	if err != nil {
		return FileInfo{}, err
	}
	return infoFor(path, fi), nil
}

// applyOwner 按名字修改属主/属组；空串表示不改。
func applyOwner(path, owner, group string) error {
	if owner == "" && group == "" {
		return nil
	}
	uid, gid := -1, -1
	if owner != "" {
		u, err := user.Lookup(owner)
		if err != nil {
			return badRequest("INVALID_REQUEST_BODY", "unknown user "+owner)
		}
		uid, _ = strconv.Atoi(u.Uid)
	}
	if group != "" {
		g, err := user.LookupGroup(group)
		if err != nil {
			return badRequest("INVALID_REQUEST_BODY", "unknown group "+group)
		}
		gid, _ = strconv.Atoi(g.Gid)
	}
	return os.Chown(path, uid, gid)
}
```

**第 2 步：原子写入。** 整个文件 API 里最重要的 25 行：

1. 临时文件必须建在**目标文件的同一目录**——`rename` 只有在同一个文件系统内才是原子的，跨文件系统会退化成"复制+删除"（`/tmp` 和目标目录往往不在同一个文件系统）；
2. 任何一步失败，`defer` 里都要把临时文件删掉，否则上传失败会留下一堆 `.upload-xxxx` 垃圾；
3. 顺序是：写入 → `Chmod` → `Chown` → `Close` → `Rename`。权限和属主要在**改名之前**设好——否则有一瞬间，别的进程能看到一个权限不对的完整文件；
4. `os.CreateTemp` 创建的文件权限是 `0600`，所以不显式 `Chmod` 的话，上传的文件会变成只有属主能读，这是个常见的坑。

**新建 `execd/fswrite.go`**

```go
package execd

import (
	"io"
	"io/fs"
	"os"
	"path/filepath"
)

// writeAtomic 把 src 的内容原子地写到 path：先写同目录临时文件，设好权限，最后 rename。
// 失败时目标文件保持原样，临时文件被清理。
func writeAtomic(path string, src io.Reader, mode fs.FileMode, owner, group string) (err error) {
	dir := filepath.Dir(path)
	if err = os.MkdirAll(dir, 0o755); err != nil {
		return err
	}
	tmp, err := os.CreateTemp(dir, ".upload-*")
	if err != nil {
		return err
	}
	defer func() {
		if err != nil {
			tmp.Close()
			os.Remove(tmp.Name())
		}
	}()
	if _, err = io.Copy(tmp, src); err != nil {
		return err
	}
	if err = tmp.Chmod(mode); err != nil {
		return err
	}
	if err = applyOwner(tmp.Name(), owner, group); err != nil {
		return err
	}
	if err = tmp.Close(); err != nil {
		return err
	}
	return os.Rename(tmp.Name(), path)
}
```

**第 3 步：上传、下载、元信息。**

**上传**的协议是：multipart 里 `metadata` 和 `file` 两种 part **成对出现**，`metadata` 在前。我们用 `MultipartReader` 流式处理——`NextPart()` 返回的 `part` 就是一个 `io.Reader`，直接喂给 `writeAtomic`，文件内容从网络一路流到磁盘，内存里始终只有一个小缓冲区。如果用 `r.ParseMultipartForm`，它会把文件缓存到内存/临时文件里，大文件很浪费。

**下载**用 `http.ServeContent`：它自动处理 `Range`（返回 `206`）、`If-Modified-Since`、`Content-Type` 嗅探。前提是传一个 `io.ReadSeeker`，`*os.File` 正好是。

**新建 `execd/files.go`**

```go
package execd

import (
	"encoding/json"
	"io"
	"net/http"
	"os"
	"path/filepath"

	"example.com/miniosb/internal/httpx"
)

type uploadMeta struct {
	Path  string `json:"path"`
	Mode  int    `json:"mode"`
	Owner string `json:"owner"`
	Group string `json:"group"`
}

func (s *Server) handleInfo(w http.ResponseWriter, r *http.Request) {
	paths, err := queryPaths(r)
	if err != nil {
		writeErr(w, err)
		return
	}
	out := make(map[string]FileInfo, len(paths))
	for _, p := range paths {
		fi, err := statInfo(p)
		if err != nil {
			writeErr(w, err)
			return
		}
		out[p] = fi
	}
	httpx.WriteJSON(w, http.StatusOK, out)
}

func (s *Server) handleUpload(w http.ResponseWriter, r *http.Request) {
	mr, err := r.MultipartReader()
	if err != nil {
		writeErr(w, badRequest("INVALID_REQUEST_BODY", "expected multipart/form-data: "+err.Error()))
		return
	}
	var meta *uploadMeta
	var saved []FileInfo
	for {
		part, err := mr.NextPart()
		if err == io.EOF {
			break
		}
		if err != nil {
			writeErr(w, badRequest("INVALID_REQUEST_BODY", err.Error()))
			return
		}
		switch part.FormName() {
		case "metadata":
			var m uploadMeta
			if err := json.NewDecoder(io.LimitReader(part, 64<<10)).Decode(&m); err != nil {
				writeErr(w, badRequest("INVALID_REQUEST_BODY", "bad metadata: "+err.Error()))
				return
			}
			meta = &m
		case "file":
			if meta == nil {
				writeErr(w, badRequest("INVALID_REQUEST_BODY", "a metadata part must come before each file part"))
				return
			}
			fi, err := s.saveUpload(meta, part)
			meta = nil
			if err != nil {
				writeErr(w, err)
				return
			}
			saved = append(saved, fi)
		}
	}
	if meta != nil {
		writeErr(w, badRequest("INVALID_REQUEST_BODY", "metadata without a file part"))
		return
	}
	httpx.WriteJSON(w, http.StatusOK, map[string]any{"uploaded": saved})
}

func (s *Server) saveUpload(m *uploadMeta, body io.Reader) (FileInfo, error) {
	path, err := cleanPath(m.Path)
	if err != nil {
		return FileInfo{}, err
	}
	mode := os.FileMode(0o644)
	if m.Mode != 0 {
		if mode, err = intToMode(m.Mode); err != nil {
			return FileInfo{}, err
		}
	}
	if err := writeAtomic(path, body, mode, m.Owner, m.Group); err != nil {
		return FileInfo{}, err
	}
	return statInfo(path)
}

func (s *Server) handleDownload(w http.ResponseWriter, r *http.Request) {
	paths, err := queryPaths(r)
	if err != nil || len(paths) != 1 {
		writeErr(w, badRequest("INVALID_REQUEST_BODY", "exactly one path is required"))
		return
	}
	f, err := os.Open(paths[0])
	if err != nil {
		writeErr(w, err)
		return
	}
	defer f.Close()
	fi, err := f.Stat()
	if err != nil {
		writeErr(w, err)
		return
	}
	if fi.IsDir() {
		writeErr(w, badRequest("INVALID_FILE_PATH", "is a directory"))
		return
	}
	w.Header().Set("Content-Disposition", `attachment; filename="`+filepath.Base(paths[0])+`"`)
	http.ServeContent(w, r, filepath.Base(paths[0]), fi.ModTime(), f) // 自动处理 Range / If-Modified-Since
}
```

**第 4 步：删除、移动、改权限、搜索、替换、目录。** 每个都不长，但有几个决定值得说：

- **删除是幂等的**：文件已经不在了就当成功。agent 重试时不应因为"上次其实已经删掉了"而报错。但**不允许用 `DELETE /files` 删目录**（`os.Remove` 能删空目录，所以要先自己 `Stat` 判断），删目录走 `/directories`，让"我要递归删除"这个意图是显式的。
- **`DELETE /directories` 拒绝 `/`**：`RemoveAll("/")` 是灾难。这是一道便宜的保险。
- **批量接口的原则**：一次请求里的多个操作**按顺序执行，遇到第一个错误就停**，已完成的不回滚。这与 OpenSandbox 一致，调用方通过错误信息知道做到哪一步。
- **搜索**用 `filepath.WalkDir`，只匹配文件名（`filepath.Match`），结果限量，防止在 `/` 下搜 `*` 把 execd 拖死。
- **替换**保留原文件的权限，并且也是原子写入。

**新建 `execd/fsops.go`**

```go
package execd

import (
	"encoding/json"
	"io/fs"
	"net/http"
	"os"
	"path/filepath"
	"strings"

	"example.com/miniosb/internal/httpx"
)

const (
	maxSearchResults = 5000
	maxReplaceSize   = 32 << 20
)

func decodeBody(r *http.Request, v any) error {
	if err := json.NewDecoder(http.MaxBytesReader(nil, r.Body, 1<<20)).Decode(v); err != nil {
		return badRequest("INVALID_REQUEST_BODY", err.Error())
	}
	return nil
}

func (s *Server) handleDeleteFiles(w http.ResponseWriter, r *http.Request) {
	paths, err := queryPaths(r)
	if err != nil {
		writeErr(w, err)
		return
	}
	for _, p := range paths {
		fi, err := os.Lstat(p)
		if os.IsNotExist(err) {
			continue // 幂等：已经不在了
		}
		if err != nil {
			writeErr(w, err)
			return
		}
		if fi.IsDir() {
			writeErr(w, badRequest("INVALID_FILE_PATH", p+" is a directory; use DELETE /directories"))
			return
		}
		if err := os.Remove(p); err != nil {
			writeErr(w, err)
			return
		}
	}
	httpx.WriteJSON(w, http.StatusOK, map[string]string{"status": "ok"})
}

func (s *Server) handleMove(w http.ResponseWriter, r *http.Request) {
	var ops []struct {
		Src  string `json:"src"`
		Dest string `json:"dest"`
	}
	if err := decodeBody(r, &ops); err != nil {
		writeErr(w, err)
		return
	}
	for _, op := range ops {
		src, err := cleanPath(op.Src)
		if err != nil {
			writeErr(w, err)
			return
		}
		dst, err := cleanPath(op.Dest)
		if err != nil {
			writeErr(w, err)
			return
		}
		if err := os.MkdirAll(filepath.Dir(dst), 0o755); err != nil {
			writeErr(w, err)
			return
		}
		if err := os.Rename(src, dst); err != nil {
			writeErr(w, err)
			return
		}
	}
	httpx.WriteJSON(w, http.StatusOK, map[string]string{"status": "ok"})
}

type permReq struct {
	Mode  int    `json:"mode"`
	Owner string `json:"owner"`
	Group string `json:"group"`
}

func (s *Server) handlePermissions(w http.ResponseWriter, r *http.Request) {
	var req map[string]permReq
	if err := decodeBody(r, &req); err != nil {
		writeErr(w, err)
		return
	}
	for raw, pr := range req {
		p, err := cleanPath(raw)
		if err != nil {
			writeErr(w, err)
			return
		}
		if pr.Mode != 0 {
			mode, err := intToMode(pr.Mode)
			if err != nil {
				writeErr(w, err)
				return
			}
			if err := os.Chmod(p, mode); err != nil {
				writeErr(w, err)
				return
			}
		}
		if err := applyOwner(p, pr.Owner, pr.Group); err != nil {
			writeErr(w, err)
			return
		}
	}
	httpx.WriteJSON(w, http.StatusOK, map[string]string{"status": "ok"})
}

func (s *Server) handleSearch(w http.ResponseWriter, r *http.Request) {
	root, err := cleanPath(r.URL.Query().Get("path"))
	if err != nil {
		writeErr(w, err)
		return
	}
	pattern := r.URL.Query().Get("pattern")
	if pattern == "" {
		pattern = "*"
	}
	if _, err := filepath.Match(pattern, "x"); err != nil {
		writeErr(w, badRequest("INVALID_REQUEST_BODY", "bad pattern: "+err.Error()))
		return
	}
	if _, err := os.Stat(root); err != nil {
		writeErr(w, err)
		return
	}
	out := []FileInfo{}
	_ = filepath.WalkDir(root, func(p string, d fs.DirEntry, err error) error {
		if err != nil {
			return nil // 读不了的子目录跳过，不中断整个搜索
		}
		if d.IsDir() {
			return nil
		}
		if ok, _ := filepath.Match(pattern, d.Name()); ok {
			if fi, err := d.Info(); err == nil {
				out = append(out, infoFor(p, fi))
			}
		}
		if len(out) >= maxSearchResults {
			return filepath.SkipAll
		}
		return nil
	})
	httpx.WriteJSON(w, http.StatusOK, out)
}

func (s *Server) handleReplace(w http.ResponseWriter, r *http.Request) {
	var req map[string]struct {
		Old string `json:"old"`
		New string `json:"new"`
	}
	if err := decodeBody(r, &req); err != nil {
		writeErr(w, err)
		return
	}
	counts := map[string]int{}
	for raw, rep := range req {
		p, err := cleanPath(raw)
		if err != nil {
			writeErr(w, err)
			return
		}
		if rep.Old == "" {
			writeErr(w, badRequest("INVALID_REQUEST_BODY", "old must not be empty"))
			return
		}
		fi, err := os.Stat(p)
		if err != nil {
			writeErr(w, err)
			return
		}
		if fi.Size() > maxReplaceSize {
			writeErr(w, badRequest("INVALID_REQUEST_BODY", p+" is too large to edit in place"))
			return
		}
		data, err := os.ReadFile(p)
		if err != nil {
			writeErr(w, err)
			return
		}
		n := strings.Count(string(data), rep.Old)
		counts[p] = n
		if n == 0 {
			continue
		}
		out := strings.ReplaceAll(string(data), rep.Old, rep.New)
		fin := infoFor(p, fi)
		if err := writeAtomic(p, strings.NewReader(out), fi.Mode().Perm(), fin.Owner, fin.Group); err != nil {
			writeErr(w, err)
			return
		}
	}
	httpx.WriteJSON(w, http.StatusOK, map[string]any{"replaced": counts})
}

func (s *Server) handleMkdir(w http.ResponseWriter, r *http.Request) {
	var req map[string]permReq
	if err := decodeBody(r, &req); err != nil {
		writeErr(w, err)
		return
	}
	for raw, pr := range req {
		p, err := cleanPath(raw)
		if err != nil {
			writeErr(w, err)
			return
		}
		mode := os.FileMode(0o755)
		if pr.Mode != 0 {
			if mode, err = intToMode(pr.Mode); err != nil {
				writeErr(w, err)
				return
			}
		}
		if err := os.MkdirAll(p, mode); err != nil {
			writeErr(w, err)
			return
		}
		if err := applyOwner(p, pr.Owner, pr.Group); err != nil {
			writeErr(w, err)
			return
		}
	}
	httpx.WriteJSON(w, http.StatusOK, map[string]string{"status": "ok"})
}

func (s *Server) handleRmdir(w http.ResponseWriter, r *http.Request) {
	paths, err := queryPaths(r)
	if err != nil {
		writeErr(w, err)
		return
	}
	for _, p := range paths {
		if p == "/" {
			writeErr(w, badRequest("INVALID_FILE_PATH", "refusing to remove /"))
			return
		}
		if err := os.RemoveAll(p); err != nil {
			writeErr(w, err)
			return
		}
	}
	httpx.WriteJSON(w, http.StatusOK, map[string]string{"status": "ok"})
}
```

**修改 `execd/server.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	s.mux.HandleFunc("GET /command/{a}/{b}", s.routeCommandGet)
```

新：

```go
	s.mux.HandleFunc("GET /command/{a}/{b}", s.routeCommandGet)

	s.mux.HandleFunc("GET /files/info", s.handleInfo)
	s.mux.HandleFunc("POST /files/upload", s.handleUpload)
	s.mux.HandleFunc("GET /files/download", s.handleDownload)
	s.mux.HandleFunc("DELETE /files", s.handleDeleteFiles)
	s.mux.HandleFunc("POST /files/mv", s.handleMove)
	s.mux.HandleFunc("POST /files/permissions", s.handlePermissions)
	s.mux.HandleFunc("GET /files/search", s.handleSearch)
	s.mux.HandleFunc("POST /files/replace", s.handleReplace)
	s.mux.HandleFunc("POST /directories", s.handleMkdir)
	s.mux.HandleFunc("DELETE /directories", s.handleRmdir)
```

**第 5 步：测试。** 重点放在原子性和边界上：

- **上传中断不破坏旧文件**：手工拼一个被截断的 multipart 请求体（没有结束边界），断言旧内容还在、目录里没有 `.upload-*` 残留；
- **Range 下载**返回 `206` 和正确的字节；
- **上传的文件权限**确实是 `metadata` 里指定的，没指定则是 `0644`（而不是 `CreateTemp` 的 `0600`）；
- 删除的幂等性、目录误删保护、批量操作的"遇错即停"；
- `chown` 只有 root 才能做，测试里检测一下，不是 root 就跳过。

**新建 `execd/files_test.go`**

```go
package execd

import (
	"bytes"
	"encoding/json"
	"io"
	"mime/multipart"
	"net/http"
	"net/http/httptest"
	"net/url"
	"os"
	"os/user"
	"path/filepath"
	"strings"
	"testing"
)

func call(t *testing.T, ts *httptest.Server, method, path, ctype string, body io.Reader, hdr ...string) (int, []byte, http.Header) {
	t.Helper()
	req, err := http.NewRequest(method, ts.URL+path, body)
	if err != nil {
		t.Fatal(err)
	}
	if ctype != "" {
		req.Header.Set("Content-Type", ctype)
	}
	for i := 0; i+1 < len(hdr); i += 2 {
		req.Header.Set(hdr[i], hdr[i+1])
	}
	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	b, _ := io.ReadAll(resp.Body)
	return resp.StatusCode, b, resp.Header
}

func doJSON(t *testing.T, ts *httptest.Server, method, path string, v any) (int, []byte) {
	t.Helper()
	b, _ := json.Marshal(v)
	code, out, _ := call(t, ts, method, path, "application/json", bytes.NewReader(b))
	return code, out
}

// upload 上传一个文件，metadata 用 map 描述。
func upload(t *testing.T, ts *httptest.Server, meta map[string]any, content string) (int, []byte) {
	t.Helper()
	var buf bytes.Buffer
	mw := multipart.NewWriter(&buf)
	m, _ := mw.CreateFormField("metadata")
	json.NewEncoder(m).Encode(meta)
	f, _ := mw.CreateFormFile("file", "x")
	io.WriteString(f, content)
	mw.Close()
	code, out, _ := call(t, ts, "POST", "/files/upload", mw.FormDataContentType(), &buf)
	return code, out
}

func q(paths ...string) string {
	v := url.Values{}
	for _, p := range paths {
		v.Add("path", p)
	}
	return "?" + v.Encode()
}

func TestUploadInfoDownload(t *testing.T) {
	ts := startServer(t, Config{})
	p := filepath.Join(t.TempDir(), "deep", "er", "hello.txt") // 父目录不存在，应自动创建
	if code, out := upload(t, ts, map[string]any{"path": p, "mode": 640}, "abcdefg"); code != 200 {
		t.Fatalf("上传 = %d %s", code, out)
	}
	code, out, _ := call(t, ts, "GET", "/files/info"+q(p), "", nil)
	var info map[string]FileInfo
	json.Unmarshal(out, &info)
	if code != 200 || info[p].Size != 7 || info[p].Mode != 640 || info[p].IsDir {
		t.Fatalf("info = %d %s", code, out)
	}
	code, out, _ = call(t, ts, "GET", "/files/download"+q(p), "", nil)
	if code != 200 || string(out) != "abcdefg" {
		t.Fatalf("下载 = %d %q", code, out)
	}
	code, out, h := call(t, ts, "GET", "/files/download"+q(p), "", nil, "Range", "bytes=2-4")
	if code != 206 || string(out) != "cde" || h.Get("Content-Range") != "bytes 2-4/7" {
		t.Fatalf("Range 下载 = %d %q %q", code, out, h.Get("Content-Range"))
	}
}

func TestUploadDefaultModeIs0644(t *testing.T) {
	ts := startServer(t, Config{})
	p := filepath.Join(t.TempDir(), "f")
	upload(t, ts, map[string]any{"path": p}, "x")
	fi, _ := os.Stat(p)
	if fi.Mode().Perm() != 0o644 {
		t.Fatalf("默认权限 = %v（CreateTemp 的 0600 泄漏出来了？）", fi.Mode().Perm())
	}
}

func TestUploadValidation(t *testing.T) {
	ts := startServer(t, Config{})
	dir := t.TempDir()
	for name, meta := range map[string]map[string]any{
		"相对路径":    {"path": "rel/x"},
		"空路径":     {"path": ""},
		"非法 mode": {"path": filepath.Join(dir, "x"), "mode": 999},
	} {
		if code, _ := upload(t, ts, meta, "x"); code != 400 {
			t.Errorf("%s: 状态码 = %d，期望 400", name, code)
		}
	}
	code, _, _ := call(t, ts, "POST", "/files/upload", "application/json", strings.NewReader("{}"))
	if code != 400 {
		t.Errorf("非 multipart 请求 = %d，期望 400", code)
	}
}

func TestAbortedUploadKeepsOldFileAndLeavesNoTemp(t *testing.T) {
	ts := startServer(t, Config{})
	dir := t.TempDir()
	p := filepath.Join(dir, "keep.txt")
	os.WriteFile(p, []byte("OLD"), 0o644)

	// 手工拼一个被截断的 multipart：文件内容写到一半，没有结束边界。
	body := "--B\r\nContent-Disposition: form-data; name=\"metadata\"\r\n\r\n" +
		`{"path":"` + p + `"}` + "\r\n" +
		"--B\r\nContent-Disposition: form-data; name=\"file\"; filename=\"x\"\r\n\r\nNEW-HALF"
	code, _, _ := call(t, ts, "POST", "/files/upload", "multipart/form-data; boundary=B", strings.NewReader(body))
	if code < 400 {
		t.Fatalf("被截断的上传应报错，得到 %d", code)
	}
	if b, _ := os.ReadFile(p); string(b) != "OLD" {
		t.Fatalf("旧文件被破坏: %q", b)
	}
	ents, _ := os.ReadDir(dir)
	if len(ents) != 1 {
		t.Fatalf("目录里有残留的临时文件: %v", ents)
	}
}

func TestMultipleFilesInOneUpload(t *testing.T) {
	ts := startServer(t, Config{})
	dir := t.TempDir()
	var buf bytes.Buffer
	mw := multipart.NewWriter(&buf)
	for _, n := range []string{"a", "b"} {
		m, _ := mw.CreateFormField("metadata")
		io.WriteString(m, `{"path":"`+filepath.Join(dir, n)+`"}`)
		f, _ := mw.CreateFormFile("file", n)
		io.WriteString(f, "content-"+n)
	}
	mw.Close()
	if code, out, _ := call(t, ts, "POST", "/files/upload", mw.FormDataContentType(), &buf); code != 200 {
		t.Fatalf("%d %s", code, out)
	}
	if b, _ := os.ReadFile(filepath.Join(dir, "b")); string(b) != "content-b" {
		t.Fatalf("b = %q", b)
	}
}

func TestInfoMissingAndMulti(t *testing.T) {
	ts := startServer(t, Config{})
	dir := t.TempDir()
	os.WriteFile(filepath.Join(dir, "a"), []byte("1"), 0o644)
	if code, _, _ := call(t, ts, "GET", "/files/info"+q(filepath.Join(dir, "a"), filepath.Join(dir, "nope")), "", nil); code != 404 {
		t.Fatalf("有一个不存在应 404，得到 %d", code)
	}
	if code, _, _ := call(t, ts, "GET", "/files/info", "", nil); code != 400 {
		t.Fatalf("缺 path 应 400，得到 %d", code)
	}
	if code, _, _ := call(t, ts, "GET", "/files/download"+q(dir), "", nil); code != 400 {
		t.Fatalf("下载目录应 400，得到 %d", code)
	}
}

func TestDeleteIsIdempotentButNotForDirs(t *testing.T) {
	ts := startServer(t, Config{})
	dir := t.TempDir()
	f := filepath.Join(dir, "f")
	os.WriteFile(f, nil, 0o644)
	for i := 0; i < 2; i++ {
		if code, _, _ := call(t, ts, "DELETE", "/files"+q(f), "", nil); code != 200 {
			t.Fatalf("第 %d 次删除 = %d", i+1, code)
		}
	}
	if code, _, _ := call(t, ts, "DELETE", "/files"+q(dir), "", nil); code != 400 {
		t.Fatalf("用 /files 删目录应 400，得到 %d", code)
	}
	if _, err := os.Stat(dir); err != nil {
		t.Fatal("目录不应被删")
	}
}

func TestMoveAndStopOnFirstError(t *testing.T) {
	ts := startServer(t, Config{})
	dir := t.TempDir()
	a, b, c := filepath.Join(dir, "a"), filepath.Join(dir, "new", "sub", "a2"), filepath.Join(dir, "c")
	os.WriteFile(a, []byte("A"), 0o644)
	os.WriteFile(c, []byte("C"), 0o644)
	ops := []map[string]string{
		{"src": a, "dest": b},
		{"src": filepath.Join(dir, "missing"), "dest": filepath.Join(dir, "x")},
		{"src": c, "dest": filepath.Join(dir, "c2")},
	}
	if code, _ := doJSON(t, ts, "POST", "/files/mv", ops); code != 404 {
		t.Fatalf("第二项源不存在应 404，得到 %d", code)
	}
	if bb, _ := os.ReadFile(b); string(bb) != "A" {
		t.Fatal("第一项应已完成（含自动创建父目录）")
	}
	if _, err := os.Stat(c); err != nil {
		t.Fatal("第三项不应被执行（遇错即停）")
	}
}

func TestPermissions(t *testing.T) {
	ts := startServer(t, Config{})
	f := filepath.Join(t.TempDir(), "f")
	os.WriteFile(f, nil, 0o644)
	if code, out := doJSON(t, ts, "POST", "/files/permissions", map[string]any{f: map[string]any{"mode": 600}}); code != 200 {
		t.Fatalf("%d %s", code, out)
	}
	if fi, _ := os.Stat(f); fi.Mode().Perm() != 0o600 {
		t.Fatalf("mode = %v", fi.Mode().Perm())
	}
}

func TestChownWhenRoot(t *testing.T) {
	if os.Geteuid() != 0 {
		t.Skip("需要 root 才能 chown")
	}
	u, err := user.Lookup("nobody")
	if err != nil {
		t.Skip("系统里没有 nobody 用户")
	}
	ts := startServer(t, Config{})
	f := filepath.Join(t.TempDir(), "owned")
	if code, out := upload(t, ts, map[string]any{"path": f, "owner": "nobody"}, "x"); code != 200 {
		t.Fatalf("%d %s", code, out)
	}
	_, out, _ := call(t, ts, "GET", "/files/info"+q(f), "", nil)
	var info map[string]FileInfo
	json.Unmarshal(out, &info)
	if info[f].Owner != u.Username {
		t.Fatalf("owner = %q", info[f].Owner)
	}
	if code, _ := upload(t, ts, map[string]any{"path": f, "owner": "no-such-user-xyz"}, "x"); code != 400 {
		t.Fatalf("未知用户应 400，得到 %d", code)
	}
}

func TestSearch(t *testing.T) {
	ts := startServer(t, Config{})
	dir := t.TempDir()
	for _, n := range []string{"a.go", "b.txt", "sub/c.go", "sub/deeper/d.go"} {
		p := filepath.Join(dir, n)
		os.MkdirAll(filepath.Dir(p), 0o755)
		os.WriteFile(p, []byte("x"), 0o644)
	}
	code, out, _ := call(t, ts, "GET", "/files/search?path="+url.QueryEscape(dir)+"&pattern=*.go", "", nil)
	var res []FileInfo
	json.Unmarshal(out, &res)
	if code != 200 || len(res) != 3 {
		t.Fatalf("*.go 应匹配 3 个: %d %s", code, out)
	}
	if code, _, _ := call(t, ts, "GET", "/files/search?path="+url.QueryEscape(dir)+"&pattern=[", "", nil); code != 400 {
		t.Fatalf("坏 pattern 应 400，得到 %d", code)
	}
	if code, _, _ := call(t, ts, "GET", "/files/search?path="+url.QueryEscape(dir+"/nope"), "", nil); code != 404 {
		t.Fatalf("目录不存在应 404，得到 %d", code)
	}
}

func TestReplacePreservesMode(t *testing.T) {
	ts := startServer(t, Config{})
	f := filepath.Join(t.TempDir(), "conf")
	os.WriteFile(f, []byte("port=80\nport=80\nhost=a\n"), 0o600)
	code, out := doJSON(t, ts, "POST", "/files/replace", map[string]any{f: map[string]string{"old": "port=80", "new": "port=8080"}})
	if code != 200 || !strings.Contains(string(out), `"`+f+`":2`) {
		t.Fatalf("%d %s", code, out)
	}
	if b, _ := os.ReadFile(f); string(b) != "port=8080\nport=8080\nhost=a\n" {
		t.Fatalf("内容 = %q", b)
	}
	if fi, _ := os.Stat(f); fi.Mode().Perm() != 0o600 {
		t.Fatalf("替换后权限变了: %v", fi.Mode().Perm())
	}
	if code, _ := doJSON(t, ts, "POST", "/files/replace", map[string]any{f: map[string]string{"old": "", "new": "x"}}); code != 400 {
		t.Fatalf("old 为空应 400，得到 %d", code)
	}
}

func TestDirectories(t *testing.T) {
	ts := startServer(t, Config{})
	d := filepath.Join(t.TempDir(), "a", "b", "c")
	if code, out := doJSON(t, ts, "POST", "/directories", map[string]any{d: map[string]any{"mode": 750}}); code != 200 {
		t.Fatalf("%d %s", code, out)
	}
	if fi, err := os.Stat(d); err != nil || !fi.IsDir() {
		t.Fatal("目录没建出来")
	}
	top := filepath.Dir(filepath.Dir(d))
	if code, _, _ := call(t, ts, "DELETE", "/directories"+q(top), "", nil); code != 200 {
		t.Fatalf("删除目录 = %d", code)
	}
	if _, err := os.Stat(top); !os.IsNotExist(err) {
		t.Fatal("目录应被递归删除")
	}
	if code, _, _ := call(t, ts, "DELETE", "/directories"+q("/"), "", nil); code != 400 {
		t.Fatalf("删除 / 必须被拒绝，得到 %d", code)
	}
}
```

**第 6 步：运行，并用 `curl` 走一遍典型工作流**：建目录 → 上传 → 查信息 → Range 下载 → 替换 → 搜索 → 删除。注意 `curl -F` 的两个 part 顺序：`metadata` 必须写在 `file` 前面。

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./... -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
?   	example.com/miniosb/cmd/execd	[no test files]
ok  	example.com/miniosb/execd	2.586s
ok  	example.com/miniosb/internal/httpx	0.004s
```

运行：

```bash
go build -o /tmp/miniosb-bin/execd ./cmd/execd && (/tmp/miniosb-bin/execd -addr 127.0.0.1:44772 2>/dev/null & PID=$!; sleep 0.6; B=http://127.0.0.1:44772; W=/tmp/miniosb-demo; rm -rf $W; echo "--- 建目录"; curl -s -X POST $B/directories -d "{\"$W/proj/src\":{\"mode\":755}}"; echo; echo "--- 上传（metadata 在前）"; printf 'package main\n\nconst port = 80\n' > /tmp/miniosb-main.go; curl -s -X POST $B/files/upload -F "metadata={\"path\":\"$W/proj/src/main.go\",\"mode\":644};type=application/json" -F "file=@/tmp/miniosb-main.go" | sed 's/"modified_at":"[^"]*"/"modified_at":"…"/'; echo; echo "--- Range 下载 bytes=0-11"; curl -s -H 'Range: bytes=0-11' "$B/files/download?path=$W/proj/src/main.go"; echo; echo "--- 替换"; curl -s -X POST $B/files/replace -d "{\"$W/proj/src/main.go\":{\"old\":\"= 80\",\"new\":\"= 8080\"}}"; echo; curl -s "$B/files/download?path=$W/proj/src/main.go" | tail -1; echo "--- 搜索 *.go"; curl -s "$B/files/search?path=$W&pattern=*.go" | sed 's/"modified_at":"[^"]*"/"modified_at":"…"/'; echo; echo "--- 相对路径 / 删根目录"; curl -s "$B/files/info?path=rel/x"; echo; curl -s -X DELETE "$B/directories?path=/"; echo; echo "--- 递归删除后再 info"; curl -s -X DELETE "$B/directories?path=$W" ; echo; curl -s -o /dev/null -w '%{http_code}\n' "$B/files/info?path=$W/proj/src/main.go"; kill -TERM $PID; wait $PID 2>/dev/null; true)
```

你应该看到（节选，时间/数字会略有出入）：

```
--- 建目录
{"status":"ok"}

--- 上传（metadata 在前）
{"uploaded":[{"path":"/tmp/miniosb-demo/proj/src/main.go","size":30,"mode":644,"owner":"root","group":"root","modified_at":"…","is_dir":false}]}

--- Range 下载 bytes=0-11
package main
--- 替换
{"replaced":{"/tmp/miniosb-demo/proj/src/main.go":1}}

const port = 8080
--- 搜索 *.go
[{"path":"/tmp/miniosb-demo/proj/src/main.go","size":32,"mode":644,"owner":"root","group":"root","modified_at":"…","is_dir":false}]

--- 相对路径 / 删根目录
{"code":"INVALID_FILE_PATH","message":"path must be absolute: rel/x"}

{"code":"INVALID_FILE_PATH","message":"refusing to remove /"}

--- 递归删除后再 info
{"status":"ok"}

404
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 临时文件建在 `/tmp` | `rename` 只在同一文件系统内才是原子的；跨文件系统会退化成“复制+删除”，中途崩溃会留下半截文件；临时文件必须建在目标同一目录 |
| `os.CreateTemp` 之后不 `Chmod` | 临时文件权限是 0600，上传的文件会变成只有属主能读 |
| 把整个 multipart 读进内存 | 大文件直接 OOM；用 `MultipartReader` 一块一块读 |
| `curl -F` 里 `metadata` 写在 `file` 后面 | 流式读取要求 metadata 先到；顺序反了解析不到元数据 |
| 到处写 `os.IsNotExist` 判断 | 错误映射散落各处会不一致；统一把 `fs.ErrNotExist`/`fs.ErrPermission` 翻成 404/403 |

## 思考题

1. （原理）原子写入为什么能保证“要么旧的、要么新的”？
2. （变形）execd 为什么不在代码里过滤 `..`？
3. （场景）下载大文件到一半断了，客户端怎么续传？

## 艾宾浩斯复习区

**次日**：不看代码，说出原子写入的四个要点（同目录、先写后 rename、权限、清理失败路径）。
**第 4 天**：手写一个 `WriteFileAtomic(path, r io.Reader, mode)`，并说明崩溃发生在每一步时目标文件处于什么状态。

- 答案要点（先自己做，再看答案）
    1. `rename` 在同一文件系统内是原子的：目标路径要么指向旧 inode，要么指向新 inode；写临时文件的过程中目标文件从未被修改。
    2. execd 不是 chroot，它本来就能访问整个沙箱文件系统；安全边界是沙箱本身（容器/microVM）和访问令牌。要求绝对路径只是为了避免“相对于哪个目录”的歧义。
    3. 带 `Range: bytes=N-` 重新请求，execd 返回 206 和对应片段；要求实现正确处理 `Content-Range` 和边界。

> ⚠️
>
> **需核对**：接口形状按 OpenSandbox execd 规范的主要部分复刻；属主（chown）相关行为需要 root 才能完整验证。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.3 后台命令：命令表、增量日志、中断与保留期](O.3-%E5%90%8E%E5%8F%B0%E5%91%BD%E4%BB%A4%EF%BC%9A%E5%91%BD%E4%BB%A4%E8%A1%A8%E3%80%81%E5%A2%9E%E9%87%8F%E6%97%A5%E5%BF%97%E3%80%81%E4%B8%AD%E6%96%AD%E4%B8%8E%E4%BF%9D%E7%95%99%E6%9C%9F.md)　｜　下一篇：[O.5 execd 收尾：绑定、指标与优雅关闭](O.5-execd-%E6%94%B6%E5%B0%BE%EF%BC%9A%E7%BB%91%E5%AE%9A%E3%80%81%E6%8C%87%E6%A0%87%E4%B8%8E%E4%BC%98%E9%9B%85%E5%85%B3%E9%97%AD.md)
