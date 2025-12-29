= Scheduler =

XLD OS implements a preemptive multitasking scheduler based on dynamic priorities, inspired by **Linux 0.11**.

== Algorithm ==
Unlike a simple Round Robin, XLD uses a **Token** (Credit) system.
# The Timer (IRQ0) decrements the current process's tokens at every tick (10ms).
# When `schedule()` is called, it searches for the process with the highest remaining tokens.
# If all processes have 0 tokens, a **Recharge** occurs:
#* `tokens = (tokens / 2) + priority`

This ensures that interactive processes (which block frequently) gain priority over CPU-intensive processes.

== Process Structure ==
Each process has a `struct process` containing:
* **PID:** Unique Identifier (Kernel is 0, User starts at 100).
* **State:** READY, RUNNING, BLOCKED, ZOMBIE.
* **Priority:** Base priority level.
* **Context:** Pointer to registers saved on the stack (`registers_t`).
* **PML4:** Its own virtual address space.
