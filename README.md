# macos-config
My personal configuration for a better macos experience (similar to linux)

## To install

In order of priority:

- OrbStack: much better docker desktop alternative
- Raycast: must have for quick access to things. Exploring extensions is a must
  - Coffee: extension to block sleep mode, replaces the Caffeine app
- Ghostty: blazing-fast terminal emulator
- AltTab: Actual good alt+tab. There's a downside, that it says it's capturing your screen all the time...
- Shottr: Best screenshot tool for macos
- Karabiner-Elements: key remapping. I use it to swap Command and Option on an external keyboard

```bash
brew install --cask orbstack raycast ghostty alt-tab shottr karabiner-elements
```

### Optional

- Stats: Cool menu bar stats, rather than having to open "Activity Monitor". Useful, but I don't use it that often
- LinearMouse: per-mouse settings, mainly to disable pointer acceleration

```bash
brew install --cask stats linearmouse
```

## Terminal

```bash
brew install starship zoxide fnm fzf ripgrep gh
```

- omz: for plugins, disable themes `ZSH_THEME=""`

  My plugins:

  ```bash
  plugins=(
    git
    zsh-autosuggestions
    zsh-syntax-highlighting
    zoxide
    copypath
    copyfile
    extract
    sudo
    web-search
    macos
    brew
  )
  ```

  Two of them don't ship with omz, so clone them first:

  ```bash
  git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
  git clone https://github.com/zsh-users/zsh-syntax-highlighting ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
  ```
- starship: for theming. I use the Tokyo Night preset: `starship preset tokyo-night -o ~/.config/starship.toml`, then add `eval "$(starship init zsh)"` to `.zshrc`
- fnm: Node version manager. Add `eval "$(fnm env --corepack-enabled --use-on-cd --shell zsh)"` to `.zshrc`
