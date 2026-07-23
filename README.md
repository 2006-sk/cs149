<div align="center">

# CS149

_Course coursework — bonus worksheet built on the MIT **xv6** teaching operating system_

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Make](https://img.shields.io/badge/GNU%20Make-A42E2B?style=for-the-badge&logo=gnu&logoColor=white)
![QEMU](https://img.shields.io/badge/QEMU-FF6600?style=for-the-badge&logo=qemu&logoColor=white)
![xv6](https://img.shields.io/badge/xv6-RISC--V-8A2BE2?style=for-the-badge)

</div>

## 📖 Overview

This repository holds coursework for **CS149**. The content currently checked in is a bonus
worksheet based on the **MIT xv6** teaching operating system
([`xv6-labs-2023`](https://pdos.csail.mit.edu/6.1810/2023/xv6.html)) — specifically the
`util` lab's **`sleep`** user-space program, together with the shell logs captured while
setting up and completing the exercise.

> **Note:** the source file here is an xv6 *user program*, not a standalone application. It
> depends on the xv6 kernel/user headers and the tick-based `sleep()` system call, so it does
> **not** build on its own from the repository root — it is meant to be dropped into a full
> `xv6-labs-2023` checkout (see [Building & Running](#-building--running)).

## 📂 Contents

| Path | Description |
| --- | --- |
| `WS_bonus/sleep.c` | xv6 user-space `sleep` program (util lab). Takes exactly one argument — a non-negative number of clock ticks — validates it, and calls the xv6 `sleep()` syscall. |
| `WS_bonus/cmds.log` | Shell history from the initial environment/repository setup. |
| `WS_bonus/worksheet1.log` | Shell history documenting the xv6 workflow: cloning `xv6-labs-2023`, checking out the `util` branch, `make qemu`, and grading with `grade-lab-util`. |

## 🛠️ Tech Stack / Toolchain

- **Language:** C
- **OS / platform:** [xv6](https://pdos.csail.mit.edu/6.1810/2023/xv6.html) (RISC-V teaching OS, `xv6-labs-2023`)
- **Build:** GNU `make` (xv6 lab Makefile)
- **Emulator:** QEMU (`make qemu`)
- **Grading:** the lab's `grade-lab-util` script

## 🚀 Building & Running

`sleep.c` runs inside xv6, so it must be compiled as part of an `xv6-labs-2023` tree. The
steps below mirror the workflow captured in `WS_bonus/worksheet1.log`:

```sh
# 1. Get the xv6 labs source and switch to the util lab
git clone git://g.csail.mit.edu/xv6-labs-2023
cd xv6-labs-2023
git checkout util

# 2. Add this program to the xv6 user space
cp /path/to/WS_bonus/sleep.c user/sleep.c
#    then register the program in the Makefile's UPROGS list

# 3. Build and boot xv6 under QEMU
make clean
make qemu

# 4. Inside the xv6 shell, run the program (sleeps for N ticks)
#    $ sleep 10

# 5. (Optional) run the lab autograder for this exercise
./grade-lab-util sleep
```

Exit the QEMU-hosted xv6 instance with `Ctrl-a x`.

## 🎓 Academic Integrity

This is coursework kept for reference and portfolio purposes. If you are taking the same
course, please follow your institution's academic-integrity policy — use this as a learning
reference, not as a solution to submit as your own.
