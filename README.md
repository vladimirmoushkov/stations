# Stations

Setup manuals, configs, and reusable tools for personal Linux workstations. Each station is a reproducible record of what was actually installed, why a method was chosen, and how to bring the setup back after a reinstall or restore.

The reference systems run **CachyOS**, **GNOME on Wayland**, and **Fish** as the interactive shell. Shell blocks use Fish syntax unless marked Bash or Python.

## Focus

- **Common workstation setup** — work VPN and Remote Desktop access, developer tools, editors, coding assistants, dictation, and small GNOME productivity customizations shared across machines.
- **Hardware-specific OS bring-up** — firmware settings, kernel quirks, audio and input fixes, and GNOME integration for a specific laptop or desktop under its station folder.
- **Verified, copy-pasteable procedures** — steps are tested on a live machine rather than written as generic guesses, including failure modes and permission traps.
- **Reversible changes** — checks, backups, and rollback or removal steps where a setting touches drivers, services, or input devices.
- **No secrets in the repository** — VPN profiles, client names, credentials, and machine-specific private metadata stay local and are never committed.

## Repository layout

| Path | Focus |
| --- | --- |
| [`README.md`](README.md) | **Common workstation and development setup** — this guide: VPN and Remote Desktop, developer tools, thumb-wheel controls, Zed, Claude/Codex, Hex dictation, and the station index. |
| [`assus_px13/README.md`](assus_px13/README.md) | **ASUS ProArt PX13 hardware setup** — dual boot baseline, SoundWire speaker fix, VRAM carveout presets and GNOME panel control, and infrared face unlock with Gaze. |
| [`assus_px13/LOCAL-LLM.md`](assus_px13/LOCAL-LLM.md) | **PX13 local LLM capabilities** — station-specific llama.cpp Vulkan build, Qwen 4 serving, OpenCode integration, and experimental Looped Qwen 4 tuning. |
| [`keyboard-shortcuts/`](keyboard-shortcuts/README.md) | **GNOME keyboard and clipboard extension** — Super+C / Super+V, image-aware clipboard history, and window-menu shortcuts. |

```text
README.md                        common workstation and development setup
assus_px13/
  README.md                      PX13 hardware bring-up
  LOCAL-LLM.md                   PX13 local LLM serving
keyboard-shortcuts/README.md     GNOME extension notes
```

## Development and work access

The workstation setup below is shared across machines and does not depend on the PX13 hardware. Station folders hold hardware bring-up and hardware-specific capabilities such as [PX13 local LLM serving](assus_px13/LOCAL-LLM.md#add-local-llm-capabilities).

- [Set up OpenVPN](#set-up-openvpn)
- [Connect to Windows with FreeRDP](#connect-to-windows-with-freerdp)
- [Install the VPN Remote Desktop tray](#install-the-vpn-remote-desktop-tray)
- [Install developer tools](#install-developer-tools)
  - [Node.js and terminal utilities](#nodejs-and-terminal-utilities)
  - [Docker Compose and Buildx](#docker-compose-and-buildx)
  - [.NET and ASP.NET Core](#net-and-aspnet-core)
  - [Map mouse thumb wheel to volume and workspaces (horizontal scroll)](#map-mouse-thumb-wheel-to-volume-and-workspaces-horizontal-scroll)
- [Install Zed and add its launcher](#install-zed-and-add-its-launcher)
- [Install Claude and Codex](#install-claude-and-codex)
- [Set up local dictation with Hex](#set-up-local-dictation-with-hex)

## Set up OpenVPN

Install the OpenVPN integration for NetworkManager. Download a fresh `.ovpn` export from your VPN administrator or portal. Keep the profile private. A self-contained export can include the client certificate and private key.

```fish
sudo pacman -S --needed openvpn networkmanager-openvpn
```

### Import the OpenVPN profile

1. Try `nmcli connection import type openvpn file /path/to/profile.ovpn` with your own export. Use the connection name that `nmcli` prints. Some exports, including Sophos profiles, use `route remote_host`, which NetworkManager's OpenVPN importer cannot represent. Ask your administrator to confirm the route can be omitted for this connection before using the workaround. [OpenVPN route directives](https://openvpn.net/community-docs/community-articles/openvpn-2-7-manual/) · [NetworkManager nmcli commands](https://networkmanager.dev/docs/api/latest/nmcli.html)
2. For a self-contained export, replace `YOUR-EXPORT.ovpn` with the actual filename and run this block from Fish. It uses a private temporary directory and removes the working copy when the import succeeds, fails, or is interrupted. If the export references separate certificate or key files, ask for a NetworkManager-compatible export so their paths remain valid.

   ```fish
   set -l vpn_export (xdg-user-dir DOWNLOAD)'/YOUR-EXPORT.ovpn'
   bash -c '
       set -eu
       umask 077
       work=$(mktemp -d "${XDG_RUNTIME_DIR:-${TMPDIR:-/tmp}}/openvpn-import.XXXXXXXX")
       profile="$work/${work##*/}.ovpn"
       cleanup() {
           rm -f -- "$profile"
           rmdir -- "$work"
       }
       trap cleanup EXIT
       trap "exit 129" HUP
       trap "exit 130" INT
       trap "exit 143" TERM
       sed -E "/^[[:space:]]*route[[:space:]]+remote_host([[:space:]]|$)/s/^/# /" \
           "$1" > "$profile"
       nmcli connection import type openvpn file "$profile"
   ' bash "$vpn_export"
   ```

3. Set the VPN username and connect. Set `vpn_connection` to the name printed by `nmcli`. The workaround gives each imported profile a distinct name so its extracted key files have distinct names. Enter your password and the current code when prompted, using a separate authenticator for a company account.

   ```fish
   set -l vpn_connection 'YOUR_CONNECTION_NAME'
   set -l vpn_user 'YOUR_VPN_USERNAME'
   nmcli connection modify "$vpn_connection" \
       vpn.user-name "$vpn_user" \
       +vpn.data "username=$vpn_user"
   and nmcli --ask connection up "$vpn_connection"
   ```

### Manage the imported key

NetworkManager's OpenVPN importer extracts inline certificates and keys as separate files. Current releases use `~/.local/share/networkmanagement/certificates/nm-openvpn/` by default and honor `XDG_DATA_HOME` or `NM_CERT_PATH`. Older releases can use `~/.cert/nm-openvpn/`. Run `nmcli -g vpn.data connection show 'YOUR_CONNECTION_NAME'` locally to find the actual `ca`, `cert`, and `key` paths. Keep the client private key readable only to its owner. The imported connection needs those files for later sign-ins. [NetworkManager OpenVPN importer](https://github.com/NetworkManager/NetworkManager-openvpn/blob/main/properties/import-export.c) · [Certificate directory selection](https://github.com/NetworkManager/NetworkManager-openvpn/blob/main/shared/nm-utils/nm-vpn-plugin-utils.c)

Keep the original export in private storage or remove it after a successful connection if you can obtain a fresh export. When retiring a connection, record its imported key paths locally, disconnect it, and delete the connection. Remove only the files you confirmed belong exclusively to that retired profile. If an earlier import left a temporary export, remove the exact copy you created after verifying the active profile uses the extracted files. Keep exports, keys, and VPN metadata out of public logs and repositories.

### Configure an approved split tunnel

Use these settings only when the VPN administrator provides a split-tunnel policy that permits local default routing and DNS. Disconnect the profile if it is active. Replace `YOUR_APPROVED_SUBNET/CIDR` with the approved network and use the administrator's DNS settings if the connection needs internal DNS. [NetworkManager route and DNS settings](https://networkmanager.dev/docs/api/latest/nm-settings-nmcli.html)

```fish
set -l vpn_connection 'YOUR_CONNECTION_NAME'
set -l vpn_subnet 'YOUR_APPROVED_SUBNET/CIDR'
nmcli connection modify "$vpn_connection" \
    ipv4.never-default yes \
    ipv4.ignore-auto-routes yes \
    ipv4.ignore-auto-dns yes \
    ipv4.routes "$vpn_subnet" \
    ipv6.never-default yes \
    ipv6.ignore-auto-routes yes \
    ipv6.ignore-auto-dns yes \
    ipv6.routes ''
and nmcli --ask connection up "$vpn_connection"
```

Check that the VPN is active and that route lookups match the approved policy. With the split tunnel above, the approved host should use the VPN interface and the public IP should use your normal network.

```fish
nmcli -f NAME,TYPE,DEVICE connection show --active
ip route get YOUR_APPROVED_HOST_IP
ip route get 1.1.1.1
```

## Connect to Windows with FreeRDP

Install FreeRDP 3.33.1 or a later security-updated build. Connect the VPN first if the Windows host is reachable only through it. Install and start PC/SC only if an approved workflow needs smart cards. [FreeRDP certificate fix](https://github.com/FreeRDP/FreeRDP/security/advisories/GHSA-jq25-3374-4262) · [FreeRDP WebAuthn fix](https://github.com/FreeRDP/FreeRDP/security/advisories/GHSA-52rf-pppx-qm55)

```fish
sudo pacman -Syu --needed freerdp remmina python xdg-utils
sdl-freerdp3 /version
```

### Restore the browser sign-in helper and launcher

For an approved Entra ID login, use the browser helper supplied by your FreeRDP package or administrator. If you already have reviewed local copies of `freerdp-xdg-aad-helper` and `freerdp-aad-handler`, restore them to `~/.local/libexec/freerdp` and restore `~/.local/share/applications/freerdp-aad-handler.desktop`. Make the scripts executable and ensure the desktop file’s `Exec=` points to the absolute path of the restored handler followed by `%u`. Register the handler from your desktop session. [FreeRDP authentication documentation](https://github.com/FreeRDP/FreeRDP/wiki/FAQ#connect-to-azure-virtual-desktop-avd)

```fish
chmod 700 ~/.local/libexec/freerdp/freerdp-{xdg-aad-helper,aad-handler}
xdg-mime default freerdp-aad-handler.desktop x-scheme-handler/ms-appx-web
xdg-mime query default x-scheme-handler/ms-appx-web
```

Test with the approved DNS hostname, account, and a server certificate trusted by your system. `/cert:deny` aborts when verification fails. If the administrator supplies the exact SHA-256 server certificate fingerprint through a separate trusted channel, use `/cert:deny,fingerprint:sha256:YOUR_VERIFIED_SHA256_HEX` in both examples. Use 64 hex digits. Ask the administrator to verify a new fingerprint after certificate rotation. Complete the browser sign-in and let it hand the callback back to FreeRDP. [FreeRDP command-line options](https://github.com/FreeRDP/FreeRDP/wiki/CommandLineInterface)

If you used the earlier trust-on-first-use example, move its cached certificate for this host and port out of FreeRDP's trust store before reconnecting. The default FreeRDP 3 location is `~/.config/freerdp/server/YOUR_WINDOWS_HOST_3389.pem`. Use the actual hostname and port, and check `$XDG_CONFIG_HOME/freerdp/server/` if you set a custom configuration directory. Move only the entry you need to reverify. [FreeRDP certificate store](https://github.com/FreeRDP/FreeRDP/blob/3.33.1/libfreerdp/crypto/certificate_store.c)

```fish
sdl-freerdp3 \
    /v:YOUR_WINDOWS_HOST \
    /u:YOUR_ENTRA_ACCOUNT \
    /sec:aad \
    /azure:auth-helper:$HOME/.local/libexec/freerdp/freerdp-xdg-aad-helper \
    /cert:deny /dynamic-resolution -clipboard
```

For a GNOME shortcut, save this template as `~/.local/share/applications/remote-desktop.desktop`. If you already have `work-rdp.desktop` from an earlier version of this guide, use this template to update that file. Replace the host, account, and helper path and keep `Exec=` on one line. The example opens fullscreen and uses dynamic resolution; on a high-DPI display add your own `/scale-desktop:…` and `/scale-device:…` values.

```ini
[Desktop Entry]
Type=Application
Name=Remote Desktop
Exec=/usr/bin/sdl-freerdp3 /v:YOUR_WINDOWS_HOST /u:YOUR_ENTRA_ACCOUNT /sec:aad /azure:auth-helper:/home/YOUR_USER/.local/libexec/freerdp/freerdp-xdg-aad-helper /cert:deny /dynamic-resolution -clipboard /f
Icon=org.remmina.Remmina
Terminal=false
```

Press **Super** and search for **Remote Desktop** to launch it. To check the file, run `desktop-file-validate ~/.local/share/applications/remote-desktop.desktop` if `desktop-file-utils` is installed.

Enable redirection individually when your administrator approves it and the session needs it. Use `+clipboard` in place of `-clipboard` to allow clipboard sharing. Use `/smartcard` or `/tune:FreeRDP_RedirectWebAuthN:TRUE` only when the remote session needs that device or channel. Local keys used by the browser for initial Entra sign-in can stay local.

### Check Windows drive redirection policy

If an approved shared folder fails to appear, check this registry value inside the remote Windows session. A value of `0x1` indicates administrator policy blocks drive redirection. Ask the Windows administrator for an approved transfer method. [Microsoft drive redirection policy](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-remotedesktopservices#donotallowdriveredirection)

```powershell
reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services" /v fDisableCdm
```

## Install the VPN Remote Desktop tray

**VPN Remote Desktop** puts **Connect VPN** and **Connect RDP** in the GNOME 51 top bar. Its split tunnel routes traffic to the configured Windows desktop. Use the NetworkManager profile above when you need approved access to additional hosts. [VPN Remote Desktop for GNOME](https://github.com/vladimirmoushkov/vpn-rdp-gnome)

1. Download the CachyOS and Arch `x86_64.pkg.tar.zst` asset from v0.5.3 or newer and verify its signed build attestation using the release's instructions. Use the downloaded file’s exact name in the command below. The package includes the extension and Entra browser helper. [CachyOS and Arch package](https://github.com/vladimirmoushkov/vpn-rdp-gnome/releases)

   ```fish
   cd (xdg-user-dir DOWNLOAD)
   sudo pacman -U ./vpn-rdp-gnome-0.5.3-1-x86_64.pkg.tar.zst
   ```

2. Enable the extension from your GNOME desktop terminal. If GNOME has yet to discover it, sign out and back in, then run the commands again. Look for `State: ACTIVE` and the VPN icon in the top bar.

   ```fish
   gnome-extensions enable vpn-rdp-gnome@vladimirmoushkov.github.io
   gnome-extensions info vpn-rdp-gnome@vladimirmoushkov.github.io
   ```

3. Open **VPN Remote Desktop** from the app grid or choose **Preferences** in the tray. In **General**, save the Windows hostname or VPN IP. Enter the registered hostname for Microsoft Entra. Saving both fields can prompt for administrator authorization to add the mapping to `/etc/hosts`. [Host and VPN setup](https://github.com/vladimirmoushkov/vpn-rdp-gnome#connect)
4. In **VPN**, select the original `.ovpn` export and enter your VPN username. The tray imports the profile and sets up the route. Use the NetworkManager prompt for your password and the current code from your separate authenticator. [VPN sign-in options](https://github.com/vladimirmoushkov/vpn-rdp-gnome#connect)
5. In **Remote Desktop**, choose **Classic Windows** or **Microsoft Entra** and set the account and port. Choose **Connect VPN** first. Once the desktop is reachable, choose **Connect RDP** and complete any browser sign-in. The two buttons also let you verify which stage is failing. [RDP connection flow](https://github.com/vladimirmoushkov/vpn-rdp-gnome#connect)

## Install developer tools

### Node.js and terminal utilities

The setup added Node.js, `htop` for process monitoring, and Midnight Commander (`mc`) for terminal file browsing.

```fish
sudo pacman -S --needed nodejs htop mc
node --version
command -v htop mc
```

### Docker Compose and Buildx

Install Docker Engine and both plugins, start the service, and test it. The test downloads a small image. [Docker Engine Linux setup](https://docs.docker.com/engine/install/linux-postinstall/)

```fish
sudo pacman -Syu --needed docker docker-compose docker-buildx
sudo systemctl enable --now docker.service
sudo docker run --rm hello-world
docker compose version
docker buildx version
```

To reproduce the passwordless setup, add your user to the `docker` group. Membership gives root-equivalent control of the host. Sign out and back in, then rerun `docker run --rm hello-world` as your user. [Docker group permissions](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user)

```fish
sudo usermod -aG docker "$USER"
```

### .NET and ASP.NET Core

Install the SDK, ASP.NET Core runtime, and targeting pack. The reference machine reported SDK **10.0.114** and runtime **10.0.14**. [Arch .NET packages](https://archlinux.org/packages/extra/x86_64/dotnet-core/)

```fish
sudo pacman -Syu --needed dotnet-sdk aspnet-runtime aspnet-targeting-pack
dotnet --list-sdks
dotnet --list-runtimes
```

### Map mouse thumb wheel to volume and workspaces (horizontal scroll)

Use Input Remapper to turn a mouse thumb wheel (horizontal scroll) into volume and workspace switching on GNOME Wayland:

- **Thumb wheel alone:** volume down/up (`KEY_VOLUMEDOWN` / `KEY_VOLUMEUP`).
- **Hold Win (`Super`) + thumb wheel:** switch GNOME workspaces left/right with GNOME's normal live slide animation (`<Super>Page_Up` and `<Super>Page_Down`). One workspace switch per wheel tick.
- **Tap Win or use Win shortcuts:** still behave normally, because the `Super` key itself is passed through.

It works at the `evdev`/`uinput` level, so it works on Wayland where `xbindkeys`, `xev` button numbers, and other X11 tools do not. Solaar's thumb-wheel diversion is not a general substitute: `thumb-scroll-mode` and `thumb_wheel_up`/`thumb_wheel_down` rules require HID++ feature `0x2150` (`THUMB_WHEEL`), which is absent on an original MX Master (`4071`) and on generic 2.4 GHz mice. Both of those already emit standard `REL_HWHEEL` scroll events (`EV_REL` code `6`, with `REL_HWHEEL_HI_RES` code `12`).

The `Super` key is held on a keyboard while the thumb wheel is on a mouse — separate Input Remapper injection processes. To connect them, a tiny preset on the keyboard group tracks `KEY_LEFTMETA` (`EV_KEY` code `125`) into Input Remapper's cross-process shared variable `win_held`, and the mouse preset branches on `$win_held` in a macro.

#### Check workspace keybindings

The workspace switching uses GNOME's `switch-to-workspace-left` and `switch-to-workspace-right` bindings. On the reference machine they already include `<Super>Page_Up` and `<Super>Page_Down`.

```fish
gsettings get org.gnome.desktop.wm.keybindings switch-to-workspace-left
gsettings get org.gnome.desktop.wm.keybindings switch-to-workspace-right
```

If `<Super>Page_Up` or `<Super>Page_Down` is not in those arrays, add them before testing:

```fish
gsettings set org.gnome.desktop.wm.keybindings switch-to-workspace-left "['<Super>Page_Up']"
gsettings set org.gnome.desktop.wm.keybindings switch-to-workspace-right "['<Super>Page_Down']"
```

#### Install Input Remapper

Input Remapper is in the AUR (`input-remapper`), not the official Arch/CachyOS repositories. Install it with the CachyOS Package Installer (with AUR enabled), an AUR helper, or directly with `makepkg`. These commands build it from the AUR checkout, enable the background service, and reload udev rules.

```fish
sudo pacman -S --needed git base-devel
set -l ir_build (mktemp -d)
git clone https://aur.archlinux.org/input-remapper.git "$ir_build/input-remapper"
and cd "$ir_build/input-remapper"
and makepkg -si
cd ~
sudo systemctl enable --now input-remapper.service
sudo udevadm control --reload-rules
sudo udevadm trigger
input-remapper-control --command autoload
```

Running the daemon alone does not inject any preset. A preset only runs after `autoload` (at login, on hotplug, or when called manually), when its group state is `RUNNING`. If you restart `input-remapper.service` manually, always run `input-remapper-control --command autoload` afterwards — a plain `systemctl restart` leaves presets in `UNKNOWN` state.

#### Find the thumb-wheel mouse and the keyboard

Do not assume the node from `/proc/bus/input/devices` order — a PC can have several paired mice or receivers (for example a `Logitech MX Master` and an active `2.4G Wireless Device` mouse), and only one reports the thumb wheel you use. While Input Remapper is injecting, it grabs the physical device exclusively, so other readers see nothing from it. The script below briefly stops the service, counts only horizontal-wheel (`REL_HWHEEL`) events for 6 seconds, and restarts it.

Run this block and scroll **only the thumb wheel** left and right while it listens:

```fish
sudo python3 -c '
import evdev, select, subprocess, time
from collections import Counter
subprocess.run(["systemctl", "stop", "input-remapper.service"], check=False)
try:
    devs = {}
    for p in evdev.list_devices():
        d = evdev.InputDevice(p)
        if 6 in d.capabilities(absinfo=False).get(2, []):
            devs[d.fileno()] = d
    print("Scroll ONLY the thumb wheel now (6 seconds)...", flush=True)
    counts = Counter()
    end = time.monotonic() + 6
    while time.monotonic() < end:
        ready, _, _ = select.select(list(devs), [], [], max(0, end - time.monotonic()))
        for fd in ready:
            for e in devs[fd].read():
                if e.type == 2 and e.code == 6 and e.value != 0:
                    counts[(devs[fd].path, devs[fd].name)] += 1
finally:
    subprocess.run(["systemctl", "start", "input-remapper.service"], check=False)
for (path, name), n in counts.most_common():
    print(f"{path} | {name} | REL_HWHEEL events: {n}")
'
```

Pick the `/dev/input/eventN` path with the clear `REL_HWHEEL` count from your thumb wheel (for example `/dev/input/event8`).

Next, list keyboard nodes that report `KEY_A` (code `30`) and `KEY_LEFTMETA` (code `125`), and pick the path for the keyboard you type on (for example `Logitech K800`):

```fish
sudo python3 -c '
import evdev
for p in sorted(evdev.list_devices()):
    d = evdev.InputDevice(p)
    caps = d.capabilities(absinfo=False).get(1, [])
    if 30 in caps and 125 in caps:
        print(d.path, "|", d.name, "|", d.uniq)
'
```

#### Create and autoload the presets

Replace the two arguments at the bottom with your **mouse thumb-wheel event path** and **keyboard event path** (in that order), and run the block. The script computes `origin_hash` with Input Remapper's own helper and resolves each device group with Input Remapper's group discovery, so no event numbers are hardcoded inside the mappings. It also preserves any other autoloaded presets and returns config-file ownership to your user.

Every mapping stores `origin_hash`. Input Remapper keys event callbacks by `(type, code, origin_hash)`, so omitting `origin_hash` causes the mappings never to fire.

```fish
sudo python3 -c '
import json, os, pwd, shutil, subprocess, sys, time
import evdev
from inputremapper import groups as groups_mod
from inputremapper.configs.paths import PathUtils
from inputremapper.utils import get_device_hash

mouse_path, kb_path = sys.argv[1], sys.argv[2]
user = os.environ.get("SUDO_USER") or pwd.getpwuid(1000).pw_name
home = pwd.getpwnam(user).pw_dir
config_dir = os.path.join(home, ".config", "input-remapper-2")
config_file = os.path.join(config_dir, "config.json")
presets_root = os.path.join(config_dir, "presets")

def hash_for(path):
    d = evdev.InputDevice(path)
    h = get_device_hash(d)
    d.close()
    return h

def group_for(path):
    g = groups_mod.groups.find(path=path)
    if g is None:
        raise SystemExit("No input-remapper group contains " + path)
    return g

groups_mod.groups.refresh()
mouse_group = group_for(mouse_path)
kb_group = group_for(kb_path)
ms_hash = hash_for(mouse_path)
kb_hash = hash_for(kb_path)

def hwheel(threshold, then_macro, else_key):
    return {
        "input_combination": [{"type": 2, "code": 6, "origin_hash": ms_hash, "analog_threshold": threshold}],
        "target_uinput": "keyboard",
        "output_symbol": f"if_eq($win_held, 1, {then_macro}, {else_key})",
        "release_timeout": 0.004,
        "rel_rate": 500,
        "macro_key_sleep_ms": 0,
    }

def hstop(threshold):
    return {
        "input_combination": [{"type": 2, "code": 12, "origin_hash": ms_hash, "analog_threshold": threshold}],
        "target_uinput": "keyboard",
        "output_symbol": "disable",
    }

mouse_preset = [
    hwheel(-1, "key(KEY_PAGEUP)", "key(KEY_VOLUMEUP)"),
    hwheel(1, "key(KEY_PAGEDOWN)", "key(KEY_VOLUMEDOWN)"),
    hstop(1),
    hstop(-1),
]

# Read/write JSON helper that keeps all ownership with the invoking user
def load_json(path, fallback):
    if os.path.exists(path):
        with open(path) as f:
            return json.load(f)
    return fallback

def save_json(path, data):
    os.makedirs(os.path.dirname(path), exist_ok=True)
    with open(path, "w") as f:
        json.dump(data, f, indent=4)
        f.write("\n")
    for root, dirs, files in os.walk(presets_root):
        shutil.chown(root, user=user, group=user)
        for name in dirs + files:
            shutil.chown(os.path.join(root, name), user=user, group=user)
    shutil.chown(config_dir, user=user, group=user)

save_json(os.path.join(presets_root, PathUtils.sanitize_path_component(mouse_group.name), "thumb-volume.json"), mouse_preset)

kb_preset_dir = os.path.join(presets_root, PathUtils.sanitize_path_component(kb_group.name))
kb_preset_path = os.path.join(kb_preset_dir, "win-track.json")
kb_preset = load_json(kb_preset_path, [])
kb_preset = [m for m in kb_preset if m.get("input_combination", [{}])[0].get("origin_hash") != kb_hash]
kb_preset.append({
    "input_combination": [{"type": 1, "code": 125, "origin_hash": kb_hash}],
    "target_uinput": "keyboard",
    "output_symbol": "key_down(KEY_LEFTMETA).set(win_held, 1).hold().key_up(KEY_LEFTMETA).set(win_held, 0)",
    "macro_key_sleep_ms": 0,
})
save_json(kb_preset_path, kb_preset)

cfg = load_json(config_file, {})
cfg["version"] = "2.2.1"
autoload = cfg.setdefault("autoload", {})
autoload[mouse_group.key] = "thumb-volume"
autoload[kb_group.key] = "win-track"
os.makedirs(config_dir, exist_ok=True)
with open(config_file, "w") as f:
    json.dump(cfg, f, indent=4)
    f.write("\n")
shutil.chown(config_file, user=user, group=user)
shutil.chown(config_dir, user=user, group=user)

subprocess.run(["systemctl", "enable", "--now", "input-remapper.service"], check=True)
subprocess.run(["systemctl", "restart", "input-remapper.service"], check=True)
subprocess.run(["runuser", "-u", user, "--", "input-remapper-control", "--command", "autoload"], check=True)
time.sleep(2)
for key in (mouse_group.key, kb_group.key):
    state = subprocess.run([
        "gdbus", "call", "--system", "--dest", "inputremapper.Control",
        "--object-path", "/inputremapper/Control",
        "--method", "inputremapper.Control.get_state", key,
    ], capture_output=True, text=True)
    print(key, "->", state.stdout.strip(), state.stderr.strip())
' /dev/input/event8 /dev/input/event17
```

Both groups should report `('RUNNING',)`. If a group says `('UNKNOWN',)`, run `input-remapper-control --command autoload` again. To add a second keyboard, rerun the same block with the same mouse path and the other keyboard's event path — `win-track.json` keeps mappings from different keyboard groups separate and merges repeat runs for the same group.

Two `input-remapper-control` gotchas: plain `autoload` works without sudo, but passing `--device "<name>"` as a regular user can fail with `Did not find any input device` because it enumerates `/dev/input` locally. Use `autoload` without `--device`, or run `input-remapper-control` with `sudo`.

#### Tune, verify, back up, and reuse

Test in order:

1. Tap **Win** alone — Activities Overview should open and close as usual.
2. Scroll the thumb wheel without modifiers — volume should change (`wpctl get-volume @DEFAULT_AUDIO_SINK@` confirms the level), and pages must not scroll horizontally.
3. Hold **Win** and scroll the thumb wheel — GNOME should slide left and right through workspaces. Release Win and scroll again to confirm volume control returns immediately.

The mappings survive reboots and replugging: they key off the group name and `origin_hash` (derived from device capabilities and name), not `/dev/input/eventN` numbers. At login `/etc/xdg/autostart/input-remapper-autoload.desktop` runs `autoload`, and udev rules reapply it on hotplug.

Generated files live under `~/.config/input-remapper-2/`:

- `config.json` — maps group keys to `thumb-volume` and `win-track` under `autoload`.
- `presets/<mouse group>/thumb-volume.json` — conditional volume/workspace mappings plus two disabled hi-res mappings.
- `presets/<keyboard group>/win-track.json` — the `KEY_LEFTMETA` tracker macro. It presses `Super` immediately on key-down, records `win_held = 1`, waits on `hold()` until release, then releases `Super` and sets `win_held = 0`. Input Remapper also releases tracked pressed keys in `reset()` if injection stops mid-hold.

To tweak, edit the JSON and run `input-remapper-control --command autoload`, or edit in the Input Remapper GUI for those groups and presets and click **Apply**:

- **Swap workspace direction:** swap `key(KEY_PAGEUP)` and `key(KEY_PAGEDOWN)` in the two mouse `then` branches.
- **Swap volume direction:** swap `key(KEY_VOLUMEUP)` and `key(KEY_VOLUMEDOWN)` in the two mouse `else` arguments.
- **Bigger volume steps:** use `key(KEY_VOLUMEUP)` replaced by `repeat(2, key(KEY_VOLUMEUP))` (and `KEY_VOLUMEDOWN`) inside the `else` branch, keeping `macro_key_sleep_ms: 0`.
- **Volume-only (no Win switching):** set the mouse `output_symbol` back to `key(KEY_VOLUMEUP)` / `key(KEY_VOLUMEDOWN)` and remove the `win-track` entries from `config.json` `autoload`, then run `autoload`.
- **Back up or copy to another install:**

  ```fish
  tar -czf ~/input-remapper-backup.tar.gz -C ~/.config input-remapper-2
  ```

  Extract into `~/.config` on the target machine, install Input Remapper, enable `input-remapper.service`, and run `input-remapper-control --command autoload`. If a mouse or keyboard model differs on that machine (or its capabilities differ), `origin_hash` differs — rerun the find and preset scripts above for that hardware.

## Install Zed and add its launcher

Run the official installer as your normal user. It installs the editor and creates the FreeDesktop launcher at `~/.local/share/applications/dev.zed.Zed.desktop`. [Zed installation](https://zed.dev/docs/installation) · [Zed launcher setup](https://zed.dev/docs/linux)

```fish
curl -f https://zed.dev/install.sh | sh
```

### Open Zed from GNOME

Press **Super**, search for **Zed**, and open it. To pin it, right-click **Zed** and choose **Pin to Dash** (**Добавяне в „Любими“**). If search has trouble finding it, check that the installed file points to the executable and PNG icon in `~/.local/zed.app`. The launcher uses absolute paths, so GNOME can open Zed before you add it to Fish’s `PATH`. [GNOME application launcher](https://help.gnome.org/gnome-help/shell-apps-open.html)

```fish
rg '^(Name|TryExec|Exec|Icon)=' ~/.local/share/applications/dev.zed.Zed.desktop
```

### Run Zed from Fish

Add the installer’s bin directory to your Fish path if you want the `zed` command in the terminal.

```fish
fish_add_path -U ~/.local/bin
zed --version
```

### Put a shortcut on the desktop

Install and enable **Desktop Icons NG (DING)** if you want an icon on the wallpaper. Then copy the existing launcher into the desktop directory. `xdg-user-dir` handles localized paths such as `~/Плот`. Right-click the copied icon and choose **Allow Launching**. [Desktop Icons NG for GNOME](https://extensions.gnome.org/extension/2087/desktop-icons-ng-ding/)

```fish
set -l zed_desktop (xdg-user-dir DESKTOP)
install -m 755 ~/.local/share/applications/dev.zed.Zed.desktop "$zed_desktop/Zed.desktop"
```

## Install Claude and Codex

### Claude Code in the terminal

Install the `claude-code` package from the CachyOS repository. Verify the binary, open a project directory, then run `claude` and sign in when prompted. [Claude Code setup](https://code.claude.com/docs/en/setup)

```fish
sudo pacman -Syu --needed claude-code
claude --version
```

### Claude Desktop with Extra

In **CachyOS Package Installer**, enable AUR support and install `claude-desktop-extra`. This is the community package of Claude Desktop with the Linux **Settings → Extra** features. Press **Super**, search for **Claude**, and open it. The installed launcher already uses `claude-desktop`. [Claude Desktop Extra installation](https://github.com/patrickjaja/claude-desktop-extra#quick-install)

```fish
pacman -Q claude-desktop-extra
```

### ChatGPT Desktop and Codex

The CachyOS package used here is `chatgpt-desktop-bin`. Install it, then open **ChatGPT** in GNOME and sign in to use Codex. The package also ships a Codex binary at `/usr/lib/chatgpt/resources/codex`. For a separate terminal installation that provides `codex` on your regular shell path, use the official Codex CLI installation instructions. [CachyOS desktop package](https://dashboard.cachyos.org/package/cachyos/x86_64/chatgpt-desktop-bin) · [ChatGPT on Linux](https://learn.chatgpt.com/docs/linux/linux-app) · [Codex CLI](https://learn.chatgpt.com/docs/codex/cli)

```fish
sudo pacman -Syu --needed chatgpt-desktop-bin
pacman -Q chatgpt-desktop-bin
/usr/lib/chatgpt/resources/codex --version
```

## Set up local dictation with Hex

Install Hex from the AUR and add `wl-clipboard` for GNOME Wayland. The `hex-bin` package lists it as optional, so installing Hex alone can leave `wl-copy` missing. Use your AUR helper or install `hex-bin` through CachyOS Package Installer with AUR support. [Hex Linux installation](https://github.com/anomalyco/hex/blob/v3.7.0/docs/linux.md#aur) · [Wayland paste requirements](https://github.com/anomalyco/hex/blob/v3.7.0/docs/linux.md#native-wayland-requirements)

```fish
sudo pacman -S --needed wl-clipboard
and yay -S hex-bin
and command -v wl-copy wl-paste
```

Open **Hex** in GNOME, download a speech model, and choose your language. For Bulgarian, select **Whisper Large v3 Turbo** and **Bulgarian**. Focus a blank document in GNOME Text Editor, hold the dictation shortcut, speak a short sentence, and release it. New GNOME setups use **Ctrl+Alt+Space** by default. Check **General** in Hex for your assigned shortcut. Approve GNOME’s keyboard-control request when Hex first pastes. [Hex shortcuts on GNOME](https://github.com/anomalyco/hex/blob/v3.7.0/docs/linux.md#shortcuts)

If the recording animation moves but no text appears, check **History** in Hex and run `command -v wl-copy`. In testing with Hex 3.7.0, recording and transcription completed while the paste failed with `wl-copy is not installed`. After installing `wl-clipboard`, the next dictation appeared in History and Hex reported sending the paste. Some models show the final text only after you stop recording.

If dictation works in Text Editor and you need it in a terminal that accepts **Ctrl+Shift+V**, enable **Labs → Terminal paste shortcut** in Hex and assign a separate dictation key. For Ptyxis with custom shortcuts, check its configured paste key in the [keyboard shortcuts guide](keyboard-shortcuts/README.md). [Hex clipboard and terminal paste](https://github.com/anomalyco/hex/blob/v3.7.0/docs/linux.md#L651-L658)


## Using these guides

1. Start with the common setup above for workstation-wide tools, then open the matching station folder for hardware-specific steps.
2. Prefer the small, standalone sections over bulk-running an entire page. Commands are grouped so each feature can be installed and tested on its own.
3. After changing services, udev rules, or input devices, run the verification commands in that section to confirm the active state — a running daemon alone does not always mean the configuration was applied.
