# Diagram 001: Linux User Space vs. Kernel Space System Call Execution

---

## Explanation

This diagram illustrates the privilege separation between **User Space (Ring 3)** and **Kernel Space (Ring 0)** in Linux. Unprivileged applications running in User Space cannot directly access hardware, physical memory, or block storage. 

When an application performs an operation like opening a file (`open()`) or sending data over a network socket (`write()`), it executes a C library (`glibc`) system call wrapper. This triggers an execution mode switch (CPU interrupt/syscall trap) transitioning CPU execution from Ring 3 to Ring 0. The Kernel System Call Handler processes the request, validates permissions via the Virtual Filesystem (VFS) or networking stack, issues the I/O request to the hardware driver, and returns execution context back to Ring 3 in User Space.

---

## Mermaid Code

```mermaid
sequenceDiagram
    autonumber
    participant App as User Space App (Ring 3)
    participant Libc as C Library (glibc)
    participant CPU as CPU Mode Register
    participant Kernel as Kernel Syscall Handler (Ring 0)
    participant VFS as Virtual Filesystem (VFS)
    participant Driver as Storage Device Driver

    App->>Libc: open("/var/log/app.log", O_RDONLY)
    Libc->>CPU: Trigger Interrupt / Syscall Trap (0x80 / sysenter)
    Note over CPU: Switch Execution Mode from Ring 3 (User) to Ring 0 (Kernel)
    CPU->>Kernel: Execute sys_open()
    Kernel->>VFS: Resolve Path & Verify Inode Permissions
    VFS->>Driver: Issue Block Read I/O Request
    Driver-->>Kernel: Return File Descriptor (fd=3)
    Kernel->>CPU: Restore User Mode Context
    Note over CPU: Switch Execution Mode from Ring 0 (Kernel) to Ring 3 (User)
    CPU-->>App: Return File Descriptor Handle (fd=3)
```

---

## Interview Tips

- **Context Switch Overhead**: Emphasize to the interviewer that transitioning between User Space (Ring 3) and Kernel Space (Ring 0) incurs CPU register context-switching overhead. High-performance software (such as NGINX or io_uring) minimizes unnecessary system calls for this reason.
- **Security Boundaries**: Highlight that Ring 3 isolation prevents a buggy user-space process from crashing the underlying host OS kernel.

---

## Production Notes

- **Diagnostics**: In production, use `strace -c -p <PID>` to display a summary table of system calls executed by a running process, along with the total time spent in kernel space for each syscall.
- **eBPF Tracing**: Modern observability tools use eBPF (Extended Berkeley Packet Filter) to hook into kernel system call execution without modifying application source code.

---

*(Diagram 001 of 150 - DevOps Interview Kit 2026 Edition)*
