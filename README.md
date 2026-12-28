# Synaptics 06cb:00da fingerprint reader on Fedora 45 (ThinkPad E14 / E15)

RPM packaging that makes the Synaptics `06cb:00da` fingerprint reader work on Fedora,
through the normal `fprintd` stack: enroll, verify, `sudo` and login.

Is this for you? Check that you have this reader:

    lsusb -d 06cb:00da

The usual symptom is `fprintd-list` or `fprintd-enroll` saying **No devices available**.
Fedora's libfprint lists this reader as a known *unsupported* device, so clearing old
Windows fingerprints does not help by itself.

## Status

Tested on **one laptop**: ThinkPad E14 Gen 1 (20RB), Fedora 45, fprintd 1.94.5,
glibc 2.44, SELinux enforcing.

- Working: enroll, match, rejecting a non-matching finger, after a reboot, after sleep.
- Other laptops with this reader (E14 Gen 2, E15 Gen 1 / Gen 2) are reported to work with
  the same driver on other distributions, but are untested with these packages.

## Read this first

- It runs **Lenovo's proprietary Windows driver** in a sandboxed process, using
  [synaTudor](https://github.com/Popax21/synaTudor). synaTudor comes with no warranty and
  warns of risks up to a bricked sensor. Use at your own risk.
- The driver is not in this repository. `fetch-sources.sh` downloads it from Lenovo and
  checks its SHA-256.
- **Do not share the built `synatudor` RPM or `r16sf12w.exe`.** They contain Lenovo's files.
- Fedora's `libfprint` and `fprintd` packages are not replaced or edited.
- If authselect already has `with-fingerprint` (see `authselect current`), an enrolled
  finger is accepted for `sudo` and login as soon as you enroll. Your password keeps working.
- There are no automatic updates. A Fedora update to fprintd or glibc can break it.
- Dual boot: the sensor stores pairing state on its own chip, so Linux and Windows Hello can
  break each other's pairing.

## 1. Build (no root)

You need `podman`, `git` and `curl`.

    git clone https://github.com/Kanziel/synaptics-06cb-00da-fedora.git
    cd synaptics-06cb-00da-fedora
    ./fetch-sources.sh
    podman build -t localhost/synatudor-build:f45 container
    ./build.sh          # offline, writes to RPMS/

## 2. Install

Keep a root shell open in a second terminal (`sudo -i`) until everything works.

    cd RPMS
    sudo dnf install ./synatudor-libfprint-1*.rpm ./synatudor-1*.rpm ./synatudor-selinux-*.rpm ./synatudor-activate-*.rpm
    sudo systemctl daemon-reload
    sudo systemctl stop fprintd.service

## 3. Enroll and test (as your user, no sudo)

    fprintd-enroll -f right-index-finger
    fprintd-verify -f right-index-finger

Also verify with a finger you did **not** enroll: it must be rejected.

To use it for `sudo` and login, if `with-fingerprint` is not enabled yet:

    sudo authselect enable-feature with-fingerprint

## If it does not work

    journalctl -b -u fprintd -u tudor-host-launcher --no-pager | tail -60

If enrolling fails on a sensor that was used with Windows, reset it in the BIOS: F1 at the
Lenovo logo > Security > Fingerprint > Reset Fingerprint Data > F10. This was not needed on
the test laptop, and the menu wording may differ. Do **not** use "Clear Security Chip": that
wipes the TPM.

A reset after pairing probably makes the pairing data in `/var/lib/tudor` stale. In that
case stop both services (see Undo), move that directory aside, and enroll again.

## Undo

    fprintd-delete $USER                     # while the driver still works
    sudo dnf remove synatudor-activate       # fprintd is back on Fedora's libfprint
    sudo systemctl daemon-reload
    sudo systemctl stop fprintd.service
    sudo systemctl stop tudor-host-launcher.service
    sudo dnf remove synatudor synatudor-libfprint synatudor-selinux

Review dnf's list before confirming: it must not include fprintd or libfprint. Pairing state
on the sensor itself is not reverted by this.

If login hangs on the reader, wait for the timeout or press Ctrl+C to get the password
prompt. Worst case, press `e` in GRUB and add `systemd.mask=fprintd.service` to the
`linux` line for one boot, then undo as above.

## Patches and credits

Nearly all of the work here is other people's. The base is
[Popax21/synaTudor](https://github.com/Popax21/synaTudor) at `31dfdb0`, with
[3v1n0's libfprint-tod](https://gitlab.freedesktop.org/3v1n0/libfprint) in a private directory.
The RPM packaging is adapted from
[mulderdj/synaptics-06cb-00fd-fedora](https://github.com/mulderdj/synaptics-06cb-00fd-fedora).

| Patch | Origin |
|---|---|
| 0001 | `00da` support: [francescomcrtl/synaptics-00da-linux](https://github.com/francescomcrtl/synaptics-00da-linux), with v108 driver and shutdown fixes combined by [Mandi-steph/synaptics-06cb-00da-ubuntu](https://github.com/Mandi-steph/synaptics-06cb-00da-ubuntu) |
| 0002 | Restart a dead host: [n-ypy/synatudor-06cb-00fd-arch](https://github.com/n-ypy/synatudor-06cb-00fd-arch), via mulderdj |
| 0003 | [synaTudor PR 80](https://github.com/Popax21/synaTudor/pull/80): seccomp and verify re-arm |
| 0004 | Fedora paths, local verified installer, memory limit: mulderdj, adapted here |
| 0005 | [synaTudor PR 67](https://github.com/Popax21/synaTudor/pull/67): timed waits |
| 0006 | [synaTudor PR 75](https://github.com/Popax21/synaTudor/pull/75): abort pending USB reads |
| 0007 | A bad scan no longer kills the host: [404salad/synatudor-00da-debian](https://github.com/404salad/synatudor-00da-debian) |
| 0008 | This repository: fprintd no longer waits forever if the host dies while probing (not exercised on hardware) |

The packaging was made with help from Claude Code.

## License

LGPL-2.1, like synaTudor; see `LICENSE`. francescomcrtl's README describes that project as
"GPL-2.0 — same as synaTudor", although synaTudor is LGPL-2.1. None of this covers Lenovo's
driver. Not affiliated with Lenovo, Synaptics or Fedora.
