# Arch Hyprland bootstrap

The public [`lichader/dot`](https://github.com/lichader/dot) repository turns a
minimal Arch installation into this Hyprland workstation. It contains the
bootstrap, package manifests, generated system configuration, and portable
desktop, application, and Git configuration, including IdeaVim. Git identity
and work/personal repository routing remain in the separate
`lichader/post-setup-config` repository and are not required to run the public
bootstrap.

The supported standalone interface is safe to rerun:

```bash
./linux-bootstrap/bootstrap.sh --user lichader
```

Cross-platform applications and CLIs are declared once in the repository-level
[`packages.yaml`](../packages.yaml). The Arch bootstrap installs its Pacman and
AUR mappings in addition to the Arch-only system packages in
[`lib/packages.sh`](lib/packages.sh). Hardware, kernel, Hyprland, and other
Linux-specific packages never enter the shared manifest.

On macOS, after installing Homebrew, install the corresponding formulae and
casks with:

```bash
./macos-bootstrap/install-packages.sh
```

The macOS helper installs `yq` as its manifest-reader bootstrap dependency.

Pass an authenticated checkout of the private repository when its Git package
should also be deployed:

```bash
./linux-bootstrap/bootstrap.sh \
    --user lichader \
    --dotfiles-dir /home/lichader/post-setup-config
```

The implementation installs only missing packages, checks before cloning or
creating user-scoped tools, replaces generated system configuration only when
its content changes, and uses `systemctl enable` without trying to start
services inside the chroot.

## Minimal installation workflow

Complete Archinstall, then choose its option to chroot into the installed
system. If Archinstall has already returned to the live ISO shell while the
target filesystems remain mounted, enter the new installation manually:

```bash
arch-chroot /mnt
```

Archinstall should already have configured the locale, timezone, hostname,
user, and bootloader. Inside the chroot, remain logged in as root, fetch the
public setup repository over HTTPS, and run the bootstrap:

```bash
pacman -Syu --needed git go-yq
mkdir -p /home/lichader
git clone https://github.com/lichader/dot.git /home/lichader/dot
cd /home/lichader/dot
./linux-bootstrap/bootstrap.sh --user lichader
```

If the user does not exist, the bootstrap creates it, adds it to `wheel`, and
prompts for its login password. A temporary sudo rule allows that non-root user
to install packages through pacman while Paru and makepkg run; the rule is
removed on success or failure.

The public `config` and `git` Stow packages are deployed automatically. The Git
package contains portable behavior and global ignore rules, then includes the
optional `~/.gitconfig.private` and `~/.gitconfig.local` overlays. On Linux,
the bootstrap writes the libsecret credential helper to the untracked local
overlay. It deliberately does not fetch the private repository or handle
GitHub credentials. If an authenticated checkout is already available, place it
somewhere the target user can read (normally
`/home/lichader/post-setup-config`) and pass it through `--dotfiles-dir`. A
checkout created as root beneath the target user's home is reassigned to that
user by the bootstrap, and its Git package supplies the private identity
overlay.

Use a dry run to inspect the planned mutations:

```bash
./linux-bootstrap/bootstrap.sh --user lichader --dry-run
```

Validate shell syntax, manifest invariants, current package availability, and
both forms of the dry-run interface with:

```bash
./linux-bootstrap/check.sh
```

## Post-install login

After rebooting and completing the first graphical login, run the interactive
user-scoped setup without `sudo`:

```bash
./linux-bootstrap/post-install.sh
```

The helper connects Tailscale first, authenticates GitHub through its browser
flow, configures GitHub's credential helper only in the untracked
`~/.gitconfig.local`, clones the private `lichader/post-setup-config`
repository when absent, Stows its private Git identity overlay, and enables
the Syncthing user service. Existing
connections, checkouts, and authenticated sessions are reused. Preview the flow
or omit Tailscale with:

```bash
./linux-bootstrap/post-install.sh --dry-run
./linux-bootstrap/post-install.sh --skip-tailscale
```

## Post-install verification

After rebooting into the installed system, inspect and validate the storage
layout without making any changes:

```bash
./linux-bootstrap/post-check.sh
```

The checker verifies the `/boot` EFI system partition, the `@`, `@home`,
`@log`, and `@pkg` Btrfs mounts, Zstd mount compression, the disk-backed swap
partition, and Zram. It prints the detected layout and exits nonzero when a
required check fails. To inspect the same information manually, use:

```bash
lsblk --output NAME,PATH,TYPE,SIZE,FSTYPE,FSVER,PARTTYPENAME,MOUNTPOINTS
findmnt --real --output TARGET,SOURCE,FSTYPE,FSROOT,OPTIONS
swapon --show=NAME,TYPE,SIZE,USED,PRIO
zramctl
```

## What it configures

- Full system upgrade, multilib, Git, sudo, Zsh, go-yq, and Paru bootstrap
- System-wide Zsh XDG routing plus persistent completion-cache and history
  directories for the target user
- Linux firmware and AMD CPU/GPU Mesa, Vulkan, VA-API, and monitoring tools
- Hyprland and Noctalia, with Noctalia providing the bar, launcher,
  notifications, wallpaper, clipboard history, idle handling, session lock,
  media controls, network and Bluetooth interfaces, and a polkit agent
- A dark desktop preference by default across Noctalia, GTK 3/4, applications
  using the desktop color-scheme portal, and Qt 5/6 through Kvantum, with
  high-contrast Adwaita icons across GTK applications
- Portals, PipeWire, WirePlumber, screenshots, input methods, and brightness
  controls, including DDC support for external monitors
- Greetd/Tuigreet as the login manager
- GNOME Keyring secret storage, unlocked through the Greetd PAM login using the
  user's login password
- NetworkManager with the iwd backend, Bluetooth, printing, Docker, libvirt,
  LACT, Tailscale, package-cache cleanup, and scheduled services
- Zstd-compressed Zram swap sized to half of system memory at priority 100,
  swappiness 100, and priority 10 for any existing disk swap in `/etc/fstab`
- GUI, terminal, development, virtualization, gaming, and AUR applications
- Nautilus as the graphical file manager and default directory handler, opened
  with `Super+Shift+E`, while `Super+E` retains terminal Yazi; GVfs integrations
  support remote shares and cameras
- GNOME Image Viewer as the default application for common image formats
- GNOME Disk Usage Analyzer and Disks for graphical storage inspection and
  maintenance
- Public application, desktop, and portable Git configuration via GNU Stow
- Optional private Git identity and repository routing via a separate overlay
- Herdr with the pinned Vim/Neovim pane-navigation plugin
- Codex, Claude Code, and Fabric from their standalone upstream installers
- NVM with the current Node LTS, SDKMAN with Java/Maven/Gradle, and uv tools

`tailscaled.service` is enabled for the first boot, but joining the machine to
a tailnet remains an interactive step performed by the post-install helper:

```bash
./linux-bootstrap/post-install.sh
```

The helper configures NetworkManager to use systemd-resolved, links
`/etc/resolv.conf` to its stub resolver, enables mDNS lookup, and accepts
Tailscale DNS even when already connected. It restarts NetworkManager and
Tailscale, briefly interrupting connectivity; run it from a local terminal.
Preview with `--dry-run`; `--skip-tailscale` skips these DNS changes too.

After connecting, the helper verifies `mynas.local` and
`mynas.tail9ee184.ts.net` through the application resolver (`getent ahosts`).
Each name gets up to three attempts with a ten-second timeout per attempt.
If either fails, it reports troubleshooting hints and stops before private
configuration setup. These checks verify address resolution, not NAS identity
or web-service reachability. Dry runs only print the checks, and
`--skip-tailscale` skips them.

For additional diagnosis, check both resolver and application lookups:

```bash
resolvectl query mynas.tail9ee184.ts.net
resolvectl query mynas.local
getent hosts mynas.tail9ee184.ts.net
getent hosts mynas.local
```

The tailnet name requires MagicDNS enabled and the NAS connected to Tailscale.
`mynas.local` requires the NAS to advertise that mDNS name on the same local
network, with multicast allowed; it is not provided by Tailscale. An existing
NetworkManager profile with an explicit mDNS override takes precedence over
the configured default; use `nmcli connection modify "PROFILE" connection.mdns 1`
and reconnect that profile if needed. DNS resolution alone does not verify the
NAS web service, port, or access rules.

The public bootstrap does not store or consume a Tailscale authentication key.

Sway and KDE/Plasma packages are intentionally excluded. Hardware-specific
Intel, Nouveau, and VMware graphics packages are also excluded from this AMD
workstation profile.

## Trust and reproducibility

Official packages come from configured Arch repositories. AUR packages execute
community-maintained `PKGBUILD` files as the daily user, with review prompts
disabled for automation. Review `packages.yaml`,
`linux-bootstrap/lib/packages.sh`, and `linux-bootstrap/fonts.sh` before running
them on a new machine. Codex, Claude Code, Fabric, NVM, and SDKMAN use their
upstream installers; existing installations and configured candidates are
checked before rerunning. Agent and provider authentication remains interactive
on first use.

The private repository is an independent trust boundary. This public bootstrap
only reads its Git package when its path is explicitly supplied.
