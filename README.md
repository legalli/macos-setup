# Introduction

Step-by-step guide to setup a new MacOS.

# Terminal

## Install terminal

- Install [Homebrew](https://brew.sh/)
- Install [Oh my Zsh](https://ohmyz.sh/)
- Run
```script
brew install --cask iterm2
brew install bat fzf tree jq bash
echo "/opt/homebrew/bin/bash" | sudo tee -a /etc/shells
```

## Configure terminal and command line

- iTerm2 → Settings → Profiles → Keys → Key Bindings → + icon
  - ⌘← → send escape sequence → OH → Apply to current session
  - ⌘→ → send escape sequence → OF → Apply to current session
  - ⌥← → send escape sequence → b → Apply to current session
  - ⌥→ → send escape sequence → f → Apply to current session

``` script
cp apple-modified.zsh-theme ~/.oh-my-zsh/custom/themes/apple-modified.zsh-theme
```

### `.zshrc`

- Modify

``` script
ZSH_THEME="apple-modified"
```

- Add

``` script
##########################################
# Personal configuration - Begin
##########################################
if [ -f ~/.bash_profile ]; then
    . ~/.bash_profile;
fi
##########################################
# Personal configuration - End
##########################################
```

### `.bash_profile`

``` shell
if [ -f ~/.bashrc ]; then
    source ~/.bashrc
fi
```

### `.bashrc`

``` script
alias ll='ls -laG'
alias python=python3
alias pip=pip3

# Set up fzf key bindings and fuzzy completion
source <(fzf --zsh)

export PATH=/opt/homebrew/bin:$PATH
```

# Utilities

- Install [Bitwarden](https://bitwarden.com/)
- Run
``` script
brew install --cask rectangle obsidian
brew install --cask alt-tab
```

# Virtualization

``` script
brew install docker kubernetes-cli helm minikube
brew install --cask docker-desktop
# start docker-desktop, configure max resources
# calculate MINIKUBE_MEM = MIN(total memory * 0.6 * 0.8, docker memory)
# output in MB, example for 36GB => 36864 * 0.6 * 0.8 = 17694
minikube start --memory="${MINIKUBE_MEM}" --driver=docker --force
```

# Confluent-specific CLI

``` script
brew install --cask confluent-cli
brew tap common-fate/granted
brew install granted
```
[Getting started with granted](https://docs.commonfate.io/granted/getting-started)

# Coding

``` script
brew install --cask visual-studio-code dbeaver-community postman
brew install git gh
brew tap hashicorp/tap && brew install hashicorp/tap/terraform
```

## Python

``` script
brew install python
curl -LsSf https://astral.sh/uv/install.sh | sh
```

## Java

``` script
brew install --cask jetbrains-toolbox
curl -s "https://get.sdkman.io" | bash
```

## NodeJS

``` script
brew install node
```

# Personal

``` script
brew install --cask spotify whatsapp telegram
```

# Configure behavior

- Setup key repetition
  - `defaults write -g ApplePressAndHoldEnabled -bool false`
- Setup redo
  - System settings --> Keyboard --> Keyboard Shortcuts --> App Shortcuts --> + --> All Applications
  - Menu Title: `Redo`
  - Keyboard Shortcut: ⌘Y
- Add separation in the Dock

``` script
defaults write com.apple.dock persistent-apps -array-add '{"tile-type"="spacer-tile";}'; killall Dock
defaults write com.apple.dock persistent-apps -array-add '{"tile-type"="small-spacer-tile";}'; killall Dock
 ```
