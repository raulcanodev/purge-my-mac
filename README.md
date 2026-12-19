![purge-my-mac — Spring cleaning for your macOS development environment](./purge-my-mac.png)

# purge-my-mac

A little spring cleaning for your macOS development environment. Reclaim space from Docker, package managers, Xcode, VS Code, and more with clear, animated output and zero dependencies.

## Install

Copy and paste this into Terminal:

```bash
curl -fsSL https://raw.githubusercontent.com/raulcanodev/purge-my-mac/main/install.sh | bash
```

Then run:

```bash
purge-my-mac
```

![purge-my-mac in action](./purgue-my-mac.gif)

It starts with a **read-only report** of where your disk went, in plain language. Nothing needs to be configured: it measures your whole home folder, follows the heaviest folders down to what actually takes the space, and explains what each one is.

```
📊  Where your space goes · home folder 261 GB
    111.0 GB  ~/Developer · 14 repo copies inside, 8 with no pending work
       55.0 GB  dopost-monorepo/.claude/worktrees · repo copies made by coding agents
     78.0 GB  ~/Library · app data, caches and containers
       30.0 GB  Containers/com.docker.docker · Docker's virtual disk
     48.0 GB  ~/RAWRAUL/PROJECTS/SALESCALING · 6 repo copies inside, 4 with no pending work
    159.0 GB  outside your home folder · apps, system, Spotlight index · --deep breaks it down

🟢  Safe to delete · 14.2 GB          caches that rebuild themselves
🟡  Worth reviewing · 38.0 GB         repo copies with no pending work, idle node_modules, Spotlight
🔴  Yours · never deleted             uncommitted work, files over 1 GB, Docker volumes
```

Nothing is deleted until you run `purge-my-mac clean`.

## Usage

```bash
purge-my-mac                  # read-only report (default)
purge-my-mac --deep           # also measure the Spotlight index and system folders (asks for your password)
purge-my-mac clean            # remove caches, then ask before each repo copy or project folder
purge-my-mac clean --deep     # also offer to rebuild an oversized Spotlight index
purge-my-mac clean --dry-run  # preview the cleanup without deleting or asking anything
purge-my-mac --path /Volumes/Drive  # also search a folder outside your home (repeatable)
purge-my-mac --days 60        # call a project idle after 60 days instead of 30
purge-my-mac --help           # show all options
```

Git repos and worktrees are found anywhere in your home folder, whatever the folders are called. App data, tool stores and media libraries (`~/Library`, `~/.npm`, `~/.cache`, Photos…) are skipped while looking for projects, but still counted in the map. To include folders outside your home, such as an external drive, use `--path` or list them one per line in `~/.config/purge-my-mac/paths`.

The first run reads every file in your home folder once, which can take a few minutes on a full disk. If macOS asks whether Terminal may access Desktop, Documents or Downloads, allow it, or give Terminal Full Disk Access once in System Settings → Privacy & Security.

## What the report checks

| Finding | How it is judged | What `clean` does |
| --- | --- | --- |
| Tool caches (see below) | Always regenerable | Removes them without asking |
| Git worktrees (extra repo copies, often left by coding agents) | No uncommitted changes, not locked, not a detached commit that would be lost | Asks, then runs `git worktree remove` (never `--force`). Unpushed commits stay on their branch. Ignored files such as `.env` are lost and the prompt says so |
| Worktrees with uncommitted work | Shown as yours | Never removed; only their `node_modules` and builds are offered |
| `node_modules`, `.next`, `.turbo`, `.nuxt`, `.svelte-kit`, `.parcel-cache` | Project has no commits and no file changes in the last 30 days | Asks per project, deletes only those folders |
| Spotlight index (`--deep`) | Larger than 10 GB (normally a few GB) | Asks, then runs `sudo mdutil -E` to rebuild it. Your files are not touched |
| Files over 1 GB anywhere in your home folder (outside app data) | Shown as yours | Never deleted |
| Big known folders: Docker's disk, iOS simulators, device support files, iPhone backups, AI models, browser profiles… | Named in the map | Never deleted; the map says what is safe to remove and how |
| Docker volumes, Trash, Time Machine local snapshots | Shown for context | Never deleted |

When asked about several items you can answer `a` to accept the rest of the group or `q` to skip it. Close editors, dev servers and agents that use those folders first.

Sizes are measured with `du`. pnpm hard links can make dependency folders look larger than the space they really free; the before/after free space at the end of `clean` is the real number.

## Caches it cleans

Regenerable caches and unused resources are removed automatically. History and workspace state always require explicit confirmation.

| Tool | Cleaned automatically | With confirmation | Preserved |
| --- | --- | --- | --- |
| Docker | Build cache and unused images | — | Containers, volumes, and images attached to containers |
| pnpm | Store and Library caches | — | Configuration and project files |
| npm / npx | npm cache, npx temporary files, and logs | — | Global packages, configuration, and project files |
| Yarn | Yarn and Library caches | — | Global installs, configuration, and project files |
| Homebrew | Old versions and cached downloads | — | Current formulae and casks |
| pip | Download and wheel caches | — | Environments and installed packages |
| TypeScript | Library cache | — | Projects and configuration |
| Cypress | Downloaded binary cache | — | Projects and configuration |
| Playwright | Downloaded browser caches | — | Projects and configuration |
| Electron | Download cache | — | Installed applications and projects |
| CocoaPods | Library cache | — | Pods installed inside projects |
| Xcode | `DerivedData` | — | Projects, archives, simulators, and settings |
| VS Code | Cache, GPU cache, logs, crash data, and Service Worker cache | Chat and workspace state in `workspaceStorage` | Settings, keybindings, extensions, and the shared global state database |
| Cursor | Cache, GPU cache, logs, crash data, and Service Worker cache | Chat databases, workspace state, and agent transcripts | Settings, keybindings, and extensions |
| Codex | `~/.codex/.tmp` and `~/.codex/cache` | All local chat/session history in `~/.codex/sessions` and `~/.codex/archived_sessions` | Plugins, logs, configuration, authentication, attachments, generated images, skills, and Application Support |

Xcode, VS Code, Cursor, and Codex are stopped with `pkill` before their files are cleaned. The script sends `TERM` first and falls back to `KILL` only when a process does not stop. If it still cannot stop, that cleanup is skipped.

Run `purge-my-mac` from Terminal, not from inside Codex or another app it may stop.

Failures do not hide successful work: the failing step and its last output are shown immediately, along with the space reclaimed so far. A final warning summary lists every failed step and the total space still recovered. `clean --dry-run` never prompts, stops applications, or removes files.

If `CODEX_HOME` is set, it is used instead of `~/.codex`. ChatGPT Atlas browser data is not managed because it may contain history, cookies, settings, and site storage—not just cache.

## Update or uninstall

Run the installation command again to update. To uninstall:

```bash
rm ~/.local/bin/purge-my-mac
```

## Compatibility and safety

- Built for macOS and compatible with the system Bash.
- The default report is read-only.
- Automatically removes only regenerable caches and unused Docker resources.
- Requires explicit confirmation before removing a worktree, project dependencies, the Spotlight index, chat history, Codex sessions, or workspace state.
- Never deletes uncommitted work, large files, or Docker volumes.
- Keeps going when a tool fails and displays the error instead of hiding it.
- Respects [`NO_COLOR`](https://no-color.org/) and disables animations when output is redirected.

The reported savings compare free disk space before and after the run. Other processes may slightly affect the result.

## Development

```bash
bash -n purge-my-mac install.sh
./purge-my-mac --no-color
./purge-my-mac clean --dry-run --no-color
```

`PURGE_MY_MAC_ANY_OS=1` lets the script run on Linux for testing.

MIT
