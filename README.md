# 42 Common Core — C & C++ Projects

My work from the **42 School Common Core**, a peer-reviewed software engineering curriculum with no teachers and no lectures. Every project is built from scratch against a strict spec, then defended in a live code review with other students.

**Constraints on all projects:** no standard library helpers unless allowed (in C, I wrote my own), strict coding style (the 42 "Norm"), zero memory leaks, no crashes on bad input, and a Makefile for each build.

---

## Skills at a glance

| Area | Where it's shown |
|---|---|
| **C systems programming** (memory, pointers, linked lists) | libft, ft_printf, get_next_line, push_swap |
| **Concurrency** (threads, mutexes, race conditions) | philosophers |
| **Unix IPC & signals** | minitalk |
| **Algorithms & optimisation** | push_swap, so_long, CPP09 |
| **Graphics & event loops** | so_long |
| **Object-oriented C++** (C++98) | CPP00 – CPP09 |
| **Linux administration & security** | Born2BeRoot |

---

## C projects

| Project | What it is | Highlights |
|---|---|---|
| [**libft**](libft/) | My own C standard library | Reimplemented `string.h`/`stdlib.h` functions plus a linked-list API; reused in every later C project |
| [**ft_printf**](ft_printf/) | A `printf` clone | Variadic functions, format parsing, number-base conversion |
| [**get_next_line**](get_nextline/) | Read a file line by line | Buffered reads with static state, works with any buffer size |
| [**push_swap**](push_swap/) | Sort numbers with two stacks and a limited set of moves, using as few moves as possible | Chunk-based strategy with a "cheapest move" cost search; includes a `checker` program that verifies the result |
| [**minitalk**](minitalk/) | A client and server that talk only through Unix signals | Sends text bit by bit with `SIGUSR1`/`SIGUSR2` |
| [**so_long**](so_long/) | A small 2D tile game | MiniLibX graphics, keyboard events, map parsing, **flood-fill** check that the map can be solved |
| [**philosophers**](philosophers/) | The classic Dining Philosophers problem | POSIX threads, mutexes, timing to the millisecond, no deadlocks or data races |

## C++ modules (CPP00 – CPP09)

Ten modules in **C++98**, moving from the basics to the STL:

- **00–01** — classes, references, memory allocation, file streams
- **02** — operator overloading, Orthodox Canonical Form, fixed-point numbers
- **03–04** — inheritance, polymorphism, abstract classes, deep copies
- **05** — exceptions
- **06** — type casts (`static`, `dynamic`, `reinterpret`) and serialisation
- **07** — function and class templates
- **08** — STL containers, iterators and algorithms
- **09** — STL in practice:
  - **BitcoinExchange** — reads a CSV price history and checks each line of an input file
  - **RPN** — a Reverse Polish Notation calculator
  - **PmergeMe** — **Ford-Johnson merge-insertion sort** on `std::vector` and `std::deque`, with timing

## System administration

[**Born2BeRoot**](Born2BeRoot/) — Set up a hardened Debian server in a virtual machine: encrypted LVM partitions, SSH on a custom port, UFW firewall, strict password and sudo policies, and a monitoring script run by cron. (The repo contains the VM signature only.)

---

## Build & run

Each project has its own Makefile (`cc -Wall -Wextra -Werror`, or `c++ -std=c++98` for C++):

```bash
cd push_swap && make
./push_swap 3 1 2
```

so_long needs MiniLibX and X11 (Linux).
