## Dependencies Installation

Clone the repository. This requires [git](https://git-scm.com/downloads) to be installed on your system.

### Windows

Recommended to use [WSL](https://learn.microsoft.com/en-us/windows/wsl/install). Then follow the Unix instructions.

### Unix (Linux Ubuntu)

#### Installing Lua and Luarocks
1. Follow [these instruction](https://github.com/luarocks/luarocks/blob/main/docs/installation_instructions_for_unix.md) on installing needed development tools on your system.
2. Instead of downloading and unpacking the latest Lua version, download lua-5.1.tar.gz from [lua.org](https://www.lua.org/ftp/) and unpack it.
3. Follow the instructions linked above for the rest of the process.
4. If you have done everything correctly, you should now have Lua and Luarocks installed on your system.

#### Installing busted and luacheck
1. Run `luarocks install --lua-version=5.1 busted` to install busted (used as a testing framework).
2. Run `luarocks install --lua-version=5.1 luacheck` to install luacheck (used for linting).
3. Make sure installed rocks are available in your path variable.
4. Test if everything is correctly installed by running `busted -C lua` and `luacheck lua --config lua/.luacheckrc` from the root of this project. If all tests pass and all checks are OK, you're installation of busted and luacheck is complete.

#### Installing npm, node and dependencies
1. Follow the instructions [here](https://github.com/nvm-sh/nvm?tab=readme-ov-file#install--update-script) to install npm
2. Run `nvm install node`
3. Run `npm install`

### Mac

- Install Lua. We use version 5.1. There are some 5.2 features which are available, but nothing from 5.3 onwards. Using a newer version is not recommended or supported. The lua version is restricted as we use [LuaJit](https://luajit.org/). If you're [curious](https://github.com/LuaJIT/LuaJIT/issues/929).
  Using brew will warn you that lua 5.1 has been deprecated and installing is disabled. Can be installed by editing the file with `brew edit lua@5.1`. Remove the line that says `disable! date: "2022-07-31", because: :unmaintained`
  Finally run `HOMEBREW_NO_INSTALL_FROM_API=1 brew install lua@5.1` which will then install it anyway.
- Install the package manager, [LuaRocks](https://luarocks.org/) `brew install luarocks`
- The project contains two third party dependencies, busted and luacheck. Install both through luarocks
  - `luarocks install --lua-version=5.1 busted` <- used as a [testing framework](https://luarocks.org/modules/lunarmodules/busted)
  - `luarocks install --lua-version=5.1 luacheck` <- for [linting](https://luarocks.org/modules/mpeterv/luacheck)
  - Make sure the installed rocks are available in your Path variable. How to do this might depend on your choice of terminal.
  - Test if everything works by running `busted` from the command line in your projects root folder. If the tests run and are all green you should be good to go.
- Install an ide/texteditor of choice. The repo contains some presets for [Visual Studio Code](https://code.visualstudio.com/download).

## IDE

### Visual Studio Code

We recommend VSCode. Highly recommend that you get the extension [Lua](https://marketplace.visualstudio.com/items?itemName=sumneko.lua). The repo is setup with presets for this.

Eslint and Stylelint extensions are recommended if you're going to work with stylesheets or javascript.

### Intellij

Highly recommend that you get the extension [SumnekoLua](https://plugins.jetbrains.com/plugin/22315-sumnekolua).

Eslint and Stylelint extensions are recommended if you're going to work with stylesheets or javascript.

### Neovim

1. Add [lua_ls](https://github.com/neovim/nvim-lspconfig/blob/master/doc/configs.md#eslint) in your Neovims lsp configuration (useful tools for lua files). Installation instruction can be found [here](https://luals.github.io/#neovim-install).
2. Add [eslint](https://github.com/neovim/nvim-lspconfig/blob/master/doc/configs.md#eslint) in your Neovims lsp configration (useful linting for Javascript files)
3. Add [stylelint_lsp](https://github.com/neovim/nvim-lspconfig/blob/master/doc/configs.md#stylelint_lsp) in your Neovims lsp configuration (useful linting for scss files). Make sure to add `scss` as a filetype to get the benefits of this LSP on scss files in this project. You can also enable `autoFixOnSave` or [other settings](https://github.com/bmatcuk/stylelint-lsp?tab=readme-ov-file#settings) if you want:

```lua
require('lspconfig').stylelint_lsp.setup {
  filetypes = {
    'css',
    'postcss',
    'less',
    'scss'
  },
  settings = {
    stylelintplus = {
      autoFixOnSave = true,
      validateOnType = true,
    },
  },
}
```
