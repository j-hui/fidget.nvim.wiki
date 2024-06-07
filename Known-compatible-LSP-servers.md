This plugin is known to work with the following LSP servers:

- [rust-analyzer](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#rust_analyzer) (Rust)
- [lua_ls](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#lua_ls) (Lua)
- [none-ls](https://github.com/nvimtools/none-ls.nvim) (generic)
- [gopls](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#gopls) (Go; [*note](https://github.com/j-hui/fidget.nvim/issues/19))
- [tsserver](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#tsserver) (Typescript, Javascript; [*caveat](https://github.com/j-hui/fidget.nvim/issues/17#issuecomment-1037164904))
- [hls](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#hls) (Haskell)
- [clangd](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#clangd) (C, C++, Objective-C)
- [pyright](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#pyright) (Python)
- [kotlin-language-server](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#kotlin_language_server) (Kotlin)
- [dartls](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#dartls) (Dart)
- [erlangls](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#erlangls) (Erlang)
- [solargraph](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#solargraph) (Ruby)
- [jdtls](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#jdtls) (Java)
- [phpactor](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#phpactor) (PHP)
- [julials](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#julials) (Julia)
- [nextls](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#nextls) (Elixir)
- [lexical](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#lexical) (Elixir)

And doesn't (yet) work with the following:

- [elixirls](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#elixirls) (Elixir; tracked by [elixir-lsp/elixir-ls#848](https://github.com/elixir-lsp/elixir-ls/issues/848))

Please raise an issue if there's something missing or incorrect here.

----

Note that Fidget relies on LSP servers sending `$/progress` messages in accordance to the [progress notification spec](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#progress). We build on top of Neovim's built-in [`$/progress` handler](https://github.com/neovim/neovim/blob/e9b9a86cd5a555943b87f0ba40c4527561c3c124/runtime/lua/vim/lsp/handlers.lua#L23-L57); Fidget simply consumes from the message buffer handler populates.

So if you notice that Fidget doesn't work with a particular language server (but works fine for others), it is _probably_ due to that server, or your configuration of it. Also note that some language servers, like hls (Haskell) and julials (Julia), are known to be quite slow to start up, so you might not see notification messages immediately.