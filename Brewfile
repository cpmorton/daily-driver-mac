# Shared tools and apps: one copy for every account on the Mac, installed and
# upgraded by the Homebrew owner account (tutorial step 7). Per-user tools
# (Python, Node, uv, Claude Code, the antidote zsh plugin manager) live in each
# home, through each person's dotfiles.
#
# Admins add to it with:  brew as-brew-user bundle --file=<absolute path>
# (the zsh "brew" wrapper does the as-brew-user part for you).

# Core
brew "git"
brew "gh"
brew "chezmoi"
brew "mise"
brew "just"          # runs ujust's recipes (step 10)

# Shell
brew "starship"
brew "fzf"
brew "ripgrep"
brew "fd"
brew "jq"

# Editors; LazyVim needs the tree-sitter CLI, lazygit is its git UI
brew "neovim"
brew "tree-sitter-cli"
brew "lazygit"
brew "shellcheck"
cask "visual-studio-code"

# Containers: the docker engine in a per-user Colima VM, plus the docker CLI and plugins
brew "colima"
brew "docker"
brew "docker-compose"
brew "docker-buildx"

# Local models (each account runs its own server; see README)
brew "ollama"

# Terminal and keys
cask "ghostty"
cask "secretive"
