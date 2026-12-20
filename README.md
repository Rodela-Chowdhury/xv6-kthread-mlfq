# xv6-kthread-mlfq
Enhanced xv6 with Kernel Threads and MLFQ Scheduling.
The video demo of the project: https://drive.google.com/file/d/1j5iN8cwsm8Xj6bl7QTMxsrpZe80S-FKS/view?usp=sharing


Project Summary

This project extends xv6 (MIT’s x86 teaching OS) with two core operating-system features that default xv6 lacks:

Kernel-Level Threads: Added kthread_create, kthread_exit, and kthread_join using a separate ptable.thread[] table. Threads share the parent process’s page table, open files, and working directory while keeping their own kernel stack, trapframe, and 2-page user stack (including an inaccessible guard page for stack-overflow protection).
4-Level MLFQ Scheduler: Replaced xv6’s plain round-robin loop with 4 priority queues (0 = highest to 3 = lowest) using time quanta of 2, 4, 8, and 16 ticks, round-robin rotation within each queue (mlfq_next()), timer-driven demotion (mlfq_tick()), and a 100-tick global priority boost run on CPU 0 to prevent starvation.
User-Space Tools & Tests: Added cps, chpr, setpriority, and getpriority system calls along with ps, nice, kthreadtest (3 threads with an xchgl spinlock), and mlfqdemo (CPU-bound vs. sleeping I/O-bound child).


Challenges Faced & Solutions


Adding threads to a process-only kernel: xv6 had no thread concept, so threads needed shared memory and files alongside separate stacks, trapframes, and parent-only joining. Solved by extending struct proc (tid, type, parentproc, stack), creating ptable.thread[], setting up the x86 call frame in kthread_create(), and adding a guard page below each user stack.
Replacing round-robin with MLFQ: Needed per-process queue tracking, timer-interrupt accounting, demotion for CPU-heavy jobs, and responsiveness for sleeping jobs. Solved with queue_level/ticks_used, mlfq_quantum = {2, 4, 8, 16}, mlfq_next(), and mlfq_tick() called from trap.c.
Starvation & lack of visibility: Lower-queue jobs could wait indefinitely, and scheduling decisions were invisible from user space. Solved with a 100-tick CPU-0 boost back to queue 0 and the ps, nice, setpriority, and getpriority tools.
Build-environment errors: Stale build files and an extracted archive missing execute bits caused ./sign.pl: Permission denied in Ubuntu. Solved by running chmod +x *.pl, installing the 32-bit toolchain and QEMU, and doing a clean rebuild (make clean && make).
Dual-scheduler & cleanup limitations: Threads are stored in ptable.thread and handled in a separate loop after MLFQ, so they don’t yet receive MLFQ levels or demotion. Documented honestly as future work alongside thread user-stack reclamation on join and locking around parent size updates in kthread_create().
