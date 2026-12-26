![The Plan 9 and 9front Book book cover](https://awdemos.github.io/books/assets/the-plan-9-and-9front-book-cover.jpg)

*Using the System and Developing Native Applications*

Every few years a software problem shows up that makes you wonder whether modern operating systems accumulated complexity because they needed it, or simply because nobody ever removed anything. Microservices that pass serialized requests through five proxies, container images that bundle an entire distribution to run a 200-line service, development environments that take a weekend to reproduce.

Plan 9 from Bell Labs asked a radical question decades ago: what happens if you take the Unix idea of files and resources seriously enough that networks, windows, devices, processes, and even remote machines are all just files in a namespace you can assemble per process?

**The Plan 9 and 9front Book** by Andrew White is a 25-chapter hands-on guide to answering that question for yourself on 9front, the actively maintained fork of Plan 9, by using the system and writing real native applications for it.

> On Plan 9 you do not configure a special subsystem to inspect a resource, mount an abstraction layer, or learn a private IPC format. You look at its files, write to its control file, or bind a new namespace over it. Once that clicks, system design feels different forever.

## What is inside: highlights from the book

- Namespaces as the core abstraction: understand per-process views of the system, `bind` and `mount`, and why Plan 9 composition works differently from Unix global state (Chapter 4).
- A workflow built around text and plumbing: Rio, mouse-driven editing, Sam and Acme, and the plumber, plus the small and sharp `rc` shell with real lists (Chapters 3, 5, and 6).
- Networking and security without magic: networking exposed as file interfaces, factotum for authentication key management, and system administration where state is inspectable rather than hidden inside daemons (Chapters 7 through 9).
- The native C environment and `mk`: learn the Plan 9 C dialect and library conventions, write clean `mk` buildfiles, and work with files, Unicode, and buffered I/O (Chapters 10 through 13).
- Processes, `rfork`, and channels: Plan 9's unique process-creation model with `rfork`, notes and signals, synchronization, and concurrent programming with `libthread` channels, procs, and alternation (Chapters 14 and 15).
- Build real native systems software: native network clients and servers, user-space file servers speaking 9P, graphical applications with `libdraw` and `event`, debugging and profiling, and porting software with APE (Chapters 16 through 20).
- Four complete, end-to-end case studies: build Tally (a structured text tool), Sumd (a concurrent TCP service), and Healthfs (a synthetic 9P filesystem) from design to packaging (Chapters 22 through 24).
- Practical appendices and contribution path: command survival guide, `rc` cookbook, native C API map, 9P protocol and server checklist, symptom-based troubleshooting, and how to package, document, and contribute to 9front (Chapter 25 and Appendices A through G).

## Who this book is for

Systems programmers, C and Go developers curious about Plan 9's influence on modern infrastructure, distributed systems designers, and anyone who wants to understand why namespaces, 9P, and Acme still shape thinking about operating systems decades later.

## Get the book

- **Buy on Leanpub (purchase page):** https://leanpub.com/the-plan-9-and-9front-book
- **Price:** $19 minimum ($29 suggested). You choose what you pay above the minimum.
- **Formats:** DRM-free PDF and EPUB, plus a free sample you can download right now on the book page.

**[Get The Plan 9 and 9front Book on Leanpub ->](https://leanpub.com/the-plan-9-and-9front-book)**

---

About the author: **Andrew White** (NVIDIA Certified Professional) writes practical systems and AI engineering books. Find all published titles and free samples linked from [the Andrew White Books index](https://awdemos.github.io/books/).

Legal disclaimer: Plan 9 and Bell Labs names belong to their respective trademark holders. This independent book is not affiliated with, endorsed by, or sponsored by Alcatel-Lucent, Nokia, or the 9front project. Content was created for educational purposes. The following content was created for educational purposes.