# Nvim Mach 2 On Diet

[Terminal of the 90is](terminal-of-the-90is.md)

Neovim configuration focusing on quick file viewing, code inspection and editing

Started one day off [Truly the Ultimate Neovim Config Nvim Mach 2](https://github.com/ChristianChiarulli/nvim)

## Install

### Install dependencies

On Mac:
```
brew install neovim ranger fzf ripgrep bat the_silver_searcher lazygit yazi
```

### Clone this config

```
git clone https://github.com/philippkastws/nvim.git ~/.config/nvim
```

### First run

First run will install plugins, needs a restart after that.

### Squiggly underlines inside tmux

Errors and warnings get a squiggly underline, red for errors and orange for warnings (set in `init.vim`). Directly in iTerm 2 this works without further setup.

Inside tmux on a Mac it needs this one time step. The `tmux-256color` terminfo entry of the system does not tell Neovim that underline styles are supported, so Neovim falls back to a plain underline without color.

```
infocmp -x tmux-256color > /tmp/tmux-256color.ti
printf '\tSmulx=\\E[4:%%p1%%dm,\n' >> /tmp/tmux-256color.ti
tic -x -o ~/.terminfo /tmp/tmux-256color.ti
```

This puts a private copy of the entry with the underline style capability into `~/.terminfo`, where Neovim looks first. It takes effect for Neovim sessions started afterwards. Nothing else is changed, and deleting the `tmux-256color` file under `~/.terminfo` undoes it.

## Nice fonts

Best with a nerd font (and make sure you use them in terminal, e. g. iTerm 2):
```
brew tap homebrew/cask-fonts
brew cask install font-hack-nerd-font
```

Space opens menu with commands.

Most important keybindings:
--
- <space>e: Toggle file manager side panel
- <space>f: Fuzzy find files
- <space>F: Like above, but include hidden files
- <space>g: Fuzzy find in files
- <space>G: Like above, but include hidden files
- <space>c: Close buffer
- <space>w: Jump to next window
- <space>i: Open git fugitive
- <space>C: Close window
- <space>q: Quit
- <space>o: Open recent files
- <space>O: Start browser
- <space>n: Clear find highlighting
- <space>h: Show command history
- <space>b: Show open files
- <space>B: Fuzzy find current buffer
- <space>s: Save file
- <space>j: Any jump, jump to definition or reference of element under cursor
- <space>D: Open diff view
- <space>dc: Close diff view
- <space>Ww: Toggle wrap lines
- <space>ac: Copy current line path to clipboard, e.g. nvim/README.md:61
- <space>.: Telescope continue



- :SSave: Save session

