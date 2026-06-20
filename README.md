# dotfiles

Mes fichiers de configuration, synchronisés entre mes différents appareils via ce dépôt.

## Principe

Le dépôt contient les configs « source de vérité ». Sur chaque machine, les
applications pointent vers ces fichiers via des **liens symboliques** (symlinks).
Ainsi, modifier un fichier (que ce soit dans le dépôt ou dans l'app) modifie le
même fichier : il suffit de `git pull` / `git push` pour synchroniser.

> Les symlinks ne sont créés qu'une fois par machine (voir « Installation »).

## Contenu

| Dossier | Application | Cible du symlink |
|---|---|---|
| `zed/` | [Zed](https://zed.dev) | `settings.json`, `AGENTS.md` → `%APPDATA%\Zed\` |
| `claude/` | [Claude Code](https://claude.com/claude-code) | `commands/` → `~\.claude\commands` |

### `claude/`

Configuration partageable de Claude Code uniquement. **Aucune donnée sensible**
(credentials, sessions, historique) n'est versionnée — voir `claude/.gitignore`.

- `commands/` — commandes slash personnalisées (ex. `/commitmsg`).

## Installation (Windows)

Les symlinks nécessitent un **PowerShell en administrateur**.

```powershell
# Zed
New-Item -ItemType SymbolicLink -Path "$env:APPDATA\Zed\settings.json" -Target "$env:USERPROFILE\Documents\dotfiles\zed\settings.json"
New-Item -ItemType SymbolicLink -Path "$env:APPDATA\Zed\AGENTS.md"     -Target "$env:USERPROFILE\Documents\dotfiles\zed\AGENTS.md"

# Claude Code
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\commands" -Target "$env:USERPROFILE\Documents\dotfiles\claude\commands"
```
