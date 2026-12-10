# monitorme

A small terminal dashboard for keeping an eye on several Linux machines at once over SSH.

I used to run htop in a grid of SSH windows to watch a handful of boxes. That works, but it's a lot of screen for what I wanted to know: is each machine up, is it busy, is it out of RAM, is it stuck on disk, is it cooking itself, and what's to blame. monitorme puts that on one screen, one panel per host, refreshed every 5 seconds.

It's a single Python file with no dependencies, and nothing gets installed on the machines you watch.

```
  web1   UP *  2s  HOT  CPU maxed                            backup1   UP ·  3s  disk-bound  RAM short  swapping
 CPU[||||||||||||||||||||||||||||||| ]  97.4% of 8          CPU[||                              ]   6.1% of 4
 Mem[||||||||||||||||||||            ] 19.6G/31.2G          Mem[|||||||||||||||||||||||||||||   ] 6.9G/7.7G
 Swp[||||                            ] 1.1G/8.0G            Swp[|||||||||                       ] 2.3G/8.0G
 IO   wait 2%  stall 0%  swap 0B/s  ramwait 0%  blocked 0   IO   wait 97%  stall 88%  swap 3M/s  ramwait 14%
 Load 9.82 9.40 8.75  Up 41d 06:12  Tasks 412               Load 16.75 15.20 12.04  Up 14d 05:46  Tasks 305
 Temp CPU 94°C  6° below throttle (100)                     Temp CPU 41°C  59° below throttle (100)
   312.5% ffmpeg -i input.mkv -c:v libx264 -preset slow         3.9% rsync -a /srv/photos/ backup:/photos/
   188.0% node shop/…/server.js                                 2.2% restic backup /home
    96.1% python3 resize_images.py --all                        1.0% kworker/u8:2
     4.2% postgres: checkpointer                                0.6% sshd-session
     1.0% nginx: worker process                                 0.4% systemd-journald
     6.8G node shop/…/server.js                                 2.6G restic backup /home
     4.1G postgres -D /var/lib/postgresql/16/main               1.9G mariadbd
     1.2G ffmpeg -i input.mkv -c:v libx264 -preset slow         480M rsync -a /srv/photos/ backup:/photos/
     612M python3 resize_images.py --all                        120M systemd-journald
     180M redis-server *:6379                                    64M sshd-session
```

(Host and process names above are made up. The layout is real.)

## Install

You need Python 3 with curses (any Linux or macOS Python has it) on the machine you run it from, and key-based SSH access to the hosts you want to watch.

```sh
git clone https://github.com/tdobson/monitorme.git
ln -s "$PWD/monitorme/monitorme" ~/.local/bin/monitorme
```

## Usage

```sh
monitorme web1 db1 backup1     # any names ssh understands, including ~/.ssh/config aliases
monitorme -i 10 web1 db1       # sample every 10 seconds instead of 5
monitorme                      # watch the hosts listed in ~/.config/monitorme/hosts
```

The hosts file is just names separated by spaces or newlines. `#` starts a comment.

Press `q` to quit. Panels lay themselves out to fit the terminal, and the process lists get shorter if it's not tall enough.

## Reading a panel

**Header.** The host name, then a green `UP` badge whose `*` flips every time fresh data arrives, and how many seconds ago that was. If updates stop it turns into a yellow `STALE`. If the connection drops it shows a red `DOWN` with the SSH error, and it keeps retrying in the background.

After that comes the verdict: a short, worst-first list of whatever is wrong, or a green `ok`. With a dozen panels on screen this is the bit you actually read.

| Verdict | Meaning |
|---|---|
| `HOT` / `warm` | CPU is within 10° / 20° of the temperature where it starts throttling |
| `disk-bound` | everything that wanted to run was stuck waiting on disk at least 20% of the time |
| `disk-slow` | something was waiting on disk at least 40% of the time |
| `CPU maxed` | CPU at 90% or more |
| `load N/core` | load average is at least 2 per core (not shown when the box is disk-bound, since that load is just tasks waiting on IO) |
| `RAM full` / `RAM short` | 90% of memory in use, or something was waiting for memory at least 10% of the time |
| `swapping` | more than 1 MB/s going in or out of swap |

**CPU, Mem, Swp.** Usage bars that go green, yellow, red as they fill. Memory counts what's actually in use, ignoring cache.

**IO.** Whether the machine is waiting rather than working. These come from the kernel's pressure stall figures and cover the last 10 seconds:

- `wait`: how much of that time at least one task was stuck waiting on disk
- `stall`: how much of that time *every* task that wanted to run was stuck waiting on disk, so nothing useful happened
- `swap`: how fast pages are moving to and from swap
- `ramwait`: how much of that time at least one task was waiting for memory
- `blocked`: how many tasks are stuck on IO right now

High load with low CPU and a red IO line almost always means a slow or overworked disk. On a spinning hard drive that can happen at only a few MB/s, because the limit is seeks, not throughput.

**Load, Up, Tasks.** Load average is coloured relative to the number of cores, so 8 on an 8-core box isn't alarming but 8 on a 2-core one is.

**Temp.** The CPU package temperature next to that chip's own throttle point, coloured by how much headroom is left. Raw degrees don't compare well across different CPUs. Most recent Intel chips throttle at 100°C, others lower (one of mine throttles at 93), and some don't report real degrees at all. So the headroom is what gets coloured. Older AMD chips report `Tctl`, a control value rather than a true temperature, and it's labelled that way. VMs usually have no sensors and say so.

**Top processes.** The five biggest CPU users, then the five biggest memory users. CPU is per process, htop-style, where 100% is one full core. Memory sizes are coloured by their share of that host's RAM: green from 1%, yellow from 10%, red from 25%. Anything under 1% is dimmed. Command lines are trimmed to the part that identifies them, so `/home/me/dev/shop/node_modules/.bin/next start` becomes `next start` and a long path becomes `project/…/file.js`.

## How it works

monitorme opens one SSH connection per host and keeps it open. On the far end a tiny `sh` loop wakes up every 5 seconds and prints the raw contents of a few `/proc` and `/sys` files, plus `ps` output for the current top processes. All the maths (CPU percentages, rates, verdicts) happens on your machine.

So the watched hosts need nothing installed beyond a normal Linux userland (`sh`, `cat`, `grep`, `ps`), and each refresh costs them a handful of very short commands. That's less work than htop does at its default refresh rate. If a host name matches the machine you're on, it reads `/proc` directly without SSH.

SSH runs in batch mode, so it never stops to ask for a password. Use keys or an ssh-agent. If a host needs a password it just shows as `DOWN` with the error.

A few things to know:

- The IO line needs pressure stall information, which arrived in Linux 4.20. Older kernels show `no PSI` there.
- A process that only just appeared shows its short name (sometimes something unhelpful like `MainThread`) until the next refresh fills in its full command line.
- It shows command lines just as `ps` would, so anything passed on a command line, secrets included, is visible on screen.

## Licence

GNU Affero General Public License v3.0 or later. See [LICENSE](LICENSE).
