Note that IceNvim requires neovim **0.9.0+** to run.

## Prerequisites

For IceNvim to function properly, you will need to install these dependencies. You can your favorite package manager to install them.

- git
- a [nerd font](https://www.nerdfonts.com/font-downloads); this is optional, but it is strongly recommended that you install one
- curl
- fd
- gcc
- cmake
- gzip / 7zip
- node and npm
- yarn
- python3 and pip3
- ripgrep
- wget

Also, if you are using Linux, you will also be needing these:

- unzip
- python virtual environment
- xclip (not required on WSL)
- zip

Some of the packages might be under different names with different package managers.

To verify if these are installed, try opening neovim with `nvim --noplugin` and then running `IceHealth`.

## Installation

On Windows:

`git clone https://github.com/Shaobin-Jiang/IceNvim "$env:LOCALAPPDATA\nvim"`

On MacOS:

`git clone https://github.com/Shaobin-Jiang/IceNvim ~/.config/nvim`

You can then run `nvim` in your terminal. IceNvim will still have some additional downloads to finish.

## Optional Installation for Windows / WSL Users

### Automatic IME Switching

For users who use IME a lot, switching modes in neovim can be a pain in the \*\*\*. IceNvim deals with this by automatically switching the input method to English when it is not in insert mode. For Windows / WSL, to enable this functionality, [im-select.exe](https://github.com/daipeihust/im-select/raw/master/win/out/x86/im-select.exe) will be needed.

After downloading it, the executable needs to be placed in the `bin` directory in the neovim configuration directory. You will need to create one if there is no such directory.

Additionally, if you are using wsl, you might have to do this:

```bash
chmod +x ~/.config/nvim/bin/im-select.exe
```

MacOS users need im-select as well to enable this feature, but no manual download is necessary. You just have to run this:

```bash
brew tap daipeihust/tap
brew install im-select
```

Note that for Linux users, IME switching is also supported for Fcitx5.

### Unicode Yanking

Although text yanked from within IceNvim is already available from outside, one might find that utf-8 characters are not copied properly on Windows and WSL. This is because the functionality is dealt with by Windows' `CLIP` command which does a poor job when used with unicode characters.

To solve this, one might need to download [uclip.exe](https://github.com/suzusime/uclip/releases/download/v0.1.0/uclip.exe) and place it in the `bin` directory in the neovim configuration directory.

Additionally, if you are using wsl, you might have to do this:

```bash
chmod +x ~/.config/nvim/bin/uclip.exe
```

## Language Specifig Installation

### C\# Development

IceNvim uses Omnisharp and Csharpier for C\# development. If you want to use IceNvim for C\# development, make sure that you have dotnet sdk installed.

If you are receiving nuget-related errors when installing csharpier, you might have to configure nuget source by running this command:

```bash
dotnet nuget add source https://api.nuget.org/v3/index.json -n nuget.org
```

### Rust Development

If you want to use IceNvim for rust development, you will need to install rust-analyzer. The recommended way is to install rustup.
