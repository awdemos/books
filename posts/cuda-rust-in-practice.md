![CUDA Rust in Practice book cover](https://awdemos.github.io/books/assets/cuda-rust-in-practice-cover.jpg)

*32 chapters plus 7 appendices on ownership, warps, tensor cores, tiling, attention, and CUDA Graphs*

GPU kernels are where Rust's safety promises get stress-tested the hardest. On the CPU you have ownership, borrowing, and a compiler that catches data races before your code runs. Move that same mental model onto a GPU and suddenly you are juggling thousands of threads, shared memory banks, warp-level divergence, raw device pointers, and launch configurations that can fail silently or race only under load.

Most GPU programming material still starts and ends in C++. If you live in Rust and want to write or understand modern GPU kernels, the gap between general Rust documentation and low-level SIMT or tensor-core programming is real.

**CUDA Rust in Practice** closes that gap with a 32-chapter, hands-on guide built around `cuda-oxide` for SIMT kernels and `cuTile-rs` for tile-level programming, anchored to a specific upstream source revision so the examples you build match what you read.

> Ownership and borrowing do not stop being useful when code moves to a GPU. The real skill is learning which guarantees carry straight over to buffers and streams, and where explicit contracts like disjoint writes and launch bounds have to do the work.

## What is inside: highlights from the book

- A mental model that transfers from Rust to GPU: map ownership, borrowing, and lifetimes onto device buffers, streams, and kernel launch contracts rather than treating GPU code as pure `unsafe` territory (Chapters 1, 2, and 8).
- SIMT fundamentals with real kernels: threads, blocks, and warps, memory and buffer management, device functions, generics, and closures on device (Chapters 4 through 7).
- Shared memory, warps, and numerical correctness: barriers, warp cooperation, reductions, atomics, disjoint-write reasoning, and systematic testing for floating-point kernels where 'close enough' can hide a real bug (Chapters 9 through 12).
- Tiling, tensor cores, and tiled GEMM: tensors, partitions, shape systems, elementwise kernels, Softmax fusion, and writing tiled GEMM kernels that actually use tensor cores (Chapters 13 through 16).
- JIT compilation and launch overhead control: specialization, bounds-check placement for tile performance, lazy device operations, stream overlap, and CUDA Graphs (Chapters 17 through 20).
- Neural network building blocks written in Rust: MLP layers, scaled dot-product attention, fused attention with online Softmax, and inference attention with causal masks, grouped-query attention (GQA), and KV caches (Chapters 28 through 31).
- Debugging, profiling, verified kernels, and unsafe audits: find out where performance actually goes, and audit the exact boundaries where Rust's safety guarantees hand off to GPU hardware (Chapters 22, 23, 26, and 27).
- Seven practical appendices you will keep open: a command and API field guide, a CUDA C++ to Rust translation guide, exercise solutions with design notes, a troubleshooting guide, glossary, source notes, and full license attributions.

## Who this book is for

Rust developers moving into GPU compute, CUDA C++ programmers curious about safer kernel development workflows, and ML systems engineers who want to understand SIMT and tile kernels from first principles rather than treating GPU kernels as black boxes.

## Get the book

- **Buy on Leanpub (purchase page):** https://leanpub.com/cuda-rust-in-practice
- **Price:** $19 minimum ($29 suggested). You choose what you pay above the minimum.
- **Formats:** DRM-free PDF and EPUB, plus a free sample you can download right now on the book page.

**[Get CUDA Rust in Practice on Leanpub ->](https://leanpub.com/cuda-rust-in-practice)**

---

About the author: **Andrew White** (NVIDIA Certified Professional) writes practical systems and AI engineering books. Find all published titles and free samples linked from [the Andrew White Books index](https://awdemos.github.io/books/).

Legal disclaimer: The NVIDIA name is a trademark of NVIDIA Corporation. Rust is a trademark of the Rust Foundation. This independent book is not affiliated with, endorsed by, or sponsored by NVIDIA Corporation or the Rust Foundation, and its content was created for educational purposes. The following content was created for educational purposes.