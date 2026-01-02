## Homebrew

- [Install Homebrew](https://brew.sh)
- Symlink the .zprofile `ln -s ~/repositories/dotfiles/.zprofile ~/.zprofile`
- Install Command Line Tools `sudo xcode-select --install`

## Shell

- [Install OhMyZSH](https://ohmyz.sh/#install)
- Symlink the .zshrc `ln -sf ~/repositories/dotfiles/.zshrc ~/.zshrc`
- Plugins:
  - [zsh-vi-mode](https://github.com/jeffreytse/zsh-vi-mode)
  - [zsh-autocomplete](https://github.com/marlonrichert/zsh-autocomplete)
  - [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions)

Plugins are installable with `git clone {plugin_repo} $HOME/.oh-my-zsh/custom/plugins/{plugin_name}`.
They also should be listed in .zshrc (so check if the above list is in sync with the file).

## Config files

- `ln -s ~/repositories/dotfiles/.vimrc ~/.vimrc`
- `ln -s ~/repositories/dotfiles/.gitconfig ~/.gitconfig`
- `ln -s ~/repositories/dotfiles/.gitignore_global ~/.gitignore_global`

## GitHub CLI

See [gh environment](https://cli.github.com/manual/gh_help_environment).

- `mkdir -p ~/.config/gh`
- `ln -s ~/repositories/dotfiles/.config/gh/config.yml ~/.config/gh/config.yml`
- `gh auth login`

## GitLab CLI

See [glab environment](https://docs.gitlab.com/cli/config/edit/).

- `mkdir -p ~/Library/Application\ Support/glab-cli`
- `ln -s ~/repositories/dotfiles/glab-cli/config.yml ~/Library/Application\ Support/glab-cli/config.yml`
- `glab auth login`

## Apps

- `ln -s ~/repositories/dotfiles/Brewfile ~/Brewfile`
- `brew bundle --file=~/Brewfile`

### WireGuard

- `open /Applications/WireGuard.app`
- Create and import the tunnel file
- System Settings > Menu Bar > VPN

## Automation

[artyorsh/infra](https://github.com/artyorsh/infra) (tends to be outdated).