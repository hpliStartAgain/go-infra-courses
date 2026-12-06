# O.24 手写 WebSocket（RFC 6455）

> 进阶 ｜ 建议 240 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P1 进阶｜预计 240 分钟｜前置：O.22、O.23｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

**手写 WebSocket（RFC 6455）**。ingress 里的 WebSocket 只是透明隧道的话，做不到：限制单条消息大小、看见“有消息经过”（活跃度/续期要靠它）、替两端守住协议。上游用 `coder/websocket`，本课只用标准库自己写：帧格式（编解码与全部校验）、连接（消息、分片、控制帧、关闭握手、大小上限）、HTTP 升级握手（服务端 Accept、客户端 Dial）。每条规则背后都是一个具体攻击或兼容性问题，非常适合用测试 + 变异来学。

## 为什么要有这一课（和你的工作的联系）

WebSocket 在 Jupyter 内核、终端、IDE 里无处不在。手写一遍协议，你以后排查“连接莫名断开”“消息被截断”“代理后失效”时就能直接对着帧级别推理。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `24-o24`。
上一课给 ingress 加上了访问控制，但 WebSocket 仍然只是一条**透明隧道**：`ReverseProxy` 看到 `Upgrade` 就把两端的字节互相拷贝。字节级的隧道有三件事做不到：

1. **限制单条消息的大小。** 一条消息可以被切成任意多个帧，大小要累加了才知道；
2. **看见"有一条消息经过"。** 下下课的活跃度和续期要靠它——一个只收发 WebSocket 消息的 Jupyter 内核或终端，没有任何普通 HTTP 请求，沙箱会被当成"空闲"而过期；
3. **替两端守住协议。** 一个畸形的帧不该原样流进沙箱里的应用。

上游 OpenSandbox 的 ingress 用 `coder/websocket` 这个库做消息级的转发。我们的课程只用标准库，所以**自己写一个**。好处是 WebSocket 比想象中小——整个协议只有帧格式、分片、三种控制帧、一个关闭握手，加一个 HTTP 升级握手——而每一条规则背后都有一个具体的攻击或兼容性问题，非常适合用"测试 + 变异"来学。

这一课只做协议本身（`ingress/ws` 包），不碰代理；下一课（O.25）再把它接到 ingress 上。

```
HTTP/1.1 升级握手（一次）                         之后全是帧（双向、任意交错）
GET /chat HTTP/1.1                                ┌─────────────────────────────────────────┐
Connection: Upgrade                               │ FIN RSV1-3 opcode │ MASK │ len (7|16|64) │
Upgrade: websocket           ───────────►         │ [mask key 4B]  [payload ...]            │
Sec-WebSocket-Key: <16 随机字节 base64>           └─────────────────────────────────────────┘
                                                  数据帧：text / binary / continuation（分片）
HTTP/1.1 101 Switching Protocols                  控制帧：ping / pong / close（≤125 字节，不分片，可插在分片中间）
Sec-WebSocket-Accept: base64(sha1(key + GUID))
```

顺序：帧头（编解码 + 全部校验）→ 连接（消息、分片、控制帧、关闭、大小上限）→ 握手（服务端 Accept、客户端 Dial）→ 变异验证。每一步都先写测试再看它们守着什么。

## 第 1 步：帧

一个帧由帧头 + 载荷组成。帧头的规则看起来琐碎，但**每一条都是为了让"同一个字节流只有一种解读"**：

- **保留位（RSV1–3）必须是 0。** 它们是留给扩展的（比如 `permessage-deflate` 用 RSV1 标记压缩）。我们握手时从不通告任何扩展，所以对方也不能用；收到保留位就是协议错误。
- **长度用最短形式编码。** 0–125 用 7 位；126–65535 用 `126` + 2 字节；更大用 `127` + 8 字节。用长形式编码一个短长度是**非法**的——否则两个解析器（比如 ingress 和沙箱里的应用）对同一个流会得出不同的长度，这是请求走私一类攻击的老套路。64 位长度的最高位必须是 0。
- **控制帧不能分片，载荷至多 125 字节。** 这让控制帧永远不需要"重组"，才能安全地插在一个分片消息的中间。
- **掩码：客户端 → 服务端的帧必须加掩码，反方向必须不加。** 4 字节的随机掩码循环地和载荷异或。这不是加密（掩码就在帧里），目的是让浏览器里的恶意脚本**没法控制线路上的确切字节**——否则它可以构造出"看起来像 HTTP 请求"的数据帧去毒化中间的缓存代理。所以服务端收到未加掩码的帧必须拒绝。

`ReadHeader` 检查所有"和方向无关"的规则；"谁该加掩码"取决于连接的角色，留给下一步的 `Conn`。

`MaskBytes(key, pos, b)` 带一个偏移 `pos`：一个载荷会被**分块**读（下一步解释为什么），每一块的掩码起点要接着上一块。

**新建 `ingress/ws/frame.go`**

```go
// Package ws 是一个手写的 WebSocket（RFC 6455）实现，只有 ingress 需要的那部分：
// 帧的编解码、消息的拆分与重组、控制帧、关闭握手，以及客户端与服务端两侧的握手。
//
// 不做的事：扩展（permessage-deflate）、HTTP/2 上的 WebSocket（RFC 8441）、自动重连。
// 握手时我们从不通告扩展，所以对方也不能使用——这就是为什么保留位（RSV1–3）一律视为协议错误。
package ws

import (
	"encoding/binary"
	"fmt"
	"io"
)

// Opcode 是帧类型。
type Opcode byte

const (
	OpContinuation Opcode = 0x0
	OpText         Opcode = 0x1
	OpBinary       Opcode = 0x2
	OpClose        Opcode = 0x8
	OpPing         Opcode = 0x9
	OpPong         Opcode = 0xA
)

// IsControl：控制帧的最高位（0x8）为 1。控制帧可以插在一个分片消息的中间。
func (o Opcode) IsControl() bool { return o&0x8 != 0 }

func (o Opcode) valid() bool {
	switch o {
	case OpContinuation, OpText, OpBinary, OpClose, OpPing, OpPong:
		return true
	}
	return false // 0x3–0x7 和 0xB–0xF 是保留的
}

func (o Opcode) String() string {
	switch o {
	case OpContinuation:
		return "continuation"
	case OpText:
		return "text"
	case OpBinary:
		return "binary"
	case OpClose:
		return "close"
	case OpPing:
		return "ping"
	case OpPong:
		return "pong"
	}
	return fmt.Sprintf("opcode(%#x)", byte(o))
}

// MaxControlPayload：控制帧的载荷不超过 125 字节（所以长度字段永远是 7 位形式）。
const MaxControlPayload = 125

// ProtocolError 表示对方违反了 RFC 6455。收到它的一方应该用 1002 关闭连接。
type ProtocolError string

func (e ProtocolError) Error() string { return "websocket: protocol error: " + string(e) }

// Header 是解码后的帧头。
type Header struct {
	Fin    bool
	Op     Opcode
	Masked bool
	Mask   [4]byte
	Length uint64
}

// ReadHeader 读一个帧头，并检查所有"和方向无关"的规则（RFC 6455 §5.2、§5.5）：
//   - 保留位必须是 0（我们没有协商任何扩展）；
//   - 操作码必须是已定义的；
//   - 长度必须用最短的形式编码（126 以下不能用 2 字节，65536 以下不能用 8 字节）——
//     同一个长度只能有一种编码，否则中间设备按"最短形式"做的检查会被绕过；
//   - 64 位长度的最高位必须是 0；
//   - 控制帧不能分片，载荷不超过 125 字节。
//
// "客户端的帧必须带掩码、服务端的帧必须不带"取决于方向，由 Conn 检查。
func ReadHeader(r io.Reader) (Header, error) {
	var b [2]byte
	if _, err := io.ReadFull(r, b[:]); err != nil {
		return Header{}, err
	}
	h := Header{Fin: b[0]&0x80 != 0, Op: Opcode(b[0] & 0x0f), Masked: b[1]&0x80 != 0}
	if b[0]&0x70 != 0 {
		return Header{}, ProtocolError("reserved bits set but no extension was negotiated")
	}
	if !h.Op.valid() {
		return Header{}, ProtocolError(fmt.Sprintf("unknown opcode %#x", byte(h.Op)))
	}
	n := uint64(b[1] & 0x7f)
	switch n {
	case 126:
		var e [2]byte
		if _, err := io.ReadFull(r, e[:]); err != nil {
			return Header{}, unexpected(err)
		}
		n = uint64(binary.BigEndian.Uint16(e[:]))
		if n < 126 {
			return Header{}, ProtocolError("non-minimal 16-bit length")
		}
	case 127:
		var e [8]byte
		if _, err := io.ReadFull(r, e[:]); err != nil {
			return Header{}, unexpected(err)
		}
		n = binary.BigEndian.Uint64(e[:])
		if n>>63 != 0 {
			return Header{}, ProtocolError("64-bit length has its high bit set")
		}
		if n < 1<<16 {
			return Header{}, ProtocolError("non-minimal 64-bit length")
		}
	}
	h.Length = n
	if h.Op.IsControl() {
		if !h.Fin {
			return Header{}, ProtocolError("fragmented control frame")
		}
		if n > MaxControlPayload {
			return Header{}, ProtocolError("control frame payload longer than 125 bytes")
		}
	}
	if h.Masked {
		if _, err := io.ReadFull(r, h.Mask[:]); err != nil {
			return Header{}, unexpected(err)
		}
	}
	return h, nil
}

// unexpected：帧头读到一半的 EOF 不是"干净的结束"。
func unexpected(err error) error {
	if err == io.EOF {
		return io.ErrUnexpectedEOF
	}
	return err
}

// AppendHeader 把帧头编码追加到 dst，总是用最短的长度形式。
func AppendHeader(dst []byte, h Header) []byte {
	b0 := byte(h.Op)
	if h.Fin {
		b0 |= 0x80
	}
	var mask byte
	if h.Masked {
		mask = 0x80
	}
	switch {
	case h.Length < 126:
		dst = append(dst, b0, mask|byte(h.Length))
	case h.Length < 1<<16:
		dst = append(dst, b0, mask|126, byte(h.Length>>8), byte(h.Length))
	default:
		dst = append(dst, b0, mask|127)
		dst = binary.BigEndian.AppendUint64(dst, h.Length)
	}
	if h.Masked {
		dst = append(dst, h.Mask[:]...)
	}
	return dst
}

// MaskBytes 把 b 与掩码异或（原地）。掩码是 4 字节循环的，pos 是 b 的第一个字节在整个载荷里的偏移，
// 这样一个载荷可以分几次读、分几次解。异或是自己的逆运算，所以加掩码和去掩码是同一个函数。
func MaskBytes(key [4]byte, pos int, b []byte) int {
	for i := range b {
		b[i] ^= key[(pos+i)&3]
	}
	return pos + len(b)
}
```

### 帧的测试

- `TestRFCExamples`：RFC 6455 §5.7 里的六个例子（未加掩码 / 加了掩码的 `Hello`、分片的 `Hel`+`lo`、ping、pong）。它们是**协议自己给的已知答案**，不是我们的实现算出来再抄回来的；解码、去掩码、再编码回去三件事都要对。
- `TestLengthEncodingsAreShortestAndRoundTrip`：9 个边界长度（0、125、126、127、65535、65536……）× 带不带掩码，帧头的字节数要恰好是 2/4/10（+4）。
- `TestMalformedHeadersAreProtocolErrors`：15 种畸形输入——三个保留位、保留的数据/控制操作码、分片的控制帧、三种非最短/越界的长度、过长的控制帧。
- `TestTruncatedHeadersAreNotCleanEOFs`：什么都没有 = 干净的 EOF；帧头读到一半 = 错误。区分这两者，上层才知道"对方正常结束"还是"连接断了"。
- `TestMasking`：异或自己的逆运算；分块掩码 = 整块掩码；第 i 字节用 `key[i%4]`。

**新建 `ingress/ws/frame_test.go`**

```go
package ws

import (
	"bytes"
	"io"
	"strings"
	"testing"
)

// RFC 6455 §5.7 给出的例子。它们是协议自己的"已知答案"，不是我们自己算出来的。
func TestRFCExamples(t *testing.T) {
	for _, c := range []struct {
		name    string
		wire    []byte
		want    Header
		payload string // 去掉掩码之后
	}{
		{"未加掩码的文本 Hello", []byte{0x81, 0x05, 0x48, 0x65, 0x6c, 0x6c, 0x6f}, Header{Fin: true, Op: OpText, Length: 5}, "Hello"},
		{"加了掩码的文本 Hello", []byte{0x81, 0x85, 0x37, 0xfa, 0x21, 0x3d, 0x7f, 0x9f, 0x4d, 0x51, 0x58},
			Header{Fin: true, Op: OpText, Masked: true, Mask: [4]byte{0x37, 0xfa, 0x21, 0x3d}, Length: 5}, "Hello"},
		{"分片的第一片 Hel", []byte{0x01, 0x03, 0x48, 0x65, 0x6c}, Header{Op: OpText, Length: 3}, "Hel"},
		{"分片的最后一片 lo", []byte{0x80, 0x02, 0x6c, 0x6f}, Header{Fin: true, Op: OpContinuation, Length: 2}, "lo"},
		{"未加掩码的 ping Hello", []byte{0x89, 0x05, 0x48, 0x65, 0x6c, 0x6c, 0x6f}, Header{Fin: true, Op: OpPing, Length: 5}, "Hello"},
		{"加了掩码的 pong Hello", []byte{0x8a, 0x85, 0x37, 0xfa, 0x21, 0x3d, 0x7f, 0x9f, 0x4d, 0x51, 0x58},
			Header{Fin: true, Op: OpPong, Masked: true, Mask: [4]byte{0x37, 0xfa, 0x21, 0x3d}, Length: 5}, "Hello"},
	} {
		r := bytes.NewReader(c.wire)
		h, err := ReadHeader(r)
		if err != nil || h != c.want {
			t.Errorf("%s: got %+v, %v want %+v", c.name, h, err, c.want)
			continue
		}
		p, _ := io.ReadAll(r)
		if h.Masked {
			MaskBytes(h.Mask, 0, p)
		}
		if string(p) != c.payload {
			t.Errorf("%s: payload %q want %q", c.name, p, c.payload)
		}
		// 编码回去必须得到一模一样的帧头（我们总是用最短形式，RFC 的例子也是）。
		hdrLen := len(c.wire) - int(c.want.Length)
		if got := AppendHeader(nil, h); !bytes.Equal(got, c.wire[:hdrLen]) {
			t.Errorf("%s: 编码 %x 想要 %x", c.name, got, c.wire[:hdrLen])
		}
	}
}

func TestLengthEncodingsAreShortestAndRoundTrip(t *testing.T) {
	for _, c := range []struct {
		n       uint64
		hdrSize int
	}{{0, 2}, {1, 2}, {125, 2}, {126, 4}, {127, 4}, {65535, 4}, {65536, 10}, {1 << 20, 10}, {1<<63 - 1, 10}} {
		for _, masked := range []bool{false, true} {
			h := Header{Fin: true, Op: OpBinary, Length: c.n, Masked: masked}
			if masked {
				h.Mask = [4]byte{1, 2, 3, 4}
			}
			b := AppendHeader(nil, h)
			want := c.hdrSize
			if masked {
				want += 4
			}
			if len(b) != want {
				t.Errorf("len=%d masked=%v: 帧头 %d 字节，想要 %d", c.n, masked, len(b), want)
			}
			got, err := ReadHeader(bytes.NewReader(b))
			if err != nil || got != h {
				t.Errorf("len=%d masked=%v: %+v %v", c.n, masked, got, err)
			}
		}
	}
}

func TestMalformedHeadersAreProtocolErrors(t *testing.T) {
	ext := func(n uint16) []byte { return []byte{byte(n >> 8), byte(n)} }
	cat := func(parts ...[]byte) []byte { return bytes.Join(parts, nil) }
	for name, wire := range map[string][]byte{
		"RSV1 置位":           {0xC1, 0x00},
		"RSV2 置位":           {0xA1, 0x00},
		"RSV3 置位":           {0x91, 0x00},
		"保留的数据操作码 0x3":      {0x83, 0x00},
		"保留的数据操作码 0x7":      {0x87, 0x00},
		"保留的控制操作码 0xB":      {0x8B, 0x00},
		"保留的控制操作码 0xF":      {0x8F, 0x00},
		"分片的 ping":          {0x09, 0x00},
		"分片的 close":         {0x08, 0x00},
		"126 以下用了 16 位长度":   cat([]byte{0x82, 126}, ext(125)),
		"0 用了 16 位长度":       cat([]byte{0x82, 126}, ext(0)),
		"65535 以下用了 64 位长度": cat([]byte{0x82, 127}, []byte{0, 0, 0, 0, 0, 0, 0xFF, 0xFF}),
		"64 位长度最高位置位":       cat([]byte{0x82, 127}, []byte{0x80, 0, 0, 0, 0, 0, 0, 0}),
		"ping 载荷 126 字节":    cat([]byte{0x89, 126}, ext(126)),
		"close 载荷 200 字节":   cat([]byte{0x88, 126}, ext(200)),
	} {
		_, err := ReadHeader(bytes.NewReader(wire))
		if _, ok := err.(ProtocolError); !ok {
			t.Errorf("%s: %x 应该是 ProtocolError，得到 %v", name, wire, err)
		}
	}
	// 控制帧的最大合法载荷是 125（最后一个能用 7 位表示的长度）。
	if _, err := ReadHeader(bytes.NewReader([]byte{0x89, 125})); err != nil {
		t.Errorf("125 字节的 ping 是合法的: %v", err)
	}
}

func TestTruncatedHeadersAreNotCleanEOFs(t *testing.T) {
	if _, err := ReadHeader(bytes.NewReader(nil)); err != io.EOF {
		t.Errorf("什么都没有 = 干净的 EOF，得到 %v", err)
	}
	for _, wire := range [][]byte{{0x81}, {0x82, 126}, {0x82, 126, 0x01}, {0x82, 127}, {0x82, 127, 0, 0, 0, 0, 0, 1}, {0x81, 0x85}, {0x81, 0x85, 1, 2}} {
		if _, err := ReadHeader(bytes.NewReader(wire)); err == nil || err == io.EOF {
			t.Errorf("%x: 帧头读到一半必须是错误而不是干净的 EOF，得到 %v", wire, err)
		}
	}
}

func TestMasking(t *testing.T) {
	key := [4]byte{0x37, 0xfa, 0x21, 0x3d}
	msg := []byte(strings.Repeat("The quick brown fox jumps over the lazy dog. ", 10))
	// 异或是自己的逆运算。
	a := append([]byte(nil), msg...)
	MaskBytes(key, 0, a)
	if bytes.Equal(a, msg) {
		t.Fatal("掩码没有改变数据")
	}
	MaskBytes(key, 0, a)
	if !bytes.Equal(a, msg) {
		t.Fatal("两次掩码应该还原")
	}
	// 分几次处理（pos 接续）和一次处理结果一样——Conn 是分块读载荷的，这条性质是它正确的前提。
	whole := append([]byte(nil), msg...)
	MaskBytes(key, 0, whole)
	chunked := append([]byte(nil), msg...)
	pos := 0
	for i := 0; i < len(chunked); i += 7 {
		pos = MaskBytes(key, pos, chunked[i:min(i+7, len(chunked))])
	}
	if !bytes.Equal(whole, chunked) || pos != len(msg) {
		t.Fatal("分块掩码和整块掩码不一致")
	}
	// 第 i 个字节用的是 key[i%4]。
	z := make([]byte, 9)
	MaskBytes(key, 0, z)
	for i, b := range z {
		if b != key[i%4] {
			t.Fatalf("第 %d 个字节 %x 想要 %x", i, b, key[i%4])
		}
	}
}

func TestOpcodeNames(t *testing.T) {
	if !OpPing.IsControl() || !OpClose.IsControl() || !OpPong.IsControl() || OpText.IsControl() || OpBinary.IsControl() || OpContinuation.IsControl() {
		t.Fatal("IsControl 不对")
	}
	if OpText.String() != "text" || Opcode(0x3).String() != "opcode(0x3)" {
		t.Fatal("String 不对")
	}
}
```

运行：

```bash
gofmt -l ingress/ws ; go vet ./ingress/ws/ 2>&1 | head -5; echo '(Conn 还没写，vet 报未定义是预期的)'
```

你应该看到（节选，时间/数字会略有出入）：

```
(Conn 还没写，vet 报未定义是预期的)
```

## 第 2 步：连接

`Conn` 把帧变成**消息**。读一条消息的循环是整个协议的核心：

```
loop:
  读帧头 → 检查方向（掩码）
  控制帧？  ping → 立刻回 pong（载荷原样）；pong → 忽略；close → 校验、回显、返回 *CloseError
  数据帧：  continuation 必须有"进行中的消息"；新的 text/binary 不能在消息进行中出现
            检查大小上限（只看帧头声明的长度）
            读载荷（分块）、去掩码、追加
            FIN？ → text 的话校验 UTF-8 → 返回
```

几个值得停一下的设计：

**大小上限只看帧头，在读载荷之前。** 对方声称"这一帧有 1 TiB"，我们读完 2–10 字节的帧头就知道该拒绝了——不分配、不读。累计的比较写成 `len(buf) > limit - h.Length` 而不是 `len(buf) + h.Length > limit`，因为后者在 `h.Length` 接近 2⁶⁴ 时会**回绕**。超限时先发 `1009`，再返回 `ErrMessageTooBig`。

**载荷分块读。** 就算声称的长度在上限之内（比如 32 MiB），也不能一次性 `make([]byte, 32<<20)`：对方可以只发 10 个字节就断开，我们白白分配了 32 MiB——一千个这样的连接就是 32 GiB。所以每次最多读 32 KiB、读到了再追加。测试里直接度量 `TotalAlloc`。

**UTF-8 要在拼完整之后才能校验。** 一个多字节字符可以被切在两个分片之间（`世` 的前两个字节在第一片，第三个在第二片），按片校验会拒绝合法消息。（更严格的实现在读的过程中增量校验，能更早失败；我们只在消息结束时校验——代价是恶意的非 UTF-8 文本会先占满缓冲区。上限已经限制了这个代价。）只有文本消息校验；二进制消息什么字节都可以。

**关闭握手。** 收到关闭帧：载荷要么空，要么 ≥2 字节（状态码 + UTF-8 原因）；1 字节是错误。状态码必须是线路上合法的——`1005`（没带状态码）、`1006`（异常断开）、`1015`（TLS 失败）是**本地**用来描述情况的，**绝不能出现在线路上**，`1004` 和 `1016–2999` 是保留的，`3000–4999` 留给应用。合法就用同样的码**回显**，然后返回 `*CloseError`。我们发出的关闭帧**只发一次**，之后任何写都返回 `ErrClosed`。

**协议错误 → 先告诉对方，再返回。** `fail` 发 `1002` 然后把错误交给调用方；调用方随后关连接。

**写可以并发，读不行。** `wmu` 保护写（一帧一次 `Write`，帧头和载荷不会被别的写者插进来）。`ReadMessage` 里收到 ping 要写 pong，所以读的 goroutine 也会写——这也是为什么写必须加锁。

**掩码用 `crypto/rand`。** 可预测的掩码形同没有。

**新建 `ingress/ws/conn.go`**

```go
package ws

import (
	"bufio"
	"crypto/rand"
	"encoding/binary"
	"errors"
	"fmt"
	"io"
	"net"
	"sync"
	"unicode/utf8"
)

// CloseCode 是关闭帧里的状态码（RFC 6455 §7.4）。
type CloseCode uint16

const (
	CloseNormal          CloseCode = 1000
	CloseGoingAway       CloseCode = 1001
	CloseProtocolError   CloseCode = 1002
	CloseUnsupported     CloseCode = 1003
	CloseNoStatus        CloseCode = 1005 // 只在本地表示"对方没带状态码"，不能出现在线路上
	CloseAbnormal        CloseCode = 1006 // 同上：连接没经过关闭握手就断了
	CloseInvalidPayload  CloseCode = 1007
	ClosePolicyViolation CloseCode = 1008
	CloseMessageTooBig   CloseCode = 1009
	CloseMandatoryExt    CloseCode = 1010
	CloseInternalError   CloseCode = 1011
)

// validOnWire：哪些状态码可以出现在线路上。1005/1006/1015 是本地用的，
// 1004 和 1016–2999 保留，3000–4999 留给库和应用。
func (c CloseCode) validOnWire() bool {
	switch {
	case c >= 1000 && c <= 1003:
		return true
	case c >= 1007 && c <= 1014:
		return true
	case c >= 3000 && c <= 4999:
		return true
	}
	return false
}

// CloseError 表示对方发来了关闭帧。它是"正常的结束"，不是故障。
type CloseError struct {
	Code   CloseCode
	Reason string
}

func (e *CloseError) Error() string {
	return fmt.Sprintf("websocket: closed by peer: %d %q", e.Code, e.Reason)
}

var (
	// ErrMessageTooBig：消息超过了读取上限。检查发生在读载荷之前——只看帧头里声明的长度。
	ErrMessageTooBig = errors.New("websocket: message too big")
	// ErrClosed：我们已经发过关闭帧，不能再发数据了。
	ErrClosed = errors.New("websocket: close frame already sent")
)

// Role 决定掩码规则：客户端发出的帧必须加掩码，服务端发出的必须不加。
type Role int

const (
	Server Role = iota
	Client
)

// DefaultReadLimit：一条消息（所有分片加起来）的默认上限。
const DefaultReadLimit = 64 << 20

// Conn 是一条已经握手完成的 WebSocket 连接。
// 同一时刻只能有一个 goroutine 调 ReadMessage；写（WriteMessage / WriteClose）可以并发。
type Conn struct {
	nc    net.Conn
	br    *bufio.Reader
	role  Role
	limit int64
	sub   string

	wmu       sync.Mutex // 保护写，以及 closeSent
	closeSent bool
}

// NewConn 把一条已握手的连接包成 Conn。br 里可能已经有握手之后到达的字节，所以必须用它读。
func NewConn(nc net.Conn, br *bufio.Reader, role Role, subprotocol string) *Conn {
	if br == nil {
		br = bufio.NewReader(nc)
	}
	return &Conn{nc: nc, br: br, role: role, limit: DefaultReadLimit, sub: subprotocol}
}

func (c *Conn) Subprotocol() string  { return c.sub }
func (c *Conn) SetReadLimit(n int64) { c.limit = n }
func (c *Conn) Close() error         { return c.nc.Close() }
func (c *Conn) NetConn() net.Conn    { return c.nc }
func (c *Conn) RemoteAddr() net.Addr { return c.nc.RemoteAddr() }

// ReadMessage 读下一条完整的数据消息（文本或二进制），把分片重组起来。
// 控制帧在中间被就地处理：ping 自动回 pong，pong 忽略，close 回一个关闭帧并返回 *CloseError。
//
// 违反协议时先发 1002（或 1007 / 1009）再返回错误；调用方随后应该 Close。
func (c *Conn) ReadMessage() (Opcode, []byte, error) {
	var (
		msgOp Opcode
		buf   []byte
		inMsg bool
	)
	for {
		h, err := ReadHeader(c.br)
		if err != nil {
			return 0, nil, c.fail(err)
		}
		// 方向规则：服务端必须收到带掩码的帧，客户端必须收到不带的。
		// 掩码是为了防止缓存代理被"看起来像 HTTP 的数据帧"投毒——所以服务端收到明文帧必须拒绝。
		if c.role == Server && !h.Masked {
			return 0, nil, c.fail(ProtocolError("client frame is not masked"))
		}
		if c.role == Client && h.Masked {
			return 0, nil, c.fail(ProtocolError("server frame is masked"))
		}

		if h.Op.IsControl() {
			payload, err := c.readControl(h)
			if err != nil {
				return 0, nil, c.fail(err)
			}
			switch h.Op {
			case OpPing:
				if err := c.writeFrame(OpPong, payload); err != nil && !errors.Is(err, ErrClosed) { // 回显 ping 的载荷
					return 0, nil, err
				}
			case OpClose:
				return 0, nil, c.onClose(payload)
			}
			continue
		}

		if h.Op == OpContinuation {
			if !inMsg {
				return 0, nil, c.fail(ProtocolError("continuation frame without a message in progress"))
			}
		} else {
			if inMsg {
				return 0, nil, c.fail(ProtocolError("new data frame while a fragmented message is in progress"))
			}
			msgOp, inMsg = h.Op, true
		}

		// 上限检查只看帧头里声明的长度，发生在分配和读取之前：
		// 对方声称一帧有 1 GiB，我们不会为此分配 1 GiB。
		if h.Length > uint64(c.limit) || uint64(len(buf)) > uint64(c.limit)-h.Length {
			_ = c.WriteClose(CloseMessageTooBig, "message too big")
			return 0, nil, ErrMessageTooBig
		}
		buf, err = c.readPayloadInto(h, buf)
		if err != nil {
			return 0, nil, c.fail(err)
		}
		if h.Fin {
			if msgOp == OpText && !utf8.Valid(buf) {
				_ = c.WriteClose(CloseInvalidPayload, "text message is not valid UTF-8")
				return 0, nil, ProtocolError("text message is not valid UTF-8")
			}
			return msgOp, buf, nil
		}
	}
}

// readControl 读一个控制帧的载荷（至多 125 字节，ReadHeader 已经保证）并去掉掩码。
func (c *Conn) readControl(h Header) ([]byte, error) {
	p := make([]byte, h.Length)
	if _, err := io.ReadFull(c.br, p); err != nil {
		return nil, unexpected(err)
	}
	if h.Masked {
		MaskBytes(h.Mask, 0, p)
	}
	return p, nil
}

// readPayloadInto 把数据帧的载荷追加到 buf。分块增长而不是一次分配 h.Length：
// 对方声称 32 MiB 却只发了 10 个字节然后断开，我们只会分配一块。
func (c *Conn) readPayloadInto(h Header, buf []byte) ([]byte, error) {
	const chunk = 32 << 10
	pos := 0
	for remaining := h.Length; remaining > 0; {
		n := min(remaining, chunk)
		start := len(buf)
		buf = append(buf, make([]byte, n)...)
		if _, err := io.ReadFull(c.br, buf[start:]); err != nil {
			return nil, unexpected(err)
		}
		if h.Masked {
			pos = MaskBytes(h.Mask, pos, buf[start:])
		}
		remaining -= n
	}
	return buf, nil
}

// onClose 处理收到的关闭帧：校验载荷、回一个关闭帧（如果我们还没发过）、返回 *CloseError。
func (c *Conn) onClose(p []byte) error {
	ce := &CloseError{Code: CloseNoStatus}
	switch {
	case len(p) == 0:
	case len(p) == 1:
		return c.fail(ProtocolError("close frame with a 1-byte payload"))
	default:
		ce.Code = CloseCode(binary.BigEndian.Uint16(p))
		if !ce.Code.validOnWire() {
			return c.fail(ProtocolError(fmt.Sprintf("close code %d must not appear on the wire", ce.Code)))
		}
		if !utf8.Valid(p[2:]) {
			_ = c.WriteClose(CloseInvalidPayload, "close reason is not valid UTF-8")
			return ProtocolError("close reason is not valid UTF-8")
		}
		ce.Reason = string(p[2:])
	}
	// 回显：对方发起的关闭，我们用同样的状态码回应，然后调用方关掉连接。
	_ = c.WriteClose(ce.Code, ce.Reason)
	return ce
}

// fail：协议错误 → 先告诉对方 1002，再把错误交给调用方。其它错误（读失败、EOF）原样返回。
func (c *Conn) fail(err error) error {
	var pe ProtocolError
	if errors.As(err, &pe) {
		_ = c.WriteClose(CloseProtocolError, string(pe))
	}
	return err
}

// WriteMessage 发一条完整的文本或二进制消息（一个帧，不分片）。可以并发调用。
func (c *Conn) WriteMessage(op Opcode, data []byte) error {
	if op != OpText && op != OpBinary {
		return fmt.Errorf("websocket: WriteMessage needs a text or binary opcode, got %v", op)
	}
	return c.writeFrame(op, data)
}

// WritePing 发一个 ping（载荷至多 125 字节）。
func (c *Conn) WritePing(data []byte) error {
	if len(data) > MaxControlPayload {
		return errors.New("websocket: ping payload longer than 125 bytes")
	}
	return c.writeFrame(OpPing, data)
}

func (c *Conn) writeFrame(op Opcode, data []byte) error {
	c.wmu.Lock()
	defer c.wmu.Unlock()
	if c.closeSent {
		return ErrClosed // 关闭帧之后不能再发任何东西
	}
	return c.writeLocked(op, data)
}

func (c *Conn) writeLocked(op Opcode, data []byte) error {
	h := Header{Fin: true, Op: op, Length: uint64(len(data))}
	if c.role == Client {
		h.Masked = true
		if _, err := rand.Read(h.Mask[:]); err != nil {
			return err
		}
	}
	frame := AppendHeader(make([]byte, 0, len(data)+14), h)
	start := len(frame)
	frame = append(frame, data...)
	if h.Masked {
		MaskBytes(h.Mask, 0, frame[start:])
	}
	_, err := c.nc.Write(frame) // 一次 Write：帧头和载荷不会被别的写者插进来
	return err
}

// WriteClose 发关闭帧。只会发一次；之后的调用什么也不做。
// 原因字符串会被截断到放得进 125 字节的控制帧里（按字符边界）。
func (c *Conn) WriteClose(code CloseCode, reason string) error {
	if code != CloseNoStatus && !code.validOnWire() {
		// 先检查再标记"已发送"：一个被拒绝的调用不该让连接从此无法再发关闭帧。
		return fmt.Errorf("websocket: close code %d must not be sent", code)
	}
	c.wmu.Lock()
	defer c.wmu.Unlock()
	if c.closeSent {
		return nil
	}
	c.closeSent = true
	if code == CloseNoStatus {
		return c.writeLocked(OpClose, nil)
	}
	for len(reason) > MaxControlPayload-2 {
		_, size := utf8.DecodeLastRuneInString(reason)
		reason = reason[:len(reason)-size]
	}
	p := binary.BigEndian.AppendUint16(nil, uint16(code))
	return c.writeLocked(OpClose, append(p, reason...))
}
```

### 连接的测试

夹具用**真的 TCP 连接**（loopback），不用 `net.Pipe`：`Pipe` 是同步的，写会一直阻塞到对方读，而"读的时候回 pong"这类读写交错的场景会死锁。测试里的"假对端"是一条原始连接，直接写字节、读字节。

**读**

- `TestReadsAMaskedTextMessage`：RFC 的例子，端到端过一遍。
- `TestFragmentsAreReassembled…`：`Hel` + ping + `l` + 没人要的 pong + `o` → 一条消息 `Hello`，并且中间的 ping **立刻**得到 pong（先从原始连接上读到 pong，才继续发后面的分片）。
- `TestEmptyMessages…`、`TestMessagesBiggerThanTheSocketBufferSurviveIntact`：空消息；1 MiB 双向（服务端→客户端、客户端→服务端）。
- `TestProtocolViolationsAreAnsweredWith1002`：**十六种**违规（没掩码、保留位、保留操作码、没有起点的 continuation、分片中间的新数据帧、分片的/过长的控制帧、非最短长度、1 字节关闭载荷、五种非法关闭码）→ 都是 `ProtocolError`，并且对端**真的收到了** `1002`。
- `TestAClientRejectsMaskedFramesFromTheServer`、`TestInvalidUTF8…`（含"一个字符被切在两个分片之间"和"二进制不校验"）。

**大小上限**

- `TestMessageSizeLimitCountsAllFragmentsAndIsInclusive`：单帧恰好等于上限通过；分两片恰好通过；每片都没超、加起来超了被拒绝（并且发了 `1009`）；单帧超了被拒绝。
- `TestAnOversizedHeaderIsRejectedBeforeAnyPayloadIsRead`：**只发帧头，不发载荷**（声称 1 TiB、2⁶³−1、刚好超 1 字节）——如果实现等着读载荷，测试会超时。
- `TestDeclaredLengthDoesNotAllocate`：声称 32 MiB，只发 10 字节就断开；度量 `TotalAlloc` 增长不到 1 MiB。

**关闭**

- `TestCloseHandshakeEchoesTheCodeAndReason`、无状态码的关闭回显成**空**帧（`1005` 不上线路）、无效 UTF-8 的原因 → `1007`、十五个合法状态码全部接受。

**写**

- `TestWritesUseTheRightMaskingForTheirRole`：服务端的帧**字节级**等于 `81 05 Hello`；客户端的帧带掩码，并且 8 个帧用了至少 2 个不同的掩码。
- `TestConcurrentWritersNeverInterleaveFrames`：8 个写者各写 50 条（内容是同一个字母重复），读端验证每条消息内容一致、长度对。
- `TestWriteCloseSendsOnceAndRefusesLaterData`、`TestWriteCloseCodesAndReasonTruncation`（原因按字符边界截断到 123 字节以内；`1005` 发空帧）、`TestPongRepliesCarryThePingPayload`（0、1、125 字节）。

**新建 `ingress/ws/conn_test.go`**

```go
package ws

import (
	"bytes"
	"encoding/binary"
	"errors"
	"io"
	"net"
	"runtime"
	"strings"
	"sync"
	"testing"
	"time"
	"unicode/utf8"
)

// ---- 夹具 ----

// tcpPair 返回一对真的 TCP 连接（loopback）。不用 net.Pipe：它是同步的，写会一直阻塞到对方读，
// 而 WebSocket 的实现里"收到 ping 立刻回 pong"这类写读交错的场景会死锁。
func tcpPair(t *testing.T) (net.Conn, net.Conn) {
	t.Helper()
	ln, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		t.Fatal(err)
	}
	defer ln.Close()
	ch := make(chan net.Conn, 1)
	go func() { c, _ := ln.Accept(); ch <- c }()
	a, err := net.Dial("tcp", ln.Addr().String())
	if err != nil {
		t.Fatal(err)
	}
	b := <-ch
	t.Cleanup(func() { a.Close(); b.Close() })
	return a, b
}

var testMask = [4]byte{0x37, 0xfa, 0x21, 0x3d}

// raw 构造一个原始帧。masked 的帧用固定掩码。
func raw(fin bool, op Opcode, masked bool, payload string) []byte {
	h := Header{Fin: fin, Op: op, Masked: masked, Mask: testMask, Length: uint64(len(payload))}
	b := AppendHeader(nil, h)
	start := len(b)
	b = append(b, payload...)
	if masked {
		MaskBytes(testMask, 0, b[start:])
	}
	return b
}

// serverSide 返回一个 Server 角色的 Conn，和一条"假客户端"的原始连接。
func serverSide(t *testing.T, limit int64) (*Conn, net.Conn) {
	t.Helper()
	cli, srv := tcpPair(t)
	c := NewConn(srv, nil, Server, "")
	if limit > 0 {
		c.SetReadLimit(limit)
	}
	return c, cli
}

func clientSide(t *testing.T) (*Conn, net.Conn) {
	t.Helper()
	cli, srv := tcpPair(t)
	return NewConn(cli, nil, Client, ""), srv
}

// readRaw 从原始连接上读下一个帧（载荷已去掉掩码）。
func readRaw(t *testing.T, c net.Conn) (Header, []byte) {
	t.Helper()
	_ = c.SetReadDeadline(time.Now().Add(5 * time.Second))
	h, err := ReadHeader(c)
	if err != nil {
		t.Fatalf("读帧头: %v", err)
	}
	p := make([]byte, h.Length)
	if _, err := io.ReadFull(c, p); err != nil {
		t.Fatalf("读载荷: %v", err)
	}
	if h.Masked {
		MaskBytes(h.Mask, 0, p)
	}
	return h, p
}

func expectClose(t *testing.T, c net.Conn, code CloseCode) string {
	t.Helper()
	h, p := readRaw(t, c)
	if h.Op != OpClose || len(p) < 2 {
		t.Fatalf("想要关闭帧 %d，得到 %v %q", code, h.Op, p)
	}
	if got := CloseCode(binary.BigEndian.Uint16(p)); got != code {
		t.Fatalf("关闭码 %d，想要 %d (%q)", got, code, p[2:])
	}
	return string(p[2:])
}

type result struct {
	op  Opcode
	msg []byte
	err error
}

// readAsync 在后台读一条消息；有的测试需要先从原始连接上读东西才能让读返回。
func readAsync(c *Conn) <-chan result {
	ch := make(chan result, 1)
	go func() { op, m, err := c.ReadMessage(); ch <- result{op, m, err} }()
	return ch
}

func wait(t *testing.T, ch <-chan result) result {
	t.Helper()
	select {
	case r := <-ch:
		return r
	case <-time.After(5 * time.Second):
		t.Fatal("5 秒内 ReadMessage 没有返回")
		return result{}
	}
}

// ---- 读：消息与分片 ----

func TestReadsAMaskedTextMessage(t *testing.T) {
	c, cli := serverSide(t, 0)
	cli.Write([]byte{0x81, 0x85, 0x37, 0xfa, 0x21, 0x3d, 0x7f, 0x9f, 0x4d, 0x51, 0x58}) // RFC 的例子
	r := wait(t, readAsync(c))
	if r.err != nil || r.op != OpText || string(r.msg) != "Hello" {
		t.Fatalf("%+v", r)
	}
}

func TestFragmentsAreReassembledAndControlFramesMayBeInterleaved(t *testing.T) {
	c, cli := serverSide(t, 0)
	ch := readAsync(c)
	cli.Write(raw(false, OpText, true, "Hel"))
	cli.Write(raw(true, OpPing, true, "mid")) // 分片中间的 ping 是合法的，而且必须被立刻回应
	if h, p := readRaw(t, cli); h.Op != OpPong || string(p) != "mid" || h.Masked {
		t.Fatalf("pong: %+v %q", h, p)
	}
	cli.Write(raw(false, OpContinuation, true, "l"))
	cli.Write(raw(true, OpPong, true, "unsolicited")) // 没人要的 pong 被忽略
	cli.Write(raw(true, OpContinuation, true, "o"))
	r := wait(t, ch)
	if r.err != nil || r.op != OpText || string(r.msg) != "Hello" {
		t.Fatalf("%+v", r)
	}
}

func TestEmptyMessagesAndEmptyFragmentsAreFine(t *testing.T) {
	c, cli := serverSide(t, 0)
	cli.Write(raw(true, OpBinary, true, ""))
	cli.Write(raw(false, OpText, true, ""))
	cli.Write(raw(false, OpContinuation, true, "x"))
	cli.Write(raw(true, OpContinuation, true, ""))
	if op, m, err := c.ReadMessage(); err != nil || op != OpBinary || len(m) != 0 {
		t.Fatalf("%v %q %v", op, m, err)
	}
	if op, m, err := c.ReadMessage(); err != nil || op != OpText || string(m) != "x" {
		t.Fatalf("%v %q %v", op, m, err)
	}
}

func TestMessagesBiggerThanTheSocketBufferSurviveIntact(t *testing.T) {
	for _, role := range []Role{Server, Client} {
		a, b := tcpPair(t)
		cli, srv := NewConn(a, nil, Client, ""), NewConn(b, nil, Server, "")
		sender, receiver := cli, srv
		if role == Client {
			sender, receiver = srv, cli
		}
		payload := bytes.Repeat([]byte("0123456789abcdef"), 1<<16) // 1 MiB
		go sender.WriteMessage(OpBinary, payload)
		op, m, err := receiver.ReadMessage()
		if err != nil || op != OpBinary || !bytes.Equal(m, payload) {
			t.Fatalf("role=%v: %v %v len=%d", role, op, err, len(m))
		}
	}
}

// ---- 读：协议违规 ----

func TestProtocolViolationsAreAnsweredWith1002(t *testing.T) {
	for _, c := range []struct {
		name string
		send []byte
	}{
		{"客户端帧没有掩码", raw(true, OpText, false, "hi")},
		{"保留位", []byte{0xC1, 0x80, 1, 2, 3, 4}},
		{"保留的操作码", []byte{0x83, 0x80, 1, 2, 3, 4}},
		{"没有起点的 continuation", raw(true, OpContinuation, true, "x")},
		{"分片中间又来一个新的数据帧", append(raw(false, OpText, true, "a"), raw(true, OpBinary, true, "b")...)},
		{"分片中间又来一个新的文本帧", append(raw(false, OpBinary, true, "a"), raw(false, OpText, true, "b")...)},
		{"分片的控制帧", []byte{0x09, 0x80, 1, 2, 3, 4}},
		{"过长的控制帧", append([]byte{0x89, 0xFE, 0, 126, 1, 2, 3, 4}, make([]byte, 126)...)},
		{"非最短长度编码", []byte{0x82, 0xFE, 0, 10, 1, 2, 3, 4}},
		{"关闭帧只有 1 字节载荷", raw(true, OpClose, true, "x")},
		{"关闭码 1005 出现在线路上", raw(true, OpClose, true, "\x03\xed")},
		{"关闭码 1006 出现在线路上", raw(true, OpClose, true, "\x03\xee")},
		{"关闭码 1004（保留）", raw(true, OpClose, true, "\x03\xec")},
		{"关闭码 999", raw(true, OpClose, true, "\x03\xe7")},
		{"关闭码 1100", raw(true, OpClose, true, "\x04\x4c")},
		{"关闭码 1015（TLS 握手失败，只在本地使用）", raw(true, OpClose, true, "\x03\xf7")},
		{"关闭码 1016（保留）", raw(true, OpClose, true, "\x03\xf8")},
		{"关闭码 2999（保留）", raw(true, OpClose, true, "\x0b\xb7")},
		{"关闭码 5000", raw(true, OpClose, true, "\x13\x88")},
	} {
		sc, cli := serverSide(t, 0)
		ch := readAsync(sc)
		cli.Write(c.send)
		r := wait(t, ch)
		if _, ok := r.err.(ProtocolError); !ok {
			t.Errorf("%s: 想要 ProtocolError，得到 %v", c.name, r.err)
			continue
		}
		expectClose(t, cli, CloseProtocolError)
	}
}

func TestAClientRejectsMaskedFramesFromTheServer(t *testing.T) {
	c, srv := clientSide(t)
	ch := readAsync(c)
	srv.Write(raw(true, OpText, true, "hi"))
	if r := wait(t, ch); !errors.As(r.err, new(ProtocolError)) {
		t.Fatalf("%+v", r)
	}
	// 客户端发出的关闭帧自己是带掩码的。
	if h, _ := readRaw(t, srv); h.Op != OpClose || !h.Masked {
		t.Fatalf("%+v", h)
	}
}

func TestInvalidUTF8TextIsRejectedWith1007ButBinaryIsNot(t *testing.T) {
	bad := "ok\xff\xfe"
	sc, cli := serverSide(t, 0)
	cli.Write(raw(true, OpBinary, true, bad))
	if op, m, err := sc.ReadMessage(); err != nil || op != OpBinary || string(m) != bad {
		t.Fatalf("二进制消息里什么字节都可以: %v %q %v", op, m, err)
	}
	cli.Write(raw(true, OpText, true, bad))
	if _, _, err := sc.ReadMessage(); err == nil {
		t.Fatal("无效 UTF-8 的文本消息必须被拒绝")
	}
	expectClose(t, cli, CloseInvalidPayload)

	// 分片也一样：UTF-8 的一个字符可以被切在两片之间，只有拼完整才能判断。
	sc, cli = serverSide(t, 0)
	cli.Write(raw(false, OpText, true, "\xe4\xb8")) // “世”的前两个字节
	cli.Write(raw(true, OpContinuation, true, "\x96"))
	if _, m, err := sc.ReadMessage(); err != nil || string(m) != "世" {
		t.Fatalf("被切开的合法字符: %q %v", m, err)
	}
}

// ---- 读：大小上限 ----

func TestMessageSizeLimitCountsAllFragmentsAndIsInclusive(t *testing.T) {
	// 恰好等于上限：通过——单个帧，和分成两片，都一样。
	sc, cli := serverSide(t, 10)
	cli.Write(raw(true, OpBinary, true, "1234567890"))
	if _, m, err := sc.ReadMessage(); err != nil || len(m) != 10 {
		t.Fatalf("单帧恰好 10 字节应该通过: %q %v", m, err)
	}
	sc, cli = serverSide(t, 10)
	cli.Write(raw(false, OpBinary, true, "12345"))
	cli.Write(raw(true, OpContinuation, true, "67890"))
	if _, m, err := sc.ReadMessage(); err != nil || len(m) != 10 {
		t.Fatalf("恰好 10 字节应该通过: %q %v", m, err)
	}
	// 多一个字节：每个分片都没超，加起来超了。
	sc, cli = serverSide(t, 10)
	ch := readAsync(sc)
	cli.Write(raw(false, OpBinary, true, "12345"))
	cli.Write(raw(false, OpContinuation, true, "67890"))
	cli.Write(raw(true, OpContinuation, true, "1"))
	if r := wait(t, ch); !errors.Is(r.err, ErrMessageTooBig) {
		t.Fatalf("%+v", r)
	}
	expectClose(t, cli, CloseMessageTooBig)
	// 单个帧就超了。
	sc, cli = serverSide(t, 10)
	ch = readAsync(sc)
	cli.Write(raw(true, OpText, true, "12345678901"))
	if r := wait(t, ch); !errors.Is(r.err, ErrMessageTooBig) {
		t.Fatalf("%+v", r)
	}
	expectClose(t, cli, CloseMessageTooBig)
}

// 上限只看帧头里声明的长度：对方声称 1 TiB，我们在读到任何载荷之前就拒绝，也不会分配。
func TestAnOversizedHeaderIsRejectedBeforeAnyPayloadIsRead(t *testing.T) {
	for _, claimed := range []uint64{1 << 40, 1<<63 - 1, 1 << 20} {
		sc, cli := serverSide(t, 1<<20-1)
		ch := readAsync(sc)
		cli.Write(AppendHeader(nil, Header{Fin: true, Op: OpBinary, Masked: true, Mask: testMask, Length: claimed})) // 只有帧头，没有载荷
		if r := wait(t, ch); !errors.Is(r.err, ErrMessageTooBig) {
			t.Fatalf("claimed=%d: %+v", claimed, r)
		}
		expectClose(t, cli, CloseMessageTooBig)
	}
}

// 声称的长度在上限之内，但对方只发了几个字节就断了：不能为"声称的"长度分配内存。
func TestDeclaredLengthDoesNotAllocate(t *testing.T) {
	sc, cli := serverSide(t, 0) // 默认上限 64 MiB
	cli.Write(AppendHeader(nil, Header{Fin: true, Op: OpBinary, Masked: true, Mask: testMask, Length: 32 << 20}))
	cli.Write([]byte("only ten b"))
	cli.Close()
	var before, after runtime.MemStats
	runtime.GC()
	runtime.ReadMemStats(&before)
	_, _, err := sc.ReadMessage()
	runtime.ReadMemStats(&after)
	if !errors.Is(err, io.ErrUnexpectedEOF) {
		t.Fatalf("想要 ErrUnexpectedEOF，得到 %v", err)
	}
	if grew := after.TotalAlloc - before.TotalAlloc; grew > 1<<20 {
		t.Fatalf("为声称的 32 MiB 分配了 %d 字节", grew)
	}
}

// ---- 读：关闭握手 ----

func TestCloseHandshakeEchoesTheCodeAndReason(t *testing.T) {
	sc, cli := serverSide(t, 0)
	ch := readAsync(sc)
	cli.Write(raw(true, OpClose, true, "\x0f\xa1bye")) // 4001
	r := wait(t, ch)
	var ce *CloseError
	if !errors.As(r.err, &ce) || ce.Code != 4001 || ce.Reason != "bye" {
		t.Fatalf("%+v", r)
	}
	if reason := expectClose(t, cli, 4001); reason != "bye" {
		t.Fatalf("回显的原因 %q", reason)
	}
	// 关闭之后不能再发。
	if err := sc.WriteMessage(OpText, []byte("late")); !errors.Is(err, ErrClosed) {
		t.Fatalf("关闭帧之后写数据: %v", err)
	}
}

func TestACloseWithoutAStatusIsEchoedWithoutOne(t *testing.T) {
	sc, cli := serverSide(t, 0)
	ch := readAsync(sc)
	cli.Write(raw(true, OpClose, true, ""))
	var ce *CloseError
	if r := wait(t, ch); !errors.As(r.err, &ce) || ce.Code != CloseNoStatus {
		t.Fatalf("%+v", r)
	}
	if h, p := readRaw(t, cli); h.Op != OpClose || len(p) != 0 {
		t.Fatalf("1005 不能出现在线路上，回显的关闭帧必须是空的: %+v %q", h, p)
	}
}

func TestACloseWithAnInvalidReasonIsA1007(t *testing.T) {
	sc, cli := serverSide(t, 0)
	ch := readAsync(sc)
	cli.Write(raw(true, OpClose, true, "\x03\xe8\xff\xfe"))
	if r := wait(t, ch); r.err == nil {
		t.Fatal("无效 UTF-8 的关闭原因必须被拒绝")
	}
	expectClose(t, cli, CloseInvalidPayload)
}

func TestEveryValidCloseCodeIsAccepted(t *testing.T) {
	for _, code := range []CloseCode{1000, 1001, 1002, 1003, 1007, 1008, 1009, 1010, 1011, 1012, 1013, 1014, 3000, 4000, 4999} {
		sc, cli := serverSide(t, 0)
		ch := readAsync(sc)
		cli.Write(raw(true, OpClose, true, string([]byte{byte(code >> 8), byte(code)})))
		var ce *CloseError
		if r := wait(t, ch); !errors.As(r.err, &ce) || ce.Code != code {
			t.Errorf("%d: %+v", code, r)
		}
	}
}

// ---- 写 ----

func TestWritesUseTheRightMaskingForTheirRole(t *testing.T) {
	sc, cli := serverSide(t, 0)
	sc.WriteMessage(OpText, []byte("Hello"))
	buf := make([]byte, 7)
	io.ReadFull(cli, buf)
	if !bytes.Equal(buf, []byte{0x81, 0x05, 'H', 'e', 'l', 'l', 'o'}) {
		t.Fatalf("服务端发出的帧必须不带掩码: %x", buf)
	}
	cc, srv := clientSide(t)
	cc.WriteMessage(OpText, []byte("Hello"))
	h, p := readRaw(t, srv)
	if !h.Masked || string(p) != "Hello" {
		t.Fatalf("客户端发出的帧必须带掩码: %+v %q", h, p)
	}
	// 掩码每帧都不一样（不可预测），否则它防不了任何东西。
	seen := map[[4]byte]bool{}
	for range 8 {
		cc.WriteMessage(OpBinary, []byte("x"))
		h, _ := readRaw(t, srv)
		seen[h.Mask] = true
	}
	if len(seen) < 2 {
		t.Fatalf("8 帧用了同一个掩码: %v", seen)
	}
}

func TestWriteMessageOnlyTakesDataOpcodes(t *testing.T) {
	sc, _ := serverSide(t, 0)
	for _, op := range []Opcode{OpClose, OpPing, OpPong, OpContinuation, 0x3} {
		if err := sc.WriteMessage(op, nil); err == nil {
			t.Errorf("%v 不该被接受", op)
		}
	}
	if err := sc.WritePing(make([]byte, 126)); err == nil {
		t.Error("过长的 ping")
	}
}

func TestConcurrentWritersNeverInterleaveFrames(t *testing.T) {
	a, b := tcpPair(t)
	w, r := NewConn(a, nil, Server, ""), NewConn(b, nil, Client, "")
	const writers, per = 8, 50
	var wg sync.WaitGroup
	for i := range writers {
		wg.Add(1)
		go func() {
			defer wg.Done()
			msg := bytes.Repeat([]byte{byte('a' + i)}, 5000+i)
			for range per {
				if err := w.WriteMessage(OpBinary, msg); err != nil {
					t.Error(err)
					return
				}
			}
		}()
	}
	counts := map[byte]int{}
	for range writers * per {
		_, m, err := r.ReadMessage()
		if err != nil {
			t.Fatal(err)
		}
		if len(m) < 5000 || len(m) > 5007 || len(bytes.Trim(m, string(m[:1]))) != 0 || len(m) != 5000+int(m[0]-'a') {
			t.Fatalf("帧被别的写者插入打乱了: len=%d", len(m))
		}
		counts[m[0]]++
	}
	wg.Wait()
	for i := range writers {
		if counts[byte('a'+i)] != per {
			t.Fatalf("%v", counts)
		}
	}
}

func TestWriteCloseSendsOnceAndRefusesLaterData(t *testing.T) {
	sc, cli := serverSide(t, 0)
	if err := sc.WriteClose(CloseGoingAway, "bye"); err != nil {
		t.Fatal(err)
	}
	if err := sc.WriteClose(CloseNormal, "again"); err != nil { // 第二次什么也不发
		t.Fatal(err)
	}
	if reason := expectClose(t, cli, CloseGoingAway); reason != "bye" {
		t.Fatal(reason)
	}
	if err := sc.WriteMessage(OpText, nil); !errors.Is(err, ErrClosed) {
		t.Fatal(err)
	}
	if err := sc.WritePing(nil); !errors.Is(err, ErrClosed) {
		t.Fatal(err)
	}
	_ = cli.SetReadDeadline(time.Now().Add(100 * time.Millisecond))
	if n, _ := cli.Read(make([]byte, 1)); n != 0 {
		t.Fatal("第二个关闭帧不该发出去")
	}
}

func TestWriteCloseCodesAndReasonTruncation(t *testing.T) {
	sc, _ := serverSide(t, 0)
	for _, code := range []CloseCode{CloseAbnormal, 1004, 999, 1015, 5000} {
		if err := sc.WriteClose(code, ""); err == nil {
			t.Errorf("%d 不能发到线路上", code)
		}
	}
	// 原因太长：截到 123 字节以内，并且不切断一个多字节字符。
	sc, cli := serverSide(t, 0)
	long := "a" + strings.Repeat("世", 100) // 301 字节；第 123 字节落在一个字符的中间
	sc.WriteClose(CloseNormal, long)
	_, p := readRaw(t, cli)
	reason := string(p[2:])
	if len(p) > MaxControlPayload || len(reason) != 121 || !utf8.ValidString(reason) || !strings.HasPrefix(long, reason) {
		t.Fatalf("len(p)=%d len(reason)=%d valid=%v", len(p), len(reason), utf8.ValidString(reason))
	}
	// 没有状态码的关闭帧是空的。
	sc, cli = serverSide(t, 0)
	sc.WriteClose(CloseNoStatus, "ignored")
	if h, p := readRaw(t, cli); h.Op != OpClose || len(p) != 0 {
		t.Fatalf("%+v %q", h, p)
	}
}

func TestPingsAreAnsweredEvenAfterWeStartedClosing(t *testing.T) {
	// 我们已经发过关闭帧之后收到的 ping：不能再写（ErrClosed），但这不是读的错误。
	sc, cli := serverSide(t, 0)
	sc.WriteClose(CloseNormal, "")
	readRaw(t, cli) // 把我们的关闭帧读走
	ch := readAsync(sc)
	cli.Write(raw(true, OpPing, true, "late"))
	cli.Write(raw(true, OpClose, true, "\x03\xe8"))
	var ce *CloseError
	if r := wait(t, ch); !errors.As(r.err, &ce) {
		t.Fatalf("%+v", r)
	}
}

func TestPongRepliesCarryThePingPayload(t *testing.T) {
	sc, cli := serverSide(t, 0)
	ch := readAsync(sc)
	for _, p := range []string{"", "x", strings.Repeat("p", 125)} {
		cli.Write(raw(true, OpPing, true, p))
		if h, got := readRaw(t, cli); h.Op != OpPong || string(got) != p {
			t.Fatalf("%q: %v %q", p, h.Op, got)
		}
	}
	cli.Write(raw(true, OpText, true, "done"))
	if r := wait(t, ch); string(r.msg) != "done" {
		t.Fatalf("%+v", r)
	}
}
```

运行：

```bash
gofmt -l ingress/ws ; go vet ./ingress/ws/ 2>&1 | head -5; echo '(握手还没写)'
```

你应该看到（节选，时间/数字会略有出入）：

```
(握手还没写)
```

## 第 3 步：握手

**服务端 `Accept`** 把一个 HTTP 请求变成 WebSocket 连接：

1. **逐项校验，失败时回对应的状态码：** 方法必须是 GET（405 + `Allow`）、HTTP/1.1、`Connection` 里有 `upgrade` token、`Upgrade` 是 `websocket`、版本是 `13`（不是的话回 **426** 并用 `Sec-WebSocket-Version: 13` 告诉客户端我们支持什么）、key 是 base64 编码的 16 字节。
2. **`Connection` 是逗号分隔的 token 列表。** 浏览器发的是 `Connection: keep-alive, Upgrade`——只比较整个值就把所有浏览器都拒绝了。token 不区分大小写，可以分多行。
3. **`Sec-WebSocket-Accept = base64(sha1(key + GUID))`。** 这不是安全机制，而是证明"对方真的懂 WebSocket"：一个不认识 WebSocket 的 HTTP 服务不会碰巧回出这个值，客户端据此判断握手成功。
4. **子协议只回显客户端通告过的。** 服务端选了客户端没提过的，客户端必须把握手视为失败。
5. **劫持连接后，要用 `brw.Reader` 读，而不是裸的 `net.Conn`。** 客户端可能不等 101 就开始发数据，那些字节已经在 `http.Server` 的 bufio 缓冲里了。（测试 `TestDataSentRightAfterTheHandshakeIsNotLost`：握手请求和第一个帧在**同一次 Write** 里发出去。）
6. 清掉连接上的读写截止时间——`http.Server` 的超时不该套在升级之后的长连接上。
7. 不检查 `Origin`：ingress 前面总是有可信的网关，浏览器的 `Origin` 和内部目标本来就不一致。需要的话由调用方在 `Accept` 之前检查。

**客户端 `Dial`** 的"不信任对方"程度要比服务端更高，因为它对着的是沙箱里用户的代码：

- 对方回的**不是 101**（401、404、302……）：返回 `*HandshakeError`，里面带着对方的**完整响应**（Body 读出来、上限 1 MiB）。代理要能把应用层的 401 原样转给自己的调用者——否则调用者只会看到一个"握手失败"。**不跟随重定向。**
- 回了 101 但是：缺 `Upgrade`/`Connection`、`Accept` 值不对、**启用了我们没通告的扩展**（之后的帧可能带着我们不懂的保留位）、选了我们没通告的子协议——都视为失败。
- 握手期间有总超时，并且 `ctx` 被取消时阻塞中的读写**立刻**失败（`context.AfterFunc` 把截止时间拨到过去）。
- 路径、转义、查询串原样发送（`u.String()`）；`Host` 可以覆盖；额外请求头可以带。

**新建 `ingress/ws/handshake.go`**

```go
package ws

import (
	"bufio"
	"bytes"
	"context"
	"crypto/rand"
	"crypto/sha1"
	"encoding/base64"
	"errors"
	"fmt"
	"io"
	"net"
	"net/http"
	"net/url"
	"strings"
	"time"
)

// guid 是 RFC 6455 规定的常量：握手响应里的 Sec-WebSocket-Accept = base64(sha1(key + guid))。
// 它的作用不是安全，而是证明"对方真的懂 WebSocket"：一个不认识 WebSocket 的 HTTP 服务不会碰巧回出这个值。
const guid = "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"

// AcceptKey 计算 Sec-WebSocket-Accept。
func AcceptKey(key string) string {
	sum := sha1.Sum([]byte(key + guid))
	return base64.StdEncoding.EncodeToString(sum[:])
}

// hasToken：逗号分隔的头里有没有某个 token（不区分大小写）。
// Connection: keep-alive, Upgrade 是浏览器最常见的写法——不能只比较整个值。
func hasToken(h http.Header, name, token string) bool {
	for _, v := range h.Values(name) {
		for _, t := range strings.Split(v, ",") {
			if strings.EqualFold(strings.TrimSpace(t), token) {
				return true
			}
		}
	}
	return false
}

// IsUpgrade：这是不是一个 WebSocket 升级请求。代理用它决定走 WebSocket 路径还是普通路径。
func IsUpgrade(r *http.Request) bool {
	return r.Method == http.MethodGet && hasToken(r.Header, "Connection", "upgrade") && hasToken(r.Header, "Upgrade", "websocket")
}

// Subprotocols 返回客户端通告的子协议（Sec-WebSocket-Protocol 可以出现多次，每次逗号分隔）。
func Subprotocols(h http.Header) []string {
	var out []string
	for _, v := range h.Values("Sec-WebSocket-Protocol") {
		for _, t := range strings.Split(v, ",") {
			if t = strings.TrimSpace(t); t != "" {
				out = append(out, t)
			}
		}
	}
	return out
}

// HandshakeError 表示握手没有成功。服务端一侧它已经把错误响应写给了客户端；
// 客户端一侧 Response 是对方回的非 101 响应（带着已读出的 Body），代理可以把它原样转给自己的客户端。
type HandshakeError struct {
	Status   int
	Msg      string
	Response *http.Response
}

func (e *HandshakeError) Error() string {
	return fmt.Sprintf("websocket: handshake failed (%d): %s", e.Status, e.Msg)
}

// AcceptOptions 配置服务端握手。
type AcceptOptions struct {
	// Subprotocol 是服务端选定的子协议。只有客户端通告过它才会回显——否则客户端会把握手视为失败。
	Subprotocol string
	// Header 是要加到 101 响应里的额外头（比如后端握手时设置的 Set-Cookie）。
	Header http.Header
	// ReadLimit 是单条消息的上限；0 用默认值。
	ReadLimit int64
}

func reject(w http.ResponseWriter, status int, msg string, hdr ...string) error {
	for i := 0; i+1 < len(hdr); i += 2 {
		w.Header().Set(hdr[i], hdr[i+1])
	}
	http.Error(w, msg, status)
	return &HandshakeError{Status: status, Msg: msg}
}

// Accept 校验升级请求、劫持连接、发 101。失败时已经向客户端写好了错误响应。
//
// 不检查 Origin：ingress 前面总是有可信的网关，浏览器的 Origin 和内部目标本来就不一致；
// 同源策略在上游强制。需要的话由调用方在 Accept 之前检查。
func Accept(w http.ResponseWriter, r *http.Request, opt AcceptOptions) (*Conn, error) {
	switch {
	case r.Method != http.MethodGet:
		return nil, reject(w, http.StatusMethodNotAllowed, "WebSocket handshake needs GET", "Allow", "GET")
	case !r.ProtoAtLeast(1, 1):
		return nil, reject(w, http.StatusBadRequest, "WebSocket needs HTTP/1.1")
	case !hasToken(r.Header, "Connection", "upgrade"):
		return nil, reject(w, http.StatusBadRequest, "missing 'Connection: Upgrade'")
	case !hasToken(r.Header, "Upgrade", "websocket"):
		return nil, reject(w, http.StatusBadRequest, "missing 'Upgrade: websocket'")
	case r.Header.Get("Sec-WebSocket-Version") != "13":
		// RFC 6455 §4.4：版本不对时告诉客户端我们支持哪个。
		return nil, reject(w, http.StatusUpgradeRequired, "unsupported WebSocket version", "Sec-WebSocket-Version", "13")
	}
	key := r.Header.Get("Sec-WebSocket-Key")
	if raw, err := base64.StdEncoding.DecodeString(key); err != nil || len(raw) != 16 {
		return nil, reject(w, http.StatusBadRequest, "Sec-WebSocket-Key must be 16 random bytes, base64-encoded")
	}

	sub := ""
	if opt.Subprotocol != "" {
		for _, s := range Subprotocols(r.Header) {
			if s == opt.Subprotocol {
				sub = s
			}
		}
	}

	nc, brw, err := http.NewResponseController(w).Hijack()
	if err != nil {
		return nil, reject(w, http.StatusInternalServerError, "connection cannot be hijacked")
	}
	_ = nc.SetDeadline(time.Time{}) // http.Server 的读写超时不该套在升级之后的长连接上

	var resp bytes.Buffer
	resp.WriteString("HTTP/1.1 101 Switching Protocols\r\nUpgrade: websocket\r\nConnection: Upgrade\r\n")
	resp.WriteString("Sec-WebSocket-Accept: " + AcceptKey(key) + "\r\n")
	if sub != "" {
		resp.WriteString("Sec-WebSocket-Protocol: " + sub + "\r\n")
	}
	_ = opt.Header.Write(&resp) // nil 的 Header 也可以 Write
	resp.WriteString("\r\n")
	if _, err := nc.Write(resp.Bytes()); err != nil {
		nc.Close()
		return nil, err
	}
	// 客户端可能在 101 之前就开始发数据（握手请求之后紧跟的字节已经在 brw.Reader 的缓冲里），必须用它读。
	c := NewConn(nc, brw.Reader, Server, sub)
	if opt.ReadLimit > 0 {
		c.limit = opt.ReadLimit
	}
	return c, nil
}

// DialOptions 配置客户端握手。
type DialOptions struct {
	Header       http.Header   // 额外的请求头（调用方负责不要放逐跳头和 Sec-WebSocket-* 头）
	Host         string        // 覆盖 Host 头；空 = 用 URL 的主机
	Subprotocols []string      // 通告的子协议
	ReadLimit    int64         // 同 AcceptOptions
	Timeout      time.Duration // 握手总超时；0 = 45 秒
	Dialer       *net.Dialer
}

// Dial 连接 u（scheme 只看 http 形式，路径、转义、查询串原样发送）并完成客户端握手。
// 对方回的不是 101 时返回 *HandshakeError，其中 Response 带着对方的响应——应用层的 401/404 要能原样转给调用者。
func Dial(ctx context.Context, u *url.URL, opt DialOptions) (*Conn, *http.Response, error) {
	timeout := opt.Timeout
	if timeout == 0 {
		timeout = 45 * time.Second
	}
	ctx, cancel := context.WithTimeout(ctx, timeout)
	defer cancel()

	d := opt.Dialer
	if d == nil {
		d = &net.Dialer{}
	}
	nc, err := d.DialContext(ctx, "tcp", u.Host)
	if err != nil {
		return nil, nil, err
	}
	// 握手期间用 ctx 的截止时间；ctx 被取消时让阻塞中的读写立刻失败。
	deadline, _ := ctx.Deadline()
	_ = nc.SetDeadline(deadline)
	stop := context.AfterFunc(ctx, func() { _ = nc.SetDeadline(time.Unix(1, 0)) })
	defer stop()
	ok := false
	defer func() {
		if !ok {
			nc.Close()
		}
	}()

	var raw [16]byte
	if _, err := rand.Read(raw[:]); err != nil {
		return nil, nil, err
	}
	key := base64.StdEncoding.EncodeToString(raw[:])

	req, err := http.NewRequestWithContext(ctx, http.MethodGet, u.String(), nil)
	if err != nil {
		return nil, nil, err
	}
	for k, vs := range opt.Header {
		req.Header[k] = append([]string(nil), vs...)
	}
	if opt.Host != "" {
		req.Host = opt.Host
	}
	req.Header.Set("Connection", "Upgrade")
	req.Header.Set("Upgrade", "websocket")
	req.Header.Set("Sec-WebSocket-Version", "13")
	req.Header.Set("Sec-WebSocket-Key", key)
	if len(opt.Subprotocols) > 0 {
		req.Header.Set("Sec-WebSocket-Protocol", strings.Join(opt.Subprotocols, ", "))
	}
	if err := req.Write(nc); err != nil {
		return nil, nil, err
	}

	br := bufio.NewReader(nc)
	resp, err := http.ReadResponse(br, req)
	if err != nil {
		return nil, nil, err
	}
	if resp.StatusCode != http.StatusSwitchingProtocols {
		// 对方拒绝了升级（401、403、404……）。读出一个有上限的 Body，让调用方能原样转发。
		body, _ := io.ReadAll(io.LimitReader(resp.Body, 1<<20))
		resp.Body.Close()
		resp.Body = io.NopCloser(bytes.NewReader(body))
		return nil, resp, &HandshakeError{Status: resp.StatusCode, Msg: "backend refused the upgrade", Response: resp}
	}
	switch {
	case !hasToken(resp.Header, "Connection", "upgrade") || !hasToken(resp.Header, "Upgrade", "websocket"):
		return nil, resp, errors.New("websocket: backend answered 101 without Upgrade: websocket")
	case resp.Header.Get("Sec-WebSocket-Accept") != AcceptKey(key):
		return nil, resp, errors.New("websocket: backend answered with a wrong Sec-WebSocket-Accept")
	case resp.Header.Get("Sec-WebSocket-Extensions") != "":
		// 我们一个扩展都没通告；对方却启用了——之后的帧可能带着我们不懂的保留位。
		return nil, resp, errors.New("websocket: backend negotiated an extension we did not offer")
	}
	sub := resp.Header.Get("Sec-WebSocket-Protocol")
	if sub != "" && !contains(opt.Subprotocols, sub) {
		return nil, resp, fmt.Errorf("websocket: backend selected subprotocol %q we did not offer", sub)
	}

	ok = true
	_ = nc.SetDeadline(time.Time{})
	c := NewConn(nc, br, Client, sub)
	if opt.ReadLimit > 0 {
		c.limit = opt.ReadLimit
	}
	return c, resp, nil
}

func contains(ss []string, s string) bool {
	for _, x := range ss {
		if x == s {
			return true
		}
	}
	return false
}
```

### 握手的测试

- `TestAcceptKeyKnownAnswer`：RFC 6455 §1.3 的例子。
- `TestIsUpgradeAndSubprotocols`：浏览器写法、大小写、分成两行的 `Connection`、POST、token 只是前缀。
- `TestAcceptRefusesBadHandshakesWithTheRightStatus`：九种坏握手 → 状态码（405/400/426）和相关响应头（`Allow`、`Sec-WebSocket-Version`）。
- `TestHandshakeAndEchoOverARealServer`：真的 `httptest` 服务器，文本/二进制/空消息/70000 字节的回显，再走一遍干净的关闭握手。
- `TestSubprotocolNegotiation`、`TestExtraHandshakeHeadersAndRequestHeadersAndHostOverride`（路径里的 `%2F` 原样到后端；`Set-Cookie` 通过握手响应带回来）。
- `TestDataSentRightAfterTheHandshakeIsNotLost`、`TestServerReadLimitOption`。
- 对着一个**假后端**（原始 TCP，想回什么回什么）：`TestDialRelaysARefusalWithItsStatusAndBody`、`TestDialRejectsDishonestBackends`（八种不诚实的后端）、`TestDialGivesUpWhenTheBackendNeverAnswers`（超时、`ctx` 取消、连接被拒绝）。

**新建 `ingress/ws/handshake_test.go`**

```go
package ws

import (
	"bufio"
	"context"
	"errors"
	"io"
	"net"
	"net/http"
	"net/http/httptest"
	"net/url"
	"strings"
	"testing"
	"time"
)

// RFC 6455 §1.3 的例子。
func TestAcceptKeyKnownAnswer(t *testing.T) {
	if got := AcceptKey("dGhlIHNhbXBsZSBub25jZQ=="); got != "s3pPLMBiTxaQ9kYGzzhZRbK+xOo=" {
		t.Fatal(got)
	}
}

func TestIsUpgradeAndSubprotocols(t *testing.T) {
	mk := func(method string, kv ...string) *http.Request {
		r := httptest.NewRequest(method, "/", nil)
		for i := 0; i+1 < len(kv); i += 2 {
			r.Header.Add(kv[i], kv[i+1])
		}
		return r
	}
	for _, c := range []struct {
		name string
		r    *http.Request
		want bool
	}{
		{"标准", mk("GET", "Connection", "Upgrade", "Upgrade", "websocket"), true},
		{"浏览器写法：多个 token", mk("GET", "Connection", "keep-alive, Upgrade", "Upgrade", "WebSocket"), true},
		{"大小写不敏感", mk("GET", "Connection", "UPGRADE", "Upgrade", "websocket"), true},
		{"分成两行的 Connection", func() *http.Request {
			r := mk("GET", "Upgrade", "websocket")
			r.Header.Add("Connection", "keep-alive")
			r.Header.Add("Connection", "upgrade")
			return r
		}(), true},
		{"POST", mk("POST", "Connection", "Upgrade", "Upgrade", "websocket"), false},
		{"没有 Connection", mk("GET", "Upgrade", "websocket"), false},
		{"没有 Upgrade", mk("GET", "Connection", "Upgrade"), false},
		{"别的协议", mk("GET", "Connection", "Upgrade", "Upgrade", "h2c"), false},
		{"token 只是前缀", mk("GET", "Connection", "upgraded", "Upgrade", "websocket"), false},
	} {
		if got := IsUpgrade(c.r); got != c.want {
			t.Errorf("%s: %v", c.name, got)
		}
	}
	h := http.Header{}
	h.Add("Sec-WebSocket-Protocol", "chat, superchat")
	h.Add("Sec-WebSocket-Protocol", " v2 ,, ")
	if got := Subprotocols(h); strings.Join(got, "|") != "chat|superchat|v2" {
		t.Fatalf("%q", got)
	}
}

func validUpgrade() *http.Request {
	r := httptest.NewRequest("GET", "/chat", nil)
	r.Header.Set("Connection", "Upgrade")
	r.Header.Set("Upgrade", "websocket")
	r.Header.Set("Sec-WebSocket-Version", "13")
	r.Header.Set("Sec-WebSocket-Key", "dGhlIHNhbXBsZSBub25jZQ==")
	return r
}

func TestAcceptRefusesBadHandshakesWithTheRightStatus(t *testing.T) {
	for _, c := range []struct {
		name   string
		mutate func(*http.Request)
		status int
		hdr    [2]string
	}{
		{"不是 GET", func(r *http.Request) { r.Method = "POST" }, 405, [2]string{"Allow", "GET"}},
		{"HTTP/1.0", func(r *http.Request) { r.Proto, r.ProtoMajor, r.ProtoMinor = "HTTP/1.0", 1, 0 }, 400, [2]string{}},
		{"没有 Connection: Upgrade", func(r *http.Request) { r.Header.Del("Connection") }, 400, [2]string{}},
		{"没有 Upgrade: websocket", func(r *http.Request) { r.Header.Set("Upgrade", "h2c") }, 400, [2]string{}},
		{"版本 8", func(r *http.Request) { r.Header.Set("Sec-WebSocket-Version", "8") }, 426, [2]string{"Sec-WebSocket-Version", "13"}},
		{"没有版本", func(r *http.Request) { r.Header.Del("Sec-WebSocket-Version") }, 426, [2]string{"Sec-WebSocket-Version", "13"}},
		{"没有 key", func(r *http.Request) { r.Header.Del("Sec-WebSocket-Key") }, 400, [2]string{}},
		{"key 不是 base64", func(r *http.Request) { r.Header.Set("Sec-WebSocket-Key", "not base64!!") }, 400, [2]string{}},
		{"key 解码后不是 16 字节", func(r *http.Request) { r.Header.Set("Sec-WebSocket-Key", "aGVsbG8=") }, 400, [2]string{}},
	} {
		r := validUpgrade()
		c.mutate(r)
		w := httptest.NewRecorder()
		conn, err := Accept(w, r, AcceptOptions{})
		var he *HandshakeError
		if conn != nil || !errors.As(err, &he) || he.Status != c.status || w.Code != c.status {
			t.Errorf("%s: conn=%v err=%v code=%d", c.name, conn, err, w.Code)
			continue
		}
		if c.hdr[0] != "" && w.Header().Get(c.hdr[0]) != c.hdr[1] {
			t.Errorf("%s: 响应头 %s=%q 想要 %q", c.name, c.hdr[0], w.Header().Get(c.hdr[0]), c.hdr[1])
		}
	}
}

// ---- 真握手 ----

// echoServer：握手后回显每条消息，直到连接关闭。opt 用来调整服务端握手。
func echoServer(t *testing.T, opt func(*http.Request) AcceptOptions) (*httptest.Server, *url.URL) {
	t.Helper()
	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		o := AcceptOptions{}
		if opt != nil {
			o = opt(r)
		}
		c, err := Accept(w, r, o)
		if err != nil {
			return
		}
		defer c.Close()
		for {
			op, m, err := c.ReadMessage()
			if err != nil {
				return
			}
			if c.WriteMessage(op, m) != nil {
				return
			}
		}
	}))
	t.Cleanup(srv.Close)
	u, _ := url.Parse(srv.URL + "/echo/a%2Fb?x=1")
	return srv, u
}

func TestHandshakeAndEchoOverARealServer(t *testing.T) {
	_, u := echoServer(t, nil)
	c, resp, err := Dial(context.Background(), u, DialOptions{})
	if err != nil {
		t.Fatal(err)
	}
	defer c.Close()
	if resp.StatusCode != 101 || c.Subprotocol() != "" {
		t.Fatalf("%d %q", resp.StatusCode, c.Subprotocol())
	}
	for _, m := range []struct {
		op Opcode
		s  string
	}{{OpText, "hello"}, {OpBinary, "\x00\xff"}, {OpText, ""}, {OpBinary, strings.Repeat("x", 70000)}} {
		if err := c.WriteMessage(m.op, []byte(m.s)); err != nil {
			t.Fatal(err)
		}
		op, got, err := c.ReadMessage()
		if err != nil || op != m.op || string(got) != m.s {
			t.Fatalf("%v: %v %d", m.op, err, len(got))
		}
	}
	// 干净地关闭：我们发关闭帧，服务端回显，读到 CloseError。
	c.WriteClose(CloseNormal, "done")
	var ce *CloseError
	if _, _, err := c.ReadMessage(); !errors.As(err, &ce) || ce.Code != CloseNormal || ce.Reason != "done" {
		t.Fatalf("%v", err)
	}
}

func TestSubprotocolNegotiation(t *testing.T) {
	for _, c := range []struct {
		name    string
		offer   []string
		pick    string
		want    string
		wantHdr bool
	}{
		{"选了通告过的", []string{"a", "b"}, "b", "b", true},
		{"选了没通告的：不回显，否则客户端会认为握手失败", []string{"a", "b"}, "c", "", false},
		{"服务端不选", []string{"a"}, "", "", false},
		{"客户端没通告", nil, "a", "", false},
	} {
		_, u := echoServer(t, func(*http.Request) AcceptOptions { return AcceptOptions{Subprotocol: c.pick} })
		conn, resp, err := Dial(context.Background(), u, DialOptions{Subprotocols: c.offer})
		if err != nil {
			t.Errorf("%s: %v", c.name, err)
			continue
		}
		if conn.Subprotocol() != c.want || (resp.Header.Get("Sec-WebSocket-Protocol") != "") != c.wantHdr {
			t.Errorf("%s: %q %q", c.name, conn.Subprotocol(), resp.Header.Get("Sec-WebSocket-Protocol"))
		}
		conn.Close()
	}
}

func TestExtraHandshakeHeadersAndRequestHeadersAndHostOverride(t *testing.T) {
	seen := make(chan *http.Request, 1)
	_, u := echoServer(t, func(r *http.Request) AcceptOptions {
		seen <- r
		return AcceptOptions{Header: http.Header{"Set-Cookie": {"a=1", "b=2"}}}
	})
	c, resp, err := Dial(context.Background(), u, DialOptions{
		Header: http.Header{"X-Trace": {"t-1"}, "Cookie": {"s=1"}}, Host: "sbx-8080.example.com",
	})
	if err != nil {
		t.Fatal(err)
	}
	defer c.Close()
	r := <-seen
	if r.Host != "sbx-8080.example.com" || r.Header.Get("X-Trace") != "t-1" || r.Header.Get("Cookie") != "s=1" {
		t.Fatalf("后端看到 host=%q %v", r.Host, r.Header)
	}
	if r.URL.EscapedPath() != "/echo/a%2Fb" || r.URL.RawQuery != "x=1" {
		t.Fatalf("路径和查询要原样发送: %q %q", r.URL.EscapedPath(), r.URL.RawQuery)
	}
	if cs := resp.Header.Values("Set-Cookie"); len(cs) != 2 {
		t.Fatalf("握手响应里的额外头: %v", resp.Header)
	}
}

// 握手请求之后紧跟着的字节（客户端不等 101 就开始发）已经在服务端的 bufio 缓冲里了，必须用它读，否则这条消息丢失。
func TestDataSentRightAfterTheHandshakeIsNotLost(t *testing.T) {
	_, u := echoServer(t, nil)
	nc, err := net.Dial("tcp", u.Host)
	if err != nil {
		t.Fatal(err)
	}
	defer nc.Close()
	req := "GET /echo HTTP/1.1\r\nHost: x\r\nConnection: Upgrade\r\nUpgrade: websocket\r\nSec-WebSocket-Version: 13\r\nSec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==\r\n\r\n"
	nc.Write(append([]byte(req), raw(true, OpText, true, "early")...)) // 一次 Write，同一个 TCP 段
	br := bufio.NewReader(nc)
	resp, err := http.ReadResponse(br, nil)
	if err != nil || resp.StatusCode != 101 || resp.Header.Get("Sec-WebSocket-Accept") != "s3pPLMBiTxaQ9kYGzzhZRbK+xOo=" {
		t.Fatalf("%v %v", resp, err)
	}
	_ = nc.SetReadDeadline(time.Now().Add(3 * time.Second))
	h, err := ReadHeader(br)
	if err != nil || h.Op != OpText || h.Length != 5 {
		t.Fatalf("%+v %v", h, err)
	}
	p := make([]byte, 5)
	io.ReadFull(br, p)
	if string(p) != "early" {
		t.Fatalf("%q", p)
	}
}

func TestServerReadLimitOption(t *testing.T) {
	_, u := echoServer(t, func(*http.Request) AcceptOptions { return AcceptOptions{ReadLimit: 100} })
	c, _, err := Dial(context.Background(), u, DialOptions{})
	if err != nil {
		t.Fatal(err)
	}
	defer c.Close()
	c.WriteMessage(OpBinary, make([]byte, 101))
	var ce *CloseError
	if _, _, err := c.ReadMessage(); !errors.As(err, &ce) || ce.Code != CloseMessageTooBig {
		t.Fatalf("%v", err)
	}
}

// ---- 客户端握手遇到不合格的后端 ----

// fakeBackend 接受一条 TCP 连接，读完握手请求，然后原样写 reply(key)。
func fakeBackend(t *testing.T, reply func(key string) string) *url.URL {
	t.Helper()
	ln, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() { ln.Close() })
	go func() {
		for {
			nc, err := ln.Accept()
			if err != nil {
				return
			}
			go func() {
				defer nc.Close()
				req, err := http.ReadRequest(bufio.NewReader(nc))
				if err != nil {
					return
				}
				io.WriteString(nc, reply(req.Header.Get("Sec-WebSocket-Key")))
			}()
		}
	}()
	u, _ := url.Parse("http://" + ln.Addr().String() + "/")
	return u
}

func TestDialRelaysARefusalWithItsStatusAndBody(t *testing.T) {
	u := fakeBackend(t, func(string) string {
		return "HTTP/1.1 401 Unauthorized\r\nWWW-Authenticate: Bearer\r\nContent-Length: 11\r\n\r\nlogin first"
	})
	c, resp, err := Dial(context.Background(), u, DialOptions{})
	var he *HandshakeError
	if c != nil || !errors.As(err, &he) || he.Status != 401 || resp == nil || resp.StatusCode != 401 {
		t.Fatalf("%v %v %v", c, resp, err)
	}
	b, _ := io.ReadAll(resp.Body)
	if string(b) != "login first" || resp.Header.Get("WWW-Authenticate") != "Bearer" {
		t.Fatalf("%q %v", b, resp.Header)
	}
}

func TestDialRejectsDishonestBackends(t *testing.T) {
	good := func(key string) string {
		return "HTTP/1.1 101 Switching Protocols\r\nUpgrade: websocket\r\nConnection: Upgrade\r\nSec-WebSocket-Accept: " + AcceptKey(key) + "\r\n"
	}
	for name, reply := range map[string]func(string) string{
		"错的 Accept": func(string) string {
			return good("other-key")[:0] + "HTTP/1.1 101 X\r\nUpgrade: websocket\r\nConnection: Upgrade\r\nSec-WebSocket-Accept: AAAA\r\n\r\n"
		},
		"没有 Accept": func(string) string { return "HTTP/1.1 101 X\r\nUpgrade: websocket\r\nConnection: Upgrade\r\n\r\n" },
		"没有 Upgrade": func(k string) string {
			return "HTTP/1.1 101 X\r\nConnection: Upgrade\r\nSec-WebSocket-Accept: " + AcceptKey(k) + "\r\n\r\n"
		},
		"没有 Connection": func(k string) string {
			return "HTTP/1.1 101 X\r\nUpgrade: websocket\r\nSec-WebSocket-Accept: " + AcceptKey(k) + "\r\n\r\n"
		},
		"启用了我们没通告的扩展": func(k string) string { return good(k) + "Sec-WebSocket-Extensions: permessage-deflate\r\n\r\n" },
		"选了没通告的子协议":   func(k string) string { return good(k) + "Sec-WebSocket-Protocol: surprise\r\n\r\n" },
		"200 而不是 101": func(string) string { return "HTTP/1.1 200 OK\r\nContent-Length: 0\r\n\r\n" },
		"3xx": func(string) string {
			return "HTTP/1.1 302 Found\r\nLocation: http://elsewhere/\r\nContent-Length: 0\r\n\r\n"
		},
	} {
		u := fakeBackend(t, reply)
		if c, _, err := Dial(context.Background(), u, DialOptions{Subprotocols: []string{"a"}}); err == nil {
			t.Errorf("%s: 握手不该成功", name)
			c.Close()
		}
	}
	// 对照：诚实的后端可以。
	u := fakeBackend(t, func(k string) string { return good(k) + "\r\n" })
	c, _, err := Dial(context.Background(), u, DialOptions{})
	if err != nil {
		t.Fatalf("诚实的后端: %v", err)
	}
	c.Close()
}

func TestDialGivesUpWhenTheBackendNeverAnswers(t *testing.T) {
	ln, _ := net.Listen("tcp", "127.0.0.1:0")
	defer ln.Close()
	go func() { // 接受连接，然后什么都不说
		for {
			nc, err := ln.Accept()
			if err != nil {
				return
			}
			defer nc.Close()
		}
	}()
	u, _ := url.Parse("http://" + ln.Addr().String() + "/")
	start := time.Now()
	_, _, err := Dial(context.Background(), u, DialOptions{Timeout: 200 * time.Millisecond})
	if err == nil || time.Since(start) > 3*time.Second {
		t.Fatalf("%v after %v", err, time.Since(start))
	}
	// ctx 被取消时同样立刻返回。
	ctx, cancel := context.WithCancel(context.Background())
	go func() { time.Sleep(100 * time.Millisecond); cancel() }()
	start = time.Now()
	if _, _, err := Dial(ctx, u, DialOptions{Timeout: 10 * time.Second}); err == nil || time.Since(start) > 3*time.Second {
		t.Fatalf("%v after %v", err, time.Since(start))
	}
	// 连不上的地址。
	ln.Close()
	if _, _, err := Dial(context.Background(), u, DialOptions{}); err == nil {
		t.Fatal("连接被拒绝应该是错误")
	}
}
```

运行：

```bash
gofmt -l ingress/ws ; go vet ./ingress/ws/ && go test -race -count=1 -v ./ingress/ws/ 2>&1 | grep -E '^(--- |ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestReadsAMaskedTextMessage (0.00s)
--- PASS: TestFragmentsAreReassembledAndControlFramesMayBeInterleaved (0.00s)
--- PASS: TestEmptyMessagesAndEmptyFragmentsAreFine (0.00s)
--- PASS: TestMessagesBiggerThanTheSocketBufferSurviveIntact (0.16s)
--- PASS: TestProtocolViolationsAreAnsweredWith1002 (0.01s)
--- PASS: TestAClientRejectsMaskedFramesFromTheServer (0.00s)
--- PASS: TestInvalidUTF8TextIsRejectedWith1007ButBinaryIsNot (0.00s)
--- PASS: TestMessageSizeLimitCountsAllFragmentsAndIsInclusive (0.00s)
--- PASS: TestAnOversizedHeaderIsRejectedBeforeAnyPayloadIsRead (0.00s)
--- PASS: TestDeclaredLengthDoesNotAllocate (0.00s)
--- PASS: TestCloseHandshakeEchoesTheCodeAndReason (0.00s)
--- PASS: TestACloseWithoutAStatusIsEchoedWithoutOne (0.00s)
--- PASS: TestACloseWithAnInvalidReasonIsA1007 (0.00s)
--- PASS: TestEveryValidCloseCodeIsAccepted (0.00s)
--- PASS: TestWritesUseTheRightMaskingForTheirRole (0.00s)
--- PASS: TestWriteMessageOnlyTakesDataOpcodes (0.00s)
--- PASS: TestConcurrentWritersNeverInterleaveFrames (0.05s)
--- PASS: TestWriteCloseSendsOnceAndRefusesLaterData (0.10s)
--- PASS: TestWriteCloseCodesAndReasonTruncation (0.00s)
--- PASS: TestPingsAreAnsweredEvenAfterWeStartedClosing (0.00s)
--- PASS: TestPongRepliesCarryThePingPayload (0.00s)
--- PASS: TestRFCExamples (0.00s)
--- PASS: TestLengthEncodingsAreShortestAndRoundTrip (0.00s)
--- PASS: TestMalformedHeadersAreProtocolErrors (0.00s)
--- PASS: TestTruncatedHeadersAreNotCleanEOFs (0.00s)
--- PASS: TestMasking (0.00s)
--- PASS: TestOpcodeNames (0.00s)
--- PASS: TestAcceptKeyKnownAnswer (0.00s)
--- PASS: TestIsUpgradeAndSubprotocols (0.00s)
--- PASS: TestAcceptRefusesBadHandshakesWithTheRightStatus (0.00s)
--- PASS: TestHandshakeAndEchoOverARealServer (0.01s)
--- PASS: TestSubprotocolNegotiation (0.00s)
--- PASS: TestExtraHandshakeHeadersAndRequestHeadersAndHostOverride (0.00s)
--- PASS: TestDataSentRightAfterTheHandshakeIsNotLost (0.00s)
--- PASS: TestServerReadLimitOption (0.00s)
--- PASS: TestDialRelaysARefusalWithItsStatusAndBody (0.00s)
--- PASS: TestDialRejectsDishonestBackends (0.00s)
--- PASS: TestDialGivesUpWhenTheBackendNeverAnswers (0.30s)
PASS
ok  	example.com/miniosb/ingress/ws	1.688s
```

## 第 4 步：压测与覆盖率

照例对整个包跑竞态检测和重复运行；再看覆盖率里**没覆盖到的是什么**。

运行：

```bash
go test -race -count=10 ./ingress/ws/ 2>&1 | tail -5; go test -count=1 -coverprofile=/tmp/ws.cover ./ingress/ws/ && go tool cover -func=/tmp/ws.cover | awk '$3 != "100.0%"'
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/ingress/ws	7.476s
ok  	example.com/miniosb/ingress/ws	0.473s	coverage: 94.4% of statements
example.com/miniosb/ingress/ws/conn.go:52:		Error		0.0%
example.com/miniosb/ingress/ws/conn.go:98:		NetConn		0.0%
example.com/miniosb/ingress/ws/conn.go:99:		RemoteAddr	0.0%
example.com/miniosb/ingress/ws/conn.go:105:		ReadMessage	94.3%
example.com/miniosb/ingress/ws/conn.go:173:		readControl	83.3%
example.com/miniosb/ingress/ws/conn.go:261:		writeLocked	91.7%
example.com/miniosb/ingress/ws/frame.go:37:		String		87.5%
example.com/miniosb/ingress/ws/frame.go:61:		Error		0.0%
example.com/miniosb/ingress/ws/handshake.go:69:		Error		0.0%
example.com/miniosb/ingress/ws/handshake.go:95:		Accept		90.6%
example.com/miniosb/ingress/ws/handshake.go:161:	Dial		93.4%
total:							(statements)	94.4%
```

没覆盖到的是：`Error()` / `String()` 这类格式化方法、`NetConn` / `RemoteAddr` 这样的访问器，以及操作系统层面的写失败分支（比如 `rand.Read` 失败、ping 的回包写失败）。协议逻辑本身——每一个校验、每一个状态转移——都被覆盖了。覆盖率只说明"跑过"，不说明"守住了"；下一步用变异来回答后一个问题。

写测试的过程中抓到了一个真 bug，值得单独记下：`WriteClose` 最初的写法是先把 `closeSent = true`，**再**检查状态码是否合法。于是一个非法状态码的调用（比如误传了 `1006`）会返回错误，但**同时把连接永久标记成了"已发过关闭帧"**——之后任何正常的关闭帧都发不出去了。测试 `TestWriteCloseCodesAndReasonTruncation` 在同一个连接上连续试五个非法码，第二个起就不再报错，才暴露出来。修复就是把校验挪到改状态之前：**一个被拒绝的调用不应该有任何副作用。**

## 第 5 步：变异验证

79 个变异，每个都拆掉一条保护，要求测试变红（必须是真正的 `--- FAIL` 或 panic，编译失败不算）。按保护的内容分：

- **帧头**：保留位不检查（以及只检查两个）/ 未知操作码 / 保留操作码当合法 / 三种长度编码违规 / 控制帧可以分片或超长 / 控制帧上限错 / 编码的长度边界错 / 不写掩码 / 掩码偏移不接续 / 帧头读一半当干净 EOF；
- **读**：两个方向的掩码规则 / pong 丢载荷或不是 pong / 控制帧或数据帧不去掩码 / **分块读时丢掉偏移（块大小不是 4 的倍数）** / continuation 和新数据帧的状态机 / 大小上限的三种错法（不累计、不查单帧、边界差一）/ 超限不发 1009 / UTF-8 的三种错法 / **为声称的长度一次性分配** / 关闭帧的四种校验 / 回显 / 1002 / 状态码区间的六个边界；
- **写**：控制帧操作码混进 `WriteMessage` / 关闭之后还能写 / 客户端不加掩码或掩码固定 / 关闭原因的两种截断错误 / 无状态码的关闭帧 / 非法关闭码的校验；
- **握手**：密钥常量 / `Connection` 的 token 匹配的两种错法 / 服务端九项校验各自 / 426 不带版本 / 子协议回显 / **不用 bufio 里已缓冲的字节** / 额外头丢失 / 客户端对 Accept、Upgrade、扩展、子协议、非 101 的校验 / 丢 Body / Host 覆盖 / 额外头 / 超时 / ctx 取消。

其中有两处是值得记下的测试改进：

1. **"分块读载荷时丢掉掩码偏移"一开始是个等价变异。** 块大小 32 KiB 是 4 的倍数，偏移每块都回到 0 mod 4，丢不丢结果一样。要杀死它得同时把块大小改成不是 4 的倍数——变异脚本里一个变异可以带两条 `sed` 表达式。这提醒我们：**一个"存活"的变异不一定是测试写得差，也可能是你的变异和实现里的某个巧合（这里是块大小）合谋了。**
2. **关闭原因的截断。** 原来的测试用 100 个"世"（3 字节，300 字节），截到 123 字节恰好是 41 个完整字符——按字节截断和按字符截断结果一样。换成 `"a" + 100×"世"` 之后，第 123 字节落在字符中间，两种实现才分得开。

**新建 `demo/mutate-ws.sh`**

```bash
#!/usr/bin/env bash
# 变异测试（O.24）：逐个拆掉 ws 包里的保护，确认对应的测试会变红。
set -u
src=$(cd "$(dirname "$0")/.." && pwd)
rc=0

try() { # try <描述> <文件> <sed 表达式> <要运行的测试正则>
  local desc=$1 file=$2 expr=$3 pat=$4 tmp
  tmp=$(mktemp -d)
  mkdir -p "$tmp/m/ingress" && cp "$src/go.mod" "$tmp/m/" && cp -r "$src/ingress/ws" "$tmp/m/ingress/"
  sed -i "$expr" "$tmp/m/ingress/ws/$file"
  if diff -q "$src/ingress/ws/$file" "$tmp/m/ingress/ws/$file" >/dev/null; then
    echo "✗ 变异没有生效（sed 没匹配到）: $desc"; rc=1; rm -rf "$tmp"; return
  fi
  if (cd "$tmp/m" && go test -count=1 -timeout 90s -run "$pat" ./ingress/ws/ >"$tmp/out" 2>&1); then
    echo "✗ 变异存活（测试没有发现）: $desc"; rc=1
  elif grep -q "\[build failed\]" "$tmp/out"; then
    echo "✗ 变异根本没编译过，这不算被抓住: $desc"; rc=1; head -3 "$tmp/out" | sed 's/^/    /'
  else
    echo "✓ 变异被抓住: $desc"
    grep -m1 -E -- "--- FAIL|panic" "$tmp/out" | sed 's/^/    /'
  fi
  rm -rf "$tmp"
}

# ---- 帧头 ----
FR='TestRFCExamples|TestLengthEncodings|TestMalformedHeaders|TestTruncatedHeaders|TestMasking'
try "保留位不检查" frame.go 's/if b\[0\]&0x70 != 0 {/if false {/' "$FR|TestProtocolViolations"
try "只检查 RSV1 和 RSV2" frame.go 's/if b\[0\]&0x70 != 0 {/if b[0]\&0x60 != 0 {/' "$FR"
try "未知操作码不检查" frame.go 's/if !h.Op.valid() {/if false {/' "$FR"
try "保留操作码 0x3 当作合法" frame.go 's/case OpContinuation, OpText, OpBinary, OpClose, OpPing, OpPong:/case OpContinuation, OpText, OpBinary, OpClose, OpPing, OpPong, 0x3:/' "$FR"
try "pong 不是合法操作码" frame.go 's/case OpContinuation, OpText, OpBinary, OpClose, OpPing, OpPong:/case OpContinuation, OpText, OpBinary, OpClose, OpPing:/' "$FR"
try "126 以下可以用 16 位长度" frame.go 's/if n < 126 {/if false {/' "$FR"
try "65536 以下可以用 64 位长度" frame.go 's/if n < 1<<16 {/if false {/' "$FR"
try "64 位长度的最高位不检查" frame.go 's/if n>>63 != 0 {/if false {/' "$FR"
try "控制帧可以分片" frame.go 's/^\t\tif !h.Fin {$/\t\tif false {/' "$FR"
try "控制帧长度不限" frame.go 's/if n > MaxControlPayload {/if n > 1<<20 {/' "$FR"
try "控制帧上限是 126" frame.go 's/MaxControlPayload = 125/MaxControlPayload = 126/' "$FR"
try "126 字节用 16 位长度编码出错（边界）" frame.go 's/case h.Length < 126:/case h.Length <= 126:/' "$FR"
try "65536 字节用 16 位长度编码出错（边界）" frame.go 's/case h.Length < 1<<16:/case h.Length <= 1<<16:/' "$FR"
try "编码时不写掩码" frame.go 's/dst = append(dst, h.Mask\[:\]...)/_ = dst/' "$FR"
try "掩码的偏移不接续" frame.go 's/key\[(pos+i)&3\]/key[i\&3]/' "$FR"
try "掩码只循环 2 字节" frame.go 's/key\[(pos+i)&3\]/key[(pos+i)\&1]/' "$FR"
try "帧头读到一半当作干净的 EOF" frame.go 's/if err == io.EOF {/if false {/' 'TestTruncatedHeaders'

# ---- 连接：读 ----
CN='TestReads|TestFragments|TestEmpty|TestMessagesBigger|TestProtocolViolations|TestAClientRejects|TestInvalidUTF8|TestMessageSizeLimit|TestAnOversized|TestDeclaredLength|TestCloseHandshake|TestACloseWith|TestEveryValidCloseCode|TestPings|TestPongReplies'
try "服务端接受没有掩码的帧" conn.go 's/if c.role == Server \&\& !h.Masked {/if false {/' "$CN"
try "客户端接受带掩码的帧" conn.go 's/if c.role == Client \&\& h.Masked {/if false {/' "$CN"
try "ping 回的 pong 丢掉载荷" conn.go 's/c.writeFrame(OpPong, payload)/c.writeFrame(OpPong, nil)/' "$CN"
try "ping 回的不是 pong" conn.go 's/c.writeFrame(OpPong, payload)/c.writeFrame(OpPing, payload)/' "$CN"
try "控制帧载荷不去掩码" conn.go 's/^\t\tMaskBytes(h.Mask, 0, p)$/\t\t_ = p/' "$CN"
try "数据帧载荷不去掩码" conn.go 's/pos = MaskBytes(h.Mask, pos, buf\[start:\])/pos += 0/' "$CN"
try "分块读载荷时丢掉掩码偏移（块大小不是 4 的倍数）" conn.go 's/const chunk = 32 << 10/const chunk = 1001/;s/pos = MaskBytes(h.Mask, pos, buf\[start:\])/pos = MaskBytes(h.Mask, 0, buf[start:]) + 0*pos/' "$CN"
try "没有起点的 continuation 被接受" conn.go 's/^\t\t\tif !inMsg {$/\t\t\tif false {/' "$CN"
try "分片中间的新数据帧被接受" conn.go 's/^\t\t\tif inMsg {$/\t\t\tif false {/' "$CN"
try "消息大小不累计分片" conn.go 's/if h.Length > uint64(c.limit) || uint64(len(buf)) > uint64(c.limit)-h.Length {/if h.Length > uint64(c.limit) {/' "$CN"
try "消息大小不检查单帧" conn.go 's/if h.Length > uint64(c.limit) || uint64(len(buf)) > uint64(c.limit)-h.Length {/if uint64(len(buf)) > uint64(c.limit)-h.Length {/' "$CN"
try "单帧恰好等于上限就被拒绝" conn.go 's/if h.Length > uint64(c.limit) ||/if h.Length >= uint64(c.limit) ||/' "$CN"
try "累计恰好等于上限就被拒绝" conn.go 's/uint64(len(buf)) > uint64(c.limit)-h.Length {/uint64(len(buf)) >= uint64(c.limit)-h.Length {/' "$CN"
try "超限时不发 1009" conn.go 's/_ = c.WriteClose(CloseMessageTooBig, "message too big")/_ = c/' "$CN"
try "不校验文本的 UTF-8" conn.go 's/if msgOp == OpText \&\& !utf8.Valid(buf) {/if false {/' "$CN"
try "二进制消息也校验 UTF-8" conn.go 's/if msgOp == OpText \&\& !utf8.Valid(buf) {/if !utf8.Valid(buf) {/' "$CN"
try "为声称的长度一次性分配" conn.go 's/const chunk = 32 << 10/const chunk = 1 << 40/' 'TestDeclaredLength'
try "关闭帧 1 字节载荷被接受" conn.go 's/case len(p) == 1:/case false:/' "$CN"
try "线路上的非法关闭码被接受" conn.go 's/if !ce.Code.validOnWire() {/if false {/' "$CN"
try "关闭原因不校验 UTF-8" conn.go 's/if !utf8.Valid(p\[2:\]) {/if false {/' "$CN"
try "收到关闭帧不回显" conn.go 's/_ = c.WriteClose(ce.Code, ce.Reason)/_ = c/' "$CN"
try "协议错误不发 1002" conn.go 's/_ = c.WriteClose(CloseProtocolError, string(pe))/_ = c/' "$CN"
try "关闭码 1004 当作合法" conn.go 's/case c >= 1000 \&\& c <= 1003:/case c >= 1000 \&\& c <= 1004:/' "$CN"
try "关闭码 1005 当作合法" conn.go 's/case c >= 1007 \&\& c <= 1014:/case c >= 1005 \&\& c <= 1014:/' "$CN"
try "关闭码 1015 当作合法" conn.go 's/case c >= 1007 \&\& c <= 1014:/case c >= 1007 \&\& c <= 1015:/' "$CN"
try "关闭码 5000 当作合法" conn.go 's/case c >= 3000 \&\& c <= 4999:/case c >= 3000 \&\& c <= 5000:/' "$CN"
try "关闭码 2999 当作合法" conn.go 's/case c >= 3000 \&\& c <= 4999:/case c >= 2999 \&\& c <= 4999:/' "$CN"

# ---- 连接：写 ----
CW='TestWritesUse|TestWriteMessageOnly|TestConcurrentWriters|TestWriteClose|TestPongReplies|TestCloseHandshake|TestACloseWithout'
try "WriteMessage 接受控制帧操作码" conn.go 's/if op != OpText \&\& op != OpBinary {/if false {/' "$CW"
try "ping 载荷不限长度" conn.go 's/if len(data) > MaxControlPayload {/if len(data) > 1000 {/' "$CW"
try "关闭帧之后还能发数据" conn.go 's/return ErrClosed \/\/ 关闭帧之后不能再发任何东西/return c.writeLocked(op, data)/' "$CW"
try "客户端发的帧不加掩码" conn.go 's/^\tif c.role == Client {$/\tif false {/' "$CW"
try "掩码是固定值" conn.go 's/if _, err := rand.Read(h.Mask\[:\]); err != nil {/h.Mask = [4]byte{9, 9, 9, 9}; if _, err := rand.Read(make([]byte, 0)); err != nil {/' "$CW"
try "关闭原因不截断" conn.go 's/for len(reason) > MaxControlPayload-2 {/for false {/' "$CW"
try "关闭原因按字节截断（切断多字节字符）" conn.go 's/reason = reason\[:len(reason)-size\]/reason = reason[:len(reason)-1]; _ = size/' "$CW"
try "没有状态码的关闭帧带着 1005 发出去" conn.go 's/^\tif code == CloseNoStatus {$/\tif false {/' "$CW"
try "非法关闭码不拒绝" conn.go 's/if code != CloseNoStatus \&\& !code.validOnWire() {/if false {/' "$CW"
try "CloseNoStatus 也被拒绝" conn.go 's/if code != CloseNoStatus \&\& !code.validOnWire() {/if !code.validOnWire() {/' "$CW"

# ---- 握手 ----
HS='TestAcceptKey|TestIsUpgrade|TestAcceptRefuses|TestHandshakeAndEcho|TestSubprotocol|TestExtraHandshake|TestDataSentRight|TestServerReadLimit|TestDialRelays|TestDialRejects|TestDialGivesUp'
try "Accept 密钥常量写错" handshake.go 's/258EAFA5-E914-47DA-95CA-C5AB0DC85B11/258EAFA5-E914-47DA-95CA-C5AB0DC85B12/' "$HS"
try "Connection 头必须整个等于 upgrade" handshake.go 's/strings.EqualFold(strings.TrimSpace(t), token)/strings.EqualFold(v, token) \&\& t == t/' "$HS"
try "Connection 头区分大小写" handshake.go 's/strings.EqualFold(strings.TrimSpace(t), token)/strings.TrimSpace(t) == token/' "$HS"
try "IsUpgrade 不检查 GET" handshake.go 's/r.Method == http.MethodGet \&\& hasToken/hasToken/' "$HS"
try "握手接受 POST" handshake.go 's/case r.Method != http.MethodGet:/case false:/' "$HS"
try "握手接受 HTTP/1.0" handshake.go 's/case !r.ProtoAtLeast(1, 1):/case false:/' "$HS"
try "握手不检查 Connection" handshake.go 's/case !hasToken(r.Header, "Connection", "upgrade"):/case false:/' "$HS"
try "握手不检查 Upgrade" handshake.go 's/case !hasToken(r.Header, "Upgrade", "websocket"):/case false:/' "$HS"
try "握手不检查版本" handshake.go 's/case r.Header.Get("Sec-WebSocket-Version") != "13":/case false:/' "$HS"
try "426 响应不告诉客户端支持的版本" handshake.go 's/http.StatusUpgradeRequired, "unsupported WebSocket version", "Sec-WebSocket-Version", "13"/http.StatusUpgradeRequired, "unsupported WebSocket version"/' "$HS"
try "握手不检查 key 的编码" handshake.go 's/if raw, err := base64.StdEncoding.DecodeString(key); err != nil || len(raw) != 16 {/if raw, err := base64.StdEncoding.DecodeString(key); len(raw) != 16 \&\& err == nil {/' "$HS"
try "握手不检查 key 的长度" handshake.go 's/err != nil || len(raw) != 16 {/err != nil || len(raw) == 0 {/' "$HS"
try "回显客户端没通告的子协议" handshake.go 's/^\t\t\tif s == opt.Subprotocol {$/\t\t\tif true {/' "$HS"
try "握手后不用 bufio 里已缓冲的字节" handshake.go 's/NewConn(nc, brw.Reader, Server, sub)/NewConn(nc, nil, Server, sub); _ = brw/' "$HS"
try "101 响应丢掉额外的头" handshake.go 's/_ = opt.Header.Write(\&resp)/_ = resp/' "$HS"
try "客户端不验证 Accept" handshake.go 's/resp.Header.Get("Sec-WebSocket-Accept") != AcceptKey(key)/false/' "$HS"
try "客户端不验证 Upgrade 头" handshake.go 's/case !hasToken(resp.Header, "Connection", "upgrade") || !hasToken(resp.Header, "Upgrade", "websocket"):/case false:/' "$HS"
try "客户端接受没通告的扩展" handshake.go 's/resp.Header.Get("Sec-WebSocket-Extensions") != ""/false/' "$HS"
try "客户端接受没通告的子协议" handshake.go 's/if sub != "" \&\& !contains(opt.Subprotocols, sub) {/if false {/' "$HS"
try "客户端把非 101 当作成功" handshake.go 's/if resp.StatusCode != http.StatusSwitchingProtocols {/if false {/' "$HS"
try "客户端丢掉被拒绝响应的 Body" handshake.go 's/resp.Body = io.NopCloser(bytes.NewReader(body))/resp.Body = io.NopCloser(bytes.NewReader(body[:0]))/' "$HS"
try "客户端忽略 Host 覆盖" handshake.go 's/req.Host = opt.Host/_ = opt/' "$HS"
try "客户端丢掉额外请求头" handshake.go 's/req.Header\[k\] = append(\[\]string(nil), vs...)/_, _ = k, vs/' "$HS"
try "客户端忽略超时" handshake.go 's/ctx, cancel := context.WithTimeout(ctx, timeout)/ctx, cancel := context.WithCancel(ctx); _ = timeout/' "$HS"
try "ctx 取消不会打断握手" handshake.go 's/stop := context.AfterFunc(ctx, func() { _ = nc.SetDeadline(time.Unix(1, 0)) })/stop := func() bool { return true }/' "$HS"

exit $rc
```

运行：

```bash
bash demo/mutate-ws.sh 2>&1 | grep -v '^    '
```

你应该看到（节选，时间/数字会略有出入）：

```
✓ 变异被抓住: 保留位不检查
✓ 变异被抓住: 只检查 RSV1 和 RSV2
✓ 变异被抓住: 未知操作码不检查
✓ 变异被抓住: 保留操作码 0x3 当作合法
✓ 变异被抓住: pong 不是合法操作码
✓ 变异被抓住: 126 以下可以用 16 位长度
✓ 变异被抓住: 65536 以下可以用 64 位长度
✓ 变异被抓住: 64 位长度的最高位不检查
✓ 变异被抓住: 控制帧可以分片
✓ 变异被抓住: 控制帧长度不限
✓ 变异被抓住: 控制帧上限是 126
✓ 变异被抓住: 126 字节用 16 位长度编码出错（边界）
✓ 变异被抓住: 65536 字节用 16 位长度编码出错（边界）
✓ 变异被抓住: 编码时不写掩码
✓ 变异被抓住: 掩码的偏移不接续
✓ 变异被抓住: 掩码只循环 2 字节
✓ 变异被抓住: 帧头读到一半当作干净的 EOF
✓ 变异被抓住: 服务端接受没有掩码的帧
✓ 变异被抓住: 客户端接受带掩码的帧
✓ 变异被抓住: ping 回的 pong 丢掉载荷
✓ 变异被抓住: ping 回的不是 pong
✓ 变异被抓住: 控制帧载荷不去掩码
✓ 变异被抓住: 数据帧载荷不去掩码
✓ 变异被抓住: 分块读载荷时丢掉掩码偏移（块大小不是 4 的倍数）
✓ 变异被抓住: 没有起点的 continuation 被接受
✓ 变异被抓住: 分片中间的新数据帧被接受
✓ 变异被抓住: 消息大小不累计分片
✓ 变异被抓住: 消息大小不检查单帧
✓ 变异被抓住: 单帧恰好等于上限就被拒绝
✓ 变异被抓住: 累计恰好等于上限就被拒绝
✓ 变异被抓住: 超限时不发 1009
✓ 变异被抓住: 不校验文本的 UTF-8
✓ 变异被抓住: 二进制消息也校验 UTF-8
✓ 变异被抓住: 为声称的长度一次性分配
✓ 变异被抓住: 关闭帧 1 字节载荷被接受
✓ 变异被抓住: 线路上的非法关闭码被接受
✓ 变异被抓住: 关闭原因不校验 UTF-8
✓ 变异被抓住: 收到关闭帧不回显
✓ 变异被抓住: 协议错误不发 1002
✓ 变异被抓住: 关闭码 1004 当作合法
✓ 变异被抓住: 关闭码 1005 当作合法
✓ 变异被抓住: 关闭码 1015 当作合法
✓ 变异被抓住: 关闭码 5000 当作合法
✓ 变异被抓住: 关闭码 2999 当作合法
✓ 变异被抓住: WriteMessage 接受控制帧操作码
✓ 变异被抓住: ping 载荷不限长度
✓ 变异被抓住: 关闭帧之后还能发数据
✓ 变异被抓住: 客户端发的帧不加掩码
✓ 变异被抓住: 掩码是固定值
✓ 变异被抓住: 关闭原因不截断
✓ 变异被抓住: 关闭原因按字节截断（切断多字节字符）
✓ 变异被抓住: 没有状态码的关闭帧带着 1005 发出去
✓ 变异被抓住: 非法关闭码不拒绝
✓ 变异被抓住: CloseNoStatus 也被拒绝
✓ 变异被抓住: Accept 密钥常量写错
✓ 变异被抓住: Connection 头必须整个等于 upgrade
✓ 变异被抓住: Connection 头区分大小写
✓ 变异被抓住: IsUpgrade 不检查 GET
✓ 变异被抓住: 握手接受 POST
✓ 变异被抓住: 握手接受 HTTP/1.0
✓ 变异被抓住: 握手不检查 Connection
✓ 变异被抓住: 握手不检查 Upgrade
✓ 变异被抓住: 握手不检查版本
✓ 变异被抓住: 426 响应不告诉客户端支持的版本
✓ 变异被抓住: 握手不检查 key 的编码
✓ 变异被抓住: 握手不检查 key 的长度
✓ 变异被抓住: 回显客户端没通告的子协议
✓ 变异被抓住: 握手后不用 bufio 里已缓冲的字节
✓ 变异被抓住: 101 响应丢掉额外的头
✓ 变异被抓住: 客户端不验证 Accept
✓ 变异被抓住: 客户端不验证 Upgrade 头
✓ 变异被抓住: 客户端接受没通告的扩展
✓ 变异被抓住: 客户端接受没通告的子协议
✓ 变异被抓住: 客户端把非 101 当作成功
✓ 变异被抓住: 客户端丢掉被拒绝响应的 Body
✓ 变异被抓住: 客户端忽略 Host 覆盖
✓ 变异被抓住: 客户端丢掉额外请求头
✓ 变异被抓住: 客户端忽略超时
✓ 变异被抓住: ctx 取消不会打断握手
```

运行：

```bash
go test -race -count=1 ./ingress/... ./kube/...
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/ingress	3.728s
ok  	example.com/miniosb/ingress/ws	1.724s
?   	example.com/miniosb/kube/api	[no test files]
ok  	example.com/miniosb/kube/apiserver	1.254s
ok  	example.com/miniosb/kube/batchsandbox	16.296s
ok  	example.com/miniosb/kube/client	1.067s
ok  	example.com/miniosb/kube/controller	4.801s
ok  	example.com/miniosb/kube/core	1.062s
ok  	example.com/miniosb/kube/informer	2.150s
ok  	example.com/miniosb/kube/kubelet	20.279s
ok  	example.com/miniosb/kube/nodelifecycle	3.697s
ok  	example.com/miniosb/kube/scheduler	3.227s
ok  	example.com/miniosb/kube/workqueue	1.184s
```

## 这一课留下的缺口

1. **没有扩展。** 最常见的是 `permessage-deflate`（压缩）。我们从不通告它，所以浏览器和后端都会退回到不压缩——能用，只是带宽大一些。实现它需要处理 RSV1、按消息的压缩上下文、"上下文接管"选项，工作量比整个这一课还大。
2. **`ReadMessage` 把整条消息读进内存。** 上限 64 MiB 的话，一条消息就能占 64 MiB。流式的读取接口（`NextReader`）能让调用方边读边处理，但会让"UTF-8 校验"和"大小上限"变得更复杂。
3. **UTF-8 只在消息结束时校验。** 严格的实现（比如 Autobahn 测试套件要求的）在读的过程中增量校验，非法字节一到就失败。我们的上限限制了代价，但不是最优。
4. **没有写超时。** 一个不读数据的对端会让 `Write` 一直阻塞（持有 `wmu`）。真实部署应该在每次写之前设截止时间。
5. **没有 ping 保活。** 空闲连接需要定期 ping 才能让中间的 NAT 和负载均衡器不把它当死连接回收。这是调用方的事（有了 `WritePing`），不是协议库的事。
6. **关闭握手没有超时。** 我们发了关闭帧之后等对方回，对方不回就一直等。调用方应该在一段时间后直接关连接。
7. **不检查 `Origin`。** 见第 3 步。
8. **没有 HTTP/2 上的 WebSocket（RFC 8441）。** 它用 `CONNECT` 方法而不是 `GET`，`Accept` 会直接拒绝。上游同样如此，要求前面的 L7 网关把 h2 翻译回 h1。

下一课（O.25）：把 `ws` 包接到 ingress 上——识别升级请求，过了访问控制之后拨后端，用这一课的 `Conn` 做**消息级**的双向转发：保留关闭码、超限回 1009、后端拒绝时把它的响应原样交给客户端。

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 客户端帧不要求掩码 / 服务端帧带掩码 | 违反 RFC，且掩码是防缓存投毒的安全要求；服务端必须拒绝未掩码的客户端帧 |
| 控制帧可以分片或超过 125 字节 | 协议明确禁止；需拒绝 |
| 分片消息大小只看单帧 | 攻击者用无数小帧拼出巨型消息；累加后超过上限就关闭 1009 |
| 忽略 RSV 位和未知 opcode | 未协商扩展时必须拒绝，否则中间层与端点理解不一致 |
| 关闭握手不等对方回 Close | 半关闭导致资源泄漏或数据丢失；按协议互发 Close 再断开 |
| 文本消息不校验 UTF-8 | 非法文本流进应用；text 帧必须是合法 UTF-8 |

## 思考题

1. （原理）为什么客户端到服务端的帧必须掩码？
2. （变形）Ping/Pong 有什么用？
3. （场景）代理后 WebSocket 总在 60 秒断开？

## 艾宾浩斯复习区

**次日**：不看代码，写出 WebSocket 帧头的字段与长度编码规则（7/16/64 位）。
**第 4 天**：手写帧头解析 `readFrameHeader`，对所有非法情形（RSV、控制帧超长、未掩码）返回协议错误。

- 答案要点（先自己做，再看答案）
    1. 防止恶意脚本构造出能被中间代理误解为 HTTP 请求的字节序列（缓存投毒）；掩码使攻击者无法控制线上的实际字节。
    2. 探测对端是否存活并保持中间设备的连接不超时；收到 Ping 必须尽快回 Pong（携带相同载荷）。
    3. 多半是中间层的空闲超时；应用层定期 Ping 保活，或调整代理的 `proxy_read_timeout` 一类设置。

> ⚠️
>
> **需核对**：本实现只含本课需要的子集（无扩展/压缩 permessage-deflate）；与标准库之外的实现互通性只经过课内测试验证。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.23 Ingress：访问令牌与签名路由](O.23-Ingress%EF%BC%9A%E8%AE%BF%E9%97%AE%E4%BB%A4%E7%89%8C%E4%B8%8E%E7%AD%BE%E5%90%8D%E8%B7%AF%E7%94%B1.md)　｜　下一篇：[O.25 Ingress：WebSocket 代理](O.25-Ingress%EF%BC%9AWebSocket-%E4%BB%A3%E7%90%86.md)
