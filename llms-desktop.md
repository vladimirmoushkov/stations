# LLM desktop clients

Install desktop and terminal AI clients on a workstation. For local model serving on the PX13, see [PX13 local LLM capabilities](assus_px13/LOCAL-LLM.md). For the shared workstation base, see [common workstation setup](README.md#work-access-and-desktop-setup).

- [Install OpenCode Desktop or CLI](#install-opencode-desktop-or-cli)
- [Install Claude and Codex](#install-claude-and-codex)
  - [Claude Code in the terminal](#claude-code-in-the-terminal)
  - [Claude Desktop with Extra](#claude-desktop-with-extra)
  - [ChatGPT Desktop and Codex](#chatgpt-desktop-and-codex)

## Install OpenCode Desktop or CLI

Install OpenCode **2.x** from the CachyOS repository, which provides the `opencode` CLI and the `opencode-desktop` desktop app. Official downloads are also available. Desktop and CLI share your global configuration at `~/.config/opencode/`. [OpenCode downloads](https://opencode.ai/docs/) · [OpenCode CLI](https://opencode.ai/docs/cli/)

```fish
sudo pacman -Syu --needed opencode opencode-desktop
opencode --version
```

Press **Super** and search for **OpenCode** to launch the desktop app. If a desktop package does not provide a global `opencode` command, the bundled CLI is shipped as `/usr/share/opencode/opencode-cli`; run it with `--standalone` before the subcommand.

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
