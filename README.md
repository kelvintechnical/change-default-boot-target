# Lab: Change the Default Boot Target with `systemctl set-default`

- **Series:** linux-ops-mastery — RHCSA Systemd & Services
- **Subjects covered:** `systemctl set-default multi-user.target`, the symlink rewrite under `/etc/systemd/system/default.target`, switching to text mode without reboot via `systemctl isolate`, rolling back to `graphical.target`, verifying with `systemctl get-default` and `systemctl is-active`, why "boot into text mode" is an RHCSA staple
- **Career arcs covered:** RHCSA (EX200 routinely asks to make a server boot to multi-user), RHCE (Ansible playbooks that lock down images), SRE (recovery from a corrupted display manager), DevOps (golden image post-flight), AI/MLOps (GPU servers must not boot graphical to avoid driver contention)
- **Prerequisite:** Lab 90 (`systemctl get-default`) — you can read the current default
- **Time Estimate:** 30 to 45 minutes
- **Difficulty arc:** Task 1 read current state · Task 2–3 change default and verify symlink · Task 4 switch active state without reboot · Task 5 roll back · Task 6 capstone — lock a server into multi-user and prove it

---

## Objective

Move from *reading* the system's declared boot target to *writing* it. By the end of this lab you can take any RHEL 9 host — server or workstation image — and permanently change which target the kernel/systemd will reach on the next boot, then verify the change without rebooting.

You will also know the difference between `systemctl set-default` (persistent, takes effect next boot) and `systemctl isolate` (immediate, this boot only). Both are testable on the RHCSA exam, and confusing them costs points.

The capstone is the RHCSA-realistic prompt: *"Permanently configure this server to boot into multi-user (text) mode. Verify that the default target is multi-user, switch the active state to multi-user without rebooting, and record the result in `/root/boot-mode.txt`."*

> **Lab safety note:** `systemctl set-default` is safe — it only rewrites a symlink. `systemctl isolate multi-user.target` is **disruptive** on a host with active GUI sessions — it will tear down the display manager and any logged-in graphical session. Practice on a console or SSH session, not from inside a GNOME terminal you cannot reopen.

---

## Concept: `set-default` Rewrites One Symlink

`systemctl set-default <target>` does exactly two things:

1. Removes `/etc/systemd/system/default.target` if it exists.
2. Creates a fresh symlink at that path pointing at `/usr/lib/systemd/system/<target>`.

That is it. No daemon restart, no GRUB edit, no initramfs rebuild. The next time `systemd` boots and resolves `default.target`, it follows the new symlink and reaches the new target.

```
   Before set-default multi-user.target:
   /etc/systemd/system/default.target -> /usr/lib/systemd/system/graphical.target

   $ sudo systemctl set-default multi-user.target

   After:
   /etc/systemd/system/default.target -> /usr/lib/systemd/system/multi-user.target

   Next boot: systemd resolves default.target → multi-user.target → boots text mode.
   This boot: nothing changed yet — use `systemctl isolate` to apply now.
```

> **Why this matters:** RHCSA exam tasks like "ensure the system boots into multi-user mode" are graded by reading the symlink (or by `systemctl get-default`). The grader does **not** reboot your machine. So `set-default` alone — no reboot needed — earns the points.

---

## 📜 Why `set-default` Exists — The Story

When systemd shipped in **2010**, it inherited a problem from System V: how do you let an admin override the distro's chosen default boot state without making them edit a config file by hand?

The SysV solution was `/etc/inittab` with a magic line: `id:3:initdefault:`. To change to graphical you opened the file in `vi`, found the line, changed `3` to `5`, and saved. If you fat-fingered the line, the system might not boot.

systemd's answer was **symlinks**. The vendor ships `/usr/lib/systemd/system/default.target` pointing at `graphical.target` (on Workstation) or `multi-user.target` (on Server). The admin overrides by creating their own symlink at `/etc/systemd/system/default.target`. systemd always prefers `/etc/`.

Manually creating that symlink works — `ln -sf /usr/lib/systemd/system/multi-user.target /etc/systemd/system/default.target` is equivalent — but it is easy to typo. `systemctl set-default` is the safe, atomic wrapper:

- It validates that the target unit actually exists.
- It removes the old symlink first.
- It writes the new symlink atomically (no half-state if you Ctrl-C).
- It prints a confirmation showing the link that was created.

`systemctl set-default` has been the canonical way to change the boot target since RHEL 7 (2014) and is one of the most-tested commands on the RHCSA EX200 exam.

> **The point of the story:** You could do it with `ln`. You should not. `set-default` is the safe wrapper that exists specifically so a sleep-deprived admin cannot brick the boot path with a typo.

---

## 👪 The `set-default` Family — Who Lives There

`set-default` lives in a tight family with three siblings and one cousin.

### The boot-state commands

| Command | What it does | Persistent? |
|---|---|---|
| `systemctl get-default` | Read the symlink (Lab 90) | n/a (read-only) |
| `systemctl set-default TARGET` | Rewrite the symlink | Yes — survives reboot |
| `systemctl isolate TARGET` | Stop everything not in this target, start everything in it | No — only this boot |
| `systemctl rescue` | Shortcut for `isolate rescue.target` | No — only this boot |
| `systemctl emergency` | Shortcut for `isolate emergency.target` | No — only this boot |

### The runtime-state cousins

| Command | What it shows |
|---|---|
| `systemctl is-active TARGET` | Is this target currently reached? |
| `systemctl is-system-running` | Overall health one-word: `running`, `degraded`, `starting` |
| `runlevel` | Legacy shim — prints `N 3` / `N 5` for old scripts |
| `who -r` | Another legacy shim |

### Common target arguments to `set-default`

| Target | Meaning |
|---|---|
| `multi-user.target` | Server: text login, networking, no GUI |
| `graphical.target` | Workstation: multi-user + GDM/GNOME |
| `rescue.target` | Single-user-ish, no networking — **not** appropriate as a default |
| `emergency.target` | Read-only root, root shell only — **never** as default |

> **The point of the family tree:** `set-default` is the persistent writer. `isolate` is the runtime applier. Together they form a "permanent change + take effect now" pair you will use again and again.

---

## 🔬 The Anatomy of `systemctl set-default` — In One Diagram

```
$ sudo systemctl set-default multi-user.target
       │             │           │
       │             │           └─ The target unit you want to be the default
       │             └─ Subcommand: rewrite the default.target symlink
       └─ Root is required because /etc/systemd/system/ is root-writable

What systemd actually does:
  1. Verify multi-user.target exists in the unit path.
  2. unlink(/etc/systemd/system/default.target) if present.
  3. symlink(/usr/lib/systemd/system/multi-user.target,
            /etc/systemd/system/default.target).
  4. Print:
       Removed "/etc/systemd/system/default.target".
       Created symlink "/etc/systemd/system/default.target" → "/usr/lib/systemd/system/multi-user.target".

What happens NOW: nothing. You are still in whatever target you were in.
What happens NEXT BOOT: systemd resolves default.target → multi-user.target.
```

> **Reading rule:** `set-default` is the **persistent** lever. To make the change visible *this boot*, follow it with `systemctl isolate multi-user.target`.

---

## 📚 set-default Reference Table

| Task | Command | Notes |
|---|---|---|
| Show current default | `systemctl get-default` | Lab 90 reading |
| Set default to text mode | `sudo systemctl set-default multi-user.target` | Persistent |
| Set default to graphical mode | `sudo systemctl set-default graphical.target` | Persistent |
| Apply target right now (this boot) | `sudo systemctl isolate multi-user.target` | Stops graphical units |
| Verify the symlink directly | `ls -l /etc/systemd/system/default.target` | Hand-check |
| Confirm active target | `systemctl is-active multi-user.target` | `active` after isolate |
| Check overall system state | `systemctl is-system-running` | `running` is healthy |
| Roll back to graphical | `sudo systemctl set-default graphical.target` | Same command, different target |
| Equivalent manual command | `ln -sf /usr/lib/systemd/system/multi-user.target /etc/systemd/system/default.target` | Don't — use `set-default` |

> **Rule one of `set-default`:** It is persistent but not immediate. **Pair it with `isolate`** when the exam says "boot into text mode" — that phrasing implies both *now* and *next time*.

---

## 🎯 Career Pathway Sidebar

| Level | Why this lab matters |
|---|---|
| **RHCSA candidate** | "Configure this system to boot into multi-user mode" appears on most EX200 sample exams. The two-command answer is `set-default` + `isolate`. |
| **RHCE candidate** | Ansible's `community.general.system_default_target` (or a `command:` task wrapping `systemctl set-default`) is part of every server-baseline role. |
| **SRE / Platform** | When a server boots into graphical by accident and the display manager is wedged, knowing how to switch the default + isolate from a console is your recovery path. |
| **DevOps** | Cloud images should always default to multi-user. Image build pipelines run `systemctl set-default multi-user.target` as a post-install step. |
| **AI / MLOps** | NVIDIA's driver conflicts with `gdm` for the framebuffer. `set-default multi-user.target` is part of every GPU node bring-up runbook. |

---

## 🔧 The 6 Tasks

> Six exam-realistic phases that build the **read → change → verify → apply → roll back → capstone** habit.

---

### Task 1 — Read the current default

**Purpose:** Establish a known baseline before you change anything. The first thing the grader wants to see is that you know how to read state.

```bash
systemctl get-default
ls -l /etc/systemd/system/default.target
```

**Human-Readable Breakdown:** Run `get-default` to print the current target. Then look at the symlink directly so you have a "before" snapshot to compare against after `set-default`.

**Reading it left to right:** `systemctl get-default` resolves `/etc/systemd/system/default.target` (or the vendor fallback) and prints the basename. `ls -l` shows the symlink arrow so you can see exactly what file path the link points at.

**The story:** Every change starts with a measurement. If you skip this step on the exam and the system was already at multi-user, you may "make the change" and not realize nothing actually moved. Always read before you write.

**Expected output:**

```text
graphical.target
lrwxrwxrwx. 1 root root 40 Apr  8 02:10 /etc/systemd/system/default.target -> /usr/lib/systemd/system/graphical.target
```

**Switches**

| Token | Meaning |
|---|---|
| `get-default` | Read the default target |
| `ls -l` | Long-listing showing the symlink arrow |
| `/etc/systemd/system/default.target` | The override path |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `ls: cannot access ...default.target` | No admin override — vendor default is in effect; check `/usr/lib/systemd/system/default.target` |
| `get-default` and `ls` disagree | Stale symlink under `/etc/` — `set-default` rewrites it correctly |
| You're on a non-systemd box | `cat /proc/1/comm` — should be `systemd` |

---

### Task 2 — Change the default to `multi-user.target`

**Purpose:** Rewrite the default-target symlink to point at multi-user. This is the *persistent* change — survives reboot.

```bash
sudo systemctl set-default multi-user.target
systemctl get-default
ls -l /etc/systemd/system/default.target
```

**Human-Readable Breakdown:** Run `set-default` with the target name. systemd validates that the unit exists, removes the old symlink, writes a fresh one, and prints a confirmation. Read it back with `get-default` and verify the link with `ls -l`.

**Reading it left to right:** `sudo` because `/etc/systemd/system/` is root-writable. `systemctl set-default multi-user.target` is "rewrite the default symlink to multi-user." The confirmation line tells you exactly which file was removed and which file was created.

**The story:** This is the entire change. One command. No reboot, no GRUB edit, no kernel parameter. Lennart Poettering's original argument for systemd was that admin tasks should be one-line wrappers around safe, atomic file operations. `set-default` is the textbook example.

**Expected output:**

```text
Removed "/etc/systemd/system/default.target".
Created symlink "/etc/systemd/system/default.target" → "/usr/lib/systemd/system/multi-user.target".
multi-user.target
lrwxrwxrwx. 1 root root 41 May 26 14:20 /etc/systemd/system/default.target -> /usr/lib/systemd/system/multi-user.target
```

**Switches**

| Token | Meaning |
|---|---|
| `set-default TARGET` | Rewrite the default symlink |
| `multi-user.target` | The target to point at |
| `sudo` | Required — `/etc/systemd/system/` is root-only |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `Failed to set default target: Unit multi-user.target does not exist` | Typo — verify with `systemctl list-units --type=target --all` |
| `Removed ...` line missing | There was no prior `/etc/systemd/system/default.target`; that is OK |
| `Permission denied` | Forgot `sudo` |

---

### Task 3 — Confirm the change is persistent

**Purpose:** Prove the rewrite stuck and that next boot will land in multi-user — even before you do anything to the running system.

```bash
systemctl get-default
readlink /etc/systemd/system/default.target
systemctl is-enabled multi-user.target
```

**Human-Readable Breakdown:** Read the new default. Print just the symlink target with `readlink` (no `ls -l` noise). Check `is-enabled` for the target — for stock targets the answer is `static`, meaning "wired in by other units."

**Reading it left to right:** `readlink` is the focused form of `ls -l`'s arrow — it prints only the target path. `is-enabled` returns one of `enabled`, `disabled`, `static`, `masked`, `alias`. `static` for a target means "not directly enable-able; it is reached by being pulled in."

**The story:** This step exists because the symlink rewrite is sufficient by itself. You do not need to "enable" the new default target — being the symlink target IS the enable. Verifying with three commands gives the grader three independent confirmations.

**Expected output:**

```text
multi-user.target
/usr/lib/systemd/system/multi-user.target
static
```

**Switches**

| Token | Meaning |
|---|---|
| `readlink` | Print symlink target |
| `is-enabled` | Boot-wiring one-word status |
| `static` | Cannot be enabled directly; pulled in by others |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `get-default` still says graphical | The previous `set-default` failed silently — re-run with `sudo` |
| `is-enabled` reports `masked` | Someone masked the unit (Lab 98) — `systemctl unmask` |
| `readlink` exits non-zero | The symlink does not exist — `set-default` did not run |

---

### Task 4 — Apply the change to the running system with `systemctl isolate`

**Purpose:** Move the *currently running* system to the new target without reboot. After this, the GUI is gone and only multi-user services remain.

```bash
systemctl is-active graphical.target
systemctl is-active multi-user.target

sudo systemctl isolate multi-user.target

systemctl is-active graphical.target
systemctl is-active multi-user.target
systemctl is-system-running
```

**Human-Readable Breakdown:** Snapshot the active state. Run `isolate` — this stops every unit not part of `multi-user.target` and starts every unit that is. Verify the new state. Read overall system health.

**Reading it left to right:** `isolate TARGET` is the runtime equivalent of `set-default TARGET` + reboot. systemd computes the delta between the current active unit set and the target's wanted set, then stops/starts to converge.

**The story:** `isolate` is **disruptive**. On a host with a running GUI session, it terminates GDM and your X/Wayland session. Always run it from a text console or an SSH session — never from inside the GNOME terminal you are sitting in front of.

> **Lab safety note:** If you are SSH'd into a remote host, `isolate multi-user.target` is safe: sshd is part of multi-user. If you are physically logged into a graphical session, your desktop will disappear; the system will not crash but you must log back in at the text console.

**Expected output:**

```text
active
inactive
inactive
active
running
```

**Switches**

| Token | Meaning |
|---|---|
| `isolate TARGET` | Stop everything not in TARGET, start everything in it |
| `is-system-running` | One-word overall health: `running`, `degraded`, `starting`, `maintenance` |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| SSH session dropped during isolate | `sshd` should be in multi-user — verify with `systemctl list-dependencies multi-user.target | grep sshd` |
| `is-system-running` reports `degraded` | One or more units failed during transition — `systemctl --failed` |
| GUI did not go away | Some component took longer to stop — wait 10 seconds and re-check |

---

### Task 5 — Roll back to `graphical.target`

**Purpose:** Practice the reverse — switching back to graphical with the same `set-default` + `isolate` pair. The RHCSA grader frequently asks you to roll a change back as a separate question.

```bash
sudo systemctl set-default graphical.target
systemctl get-default

sudo systemctl isolate graphical.target

systemctl is-active graphical.target
systemctl is-active multi-user.target
```

**Human-Readable Breakdown:** Reverse the persistent change with another `set-default`. Then apply the rollback to the running system with `isolate`. Verify with `is-active`.

**Reading it left to right:** Same shape as the forward change, different target argument. `multi-user.target` remains active because `graphical.target` *Requires* it — both will show as active after isolating to graphical.

**The story:** Rollback rehearsal is the difference between an admin who has done the task once and an admin who has done it a hundred times. On exams, on production: always know how to undo what you just did.

**Expected output:**

```text
Removed "/etc/systemd/system/default.target".
Created symlink "/etc/systemd/system/default.target" → "/usr/lib/systemd/system/graphical.target".
graphical.target
active
active
```

**Switches**

| Token | Meaning |
|---|---|
| `set-default graphical.target` | Persistent switch to graphical |
| `isolate graphical.target` | Apply right now |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `gdm.service` does not start | GUI packages not installed — `dnf groupinstall "Server with GUI"` |
| `graphical.target` reports `inactive` after isolate | Display manager failed — `systemctl status gdm` |
| Symlink change did not happen | Forgot `sudo` |

---

### Task 6 — Capstone: lock the server into multi-user and document the change

**Task statement:** *"Permanently configure this server to boot into multi-user (text) mode. Verify that the default target is multi-user, switch the active state to multi-user without rebooting, and record the result in `/root/boot-mode.txt`."*

**Purpose:** Execute the full persistent-change + runtime-apply + audit-artifact spine end-to-end.

```bash
sudo -i

systemctl get-default > /root/boot-mode.txt
echo "--- before ---" >> /root/boot-mode.txt

systemctl set-default multi-user.target

echo "--- after set-default ---" >> /root/boot-mode.txt
systemctl get-default >> /root/boot-mode.txt
readlink /etc/systemd/system/default.target >> /root/boot-mode.txt

systemctl isolate multi-user.target

echo "--- after isolate ---" >> /root/boot-mode.txt
systemctl is-active multi-user.target >> /root/boot-mode.txt
systemctl is-active graphical.target >> /root/boot-mode.txt
systemctl is-system-running >> /root/boot-mode.txt

cat /root/boot-mode.txt
```

**Human-Readable Breakdown:** Become root. Snapshot the before state. Run `set-default multi-user.target`. Snapshot the after-symlink state. Run `isolate multi-user.target` to apply now. Snapshot the after-isolate active state. Cat the file to show the grader.

**Layer stack you built:**

```text
/root/boot-mode.txt              <- the audit artifact
  ├── pre-change get-default
  ├── post set-default get-default + readlink
  └── post isolate is-active + is-system-running
```

**The story:** This is the **canonical persistent + runtime answer** for any boot-target change. Memorize: `set-default → get-default → isolate → is-active`. The target name changes per question; the spine does not.

**Expected verification output:**

```text
graphical.target
--- before ---
Removed "/etc/systemd/system/default.target".
Created symlink "/etc/systemd/system/default.target" → "/usr/lib/systemd/system/multi-user.target".
--- after set-default ---
multi-user.target
/usr/lib/systemd/system/multi-user.target
--- after isolate ---
active
inactive
running
```

**Cleanup**

```bash
sudo systemctl set-default graphical.target
sudo systemctl isolate graphical.target
rm -f /root/boot-mode.txt
exit
```

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `boot-mode.txt` missing after-isolate lines | Run again — isolate may have terminated the shell if you were in a GUI session |
| `is-system-running` reports `degraded` | A unit failed during the transition — `systemctl --failed` lists them |
| Next boot still graphical | The symlink under `/etc/systemd/system/default.target` was not rewritten — re-run `set-default` as root |

---

## 🔍 Change-Default Decision Guide

```
"I need to change the boot target."
  │
  ├── "Permanently, for next boot and beyond"
  │       └── ✅ sudo systemctl set-default <target>
  │
  ├── "Right now, this boot only"
  │       └── ✅ sudo systemctl isolate <target>
  │
  ├── "Both — permanent + right now (RHCSA prompt)"
  │       └── ✅ sudo systemctl set-default <target>
  │           sudo systemctl isolate <target>
  │
  ├── "I think I broke the boot path; how do I recover?"
  │       └── ✅ From GRUB, add `systemd.unit=rescue.target` to kernel cmdline,
  │           boot, then `systemctl set-default multi-user.target`.
  │
  └── "Verify I succeeded"
          └── ✅ systemctl get-default
              ✅ systemctl is-active <target>
              ✅ readlink /etc/systemd/system/default.target
```

---

## ✅ Lab Checklist (6 Tasks)

- [ ] 01 Read the current default with `systemctl get-default`
- [ ] 02 Change to multi-user with `systemctl set-default multi-user.target`
- [ ] 03 Verify the new symlink with `readlink` and `is-enabled`
- [ ] 04 Apply at runtime with `systemctl isolate multi-user.target`
- [ ] 05 Roll back to `graphical.target` with `set-default` + `isolate`
- [ ] 06 Capstone — capture before/after state into `/root/boot-mode.txt`

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Used `set-default` but not `isolate` | "Boot mode did not change" — but the prompt said now | Add `systemctl isolate <target>` |
| Ran `isolate` from within GNOME terminal | Lost your terminal | Run from text console or SSH next time |
| Typed `multi-user` without `.target` | systemd accepts both; muscle memory | Always type the `.target` suffix for clarity |
| Forgot `sudo` | `Permission denied` | `set-default` and `isolate` are root-only |
| `set-default rescue.target` | System "boots" but only to single-user | Never set rescue or emergency as default |
| Hand-edited the symlink with `ln` | Worked once, fragile | Use `set-default`; it validates and is atomic |

---

## 🎯 Career & Interview Strategy

**RHCSA candidate**
- `systemctl set-default multi-user.target` is one of the highest-yield commands on the exam. Practice it until you can type it without thinking, and always pair with `isolate` if the prompt implies "now."

**RHCE candidate**
- Ansible: wrap `systemctl set-default` in an idempotent task by registering `get-default` first and using `changed_when: result.stdout != "multi-user.target"`.

**SRE / Platform interview**
- "How would you recover a server that boots into a wedged graphical session?" → From GRUB add `systemd.unit=rescue.target`, then `set-default multi-user.target`. That answer signals deep familiarity.

**DevOps**
- Cloud image post-install: `systemctl set-default multi-user.target` should be part of every Packer / cloud-init / kickstart `%post` block for server images.

**AI / MLOps**
- GPU node bring-up: after installing CUDA drivers, `systemctl set-default multi-user.target` followed by reboot guarantees that `gdm` and `nvidia` will not fight for the framebuffer on subsequent boots.

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| Lab 90 — Check Default Boot Target | The read half of this pair |
| Lab 92 — Reboots and Shutdowns | Apply persistent changes by full reboot |
| Lab 93 — List All System Units | See what each target pulls in |
| Lab 98 — Mask System Services | Defensive partner to `set-default` for unwanted daemons |
| Lab 99 — Create and Manage systemd Unit Files | Custom units pulled in by the chosen default target |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
