# monitorme

A small terminal dashboard for keeping an eye on several Linux machines at once over SSH. For each host it shows CPU, RAM, swap, disk pressure, load, uptime, CPU temperature, power draw and the top processes by CPU and by memory, with a one-line verdict so you can see which box needs attention without reading every number.

I wrote it to replace a screen of tiled terminals each running htop over ssh. That worked, but with a dozen machines it was hard to tell at a glance which one was struggling, and why.

```
  web1   UP *  2s  HOT  CPU maxed                            backup1   UP ·  3s  disk-bound  RAM short  swapping
 CPU[||||||||||||||||||||||||||||||| ]  97.4% of 8          CPU[||                              ]   6.1% of 4
 Mem[||||||||||||||||||||            ] 19.6G/31.2G          Mem[|||||||||||||||||||||||||||||   ] 6.9G/7.7G
 Swp[||||                            ] 1.1G/8.0G            Swp[|||||||||                       ] 2.3G/8.0G
 IO   wait 2%  stall 0%  swap 0B/s  ramwait 0%  blocked 0   IO   wait 97%  stall 88%  swap 3M/s  ramwait 14%
 Load 9.82 9.40 8.75  Up 41d 06:12  Tasks 412               Load 16.75 15.20 12.04  Up 14d 05:46  Tasks 305
 Temp CPU 94°C  6° below throttle (100)  ~122W              Temp CPU 41°C  59° below throttle (100)  ~42W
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

 2/2 up  CPU 67% of 12 cores  RAM 26.5G/38.9G  Power ~164W (all estimated)  3.9 kWh/day  ~£35.42 per 30 days at 30p/kWh  monitorme ...
```

Host and process names here are made up; the layout is real. In colour, problems show up in yellow and red. Here `web1` is busy and running close to its thermal limit. `backup1` has idle CPUs but a high load, because almost everything on it is waiting for the disk.

## Install

You need Python 3 on the machine you run it from (standard library only) and SSH key access to each host. The hosts need nothing installed beyond a normal Linux userland: `sh`, `cat`, `grep` and `ps`.

```sh
git clone https://github.com/tdobson/monitorme.git
ln -s "$PWD/monitorme/monitorme" ~/.local/bin/monitorme
```

## Usage

```sh
monitorme web1 db1 backup1        # host names as you'd pass them to ssh
monitorme -i 10 web1 db1          # sample every 10 seconds instead of 5
monitorme -p 0.245 web1 db1       # electricity at 24.5p per kWh (default 30p)
monitorme                         # use the hosts listed in ~/.config/monitorme/hosts
```

The hosts file is just names separated by spaces or newlines, with `#` comments:

```
web1 db1
backup1   # the slow one
```

The footer adds the fleet up: how many hosts are up, CPU use across all of them (weighted by core count, so a 12-core box counts for more than a 2-core one), total RAM in use and total power.

Press `?` for a help overlay that explains everything on screen (Esc or `c` closes it, arrow keys scroll it), and `q` to quit. Panels are laid out in a grid that fits the terminal, and the process lists shrink if there isn't room for all of them.

SSH runs in batch mode, so it never stops to ask for a password. Use keys or an ssh-agent, and anything in `~/.ssh/config` (users, ports, jump hosts) applies as normal. If a host name matches the machine you're on, it reads locally instead of going over SSH.

## Reading the screen

**Header.** `UP` with a marker that flips each time fresh data arrives, and how many seconds ago that was. It turns into `STALE` if updates stop, or `DOWN` with the ssh error if the connection drops. It reconnects on its own.

**Verdict.** After the age, each header lists what's wrong with that host, worst first, or a green `ok`. With a dozen panels on screen this is the bit you actually read.

| Verdict | Meaning |
|---|---|
| `HOT` / `warm` | CPU is within 10° / 20° of the temperature where it starts throttling |
| `disk-bound` | every running task was stuck waiting on disk for at least 20% of the last 10s |
| `disk-slow` | some task was waiting on disk for at least 40% of the last 10s |
| `CPU maxed` | CPU use is 90% or more |
| `load N/core` | load average is at least 2 per core (not shown when disk-bound, since then the load is just tasks waiting on IO) |
| `RAM full` | 90% or more of RAM is in use |
| `RAM short` | some task was waiting for memory for at least 10% of the last 10s |
| `swapping` | more than 1 MB/s going to or from swap |
| `undervolt` | a Raspberry Pi's power supply is sagging below spec, which causes odd crashes and SD card corruption |

**Bars.** CPU is across all cores. Mem is total RAM minus what the kernel reports as available, so cache it can drop doesn't count as used. Green under 60%, yellow under 85%, red above.

**IO line.** These come from the kernel's pressure stall information (`/proc/pressure`), averaged over the last 10 seconds:

- `wait`: share of time at least one task was waiting on disk. A little is normal.
- `stall`: share of time every task that wanted to run was waiting on disk, so the machine got nothing done. This is the one to worry about.
- `swap`: how fast pages are moving to and from swap.
- `ramwait`: share of time at least one task was waiting for memory.
- `blocked`: tasks stuck in uninterruptible IO right now.

High load with low CPU and a red IO line nearly always means a slow or overloaded disk, not a busy CPU.

**Temp.** The CPU package sensor, shown next to that chip's own throttle point, and coloured by the headroom between them. Different CPUs report temperature differently, so raw degrees aren't a fair comparison across machines. Older AMD chips report `Tctl`, a control value rather than a real temperature, and it is labelled as such. Virtual machines usually have no sensors.

**Power.** The watts at the end of the Temp line. The footer has the total for all hosts, the kWh per day, and what that comes to over 30 days. The cost assumes 30p per kWh; change it with `-p` (in pounds, so `-p 0.245` for 24.5p) or by setting `MONITORME_PRICE` in your shell profile. A number with `~` in front is an estimate; without it, it was measured.

Most machines can't tell you what they draw at the wall, so monitorme measures where it can:

- a laptop running on battery reports its own draw, which is the most accurate figure you'll get
- an ACPI power meter (some servers have one) also covers the whole machine
- RAPL, Intel's energy counters. `package` replaces the CPU part of the estimate with a real figure, and `psys`, which newer Intel laptops have, covers the whole platform as the charging circuit sees it, so it counts as measured. These counters are root-only by default (since CVE-2020-8694, a power side channel), so you need to open them up on each host. On single-user machines I think that's a fair trade; this udev rule does it at boot:

  ```
  # /etc/udev/rules.d/70-monitorme-rapl.rules
  ACTION=="add", SUBSYSTEM=="powercap", KERNEL=="intel-rapl:*", RUN+="/bin/chmod 0444 /sys%p/energy_uj"
  ```

  Run `sudo udevadm trigger --action=add --subsystem-match=powercap` to apply it without a reboot.
- AMD GPU power sensors, and the `zenpower` CPU sensor, are added on top when present. The older `fam15h_power` sensor gives nonsense live readings on some APUs, so only its rated-power figure is used

Everything else is a guess: an idle figure for the chassis type (8W for a laptop or mini PC, 20W for a desktop, 70W for a rack server), plus the CPU's rated power scaled by how busy it is, plus 5W for each spinning disk. Raspberry Pis are recognised by board model and get their own small figures (a Pi 1 idles at under 2W, a Pi 5 at about 3W). The rated power is worked out from the model number, so an `i7-8850H` counts as 45W and a `Ryzen 7 5800X` as 105W. Graphics cards, fans and screens aren't counted, so a gaming desktop will read low. A plugged-in laptop with a full battery runs straight off the charger, so the battery reports nothing; only `psys` sees the draw then. Treat the estimate as good for comparing machines and spotting the hungry one, not for checking your electricity bill. Virtual machines (spotted by the CPU's hypervisor flag or by DMI names like QEMU, Xen or Amazon EC2, which also catches ARM cloud VMs) show `VM` and are left out of the total, since their power is part of whatever host they run on.

**Processes.** The top five by CPU (100% means one full core, as in htop) and then the top five by resident memory. Memory sizes are coloured by their share of that host's RAM: green from 1%, yellow from 10%, red from 25%. Command lines are shortened so the part that identifies the process fits. Long paths become `project/…/file.js`, and `--key=value` options and inline JSON are dropped.

## How it works

For each host, monitorme opens one SSH connection and keeps it open. On the far end a short `sh` loop prints the raw contents of `/proc` (CPU counters, memory, load, per-process stats), the hwmon temperature sensors, the pressure files and the swap counters, then sleeps. All the maths happens locally. After each sample it sends back the IDs of the current top processes, and the next round includes their full command lines.

Each cycle costs the monitored host a few tiny `cat`, `grep` and `ps` calls, which is less work than running htop. There's no agent, daemon or package to install.

## Caveats

- Linux only, on both ends. Pressure stall figures need kernel 4.20 or later; without them the IO line shows `no PSI`.
- Command lines are shown as they appear in `ps`. If you pass secrets as command-line arguments, they will be on screen.
- A brand-new short-lived process shows its short kernel name (for example `MainThread`) for one round, until its full command line arrives.
- Memory is resident set size, so memory shared between processes is counted in each of them, as htop does.

## Licence

[GNU Affero General Public License v3.0 or later](LICENSE).
