The best thing about neovim is how much it can be customized. Even here, with IceNvim, where so many things have been done for you already, you are still at liberty to customize almost anything to your own need.

## Where to Put the Customization Files

First, find you got to find your config directory, which is `~/.config/nvim` for unix systems and `~/AppData/Local/nvim` for Windows system. This would be where you have git cloned the IceNvim repo and if you have done that already, you will see that there is a `lua` directory here, and under it are the `core` and `plugins` directories.

```txt
📂 nvim
|-- 📂 after
|-- 📂 ftplugin
|-- 📂 lua
    |-- 📂 core
    |-- 📂 plugins
|-- 📂 screenshots
|-- 📄 .gitignore
|-- 📄 .stylua.toml
|-- 📄 LICENSE
|-- 📄 README.md
|-- 📄 init.lua
```

IceNvim will be looking for a directory called `custom` under `lua`, and inside it, an `init.lua` file. The directory is not tracked by git and the `init.lua` file is loaded if present, which is how customization is enabled. So, if you want to enable customization, you should create the directory and the file, so your directory structure would be something like:

```txt
📂 nvim
|-- 📂 after
|-- 📂 ftplugin
|-- 📂 lua
    |-- 📂 core
    |-- 📂 custom
        |-- 📄 init.lua
        |-- 📄 file-loaded-in-init.lua
    |-- 📂 plugins
|-- 📂 screenshots
|-- 📄 .gitignore
|-- 📄 .stylua.toml
|-- 📄 LICENSE
|-- 📄 README.md
|-- 📄 init.lua
```

You can, as you can see from above, also add other files in the `custom` directory and load them in `init.lua`.

## How Things Work

IceNvim loads its configuration file following this procedure: it loads the `core` module and the `plugins` module and store the values in a global table called `Ice`. What is loaded are things like keymaps and plugin configurations, but what is important is that, while I am using the word "load", they are actually only "**stored**" in the table. The keymaps are described but not yet set, and the plugins configuration are not yet accessed by the Lazy plugin manager (which means that up to now, the plugins are **not loaded**, something you ought to keep in mind when customizing later).

After this loading process, IceNvim goes on to loading the `custom` module. Since `Ice` now stores the default configuration and is globally accessible, you can now tweak with them however you want to. Also, while some settings done in `core/basic.lua` have not been stored in the table, you can also easily override them in your `custom/init.lua` file.

Afterwards, when your customization is finished, IceNvim uses the eventual `Ice` table for setting keymaps and loading the plugins.

## Plugins

The most important thing you might want to know about customization is to add / remove a plugin or change its configuration. It is easy. All plugin configurations are stored in `Ice.plugins`. Each plugin is stored as a table that can be recognized by Lazy (see its [documentation](https://github.com/folke/lazy.nvim?tab=readme-ov-file#-plugin-spec)). Adding a plugin mostly involves adding a key that is not already in `Ice.plugins` and set its value to the proper table.

If you want to change how a plugin is loaded, you will need to look into how it is loaded by default by checking in `lua/plugins/config.lua`, but it would not be too hard.

If you want to remove a plugin, just set its value to `nil`.

For example

```lua
local view = Ice.plugins["nvim-tree"].opts.view
view.number = true
view.relativenumber = true

Ice.plugins.bufferline = nil
```

## Lsp

Lsp-related configurations are stored in `Ice.lsp`. You can check out the defaults at `lua/plugins/lsp.lua`. Some important fields are:

### `Ice.lsp.ensure_installed`

A table containing the lsp / dap / formatter / linter to automatically install; you can find the name by calling `Mason`.

### `Ice.lsp.servers`

The lsp servers to load.

Note that these servers do not always have the same name as displayed in Mason (for example, while you see "lua-language-server" in Mason, the item you enter here should be "lua_ls"; check [this](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md) for more details)!

### `Ice.lsp["server-config]`

A table that contains the configuration for the servers. Each field is a function that returns the configuration table for the server and the field name is the same as entered in `Ice.lsp.servers`. For example:

```lua
Ice.plugins["server-config"].lua_ls = function()
    local runtime_path = vim.split(package.path, ";")
    table.insert(runtime_path, "lua/?.lua")
    table.insert(runtime_path, "lua/?/init.lua")
    return vim.tbl_extend("force", Ice.plugins["server-config"].default(), {
        settings = {
            Lua = {
                runtime = {
                    version = "LuaJIT",
                    path = runtime_path,
                },
                diagnostics = {
                    globals = { "vim" },
                },
                workspace = {
                    library = vim.api.nvim_get_runtime_file("", true),
                    checkThirdParty = false,
                },
                telemetry = {
                    enable = false,
                },
            },
        },
    })
end
```

## Keymap

This part is a bit chaotic as IceNvim has placed the keymaps to where they should belong, namely by putting general plugins to the core module, plugin-related modules to plugin configurations and lsp-related plugins to the lsp part. Therefore, you might have to visit quite a lot of places to find all the keymaps.

### `Ice.keymap.general`

This is a table that stores keymaps which do not require any plugin. The key is the `desc` of the keymap, and the value is a table that contains the mode, lhs, rhs and options. For example:

```lua
Ice.keymap.general.black_hole_register = { { "n", "v" }, "\\", '"_' }
```

Note that `options` can be omitted and `rhs` can be either a string or a function. The `desc`, i.e., the key here, will be the description in which-key.nvim.

### `Ice.keymap.plugins`

Beware that, despite the name, this is where the keymaps for individual plugins are stored. Rather, these are keys mapped to functions not provided by the plugins themselves but which cannot function unless the plugins are installed. They follow the same format as `Ice.keymap.general`.

### The `keys` Property in Plugin Configurations

Check the lazy.nvim [documentation](https://github.com/folke/lazy.nvim?tab=readme-ov-file#-plugin-spec).

For example:

```lua
Ice.plugins.bufferline.keys = {
    { "<leader>bc", ":BufferLinePickClose<CR>", desc = "pick close", silent = true, noremap = true },
    { "<leader>bd", ":BufferLineClose 0<CR><ESC>", desc = "close current buffer", silent = true, noremap = true },
    { "<leader>bh", ":BufferLineCyclePrev<CR>", desc = "prev buffer", silent = true, noremap = true },
    { "<leader>bl", ":BufferLineCycleNext<CR>", desc = "next buffer", silent = true, noremap = true },
    { "<leader>bo", ":BufferLineCloseOthers<CR>", desc = "close others", silent = true, noremap = true },
    { "<leader>bp", ":BufferLinePick<CR>", desc = "pick buffer", silent = true, noremap = true },
}
```

### Lsp-Related Keys

These are stored in `Ice.lsp.keymap`. `Ice.lsp.keymap.mapLsp` follows the same mapping rule as `Ice.keymap.general`, but `Ice.lsp.keymap.cmp` follows a different rule which you can either check out at `lua/plugins/lsp.lua` or at the [documentation](https://github.com/hrsh7th/nvim-cmp?tab=readme-ov-file#setup) of nvim-cmp.

## Colorscheme

You can add a colorscheme by adding a field into `Ice.colorschemes`. The value of that field would be a table that contains:

- `name`: the name of the colorscheme plugin
- `background`: either `"light"` or `"dark"`
- `setup` (optional): a function executed when setting the colorscheme

Note that the colorscheme has to be installed in `Ice.plugins` first!

You can also set a colorscheme in `Ice.colorscheme` (notice the missing "s" compared to above). The value has to be a key in `Ice.colorschemes`. This way of setting the colorscheme has the highest priority. Without setting the value, the colorscheme picker provided by IceNvim would memorize your selected colorscheme, but once you set this value, whichever colorscheme you have picked in the colorscheme picker would be overridden in the next launch of neovim.

## Misc

There also other keys in `Ice` already taken. For now, they include:

### `Ice.auto_chdir`

Whether to enable automatic root directory switching. The default value is `true`.

### `Ice.chdir_root_pattern`

A table containing patterns that determine a root directory. The default pattern is:

```lua
{
    ".git",
    "package.json",
    ".prettierrc",
    "tsconfig.json",
    "pubspec.yaml",
    ".gitignore",
    "stylua.toml",
    "README.md",
}
```

### `Ice.chdir_exclude_filetype`

A table containing the file types not to enable automatic root directory switching for. The default value is:

```lua
{ "NvimTree", "help" }
```

### `Ice.chdir_exclude_buftype`

A table containing the buffer types not to enable automatic root directory switching for. The default value is:

```lua
{ "terminal", "nofile" }
```

### `Ice.ft`

A table that defines what to do when a specific filetype is detected. For example, if you want to set `colorcolumn` to 120, you can do this:

```lua
Ice.ft.javascript = function()
    vim.wo.colorcolumn = "120"
end
```

If you want to disable colorcolumn in neogit, you can do this:

```lua
Ice.ft["Neogit*"] = function()
    vim.wo.colorcolumn = ""
end
```

Some filetypes have default callbacks. If you want to add your own callback to them instead of just overriding them, you can use the `Ice.ft:set()` method:

```lua
Ice.ft:set("typst", function ()
    vim.wo.colorcolumn = "120"
end)
```

You can use the `Ice.ft:set()` method on filetypes that do not have default values as well. Beware that it is `:set()` instead of `.set()` though.

### `Ice.symbols`

A table that defines the nerd font icons for such symbols as function / number / object / string / ...

## `lua/custom` is Included in `runtimepath`

Neovim looks for such folders as `queries`, `ftplugin`, `spell`, etc., in your `runtimepath`. Typically, if one wishes to override the default treesitter queries or ftplugins or other things already set up by neovim, they would need to create the corresponding directory under their config directory.

However, that would prove inconvenient for IceNvim users as these new files would then be tracked by git and cause a lot of trouble. So the better way is to place the folders under `lua/custom` as well. For example, where you should have `~/.config/nvim/queries/markdown/highlights.scm`, with IceNvim, it should be placed at `~/.config/nvim/queries/lua/custom/queries/markdown/highlights.scm`:

```txt
📂 nvim
|-- 📂 after
|-- 📂 ftplugin
|-- 📂 lua
    |-- 📂 core
    |-- 📂 custom
        |-- 📄 init.lua
        |-- 📄 file-loaded-in-init.lua
        |-- 📂 queries
            |-- 📂 markdown
                |-- 📄 highlights.scm
    |-- 📂 plugins
|-- 📂 screenshots
|-- 📄 .gitignore
|-- 📄 .stylua.toml
|-- 📄 LICENSE
|-- 📄 README.md
|-- 📄 init.lua
```
