# Zed configuration

Linked as a whole directory to `~/.config/zed` by
`setup_scripts/macos/3.create_symlinks.sh`.

| File | Purpose |
| -- | -- |
| `settings.json` | Settings; each one has a comment saying what it does |
| `keymap.json` | Key bindings: LazyVim's defaults, with space as the leader key |
| `prompts/` | Zed's prompt library, a local database; ignored by git |

The rest of this file records how the VS Code configuration in
`symlinks_to/vscode/` was carried over: what moved where, what needs no
setting in Zed, and what Zed cannot do. `settings.json` itself only describes
the settings it holds.

Defaults were checked against Zed's default settings (`zed: open default
settings`) on 2026-12-10; a setting equal to its default is left out of
`settings.json`. Entries marked (unverified) were written from memory.

## Extensions

Zed installs the extensions listed under `auto_install_extensions` on
start-up. `html` is installed by default and needs no entry.

| VS Code extension | In Zed |
| -- | -- |
| built-in Monokai theme | `zedokai` |
| `pkief.material-icon-theme` | `material-icon-theme` |
| `tamasfe.even-better-toml` | `toml` |
| `mechatroner.rainbow-csv` | `rainbow-csv` |
| `davidanson.vscode-markdownlint` | `markdownlint` |
| `docker.docker`, `ms-azuretools.vscode-docker` | `dockerfile`, `docker-compose` |
| `ms-ossdata.vscode-pgsql` | `sql` (syntax only, not a database client) |
| `streetsidesoftware.code-spell-checker` | `cspell`; see "Spell checking" below |
| `anthropic.claude-code` | `agent_servers` in `settings.json` |
| `vscodevim.vim` | built in: `vim_mode` |
| `charliermarsh.ruff`, `ms-python.python`, `ms-python.vscode-pylance`, `debugpy` | built in |
| `redhat.vscode-yaml`, `zainchen.json`, `path-intellisense` | built in |
| `usernamehw.errorlens` | built in: `diagnostics.inline` |
| `yzhang.markdown-all-in-one` | built in, partly |
| `ms-vscode-remote.*` | built in: Zed has its own SSH and dev container remoting |
| `ms-toolsai.jupyter*` | none: Zed has a REPL but no notebook editor |
| `ms-toolsai.datawrangler`, `mhutchie.git-graph`, `ms-vscode.live-server` | none |
| `njpwerner.autodocstring`, `ms-vscode-python-envs`, `openai.chatgpt` | none |

## Spell checking

The Zed CSpell extension has no settings in `settings.json`. It reads the
global cspell configuration, `symlinks_to/.config/cspell/cspell.json`, which
holds the language and the word lists. VS Code keeps the same values in its
own `cSpell.*` settings; both read the same word list files.

## VS Code settings that need nothing in Zed

| VS Code setting | Why |
| -- | -- |
| `editor.fontLigatures` false | FiraMono has no ligatures |
| `workbench.tree.enableStickyScroll` | `project_panel.sticky_scroll` is on by default |
| `workbench.editor.highlightModifiedTabs` | unsaved tabs show a dot |
| `git.untrackedChanges` "separate" | `git_panel.group_by` is "status" by default |
| `editor.tabSize` 4, `files.insertFinalNewline` | the defaults: `tab_size` 4, `ensure_final_newline_on_save` true |
| `editor.inlineSuggest.enabled` | `show_edit_predictions` is on by default |
| `terminal.integrated.fontFamily`, `.cursorStyle` block | the terminal follows the editor font; its cursor is a block by default |
| `security.workspace.trust.*` | `session.trust_all_worktrees` is false by default |
| `python.analysis.typeCheckingMode` "standard" | Zed runs basedpyright in standard mode by default |
| `[python] editor.defaultFormatter` ruff | ruff is the default formatter |
| `python.analysis.autoImportCompletions` | on by default |
| `python.analysis.inlayHints.callArgumentNames` | on by default in basedpyright (unverified) |
| `cSpell.import` of the en-GB dictionary | cspell ships one |
| format on save (off in VS Code) | `format_on_save` is off by default |
| error marks in the scrollbar | `scrollbar.diagnostics` is "all" by default |

## VS Code settings with no Zed counterpart

| VS Code setting | Why |
| -- | -- |
| `workbench.colorCustomizations` status bar colours, `vim.statusBarColorControl` | Zed cannot recolour the status bar per vim mode |
| `material-icon-theme.opacity`, `.saturation`, `.folders.theme` | not in the Zed extension |
| `workbench.activityBar.location` | Zed has no activity bar; panels are docked to a side |
| `workbench.editor.showTabIndex`, `workbench.startupEditor`, `workbench.editor.useModal` | no such setting found |
| `explorer.expandSingleFolderWorkspaces` | no such setting found |
| `editor.glyphMargin` | Zed's gutter has no separate glyph margin |
| `editor.quickSuggestions` | completions cannot be switched per comments / strings |
| `editor.detectIndentation` | no such setting found |
| `diffEditor.ignoreTrimWhitespace`, `search.showLineNumbers` | no such setting found |
| `[csv] editor.inlayHints.maximumLength` | no such setting found |
| `python.analysis.completeFunctionParens` | Pylance only |
| `pylint.args` | no pylint in Zed; ruff covers linting |
| `python.terminal.activateEnvInCurrentTerminal` | covered by `terminal.detect_venv` |
| `notebook.*`, `jupyter.*`, `dataWrangler.*`, `interactiveWindow.*` | Zed has a REPL but no notebook editor |
| `terminal.integrated.tabs.enabled` | Zed terminals are always tabs |
| `terminal.integrated.customGlyphs`, `.stickyScroll.enabled`, `.suggest.enabled`, `.commandsToSkipShell` | no such setting found |
| `terminal.integrated.profiles.windows` | Windows only |
| `github.copilot.nextEditSuggestions.enabled` | deliberately not carried over; Zed's own model is used |
| `chat.viewSessions.orientation` | Copilot chat |
| `docker.extension.enableComposeLanguageServer` | Docker extension |
| `extensions.experimental.affinity` | VS Code extension host |

## Vim settings not carried over yet

| VS Code setting | In Zed |
| -- | -- |
| `vim.highlightedyank.enable` | on by default: `vim.highlight_on_yank_duration` is 200 ms |
| `vim.hlsearch`, `vim.incsearch`, `vim.surround` | built into vim mode (unverified) |
| `vim.smartRelativeLine` | close: `vim.toggle_relative_line_numbers`, off by default |
| `vim.camelCaseMotion.enable` | no such setting found |
| `vim.easymotion` | not built in |
| `space f g`, `space f s`, `ctrl-n` for `:nohl` | not bound; add to `keymap.json` when needed |
