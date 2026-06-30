# 01 — Machine & OS (Layer 1)

Table of contents for the first rung. This is **coverage/order, not a depth spec** — how far we go on each item is a live dial turned in the room. (← back to [training plan index](../index.md))

1. **Install & setup**
   - Ubuntu, **native install, dual boot**
2. **OS mental model** — 📄 [Linux vs Windows, and why Linux](./sections/02_linux_vs_windows.md)
   - what an OS does (manages hardware, processes, memory, files)
   - kernel vs userland
   - why Linux (servers, deploy targets)
3. **Filesystem** — 📄 [The filesystem: one big tree, and who can touch it](./sections/03_filesystem.md)
   - tree & paths (absolute vs relative, `~`, `/`, hidden files)
   - where things live (FHS): `/home`, `/etc`, `/bin` & `/usr/bin`, `/var/log`, `/tmp`, `/usr/local` & `/opt`, `/dev` & `/proc` (light)
   - permissions & ownership (`rwx`, `chmod`, `chown`, `sudo`)
4. **The shell (composition engine)** — 📄 [The shell: small tools, composed](./sections/04_shell_composition.md)
   - `stdin` / `stdout` / `stderr`
   - pipes `|`
   - redirection `>` `>>`
   - Unix philosophy: small tools composed
5. **Processes** — 📄 [Processes: what's running, and how to control it](./sections/05_processes.md)
   - what a process is
   - `ps` / `htop`
   - `kill`, foreground/background, `&`
6. **Environment & PATH** — 📄 [Environment & PATH: how the shell carries config and finds commands](./sections/06_environment_and_path.md)
   - env vars
   - `PATH` — how the shell finds a command (ties to `/usr/bin` + package managers)
7. **Getting help (self-sufficiency)** — 📄 [Getting help: man, --help, tldr, and the ask-good-questions discipline](./sections/07_getting_help.md)
   - `man`, `--help`, `tldr`
   - "try these before asking me"
8. **Inspecting & searching** — 📄 [Inspecting & searching: cat/less, grep, find](./sections/08_inspecting_and_searching.md)
   - `cat` / `less`
   - `grep`
   - `find`
9. **Packages & package managers** — 📄 [Packages & package managers: apt, repositories, and the npm payoff](./sections/09_packages.md)
   - the *concept*: curated remote source + dependency resolution (same idea as `npm` later)
   - `apt`: update / upgrade / install / remove
   - repositories; `apt` vs `snap`
10. **Build (rung artifact)** — 📄 [Build: your first bash script + customizing .bashrc (Layer 1 capstone)](./sections/10_build_bash_script.md)
    - a bash script (shebang, `chmod +x`, run it) that automates a small chore
    - customize `.bashrc` (aliases, prompt) — make the machine *his*
11. **Threads switched on now** — 📄 [Threads: git identity, terminal habit, English, ask-good-questions](./sections/11_threads.md)
    - git identity (install + configure)
    - terminal habit
    - English (man pages)
    - ask-first-then-ask-me discipline
