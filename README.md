# macos-config
My personal configuration for a better macos experience (similar to linux)

## To install

- AltTab: Actual good alt+tab. There's a downside, that it says it's capturing your screen all the time...
- Shottr: Best screenshot tool for macos
- Stats: Cool menu bar stats, rather than having to open "Activity Monitor". I just have CPU, RAM, and Battery + percentage replacing macos native battery
- Ice: Easy and fast management of the menubar
- OrbStack: much better docker desktop alternative
- Raycast: must have for quick access to things. Exploring plugins is a must
- Ghostty: blazing-fast terminal emulator
- Caffeine: simple app to block sleep mode

## Terminal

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
- starship: for theming. I personally liked the Tokyo Night theme, but I'll likely change it in the future
