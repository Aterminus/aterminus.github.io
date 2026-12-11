# SkylineSystem

SkylineSystem is an x86_64 operating system written from scratch: boot path, scheduler, virtual memory,
filesystems, network stack, window compositor and applications in one tree. It does not implement the
POSIX/Linux ABI — interfaces are designed from what a modern desktop system needs instead of inherited
from Unix.

A few rules shape the design:

- **One architecture, done properly.** x86_64 only. Other architectures have build parameters and
  nothing else; the ports do not exist.
- **Mechanism in the kernel, policy in userspace.** Window decorations, compositing policy and the
  shell live in userspace. The kernel exposes shared frames, threads and sysinfo, and stops there.
- **A small fixed core, loadable components.** Drivers, filesystems and other subsystems are built as
  component `.ko` files, packed into `modules.saf` and loaded through contract-checked manifests.
- **Measured, not assumed.** Fitting the system into 64 MiB is an optimization log with numbers, and
  stability claims come with soak-test data.

Today that includes an EEVDF-derived scheduler with PMU progress feedback, a CPU-parallel window
compositor, an installer with desktop applications, a PureDOOM port, a DOS VM and an e1000 + lwIP
network stack.

## Documentation

The documentation lives in [`docs/`](docs/). It is 37 documents — architecture notes, design ledgers,
measurements and debugging reports — written against the sources under `kernel/`, not from the
changelog.

- [Documentation index](docs/README.md) — the entry page, grouped by subsystem
- [Full documentation map](docs/skylinesystem/README.md) — every document with the code it maps to
- [Architecture and boot flow](docs/skylinesystem/architecture.md) — start here for the internals
- [Goal status](docs/skylinesystem/goal-status.md) — goals, checklist and open debts

```text
docs/
├── README.md          entry page and index
└── skylinesystem/     the documents (English and Chinese, MIT)
```

Most documents are in English; the component ledgers and debugging reports are in Chinese. Titles are
kept as written.

This repository carries the documentation; the kernel sources are not part of it.
