# Enabling Suspend-then-Hibernate on Ubuntu

Reference guide for enabling hibernation and suspend-then-hibernate on a Ubuntu laptop.
Goal: lid close → instant suspend; after a delay with the lid still closed → automatic hibernate (zero battery drain).

Three machine-specific values are needed along the way. Each is obtained in the step where it's first used:

| Value | Placeholder used below | Obtained in |
|---|---|---|
| UUID of the partition holding the swap file | `<UUID>` | Step 2 |
| Physical offset of the swap file | `<OFFSET>` | Step 2 |
| Major:minor number of that partition | `<MAJ:MIN>` | Step 5 |

---

## Prerequisite: Secure Boot

Hibernation is blocked when Secure Boot is enabled (kernel lockdown). Check:

```bash
mokutil --sb-state
```

If enabled, disable Secure Boot in BIOS before proceeding.

---

## Step 1 — Create a swap file (size ≥ RAM)

Check existing swap and RAM size:

```bash
swapon --show    # empty output = no swap exists
free -h          # shows RAM size and current swap
df -h /          # confirm enough free disk space for the swap file plus headroom
```

The swap must be at least as large as RAM (RAM + 2 GB is safer). If no swap exists or it's too small, create a swap file (example below is 18 GB for 16 GB RAM — adjust `-l` to your RAM size + 2 GB):

```bash
sudo fallocate -l 18G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

If replacing an existing swap file, first run `sudo swapoff -a` and remove the old file/fstab entry.

Verify with `swapon --show` — `/swapfile` should now be listed.

Note: this assumes an unencrypted ext4 root filesystem. ZFS/Btrfs need different handling.

---

## Step 2 — Obtain the resume UUID and offset

**`<UUID>`** — the UUID of the partition the swap file lives on:

```bash
findmnt -no UUID -T /swapfile
```

**`<OFFSET>`** — the physical offset of the swap file on that partition:

```bash
sudo filefrag -v /swapfile | awk 'NR==4 {print $4}' | sed 's/\.\.//'
```

(This is the first number on the first data row of `filefrag`'s output, i.e. the `physical_offset` of extent 0.)

Record both values — they're used in Steps 3 and 4.

---

## Step 3 — Add kernel parameters (GRUB)

Edit `/etc/default/grub` and add the two values to the existing `GRUB_CMDLINE_LINUX_DEFAULT` line (everything inside one pair of quotes, space-separated):

```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash resume=UUID=<UUID> resume_offset=<OFFSET>"
```

Apply:

```bash
sudo update-grub
```

---

## Step 4 — Configure the initramfs

```bash
echo 'RESUME=UUID=<UUID>' | sudo tee /etc/initramfs-tools/conf.d/resume
sudo update-initramfs -u -k all
```

Note: `RESUME=` must be uppercase. Reboot after this step.

Verify the parameters took effect:

```bash
cat /proc/cmdline    # should contain both resume=UUID=<UUID> and resume_offset=<OFFSET>
```

---

## Step 5 — Set the resume device (major:minor)

The kernel cannot resolve `resume=UUID=...` by itself. If `/sys/power/resume` stays at `0:0`, hibernation fails with:

```
Call to Hibernate failed: Invalid resume config: resume= is not populated yet resume_offset= is
```

Check:

```bash
cat /sys/power/resume    # 0:0 means the resume device is not set
```

**`<MAJ:MIN>`** — find the major:minor number of the partition holding the swap file (use the `<UUID>` from Step 2 in the grep):

```bash
lsblk -o NAME,MAJ:MIN,UUID | grep <UUID>
```

The second column is the value, e.g. `259:6` for an NVMe partition.

Set it for the current session:

```bash
echo <MAJ:MIN> | sudo tee /sys/power/resume
```

Make it persistent across reboots:

```bash
echo 'w /sys/power/resume - - - - <MAJ:MIN>' | sudo tee /etc/tmpfiles.d/hibernate-resume.conf
```

Caveat: major:minor numbers are stable on a single-drive laptop, but re-run the `lsblk` command and update the tmpfiles entry if drives are ever added or removed.

---

## Step 6 — Test hibernation

```bash
sudo systemctl hibernate
```

Expected: disk activity for several seconds, then full power off. Press the power button → normal boot splash → session restored exactly as left.

Also verify after a reboot:

```bash
cat /sys/power/resume        # should show <MAJ:MIN>, not 0:0
sudo systemctl hibernate     # should work without errors
```

Do not proceed until this works reliably.

---

## Step 7 — Configure suspend-then-hibernate delay

Edit `/etc/systemd/sleep.conf`. Note the default entries are commented out with `#` — remove the `#` when setting a value (a commented line has no effect):

```
[Sleep]
HibernateDelaySec=45min
```

Pick 30–60 min to taste. Shorter = more battery saved; longer = more lid-closes stay instant.

Optional (if the systemd version supports it): `HibernateOnACPower=no` makes the escalation to hibernate happen only on battery.

Test manually (temporarily set the delay to `2min` to avoid waiting):

```bash
sudo systemctl suspend-then-hibernate
```

Expected: instant suspend → after the delay, brief self-wake → full power off → power button restores the session. Restore the real delay value afterwards.

---

## Step 8 — Wire the lid switch

Edit `/etc/systemd/logind.conf`. As with sleep.conf, these lines exist but are commented out by default — uncomment them and set the values:

```
HandleLidSwitch=suspend-then-hibernate
HandleLidSwitchExternalPower=suspend-then-hibernate
HandleLidSwitchDocked=ignore
```

(Alternative: `HandleLidSwitchExternalPower=suspend` if instant wake while plugged in is preferred.)

Apply (save open work first — this restarts the session):

```bash
sudo systemctl restart systemd-logind
```

Or simply reboot.

---

## Optional — Show Hibernate in the power menu

GNOME hides the Hibernate button by default. To allow it, create `/etc/polkit-1/rules.d/10-enable-hibernate.rules`:

```javascript
polkit.addRule(function(action, subject) {
    if (action.id == "org.freedesktop.login1.hibernate" ||
        action.id == "org.freedesktop.login1.hibernate-multiple-sessions") {
        return polkit.Result.YES;
    }
});
```

Then install the GNOME extension "Hibernate Status Button" to add it to the menu. This is cosmetic — the lid switch and `systemctl hibernate` work without it.

---

## Behavior summary

| Action | Result |
|---|---|
| Close lid, reopen within delay | Instant suspend / instant wake |
| Lid closed past delay | Auto-hibernate, zero battery drain |
| Open lid mid-transition to hibernate | Usually completes hibernate and powers off; press power button to resume. No data loss — the hibernate image is written atomically. |

## Troubleshooting notes

- **"Invalid resume config" error** → `/sys/power/resume` is `0:0`; redo Step 5.
- **GRUB params not taking effect** → check `cat /proc/cmdline` matches `/etc/default/grub`; reboot after `update-grub`.
- **Black screen / fresh boot on resume** → known flakiness on some Ryzen laptops with certain kernels; try a kernel or BIOS update.
- **Mid-hibernate lid opening** → never hold the power button to force it; let it finish and press power once.
