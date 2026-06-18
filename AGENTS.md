# Agents

# Sig Learning - Interactive Low-Level Fundamentals Course

This repository contains a self-contained, browser-based interactive learning course for understanding the low-level concepts behind the Sig Solana validator client.

## Repository Structure

```
sig-learning/
├── index.html                 # Course hub (progress tracking, module list)
├── 01-bits-and-bytes.html     # Binary, hex, bitwise ops, packed structs
├── 02-memory-layout.html      # Pointers, alignment, stack/heap, extern structs
├── 03-allocators.html         # Explicit allocators, arena, errdefer
├── 04-atomics.html            # Atomic operations, memory ordering
├── 05-simd.html               # @Vector, SIMD operations, parallel comparison
├── 06-hashing.html            # FNV, gxhash, bloom filters
├── 07-cryptography.html       # Ed25519, SHA-256, Proof of History
├── 08-networking.html         # UDP sockets, POSIX API, packet formats
├── 09-erasure-coding.html     # Reed-Solomon, GF(2^8), Vandermonde matrices
├── 10-concurrency.html        # MPSC channels, ref counting, thread pools
├── 11-assembly-basics.html    # x86-64 registers, basic instructions
├── 12-assembly-memory.html    # Stack frames, calling conventions, ABI
├── 13-assembly-simd.html      # SSE/AVX, SHA-NI, AES-NI instructions
├── README.md                  # User-facing documentation
└── AGENTS.md                  # This file (agent instructions)
```

## Key Technical Details

### Architecture

- **Pure static HTML** - No build system, no bundler, no server required
- **Inline CSS** - Each file is self-contained with its own styles
- **Vanilla JavaScript** - No frameworks, no libraries
- **LocalStorage** - Progress persistence via `sig_course_progress` key

### LocalStorage Schema

```json
{
  "01": { "completed": true, "xp": 85, "questionsAnswered": 7, "correctAnswers": 6, "timestamp": 1718000000 },
  "02": { "completed": true, "xp": 120, "questionsAnswered": 6, "correctAnswers": 6, "timestamp": 1718000100 },
  ...
}
```

### Module Structure (each HTML file)

1. **Header** - Navigation back to index, XP badge
2. **Lesson sections** - h2/h3 headings, code blocks with syntax highlighting (manual spans)
3. **Interactive tools** - Module-specific (converter, simulator, etc.)
4. **Challenge section** - Infinite practice games before the quiz
5. **Quiz section** - Fixed questions with answer validation
6. **Complete button** - Saves progress and returns to index

### Code Style Conventions

- CSS classes: `.quiz-section`, `.question`, `.option`, `.feedback`, `.sig-note`, `.complete-btn`
- Challenge containers reuse `.quiz-section` with `border-color: #7c3aed`
- Color scheme: background `#0a0e17`, text `#e0e6f0`, accent `#00d4ff`, purple `#7c3aed`, green `#10b981`, yellow `#f59e0b`, red `#ef4444`
- Font: JetBrains Mono / Fira Code (monospace)

### Adding a New Module

1. Create `NN-topic-name.html` following the existing template structure
2. Set unique `MODULE_ID` (e.g., `'14'`) and `MODULE_XP` in the script
3. Include at minimum: lesson content, challenge section, quiz section, complete button
4. Add the module entry to the `MODULES` array in `index.html`
5. The unlock system is sequential (module N requires module N-1 completed)

### Quiz Answer Pattern

Correct answers always use `onclick="answer(N, this, 'a')"` - the `'a'` marks the correct option. Wrong options use `'b'`. This pattern is consistent across all modules.

### Challenge Patterns

Challenges use module-scoped variables (prefixed `ch1_`, `ch2_`, etc.) to avoid conflicts. Common patterns:
- `ch1_gen()` / `ch1_next()` - generate new problem
- `ch1_check()` / `ch1_pick(value)` - validate answer
- Streak/score counters updated in DOM spans

## Related Repositories

| Repository | Purpose |
|-----------|---------|
| [Syndica/sig](https://github.com/Syndica/sig) | The Sig Solana validator client (Zig) |
| [anza-xyz/agave](https://github.com/anza-xyz/agave) | Agave - Rust reference implementation |
| [firedancer-io/firedancer](https://github.com/firedancer-io/firedancer) | Firedancer - C reference implementation |

## Development Notes

- All code examples reference the Sig codebase at specific file paths
- Assembly examples target x86-64 (System V ABI / Linux)
- The course assumes the learner will use this alongside reading Sig source code
- Challenges are designed to be repeatable (infinite random generation) for confidence building
- No external resources are loaded (fonts fall back to system monospace if not installed)

## Maintenance

When Sig's codebase changes:
- Update code examples if file paths or function signatures change
- The concepts themselves are stable (bit manipulation, memory, atomics don't change)
- Check that referenced patterns (packed struct layouts, channel bit flags, etc.) still match
