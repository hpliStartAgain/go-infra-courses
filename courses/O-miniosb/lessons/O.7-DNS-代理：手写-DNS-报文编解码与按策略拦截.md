# O.7 DNS 代理：手写 DNS 报文编解码与按策略拦截

> 必修 ｜ 建议 120 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 120 分钟｜前置：O.6｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

让策略真正**拦住 DNS 查询**：沙箱里的程序查不允许的域名，代理直接回 NXDOMAIN；允许的转发给上游并把答案里的 IP 与 TTL 交给回调。Go 标准库没有 DNS 报文的编解码，所以先**手写一个最小的 DNS 报文库**（头部、问题段、名字压缩指针、A/AAAA 应答、构造查询与应答），再写 UDP+TCP 的 DNS 代理，以及测试用的假上游 `fakedns` 与演示命令。

## 为什么要有这一课（和你的工作的联系）

手写一次 DNS 报文，你以后看抓包、排查 NXDOMAIN/SERVFAIL、理解 CoreDNS 与各种 DNS 代理时就不再是黑盒。压缩指针循环、截断报文这类“解析不可信输入”的安全问题，是所有协议解析器共通的。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `07-o7`。
**这一课做什么。** 上一课的策略能回答"`api.github.com` 能不能访问"，这一课让它真正**拦住 DNS 查询**：

- 沙箱里程序查 `evil.com` → 我们的代理直接回 **NXDOMAIN**（"没有这个域名"）。程序连 IP 都拿不到，连接根本无从发起；
- 查 `pypi.org` → 代理转发给上游 DNS，把答案原样返回，同时**把答案里的 IP 和 TTL 交给一个回调**——下一课、下下课，这个回调会把这些 IP 加进 nftables 的放行集合。

Go 标准库**只有 DNS 客户端（`net.Resolver`），没有 DNS 报文的解析和构造 API**（`golang.org/x/net/dns/dnsmessage` 在扩展库里，我们这里不用第三方依赖）。所以这一课先**手写一个最小的 DNS 报文编解码器**——DNS 的二进制格式只有几十行代码的复杂度，是理解"网络协议到底长什么样"的绝佳练习。

本课产出：

| 包 | 内容 |
| --- | --- |
| `internal/dnsmsg` | DNS 报文：头部、问题段、名字压缩指针、A/AAAA 应答的解析；构造查询和应答 |
| `internal/netutil` | 同一端口上监听 UDP+TCP 的小工具 |
| `internal/fakedns` | 一个**测试用**的假上游 DNS 服务器（静态记录表），后面几课的测试和演示都靠它 |
| `egress/dns.go` | DNS 代理：UDP + TCP 监听，按策略拦截，转发，答案回调，失败时 SERVFAIL |
| `cmd/egress`、`cmd/dnsq`、`cmd/fakedns` | 演示用的三个小命令 |

**DNS 报文格式速览**（RFC 1035）。一条报文 = 12 字节**头部** + 若干段：

```
 0                   1
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5
+-------------------------------+
|              ID               |   客户端随机选的 16 位，应答里原样带回
+-------------------------------+
|QR|Opcode |AA|TC|RD|RA| Z |RCODE|   QR=1 表示应答；RD=期望递归；RCODE=结果码
+-------------------------------+
|    QDCOUNT（问题数）            |
|    ANCOUNT（应答记录数）         |
|    NSCOUNT / ARCOUNT           |
+-------------------------------+
| 问题段： NAME  TYPE  CLASS      |
| 应答段： NAME  TYPE  CLASS  TTL  RDLENGTH  RDATA ... |
```

**名字的编码**：`api.github.com` 编码成 `3 api 6 github 3 com 0`——每个标签前面是长度字节，最后以 0 结束。

**名字压缩**：应答里同一个名字会反复出现，为了省空间，允许用一个 **2 字节指针**（高两位是 `11`，后 14 位是偏移量）指向报文里前面已经出现过的名字。常见的 `0xC00C` 就是"指向偏移 12，也就是问题段里的那个名字"。

**压缩指针是 DNS 解析器里经典的漏洞来源**：指针可以指向自己或者互相指向，造成死循环；可以指向报文之外，造成越界读。我们的 `readName` 要同时防住：**指针只能指向当前位置之前**（这样永远不可能成环），并且额外限制总跳转次数。

**第 1 步：`dnsmsg`——解析。** 核心是 `readName`。思路：一个循环，看当前字节的高两位——

- `00`：普通标签，长度就是这个字节的值（0 表示名字结束）；
- `11`：压缩指针，跳到指针所指的位置继续读，但**名字在原报文里占的字节数**只算到指针为止（`end` 记录第一次跳转前的位置）；
- `01`/`10`：保留，当作格式错误。

名字我们表示成小写无关的、不带末尾点的字符串（根是空串）。标签里如果真的出现 `.` 字节，拼接后会和分隔符混淆，所以直接拒绝。

`ParseAnswers` 只关心 A 和 AAAA 记录——它们是"域名 → IP"的映射，是 nftables 要放行的东西；其他类型（CNAME、MX、TXT……）只需要正确地**跳过**。

**新建 `internal/dnsmsg/msg.go`**

```go
// Package dnsmsg 是一个最小的 DNS 报文编解码器，只覆盖 egress 代理需要的部分：
// 解析头部/问题/A 与 AAAA 应答，构造查询和简单应答。
package dnsmsg

import (
	"encoding/binary"
	"errors"
	"net/netip"
	"strings"
)

// 记录类型、类别、结果码。
const (
	TypeA     = 1
	TypeCNAME = 5
	TypeAAAA  = 28
	ClassIN   = 1

	RcodeOK       = 0
	RcodeFormErr  = 1
	RcodeServFail = 2
	RcodeNXDomain = 3
	RcodeNotImp   = 4
	RcodeRefused  = 5
)

var (
	ErrShort   = errors.New("dns: message too short")
	ErrFormat  = errors.New("dns: malformed message")
	ErrQDCount = errors.New("dns: expected exactly one question")
)

// Header 是报文头部。
type Header struct {
	ID             uint16
	Flags          uint16
	QD, AN, NS, AR uint16
}

func (h Header) Response() bool  { return h.Flags&0x8000 != 0 }
func (h Header) Opcode() int     { return int(h.Flags>>11) & 0xF }
func (h Header) Truncated() bool { return h.Flags&0x0200 != 0 }
func (h Header) Rcode() int      { return int(h.Flags & 0xF) }

// Question 是问题段里的一项。Name 保持报文里的原样（大小写不变），不带末尾的点。
type Question struct {
	Name  string
	Type  uint16
	Class uint16
}

// Answer 是一条 A/AAAA 应答记录。
type Answer struct {
	Name string
	TTL  uint32
	Addr netip.Addr
}

func ParseHeader(msg []byte) (Header, error) {
	if len(msg) < 12 {
		return Header{}, ErrShort
	}
	b := binary.BigEndian
	return Header{b.Uint16(msg), b.Uint16(msg[2:]), b.Uint16(msg[4:]), b.Uint16(msg[6:]), b.Uint16(msg[8:]), b.Uint16(msg[10:])}, nil
}

// readName 从 off 处读一个（可能被压缩的）名字，返回名字和它在原位置之后的下一个偏移。
func readName(msg []byte, off int) (name string, next int, err error) {
	var sb strings.Builder
	next = -1
	jumps := 0
	for {
		if off >= len(msg) {
			return "", 0, ErrShort
		}
		c := int(msg[off])
		switch c & 0xC0 {
		case 0x00: // 普通标签
			if c == 0 {
				if next < 0 {
					next = off + 1
				}
				return sb.String(), next, nil
			}
			if off+1+c > len(msg) {
				return "", 0, ErrShort
			}
			label := msg[off+1 : off+1+c]
			for _, ch := range label {
				if ch == '.' {
					return "", 0, ErrFormat
				}
			}
			if sb.Len() > 0 {
				sb.WriteByte('.')
			}
			sb.Write(label)
			if sb.Len() > 253 {
				return "", 0, ErrFormat
			}
			off += 1 + c
		case 0xC0: // 压缩指针
			if off+1 >= len(msg) {
				return "", 0, ErrShort
			}
			ptr := (c&0x3F)<<8 | int(msg[off+1])
			if next < 0 {
				next = off + 2
			}
			jumps++
			if ptr >= off || jumps > 10 { // 只允许向前指：这样不可能成环
				return "", 0, ErrFormat
			}
			off = ptr
		default: // 0x40、0x80 是保留的
			return "", 0, ErrFormat
		}
	}
}

// ParseQuestion 解析头部和唯一的问题。返回问题段结束的偏移。
// 如果问题数不是 1，返回头部和 ErrQDCount（调用方仍可用头部里的 ID 回 FORMERR）。
func ParseQuestion(msg []byte) (Header, Question, int, error) {
	h, err := ParseHeader(msg)
	if err != nil {
		return h, Question{}, 0, err
	}
	if h.QD != 1 {
		return h, Question{}, 0, ErrQDCount
	}
	name, off, err := readName(msg, 12)
	if err != nil {
		return h, Question{}, 0, err
	}
	if off+4 > len(msg) {
		return h, Question{}, 0, ErrShort
	}
	q := Question{Name: name, Type: binary.BigEndian.Uint16(msg[off:]), Class: binary.BigEndian.Uint16(msg[off+2:])}
	return h, q, off + 4, nil
}

// ParseAnswers 返回应答段里所有 IN 类的 A/AAAA 记录；其他记录被跳过。
func ParseAnswers(msg []byte) ([]Answer, error) {
	h, err := ParseHeader(msg)
	if err != nil {
		return nil, err
	}
	off := 12
	for i := 0; i < int(h.QD); i++ { // 跳过问题段
		_, o, err := readName(msg, off)
		if err != nil {
			return nil, err
		}
		off = o + 4
		if off > len(msg) {
			return nil, ErrShort
		}
	}
	var out []Answer
	for i := 0; i < int(h.AN); i++ {
		name, o, err := readName(msg, off)
		if err != nil {
			return nil, err
		}
		if o+10 > len(msg) {
			return nil, ErrShort
		}
		typ := binary.BigEndian.Uint16(msg[o:])
		class := binary.BigEndian.Uint16(msg[o+2:])
		ttl := binary.BigEndian.Uint32(msg[o+4:])
		rdlen := int(binary.BigEndian.Uint16(msg[o+8:]))
		o += 10
		if o+rdlen > len(msg) {
			return nil, ErrShort
		}
		rdata := msg[o : o+rdlen]
		off = o + rdlen
		if class != ClassIN {
			continue
		}
		switch {
		case typ == TypeA && rdlen == 4, typ == TypeAAAA && rdlen == 16:
			if a, ok := netip.AddrFromSlice(rdata); ok {
				out = append(out, Answer{Name: name, TTL: ttl, Addr: a.Unmap()})
			}
		}
	}
	return out, nil
}
```

**第 2 步：`dnsmsg`——构造。** 三个构造函数：

- `BuildQuery`：测试和 `dnsq` 用，生成一个标准查询（RD=1）；
- `BuildReply(req, rcode)`：**回一个只带结果码的应答**——ID 原样、RD 原样、**问题段逐字节原样复制**。注意"逐字节"：有些解析器会做 **0x20 编码**（随机化查询名的大小写来防投毒），它们会检查应答里的大小写是否和查询一致，所以不能把名字小写化后再写回去；
- `BuildAnswerReply`：带 A/AAAA 记录的应答，用 `0xC00C` 指针引用问题段里的名字（给 `fakedns` 用）。

`BuildFormErr` 专门处理"连问题都解析不出来"的情况：只回一个头部。

**新建 `internal/dnsmsg/build.go`**

```go
package dnsmsg

import (
	"encoding/binary"
	"strings"
)

func encodeName(name string) []byte {
	var out []byte
	name = strings.TrimSuffix(name, ".")
	if name != "" {
		for _, label := range strings.Split(name, ".") {
			out = append(out, byte(len(label)))
			out = append(out, label...)
		}
	}
	return append(out, 0)
}

// BuildQuery 构造一个标准查询（期望递归）。
func BuildQuery(id uint16, name string, qtype uint16) []byte {
	msg := make([]byte, 12, 64)
	binary.BigEndian.PutUint16(msg, id)
	binary.BigEndian.PutUint16(msg[2:], 0x0100) // RD
	binary.BigEndian.PutUint16(msg[4:], 1)
	msg = append(msg, encodeName(name)...)
	msg = binary.BigEndian.AppendUint16(msg, qtype)
	return binary.BigEndian.AppendUint16(msg, ClassIN)
}

// replyHeader 生成应答头部：ID 与 RD 取自请求，QR=1，RA=1。
func replyHeader(req []byte, rcode int, qd, an uint16) []byte {
	h := make([]byte, 12)
	copy(h, req[:2])
	reqFlags := binary.BigEndian.Uint16(req[2:])
	flags := 0x8000 | 0x0080 | (reqFlags & 0x7900) | uint16(rcode&0xF) // QR | RA | Opcode,RD 原样 | RCODE
	binary.BigEndian.PutUint16(h[2:], flags)
	binary.BigEndian.PutUint16(h[4:], qd)
	binary.BigEndian.PutUint16(h[6:], an)
	return h
}

// BuildReply 构造只带结果码的应答，问题段从请求里逐字节复制。req 必须能被 ParseQuestion 解析。
func BuildReply(req []byte, rcode int) []byte {
	return BuildAnswerReply(req, rcode, nil)
}

// BuildAnswerReply 构造带 A/AAAA 记录的应答。
func BuildAnswerReply(req []byte, rcode int, answers []Answer) []byte {
	_, _, end, err := ParseQuestion(req)
	if err != nil {
		return nil
	}
	msg := replyHeader(req, rcode, 1, uint16(len(answers)))
	msg = append(msg, req[12:end]...)
	for _, a := range answers {
		typ := uint16(TypeA)
		rdata := a.Addr.As4()
		raw := rdata[:]
		if a.Addr.Is6() {
			typ = TypeAAAA
			r6 := a.Addr.As16()
			raw = r6[:]
		}
		msg = append(msg, 0xC0, 0x0C) // 指向问题段里的名字
		msg = binary.BigEndian.AppendUint16(msg, typ)
		msg = binary.BigEndian.AppendUint16(msg, ClassIN)
		msg = binary.BigEndian.AppendUint32(msg, a.TTL)
		msg = binary.BigEndian.AppendUint16(msg, uint16(len(raw)))
		msg = append(msg, raw...)
	}
	return msg
}

// BuildFormErr 为连问题都解析不出来的请求回一个只有头部的 FORMERR。请求太短或本身就是应答时返回 nil。
func BuildFormErr(req []byte) []byte {
	h, err := ParseHeader(req)
	if err != nil || h.Response() {
		return nil
	}
	return replyHeader(req, RcodeFormErr, 0, 0)
}
```

**插播：同端口的 UDP + TCP 监听。** DNS 要求同一个地址上 UDP 和 TCP 都能用（应答太大时客户端会改用 TCP 重试）。我们常常用端口 `0` 让系统挑一个空闲端口——但是"UDP 的 0 号端口挑到 5353"不代表"TCP 的 5353 也空着"。并行跑测试时，TCP 端口恰好被别的连接占着的概率不为零，于是测试**偶发失败**。这种偶发失败的正确修法不是"重跑"，而是让监听函数自己**换个端口重试**。这个小工具放在 `internal/netutil`，代理和假上游都用它。

**新建 `internal/netutil/pair.go`**

```go
// Package netutil 放几个跨包共用的小网络工具。
package netutil

import (
	"net"
)

// ListenPair 在同一个 host:port 上监听 UDP 和 TCP。端口为 0 时，如果 TCP 端口恰好被占用，会换一个端口重试。
func ListenPair(addr string) (net.PacketConn, net.Listener, error) {
	host, port, err := net.SplitHostPort(addr)
	if err != nil {
		return nil, nil, err
	}
	attempts := 1
	if port == "0" {
		attempts = 20
	}
	var lastErr error
	for i := 0; i < attempts; i++ {
		pc, err := net.ListenPacket("udp", addr)
		if err != nil {
			return nil, nil, err
		}
		_, actual, _ := net.SplitHostPort(pc.LocalAddr().String())
		l, err := net.Listen("tcp", net.JoinHostPort(host, actual))
		if err == nil {
			return pc, l, nil
		}
		pc.Close()
		lastErr = err
	}
	return nil, nil, lastErr
}
```

**第 3 步：`fakedns`——测试用的假上游。** 之后四课的测试都需要一个"上游 DNS"，但测试里不能依赖外网。`fakedns` 就是一个能在 `127.0.0.1` 上同时监听 UDP 和 TCP 的小服务器：

- 记录表里有的名字 → 返回 A 记录；
- 名字存在但没有这个类型的记录（比如只有 A 却被问 AAAA） → `NOERROR` + 零条应答（这是 DNS 的标准写法，**不是** NXDOMAIN）；
- 名字不存在 → `NXDOMAIN`；
- 还有几个"捣乱开关"，模拟上游的各种故障：`Delay`（慢，启动前设置）、`SetDrop`（不应答）、`SetWrongID`（应答 ID 不对，模拟伪造），后两个可以在运行中切换。
- 它记录收到过的查询名——测试可以据此断言"被拦截的名字根本没有到达上游"。

**新建 `internal/fakedns/fakedns.go`**

```go
// Package fakedns 是测试和演示用的假 DNS 服务器：用静态记录表回答 A/AAAA 查询。
package fakedns

import (
	"encoding/binary"
	"io"
	"net"
	"net/netip"
	"strings"
	"sync"
	"time"

	"example.com/miniosb/internal/dnsmsg"
	"example.com/miniosb/internal/netutil"
)

// Server 是假上游。字段在服务启动后不应再修改（除了通过方法）。
type Server struct {
	Records map[string][]netip.Addr // 小写域名 → 地址
	TTL     uint32                  // 应答的 TTL，默认 30
	Delay   time.Duration           // 每次应答前先等这么久

	mu      sync.Mutex
	queries []string
	drop    bool // 不应答（模拟上游挂起）
	wrongID bool // 应答里的 ID 故意写错（模拟伪造）
}

// SetDrop 开关"不应答"。可以在服务运行时调用。
func (s *Server) SetDrop(v bool) { s.mu.Lock(); s.drop = v; s.mu.Unlock() }

// SetWrongID 开关"应答 ID 写错"。可以在服务运行时调用。
func (s *Server) SetWrongID(v bool) { s.mu.Lock(); s.wrongID = v; s.mu.Unlock() }

// New 用 name → []ip 的文本表创建服务器。
func New(records map[string][]string) *Server {
	s := &Server{Records: map[string][]netip.Addr{}, TTL: 30}
	for name, ips := range records {
		for _, ip := range ips {
			s.Records[strings.ToLower(name)] = append(s.Records[strings.ToLower(name)], netip.MustParseAddr(ip))
		}
	}
	return s
}

// Queries 返回已经收到的查询名（小写，按到达顺序）。
func (s *Server) Queries() []string {
	s.mu.Lock()
	defer s.mu.Unlock()
	return append([]string(nil), s.queries...)
}

// Handle 处理一个请求，返回应答（nil 表示不应答）。
func (s *Server) Handle(req []byte) []byte {
	_, q, _, err := dnsmsg.ParseQuestion(req)
	if err != nil {
		return dnsmsg.BuildFormErr(req)
	}
	name := strings.ToLower(q.Name)
	s.mu.Lock()
	s.queries = append(s.queries, name)
	drop, wrongID := s.drop, s.wrongID
	s.mu.Unlock()
	if drop {
		return nil
	}
	if s.Delay > 0 {
		time.Sleep(s.Delay)
	}
	var resp []byte
	addrs, ok := s.Records[name]
	if !ok {
		resp = dnsmsg.BuildReply(req, dnsmsg.RcodeNXDomain)
	} else {
		var answers []dnsmsg.Answer
		for _, a := range addrs {
			if (q.Type == dnsmsg.TypeA && a.Is4()) || (q.Type == dnsmsg.TypeAAAA && a.Is6()) {
				answers = append(answers, dnsmsg.Answer{Addr: a, TTL: s.TTL})
			}
		}
		resp = dnsmsg.BuildAnswerReply(req, dnsmsg.RcodeOK, answers)
	}
	if wrongID && len(resp) >= 2 {
		resp[0] ^= 0xFF
	}
	return resp
}

// ServeUDP 在 pc 上服务，直到它被关闭。
func (s *Server) ServeUDP(pc net.PacketConn) {
	buf := make([]byte, 65535)
	for {
		n, addr, err := pc.ReadFrom(buf)
		if err != nil {
			return
		}
		pkt := append([]byte(nil), buf[:n]...)
		go func() {
			if resp := s.Handle(pkt); resp != nil {
				pc.WriteTo(resp, addr)
			}
		}()
	}
}

// ServeTCP 在 l 上服务，直到它被关闭。
func (s *Server) ServeTCP(l net.Listener) {
	for {
		c, err := l.Accept()
		if err != nil {
			return
		}
		go func() {
			defer c.Close()
			for {
				var lb [2]byte
				c.SetDeadline(time.Now().Add(5 * time.Second))
				if _, err := io.ReadFull(c, lb[:]); err != nil {
					return
				}
				msg := make([]byte, binary.BigEndian.Uint16(lb[:]))
				if _, err := io.ReadFull(c, msg); err != nil {
					return
				}
				resp := s.Handle(msg)
				if resp == nil {
					return
				}
				c.Write(binary.BigEndian.AppendUint16(nil, uint16(len(resp))))
				c.Write(resp)
			}
		}()
	}
}

// Start 在 addr（如 "127.0.0.1:0"）上同时启动 UDP 和 TCP，返回实际地址和关闭函数。
func (s *Server) Start(addr string) (string, func(), error) {
	pc, l, err := netutil.ListenPair(addr)
	if err != nil {
		return "", nil, err
	}
	go s.ServeUDP(pc)
	go s.ServeTCP(l)
	return pc.LocalAddr().String(), func() { pc.Close(); l.Close() }, nil
}
```

**第 4 步：DNS 代理的核心——`Handle`。** 它是一个"请求字节 → 应答字节"的纯函数式入口，UDP 和 TCP 服务器只是把它包起来。逻辑：

1. **解析失败**：连头部都不全 → 丢弃（不回，防止被利用做反射放大）；问题数不是 1 → `FORMERR`；
2. **只处理标准查询**（opcode 0），别的 → `NOTIMP`；收到的其实是应答（QR=1）→ 丢弃；
3. **查策略**：不允许 → `NXDOMAIN`，**根本不碰上游**；
4. **转发**：用一个全新的 socket 把原始请求发给上游（每个查询独立 socket，上游应答的 ID 不会和别的查询串）；
5. **校验上游应答**：ID 一致、是应答、问题段一致，否则 `SERVFAIL`（防伪造/串包）；
6. **答案回调** `OnAnswer`：成功的应答里若有 A/AAAA，先把它们交给回调。**回调失败 → `SERVFAIL`，不把应答给客户端**。这就是"**失败即关闭（fail-closed）**"：如果我们没能把 IP 登记进防火墙，宁可让这次解析失败，也不能让程序拿到一个会被防火墙默默丢包的 IP——那样它的行为更难排查，而放行侧出错更是危险。

为什么拒绝时用 `NXDOMAIN` 而不是 `REFUSED`？大多数客户端对 NXDOMAIN 的处理最干净（立即报"找不到主机"，不重试，不换下一个上游）；REFUSED 往往会触发客户端去试备用 DNS 服务器，反而增加延迟。

**新建 `egress/dns.go`**

```go
package egress

import (
	"context"
	"encoding/binary"
	"errors"
	"io"
	"net"
	"strings"
	"time"

	"example.com/miniosb/internal/dnsmsg"
	"example.com/miniosb/internal/netutil"
)

// DomainPolicy 是 DNS 代理需要的策略接口。*Engine 满足它。
type DomainPolicy interface {
	Domain(name string) Decision
}

// DNSProxy 是按策略过滤的 DNS 代理。
type DNSProxy struct {
	Policy   DomainPolicy
	Upstream string        // "host:port"
	Timeout  time.Duration // 等待上游的时间，默认 3 秒

	// OnAnswer 在把含有 A/AAAA 的成功应答交给客户端之前调用。返回错误则该查询得到 SERVFAIL。
	OnAnswer func(name string, answers []dnsmsg.Answer) error
	// Logf 记录每次判定，可为 nil。
	Logf func(format string, args ...any)
}

func (p *DNSProxy) timeout() time.Duration {
	if p.Timeout > 0 {
		return p.Timeout
	}
	return 3 * time.Second
}

func (p *DNSProxy) logf(format string, args ...any) {
	if p.Logf != nil {
		p.Logf(format, args...)
	}
}

// Handle 处理一个 DNS 请求，network 是 "udp" 或 "tcp"（决定怎样连上游）。返回 nil 表示丢弃。
func (p *DNSProxy) Handle(req []byte, network string) []byte {
	h, q, _, err := dnsmsg.ParseQuestion(req)
	if err != nil {
		return dnsmsg.BuildFormErr(req)
	}
	if h.Response() {
		return nil
	}
	if h.Opcode() != 0 {
		return dnsmsg.BuildReply(req, dnsmsg.RcodeNotImp)
	}
	d := p.Policy.Domain(q.Name)
	if !d.Allow {
		p.logf("DNS deny  %s (%s)", q.Name, d.Reason)
		return dnsmsg.BuildReply(req, dnsmsg.RcodeNXDomain)
	}
	resp, err := p.exchange(req, network)
	if err != nil {
		p.logf("DNS upstream error for %s: %v", q.Name, err)
		return dnsmsg.BuildReply(req, dnsmsg.RcodeServFail)
	}
	rh, rq, _, err := dnsmsg.ParseQuestion(resp)
	if err != nil || rh.ID != h.ID || !rh.Response() || !strings.EqualFold(rq.Name, q.Name) || rq.Type != q.Type {
		p.logf("DNS bad upstream reply for %s", q.Name)
		return dnsmsg.BuildReply(req, dnsmsg.RcodeServFail)
	}
	if rh.Rcode() == dnsmsg.RcodeOK && p.OnAnswer != nil {
		if answers, err := dnsmsg.ParseAnswers(resp); err == nil && len(answers) > 0 {
			if err := p.OnAnswer(strings.ToLower(q.Name), answers); err != nil {
				p.logf("DNS fail-closed for %s: %v", q.Name, err)
				return dnsmsg.BuildReply(req, dnsmsg.RcodeServFail)
			}
		}
	}
	p.logf("DNS allow %s (%s)", q.Name, d.Reason)
	return resp
}

// exchange 把请求原样发给上游并读回应答。每次用全新的连接，所以不同查询的 ID 不会互相串。
func (p *DNSProxy) exchange(req []byte, network string) ([]byte, error) {
	ctx, cancel := context.WithTimeout(context.Background(), p.timeout())
	defer cancel()
	var d net.Dialer
	c, err := d.DialContext(ctx, network, p.Upstream)
	if err != nil {
		return nil, err
	}
	defer c.Close()
	c.SetDeadline(time.Now().Add(p.timeout()))
	if network == "tcp" {
		if _, err := c.Write(append(binary.BigEndian.AppendUint16(nil, uint16(len(req))), req...)); err != nil {
			return nil, err
		}
		var lb [2]byte
		if _, err := io.ReadFull(c, lb[:]); err != nil {
			return nil, err
		}
		resp := make([]byte, binary.BigEndian.Uint16(lb[:]))
		_, err := io.ReadFull(c, resp)
		return resp, err
	}
	if _, err := c.Write(req); err != nil {
		return nil, err
	}
	buf := make([]byte, 65535)
	n, err := c.Read(buf)
	return buf[:n], err
}

const maxInflight = 512

// ServeUDP 在 pc 上服务 UDP 查询，直到 pc 被关闭。同时处理的查询数有上限，超出的直接丢弃（客户端会重试）。
func (p *DNSProxy) ServeUDP(pc net.PacketConn) error {
	sem := make(chan struct{}, maxInflight)
	buf := make([]byte, 65535)
	for {
		n, addr, err := pc.ReadFrom(buf)
		if err != nil {
			if errors.Is(err, net.ErrClosed) {
				return nil
			}
			return err
		}
		pkt := append([]byte(nil), buf[:n]...)
		select {
		case sem <- struct{}{}:
		default:
			continue
		}
		go func() {
			defer func() { <-sem }()
			if resp := p.Handle(pkt, "udp"); resp != nil {
				pc.WriteTo(resp, addr)
			}
		}()
	}
}

// ServeTCP 在 l 上服务 TCP 查询（2 字节长度前缀），直到 l 被关闭。
func (p *DNSProxy) ServeTCP(l net.Listener) error {
	for {
		c, err := l.Accept()
		if err != nil {
			if errors.Is(err, net.ErrClosed) {
				return nil
			}
			return err
		}
		go p.serveConn(c)
	}
}

func (p *DNSProxy) serveConn(c net.Conn) {
	defer c.Close()
	for i := 0; i < 100; i++ { // 一条连接上最多处理 100 个查询
		c.SetDeadline(time.Now().Add(10 * time.Second))
		var lb [2]byte
		if _, err := io.ReadFull(c, lb[:]); err != nil {
			return
		}
		msg := make([]byte, binary.BigEndian.Uint16(lb[:]))
		if _, err := io.ReadFull(c, msg); err != nil {
			return
		}
		resp := p.Handle(msg, "tcp")
		if resp == nil {
			return
		}
		if _, err := c.Write(append(binary.BigEndian.AppendUint16(nil, uint16(len(resp))), resp...)); err != nil {
			return
		}
	}
}

// Listen 在 addr 上同时监听 UDP 和 TCP，在后台服务，返回实际地址和关闭函数。
func (p *DNSProxy) Listen(addr string) (string, func(), error) {
	pc, l, err := netutil.ListenPair(addr)
	if err != nil {
		return "", nil, err
	}
	go p.ServeUDP(pc)
	go p.ServeTCP(l)
	return pc.LocalAddr().String(), func() { pc.Close(); l.Close() }, nil
}

// UpstreamFromResolvConf 读取 resolv.conf 里的第一个 nameserver，返回 "ip:53"。
func UpstreamFromResolvConf(data string) (string, error) {
	for _, line := range strings.Split(data, "\n") {
		f := strings.Fields(line)
		if len(f) >= 2 && f[0] == "nameserver" {
			return net.JoinHostPort(f[1], "53"), nil
		}
	}
	return "", errors.New("no nameserver in resolv.conf")
}
```

**第 5 步：三个演示用的小命令。** 这样你能在终端里亲眼看到代理工作。

- `cmd/fakedns`：启动假上游，参数形如 `pypi.org=10.1.1.1`；
- `cmd/egress`：目前只启动 DNS 代理，策略用 `-policy` 传一段 JSON。**第 10 课会把它扩展成完整的 sidecar**（nftables、策略 API），所以这里的 `main` 写得很薄；
- `cmd/dnsq`：用 Go 的 `net.Resolver` 查询指定的 DNS 服务器。这里展示了怎么让标准库解析器走你指定的服务器——覆盖 `Dial` 字段，忽略它传进来的地址，改连我们要的。

**新建 `cmd/fakedns/main.go`**

```go
// 命令 fakedns 启动一个假的上游 DNS 服务器，用于演示和测试。
// 用法：fakedns -listen 127.0.0.1:15354 pypi.org=10.1.1.1 api.github.com=10.2.2.2,10.2.2.3
package main

import (
	"flag"
	"fmt"
	"log"
	"os"
	"os/signal"
	"strings"
	"syscall"

	"example.com/miniosb/internal/fakedns"
)

func main() {
	listen := flag.String("listen", "127.0.0.1:15354", "监听地址（UDP 和 TCP）")
	flag.Parse()
	records := map[string][]string{}
	for _, arg := range flag.Args() {
		name, ips, ok := strings.Cut(arg, "=")
		if !ok {
			fmt.Fprintf(os.Stderr, "参数应形如 name=ip[,ip]: %q\n", arg)
			os.Exit(2)
		}
		records[name] = strings.Split(ips, ",")
	}
	s := fakedns.New(records)
	addr, stop, err := s.Start(*listen)
	if err != nil {
		log.Fatal(err)
	}
	defer stop()
	log.Printf("fakedns 监听 %s，%d 个名字", addr, len(records))
	sig := make(chan os.Signal, 1)
	signal.Notify(sig, syscall.SIGINT, syscall.SIGTERM)
	<-sig
	for _, q := range s.Queries() {
		log.Printf("上游收到查询: %s", q)
	}
}
```

**新建 `cmd/dnsq/main.go`**

```go
// 命令 dnsq 向指定的 DNS 服务器查询域名，用标准库的解析器。
package main

import (
	"context"
	"errors"
	"flag"
	"fmt"
	"net"
	"strings"
	"time"
)

func main() {
	server := flag.String("server", "127.0.0.1:15353", "DNS 服务器 host:port")
	flag.Parse()
	r := &net.Resolver{
		PreferGo: true, // 用 Go 自带的解析器（不走 cgo/系统）
		Dial: func(ctx context.Context, network, _ string) (net.Conn, error) {
			var d net.Dialer
			return d.DialContext(ctx, network, *server) // 忽略它想连的地址，改连我们指定的
		},
	}
	for _, name := range flag.Args() {
		ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		ips, err := r.LookupHost(ctx, name)
		cancel()
		var de *net.DNSError
		switch {
		case err == nil:
			fmt.Printf("%-20s -> %s\n", name, strings.Join(ips, ", "))
		case errors.As(err, &de) && de.IsNotFound:
			fmt.Printf("%-20s -> NXDOMAIN\n", name)
		default:
			fmt.Printf("%-20s -> 失败: %v\n", name, err)
		}
	}
}
```

**新建 `cmd/egress/main.go`**

```go
// 命令 egress 是出站控制 sidecar。目前（O.7）只启动 DNS 代理；之后的课程会逐步补全。
package main

import (
	"encoding/json"
	"flag"
	"log"
	"os"
	"os/signal"
	"syscall"

	"example.com/miniosb/egress"
)

func main() {
	listen := flag.String("dns-listen", "127.0.0.1:15353", "DNS 代理监听地址")
	upstream := flag.String("upstream", "", "上游 DNS（host:port）；为空则读 /etc/resolv.conf")
	policyJSON := flag.String("policy", `{"defaultAction":"deny"}`, "出站策略（JSON）")
	flag.Parse()

	var pol egress.Policy
	if err := json.Unmarshal([]byte(*policyJSON), &pol); err != nil {
		log.Fatalf("策略 JSON 无效: %v", err)
	}
	eng, err := egress.NewEngine(pol, egress.Options{})
	if err != nil {
		log.Fatalf("策略无效: %v", err)
	}
	up := *upstream
	if up == "" {
		data, _ := os.ReadFile("/etc/resolv.conf")
		if up, err = egress.UpstreamFromResolvConf(string(data)); err != nil {
			log.Fatal(err)
		}
	}
	proxy := &egress.DNSProxy{Policy: eng, Upstream: up, Logf: log.Printf}
	addr, stop, err := proxy.Listen(*listen)
	if err != nil {
		log.Fatal(err)
	}
	defer stop()
	log.Printf("egress DNS 代理监听 %s，上游 %s", addr, up)

	sig := make(chan os.Signal, 1)
	signal.Notify(sig, syscall.SIGINT, syscall.SIGTERM)
	<-sig
}
```

**第 6 步：测试。** 分两个文件。

**`dnsmsg` 的测试**重点是安全性：手工拼一个用压缩指针的真实风格应答；"指针指向自己""指针向前跳"必须被拒绝而不是死循环；截断的报文不能 panic；`BuildReply` 必须原样复制问题段（含大小写）。

**代理的测试**覆盖：放行并转发、拒绝（且上游根本没收到）、大小写、`OnAnswer` 成功和失败、上游宕机/无响应/伪造 ID、各种畸形请求、策略热更新立即生效、UDP 和 TCP 的端到端——用的是**真正的 Go 标准库解析器**去查询我们的代理，这是对编解码器最严格的验证：如果我们的报文有任何不合规的地方，标准库解析器会直接拒绝。最后一个并发测试在 `-race` 下跑。

**新建 `internal/dnsmsg/msg_test.go`**

```go
package dnsmsg

import (
	"encoding/binary"
	"net/netip"
	"testing"
)

func TestQueryRoundTrip(t *testing.T) {
	req := BuildQuery(0xBEEF, "Api.GitHub.com", TypeA)
	h, q, end, err := ParseQuestion(req)
	if err != nil {
		t.Fatal(err)
	}
	if h.ID != 0xBEEF || h.Response() || h.Opcode() != 0 || q.Name != "Api.GitHub.com" || q.Type != TypeA || q.Class != ClassIN || end != len(req) {
		t.Fatalf("%+v %+v %d/%d", h, q, end, len(req))
	}
}

func TestReplyEchoesQuestionBytesAndFlags(t *testing.T) {
	req := BuildQuery(7, "ExAmPlE.com", TypeAAAA)
	rep := BuildReply(req, RcodeNXDomain)
	h, q, _, err := ParseQuestion(rep)
	if err != nil {
		t.Fatal(err)
	}
	if h.ID != 7 || !h.Response() || h.Rcode() != RcodeNXDomain || q.Name != "ExAmPlE.com" || h.Flags&0x0100 == 0 || h.Flags&0x0080 == 0 {
		t.Fatalf("%+v %+v", h, q)
	}
	if string(rep[12:]) != string(req[12:]) {
		t.Fatal("问题段必须逐字节复制（0x20 大小写随机化依赖它）")
	}
}

func TestAnswersWithCompressionAndOtherTypes(t *testing.T) {
	req := BuildQuery(1, "www.example.com", TypeA)
	msg := replyHeader(req, 0, 1, 3)
	msg = append(msg, req[12:]...)
	// 记录 1：CNAME（要被跳过），名字用 0xC00C 指针，RDATA 是 "cdn" + 指向 example.com 的指针（偏移 16：www 之后）
	cname := []byte{3, 'c', 'd', 'n', 0xC0, 16}
	msg = append(msg, 0xC0, 0x0C, 0, TypeCNAME, 0, 1, 0, 0, 0, 60)
	msg = binary.BigEndian.AppendUint16(msg, uint16(len(cname)))
	msg = append(msg, cname...)
	// 记录 2：A；记录 3：AAAA
	msg = append(msg, 0xC0, 0x0C, 0, TypeA, 0, 1, 0, 0, 1, 0, 0, 4, 93, 184, 216, 34)
	v6 := netip.MustParseAddr("2001:db8::1").As16()
	msg = append(msg, 0xC0, 0x0C, 0, TypeAAAA, 0, 1, 0, 0, 0, 5, 0, 16)
	msg = append(msg, v6[:]...)

	ans, err := ParseAnswers(msg)
	if err != nil {
		t.Fatal(err)
	}
	if len(ans) != 2 || ans[0].Addr != netip.MustParseAddr("93.184.216.34") || ans[0].TTL != 256 || ans[0].Name != "www.example.com" ||
		ans[1].Addr != netip.MustParseAddr("2001:db8::1") || ans[1].TTL != 5 {
		t.Fatalf("%+v", ans)
	}
}

func TestBuildAnswerReplyParsesBack(t *testing.T) {
	req := BuildQuery(9, "a.test", TypeA)
	rep := BuildAnswerReply(req, 0, []Answer{{Addr: netip.MustParseAddr("1.2.3.4"), TTL: 42}, {Addr: netip.MustParseAddr("1.2.3.5"), TTL: 42}})
	ans, err := ParseAnswers(rep)
	if err != nil || len(ans) != 2 || ans[1].Addr.String() != "1.2.3.5" || ans[0].TTL != 42 {
		t.Fatalf("%+v %v", ans, err)
	}
}

func TestMalformedInputNeverHangsOrPanics(t *testing.T) {
	hdr := func(qd uint16) []byte {
		h := make([]byte, 12)
		binary.BigEndian.PutUint16(h[4:], qd)
		return h
	}
	cases := map[string][]byte{
		"空":       nil,
		"头部不完整":   make([]byte, 11),
		"指针指向自己":  append(hdr(1), 0xC0, 12, 0, 1, 0, 1),
		"指针向前跳":   append(hdr(1), 0xC0, 14, 0, 0, 0, 1, 0, 1),
		"保留的标签类型": append(hdr(1), 0x80, 0, 0, 1, 0, 1),
		"标签长度越界":  append(hdr(1), 63, 'a', 'b'),
		"缺少类型和类别": append(hdr(1), 1, 'a', 0),
		"标签里含点":   append(hdr(1), 3, 'a', '.', 'b', 0, 0, 1, 0, 1),
		"问题数为 0":  hdr(0),
		"问题数为 2":  hdr(2),
	}
	for name, msg := range cases {
		if _, _, _, err := ParseQuestion(msg); err == nil {
			t.Errorf("%s: 应当返回错误", name)
		}
		ParseAnswers(msg) // 只要不 panic、不死循环
	}
	// 应答记录的 RDLENGTH 超出报文
	req := BuildQuery(1, "a.test", TypeA)
	bad := append(replyHeader(req, 0, 1, 1), req[12:]...)
	bad = append(bad, 0xC0, 0x0C, 0, TypeA, 0, 1, 0, 0, 0, 1, 0, 200, 1, 2)
	if _, err := ParseAnswers(bad); err == nil {
		t.Error("RDLENGTH 越界应报错")
	}
}

func TestFormErr(t *testing.T) {
	bad := make([]byte, 12)
	bad[1] = 5
	binary.BigEndian.PutUint16(bad[4:], 2)
	rep := BuildFormErr(bad)
	h, err := ParseHeader(rep)
	if err != nil || h.ID != 5 || h.Rcode() != RcodeFormErr || !h.Response() {
		t.Fatalf("%+v %v", h, err)
	}
	if BuildFormErr(rep) != nil {
		t.Error("不应该回应一个应答（会造成回声循环）")
	}
	if BuildFormErr([]byte{1, 2}) != nil {
		t.Error("太短的包应丢弃")
	}
}
```

**新建 `egress/dns_test.go`**

```go
package egress

import (
	"context"
	"encoding/binary"
	"errors"
	"io"
	"net"
	"net/netip"
	"strings"
	"sync"
	"testing"
	"time"

	"example.com/miniosb/internal/dnsmsg"
	"example.com/miniosb/internal/fakedns"
)

// setup 启动假上游和一个使用它的代理（不监听端口，直接调用 Handle）。
func setup(t *testing.T, pol Policy) (*DNSProxy, *fakedns.Server, *Engine) {
	t.Helper()
	up := fakedns.New(map[string][]string{
		"pypi.org":       {"10.1.1.1"},
		"api.github.com": {"10.2.2.2", "10.2.2.3"},
		"evil.com":       {"6.6.6.6"},
	})
	addr, stop, err := up.Start("127.0.0.1:0")
	if err != nil {
		t.Fatal(err)
	}
	t.Cleanup(stop)
	eng, err := NewEngine(pol, Options{})
	if err != nil {
		t.Fatal(err)
	}
	return &DNSProxy{Policy: eng, Upstream: addr, Timeout: 500 * time.Millisecond}, up, eng
}

var allowPyPIAndGitHub = Policy{Egress: []Rule{{Allow, "pypi.org"}, {Allow, "*.github.com"}}}

func rcodeOf(t *testing.T, resp []byte) int {
	t.Helper()
	h, err := dnsmsg.ParseHeader(resp)
	if err != nil {
		t.Fatalf("应答不合法: %v", err)
	}
	return h.Rcode()
}

func TestAllowedIsForwarded(t *testing.T) {
	p, up, _ := setup(t, allowPyPIAndGitHub)
	for _, network := range []string{"udp", "tcp"} {
		resp := p.Handle(dnsmsg.BuildQuery(1, "api.github.com", dnsmsg.TypeA), network)
		ans, err := dnsmsg.ParseAnswers(resp)
		if err != nil || len(ans) != 2 || ans[0].Addr != netip.MustParseAddr("10.2.2.2") || ans[0].TTL != 30 {
			t.Fatalf("%s: %+v %v", network, ans, err)
		}
	}
	if got := up.Queries(); len(got) != 2 {
		t.Fatalf("上游应收到 2 次查询，实际 %v", got)
	}
}

func TestDeniedNeverReachesUpstream(t *testing.T) {
	p, up, _ := setup(t, allowPyPIAndGitHub)
	req := dnsmsg.BuildQuery(0x1234, "EVIL.com", dnsmsg.TypeA)
	resp := p.Handle(req, "udp")
	h, q, _, err := dnsmsg.ParseQuestion(resp)
	if err != nil || h.ID != 0x1234 || h.Rcode() != dnsmsg.RcodeNXDomain || q.Name != "EVIL.com" {
		t.Fatalf("%+v %+v %v", h, q, err)
	}
	// 裸域名 github.com 不被 *.github.com 覆盖。
	if rcodeOf(t, p.Handle(dnsmsg.BuildQuery(2, "github.com", dnsmsg.TypeA), "udp")) != dnsmsg.RcodeNXDomain {
		t.Error("github.com 应被拒绝")
	}
	if got := up.Queries(); len(got) != 0 {
		t.Fatalf("被拒绝的查询不应到达上游: %v", got)
	}
}

func TestCaseInsensitiveAndEchoedCase(t *testing.T) {
	p, _, _ := setup(t, allowPyPIAndGitHub)
	resp := p.Handle(dnsmsg.BuildQuery(1, "PyPI.Org", dnsmsg.TypeA), "udp")
	_, q, _, _ := dnsmsg.ParseQuestion(resp)
	ans, _ := dnsmsg.ParseAnswers(resp)
	if q.Name != "PyPI.Org" || len(ans) != 1 {
		t.Fatalf("%+v %+v", q, ans)
	}
}

func TestPolicyChangeIsImmediate(t *testing.T) {
	p, _, eng := setup(t, Policy{})
	q := dnsmsg.BuildQuery(1, "pypi.org", dnsmsg.TypeA)
	if rcodeOf(t, p.Handle(q, "udp")) != dnsmsg.RcodeNXDomain {
		t.Fatal("空策略应拒绝")
	}
	if err := eng.Set(allowPyPIAndGitHub); err != nil {
		t.Fatal(err)
	}
	if rcodeOf(t, p.Handle(q, "udp")) != dnsmsg.RcodeOK {
		t.Fatal("更新策略后应立即放行")
	}
}

func TestEmptyAnswerForMissingType(t *testing.T) {
	p, _, _ := setup(t, allowPyPIAndGitHub)
	resp := p.Handle(dnsmsg.BuildQuery(1, "pypi.org", dnsmsg.TypeAAAA), "udp")
	ans, _ := dnsmsg.ParseAnswers(resp)
	if rcodeOf(t, resp) != dnsmsg.RcodeOK || len(ans) != 0 {
		t.Fatal("只有 A 记录的名字被问 AAAA：NOERROR + 零条应答")
	}
}

func TestOnAnswerReceivesAddressesAndTTL(t *testing.T) {
	p, _, _ := setup(t, allowPyPIAndGitHub)
	var gotName string
	var got []dnsmsg.Answer
	p.OnAnswer = func(name string, a []dnsmsg.Answer) error { gotName, got = name, a; return nil }
	p.Handle(dnsmsg.BuildQuery(1, "API.github.com", dnsmsg.TypeA), "udp")
	if gotName != "api.github.com" || len(got) != 2 || got[1].Addr.String() != "10.2.2.3" || got[0].TTL != 30 {
		t.Fatalf("%q %+v", gotName, got)
	}
	// NXDOMAIN 或没有答案时不调用回调
	called := false
	p.OnAnswer = func(string, []dnsmsg.Answer) error { called = true; return nil }
	p.Handle(dnsmsg.BuildQuery(2, "pypi.org", dnsmsg.TypeAAAA), "udp")
	if called {
		t.Error("没有 A/AAAA 答案时不应调用 OnAnswer")
	}
}

func TestOnAnswerFailureIsFailClosed(t *testing.T) {
	p, _, _ := setup(t, allowPyPIAndGitHub)
	p.OnAnswer = func(string, []dnsmsg.Answer) error { return errors.New("nft add failed") }
	resp := p.Handle(dnsmsg.BuildQuery(1, "pypi.org", dnsmsg.TypeA), "udp")
	ans, _ := dnsmsg.ParseAnswers(resp)
	if rcodeOf(t, resp) != dnsmsg.RcodeServFail || len(ans) != 0 {
		t.Fatalf("回调失败时必须 SERVFAIL 且不泄漏地址: rcode=%d ans=%v", rcodeOf(t, resp), ans)
	}
}

func TestUpstreamFailures(t *testing.T) {
	p, up, _ := setup(t, allowPyPIAndGitHub)
	q := dnsmsg.BuildQuery(1, "pypi.org", dnsmsg.TypeA)

	up.SetWrongID(true)
	if rcodeOf(t, p.Handle(q, "udp")) != dnsmsg.RcodeServFail {
		t.Error("上游应答 ID 不对（疑似伪造）应 SERVFAIL")
	}
	up.SetWrongID(false)

	up.SetDrop(true)
	start := time.Now()
	if rcodeOf(t, p.Handle(q, "udp")) != dnsmsg.RcodeServFail {
		t.Error("上游无响应应 SERVFAIL")
	}
	if took := time.Since(start); took < 400*time.Millisecond || took > 3*time.Second {
		t.Errorf("应在超时时间附近返回，实际 %v", took)
	}
	up.SetDrop(false)

	p.Upstream = "127.0.0.1:1" // 没人监听
	if rcodeOf(t, p.Handle(q, "tcp")) != dnsmsg.RcodeServFail {
		t.Error("连不上上游应 SERVFAIL")
	}
}

func TestMalformedRequests(t *testing.T) {
	p, up, _ := setup(t, allowPyPIAndGitHub)
	if p.Handle([]byte{1, 2, 3}, "udp") != nil {
		t.Error("太短的包应丢弃")
	}
	resp := dnsmsg.BuildReply(dnsmsg.BuildQuery(1, "pypi.org", dnsmsg.TypeA), 0)
	if p.Handle(resp, "udp") != nil {
		t.Error("收到应答包应丢弃（防回声循环）")
	}
	twoQ := dnsmsg.BuildQuery(3, "pypi.org", dnsmsg.TypeA)
	binary.BigEndian.PutUint16(twoQ[4:], 2)
	if rcodeOf(t, p.Handle(twoQ, "udp")) != dnsmsg.RcodeFormErr {
		t.Error("两个问题应 FORMERR")
	}
	notify := dnsmsg.BuildQuery(4, "pypi.org", dnsmsg.TypeA)
	notify[2] |= 4 << 3 // opcode 4
	if rcodeOf(t, p.Handle(notify, "udp")) != dnsmsg.RcodeNotImp {
		t.Error("非标准查询应 NOTIMP")
	}
	if len(up.Queries()) != 0 {
		t.Error("畸形请求不应到达上游")
	}
}

// 用真正的 Go 解析器查询我们的代理：任何不合规的报文都会被它拒绝。
func TestEndToEndWithStdlibResolver(t *testing.T) {
	p, up, _ := setup(t, allowPyPIAndGitHub)
	addr, stop, err := p.Listen("127.0.0.1:0")
	if err != nil {
		t.Fatal(err)
	}
	defer stop()
	for _, network := range []string{"udp", "tcp"} {
		r := &net.Resolver{PreferGo: true, Dial: func(ctx context.Context, _, _ string) (net.Conn, error) {
			var d net.Dialer
			return d.DialContext(ctx, network, addr) // 强制使用指定的传输协议
		}}
		ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
		ips, err := r.LookupHost(ctx, "api.github.com")
		if err != nil || strings.Join(ips, ",") != "10.2.2.2,10.2.2.3" {
			t.Errorf("%s: %v %v", network, ips, err)
		}
		_, err = r.LookupHost(ctx, "evil.com")
		var de *net.DNSError
		if !errors.As(err, &de) || !de.IsNotFound {
			t.Errorf("%s: evil.com 应得到 NXDOMAIN，实际 %v", network, err)
		}
		cancel()
	}
	for _, q := range up.Queries() {
		if q == "evil.com" {
			t.Fatal("evil.com 不应到达上游")
		}
	}
}

func TestTCPConnectionCarriesManyQueries(t *testing.T) {
	p, _, _ := setup(t, allowPyPIAndGitHub)
	addr, stop, err := p.Listen("127.0.0.1:0")
	if err != nil {
		t.Fatal(err)
	}
	defer stop()
	c, err := net.Dial("tcp", addr)
	if err != nil {
		t.Fatal(err)
	}
	defer c.Close()
	for i, name := range []string{"pypi.org", "evil.com", "pypi.org"} {
		q := dnsmsg.BuildQuery(uint16(i+1), name, dnsmsg.TypeA)
		c.Write(append(binary.BigEndian.AppendUint16(nil, uint16(len(q))), q...))
		var lb [2]byte
		if _, err := io.ReadFull(c, lb[:]); err != nil {
			t.Fatal(err)
		}
		resp := make([]byte, binary.BigEndian.Uint16(lb[:]))
		io.ReadFull(c, resp)
		want := dnsmsg.RcodeOK
		if name == "evil.com" {
			want = dnsmsg.RcodeNXDomain
		}
		if h, _ := dnsmsg.ParseHeader(resp); int(h.ID) != i+1 || h.Rcode() != want {
			t.Fatalf("第 %d 个查询: %+v", i, h)
		}
	}
}

func TestConcurrentQueries(t *testing.T) {
	p, _, _ := setup(t, allowPyPIAndGitHub)
	addr, stop, err := p.Listen("127.0.0.1:0")
	if err != nil {
		t.Fatal(err)
	}
	defer stop()
	var wg sync.WaitGroup
	errs := make(chan error, 200)
	r := &net.Resolver{PreferGo: true, Dial: func(ctx context.Context, network, _ string) (net.Conn, error) {
		var d net.Dialer
		return d.DialContext(ctx, network, addr)
	}}
	for i := 0; i < 200; i++ {
		wg.Add(1)
		go func(i int) {
			defer wg.Done()
			ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
			defer cancel()
			name, ok := "pypi.org", true
			if i%2 == 1 {
				name, ok = "evil.com", false
			}
			_, err := r.LookupHost(ctx, name)
			if ok != (err == nil) {
				errs <- errors.New(name + ": " + errString(err))
			}
		}(i)
	}
	wg.Wait()
	close(errs)
	for err := range errs {
		t.Error(err)
	}
}

func errString(err error) string {
	if err == nil {
		return "<nil>"
	}
	return err.Error()
}

func TestUpstreamFromResolvConf(t *testing.T) {
	got, err := UpstreamFromResolvConf("# c\nsearch x\nnameserver 10.96.0.10\nnameserver 8.8.8.8\n")
	if err != nil || got != "10.96.0.10:53" {
		t.Fatalf("%q %v", got, err)
	}
	got, _ = UpstreamFromResolvConf("nameserver ::1")
	if got != "[::1]:53" {
		t.Fatalf("IPv6 应带方括号: %q", got)
	}
	if _, err := UpstreamFromResolvConf("search x"); err == nil {
		t.Fatal("没有 nameserver 应报错")
	}
}
```

**第 7 步：运行并亲眼看一遍。** 演示里起了三个进程：假上游（监听 15354）、egress 代理（监听 15353，策略只放行 `pypi.org` 和 `*.github.com`）、以及 `dnsq` 查询。最后看**上游收到了哪些查询**——被拒绝的名字一个都不该出现。

运行：

```bash
gofmt -l . ; go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test -race -count=1 ./...
```

你应该看到（节选，时间/数字会略有出入）：

```
?   	example.com/miniosb/cmd/dnsq	[no test files]
?   	example.com/miniosb/cmd/egress	[no test files]
?   	example.com/miniosb/cmd/execd	[no test files]
?   	example.com/miniosb/cmd/fakedns	[no test files]
ok  	example.com/miniosb/egress	1.634s
ok  	example.com/miniosb/execd	6.649s
ok  	example.com/miniosb/internal/dnsmsg	1.015s
?   	example.com/miniosb/internal/fakedns	[no test files]
ok  	example.com/miniosb/internal/httpx	1.015s
?   	example.com/miniosb/internal/netutil	[no test files]
```

运行：

```bash
mkdir -p /tmp/miniosb-bin && go build -o /tmp/miniosb-bin ./cmd/... && cd /tmp/miniosb-bin && (./fakedns -listen 127.0.0.1:15354 pypi.org=10.1.1.1 api.github.com=10.2.2.2 evil.com=6.6.6.6 github.com=10.9.9.9 2>/tmp/miniosb-fakedns.log & UP=$!; ./egress -dns-listen 127.0.0.1:15353 -upstream 127.0.0.1:15354 -policy '{"defaultAction":"deny","egress":[{"action":"allow","target":"pypi.org"},{"action":"allow","target":"*.github.com"}]}' 2>/tmp/miniosb-egress.log & EG=$!; sleep 0.6; ./dnsq -server 127.0.0.1:15353 pypi.org api.github.com github.com evil.com PyPI.ORG; kill -TERM $EG $UP; wait $EG $UP 2>/dev/null; echo "--- egress 的判定日志:"; sed 's/^[0-9\/: ]* //' /tmp/miniosb-egress.log; echo "--- 上游实际收到的查询:"; grep '上游收到' /tmp/miniosb-fakedns.log | sed 's/^[0-9\/: ]* //'; true)
```

你应该看到（节选，时间/数字会略有出入）：

```
pypi.org             -> 10.1.1.1
api.github.com       -> 10.2.2.2
github.com           -> NXDOMAIN
evil.com             -> NXDOMAIN
PyPI.ORG             -> 10.1.1.1
--- egress 的判定日志:
egress DNS 代理监听 127.0.0.1:15353，上游 127.0.0.1:15354
DNS allow pypi.org (rule #1)
DNS allow pypi.org (rule #1)
DNS allow api.github.com (rule #2)
DNS allow api.github.com (rule #2)
DNS deny  github.com (default)
DNS deny  github.com (default)
DNS deny  evil.com (default)
DNS deny  evil.com (default)
DNS allow PyPI.ORG (rule #1)
DNS allow PyPI.ORG (rule #1)
--- 上游实际收到的查询:
上游收到查询: pypi.org
上游收到查询: pypi.org
上游收到查询: api.github.com
上游收到查询: api.github.com
上游收到查询: pypi.org
上游收到查询: pypi.org
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 压缩指针没有防环 | 指向自己或向前跳的指针让解析器死循环；必须拒绝 |
| 解析截断报文时越界 panic | 不可信输入不能让进程崩溃；每次读取前检查长度 |
| 构造应答时把问题名小写化 | 有的解析器做 0x20 编码（随机大小写防投毒）会检查应答大小写是否一致；问题段必须逐字节原样复制 |
| 只监听 UDP | 响应超过 512 字节会被截断，客户端回退 TCP；必须同端口监听 UDP 与 TCP |
| 上游失败时静默丢包 | 客户端等到超时；应回 SERVFAIL 让它立刻知道 |

## 思考题

1. （原理）为什么拦 DNS 能“拦住连接”？
2. （变形）NXDOMAIN 和 REFUSED 应该回哪个？
3. （场景）测试里怎么避免依赖真实网络？

## 艾宾浩斯复习区

**次日**：不看代码，说出 DNS 头部的 6 个字段，以及压缩指针的两个高位比特。
**第 4 天**：手写 `readName(msg, off)`：支持压缩指针、拒绝环和越界，返回名字与新偏移。

- 答案要点（先自己做，再看答案）
    1. 程序拿不到 IP 就没法发起连接；但它不是完整防线——硬编码 IP 或自己走 DoH 可以绕过，所以还需要下一课的网络层防线。
    2. NXDOMAIN 表示“没有这个域名”，对程序的行为最像域名不存在、不会触发重试风暴；REFUSED 可能让客户端换上游重试。本课选 NXDOMAIN。
    3. 用 `fakedns` 提供静态记录表作为上游，代理指向它；这样所有 DNS 测试都是确定性的、可并行的。

> ⚠️
>
> **需核对**：DNS 编解码只实现 A/AAAA 与本课需要的部分，不是完整实现；遇到 EDNS、DNSSEC 等需要另行处理。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.6 出站策略模型：目标语法、匹配规则与可回滚的 Engine](O.6-%E5%87%BA%E7%AB%99%E7%AD%96%E7%95%A5%E6%A8%A1%E5%9E%8B%EF%BC%9A%E7%9B%AE%E6%A0%87%E8%AF%AD%E6%B3%95%E3%80%81%E5%8C%B9%E9%85%8D%E8%A7%84%E5%88%99%E4%B8%8E%E5%8F%AF%E5%9B%9E%E6%BB%9A%E7%9A%84-Engine.md)　｜　下一篇：[O.8 网络层强制：生成并原子加载 nftables 规则（在独立网络命名空间里真刀真枪地测）](O.8-%E7%BD%91%E7%BB%9C%E5%B1%82%E5%BC%BA%E5%88%B6%EF%BC%9A%E7%94%9F%E6%88%90%E5%B9%B6%E5%8E%9F%E5%AD%90%E5%8A%A0%E8%BD%BD-nftables-%E8%A7%84%E5%88%99%EF%BC%88%E5%9C%A8%E7%8B%AC%E7%AB%8B%E7%BD%91%E7%BB%9C%E5%91%BD%E5%90%8D%E7%A9%BA%E9%97%B4%E9%87%8C%E7%9C%9F%E5%88%80%E7%9C%9F%E6%9E%AA%E5%9C%B0%E6%B5%8B%EF%BC%89.md)
