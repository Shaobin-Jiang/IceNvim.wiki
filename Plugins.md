IceNvim would not be half as powerful without the aid of the numerous plugins provided by the community.

## Plugin Manager

IceNvim uses [lazy.nvim](https://github.com/folke/lazy.nvim) as plugin manager. It is modern, powerful, and extremely easy to use. The first time IceNvim is launched, it will try to set up lazy which will then go on and take care of the installation and loading of the other 50 or so plugins.

While lazy is already powerful enough, IceNvim has made just a slight tweak with it, which we shall see later in the [customization](./Customization) section. The majority, though, remains unchanged. Therefore, should you with to add or remove certain functionalities with IceNvim, it is recommended that you take a look at the documentation of lazy as well. It will not take long.

## Colorscheme and UI

IceNvim comes with the following colorschemes (and their variants; for details, check out the corresponding repositories):

- [ayu theme](https://github.com/Luxed/ayu-vim)
- [github theme](https://github.com/projekt0n/github-nvim-theme)
- [gruvbox theme](https://github.com/ellisonleao/gruvbox.nvim)
- [kanagawa theme](https://github.com/rebelot/kanagawa.nvim)
- [nightfox theme](https://github.com/EdenEast/nightfox.nvim)
- [tokyonight theme](https://github.com/folke/tokyonight.nvim) (this is the first theme I used for neovim btw)

As well as some other UI-related plugins, including:

- [bufferline](https://github.com/akinsho/bufferline.nvim): displays opened buffers at the top
- [dashboard](https://github.com/nvimdev/dashboard-nvim): provides a welcome screen when opening neovim
- [indent-blankline](https://github.com/lukas-reineke/indent-blankline.nvim): adds indentation lines
- [lualine](https://github.com/nvim-lualine/lualine.nvim): displays various info about neovim at the bottom
- [neoscroll](https://github.com/karb94/neoscroll.nvim): enables smooth scrolling
- [nvim-notify](https://github.com/rcarriga/nvim-notify): enables prettier notification
- [nvim-scrollview](https://github.com/dstein64/nvim-scrollview): displays a scroll bar
- [nvim-transparent](https://github.com/xiyaowong/nvim-transparent): makes most background colors of neovim transparent

## Improving Editting Experience

IceNvim uses various plugins for better editting experience:

- [hop](https://github.com/smoka7/hop.nvim): hops to the desired position with a few key presses
- [nvim-autopairs](https://github.com/windwp/nvim-autopairs): automatically closes pairs such as parentheses
- [vim-surround](https://github.com/tpope/vim-surround): surround text with parentheses or tags easily
- [undotree](https://github.com/mbbill/undotree): visualize your edits so that you can undo them with much ease
- [zen-mode](https://github.com/folke/zen-mode.nvim): distraction-free coding for neovim

## Useful Tools for Development

Apart from the necessary plugins for basic editting, IceNvim also includes several useful plugins that boost development efficiency:

- [colorizer](https://github.com/NvChad/nvim-colorizer.lua): colorize rgb / hex / ... colors
- [comment](https://github.com/numToStr/Comment.nvim): comment your codes as you like
- [gitsigns](https://github.com/lewis6991/gitsigns.nvim): git integration for buffers
- [markdown-preview](https://github.com/iamcco/markdown-preview.nvim): live preview for markdown files
- [neogit](https://github.com/NeogitOrg/neogit): an extremely powerful and handy git interface
- [nvim-tree](https://github.com/nvim-tree/nvim-tree.lua): displays file tree
- [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter): build a syntax tree and enable better highlighting, and much much more
- [symbols-outline](https://github.com/simrat39/symbols-outline.nvim): displays the outline of your code
- [telescope](https://github.com/nvim-telescope/telescope.nvim): find, filter, preview, pick... you name it
- [todo-comments](https://github.com/folke/todo-comments.nvim): highlight todo / warn / fix / perf / ... comments
- [trouble](https://github.com/folke/trouble.nvim): a pretty list for showing diagnostics, references, etc.

## Misc

IceNvim has these plugins made ready as well:

- [nui](https://github.com/MunifTanjim/nui.nvim): UI Component Library for neovim
- [which-key](https://github.com/folke/which-key.nvim): display possible keymaps as you type them
