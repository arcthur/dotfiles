# Keybindings Cheatsheet

## Zsh (z4m)

### Directory Navigation
| Key | Action |
|-----|--------|
| `M-h` | cd back |
| `M-l` | cd forward |
| `M-k` | cd up (parent) |
| `M-j` | cd history (fzf) |
| `Shift+←/→` | cd back/forward |
| `Shift+↑/↓` | cd up/subdirectory |

### Word Movement
| Key | Action |
|-----|--------|
| `M-b` / `M-←` | Backward word |
| `M-f` / `M-→` | Forward word |
| `C-←` / `C-→` | Backward/forward word |
| `C-M-←` / `C-M-→` | Backward/forward zword |

### Deletion
| Key | Action |
|-----|--------|
| `M-Backspace` | Kill word backward |
| `C-w` | Kill word backward |
| `M-d` / `C-Delete` | Kill word forward |
| `C-M-w` | Kill zword backward |
| `C-M-d` | Kill zword forward |
| `C-u` | Kill to line start |
| `M-u` | Kill to line end |
| `M-i` | Kill whole line |

### History & Completion
| Key | Action |
|-----|--------|
| `↑` / `↓` | History (prefix match) |
| `C-↑` / `C-↓` | Global history |
| `C-r` | Fuzzy history (atuin/fzf) |
| `Tab` | Fuzzy completion |
| `C-Space` | Expand alias/glob |

### Editing
| Key | Action |
|-----|--------|
| `M-e` | Edit in $EDITOR |
| `C-M-h` | Show command help |
| `C-/` / `Shift+Tab` | Undo |
| `M-/` | Redo |
| `C-z` | Toggle fg/bg |
| `C-d` | Exit / delete char |

---

## FZF (inside widgets)
| Key | Action |
|-----|--------|
| `C-u` / `C-d` | Preview scroll |
| `Tab` | Select multiple |
| `Enter` | Confirm |
| `Escape` | Cancel |
