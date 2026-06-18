# Sig Learning - Low-Level Fundamentals 101

An interactive, browser-based course covering the low-level concepts behind the [Sig](https://github.com/Syndica/sig) Solana validator client. Built to take you from zero systems knowledge to confidently reading the Sig codebase.

## What is Sig?

Sig is a Solana validator client written in Zig - a port of the Rust reference implementation (Agave). It processes millions of transactions per second using low-level optimizations: SIMD, lock-free concurrency, hardware cryptography, erasure coding, and explicit memory management.

This course teaches you every fundamental concept the codebase relies on.

## Quick Start

```bash
# Clone the repo
git clone git@github.com:hamza-syndica/sig-learning.git
cd sig-learning

# Open in browser (pick one)
xdg-open index.html        # Linux
open index.html             # macOS
start index.html            # Windows
```

No build step. No dependencies. Just HTML + JavaScript + localStorage.

## Course Structure

### Part 1: Core Low-Level Concepts (Modules 01-10)

| # | Module | Key Topics | Challenge |
|---|--------|-----------|-----------|
| 01 | **Bits & Bytes** | Binary, hex, bitwise AND/OR/XOR/shift, packed structs | Bit Flag Decoder, Speed Round, Packed Struct Builder |
| 02 | **Memory Layout** | Pointers, alignment, stack vs heap, extern/packed structs | Struct Size Calculator, Alignment Check |
| 03 | **Allocators** | Explicit allocation, arena, errdefer, GaugeAllocator | Spot the Memory Bug |
| 04 | **Atomics & Ordering** | Atomic ops, acquire/release/monotonic/seq_cst | Pick the Right Ordering |
| 05 | **SIMD Vectors** | @Vector, @reduce, @splat, @bitCast, @ctz | Find First Differing Byte |
| 06 | **Hash Functions & Bloom Filters** | FNV, gxhash (AES-NI), bloom filter math | Bloom Filter Prediction |
| 07 | **Cryptography** | Ed25519, SHA-256, Proof of History | PoH Chain Verification |
| 08 | **Network Programming** | UDP sockets, POSIX API, MTU, gossip protocol | Packet Size + Byte Order |
| 09 | **Erasure Coding** | Reed-Solomon, GF(2^8), Vandermonde matrices | Reconstruction Check + GF Math |
| 10 | **Lock-Free Concurrency** | MPSC channels, ref counting, thread pools, Mux | Reference Counter Simulator |

### Part 2: Assembly Language (Modules 11-13)

| # | Module | Key Topics | Challenge |
|---|--------|-----------|-----------|
| 11 | **Assembly: CPU's Language** | x86-64 registers, MOV/ADD/CMP, LOCK prefix | Trace Assembly (What's in RAX?) |
| 12 | **Assembly: Stack & Calls** | Stack frames, CALL/RET, System V ABI, addressing modes | Calling Convention Quiz |
| 13 | **Assembly: SIMD & Crypto** | SSE/AVX, SHA-NI, AES-NI, Zig to hardware mapping | Zig-to-Instruction Matcher |

## How It Works

Each module has three sections:

1. **Lessons** - Detailed explanations with real code examples from the Sig codebase
2. **Challenges** - Interactive games with infinite problems to build confidence
3. **Quiz** - Multiple-choice questions with detailed feedback

### Gamification

- **XP System** - Earn XP based on quiz accuracy (100-190 per module)
- **Sequential Unlocking** - Complete a module to unlock the next
- **Streak Tracking** - Challenges track your consecutive correct answers
- **Progress Saved** - Everything persists in localStorage (close browser, come back anytime)
- **Total: ~1900 XP** available across all modules

## Topics Mapped to Sig Codebase

| Concept You Learn | Where It's Used in Sig |
|-------------------|----------------------|
| Bit flags & packed structs | `sync/channel.zig` slot states, `sync/reference_counter.zig` |
| Memory alignment | `accountsdb/buffer_pool.zig` page-aligned I/O |
| Arena allocators | `ledger/reed_solomon.zig` reconstruction |
| Acquire/Release ordering | `sync/channel.zig`, `sync/reference_counter.zig` |
| SIMD @Vector comparison | `shared/core/pubkey.zig` equals/order |
| Bloom filters | `gossip/` pull request protocol |
| Ed25519 + SHA-256 | Gossip signing, Proof of History |
| UDP sockets | `gossip/service.zig`, `net/socket.zig` |
| Reed-Solomon | `ledger/reed_solomon.zig` shred FEC |
| Lock-free MPSC | `sync/channel.zig` gossip pipeline |
| x86 LOCK prefix | Compiled atomic operations throughout |
| AES-NI instructions | `shared/core/pubkey.zig` gxhash |
| SHA-NI instructions | PoH hashing (enforced at compile time) |

## Prerequisites

- A web browser (Chrome, Firefox, Safari, Edge)
- Curiosity about how computers actually work
- No prior systems/low-level knowledge required

## Design Decisions

- **No frameworks** - Pure HTML/CSS/JS, zero dependencies
- **Offline-first** - Works without internet after clone
- **Dark mode** - Easy on the eyes for long study sessions
- **Monospace font** - Code-friendly typography throughout
- **Real examples** - Every concept references actual Sig source files
- **Interleaved practice** - Challenges between lessons and quizzes prevent passive reading

## Contributing

Found a bug? Want to add a module? PRs welcome.

Ideas for future modules:
- Zig comptime and generics
- Serialization (bincode format)
- io_uring and async I/O
- Cache optimization and data-oriented design
- Solana-specific: epochs, slots, leader schedule

## License

Educational material for the Sig project. Part of the [Syndica](https://github.com/Syndica) ecosystem.
