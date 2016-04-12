#alchemist.vim
<img src="https://github.com/slashmili/alchemist.vim/raw/master/logo.png" width="200" align="right">


This plugin uses [alchemist-server](https://github.com/tonini/alchemist-server) to give inside about your elixir project in vim.

## Installation

### Dependencies
* **Elixir** > v1.0.4 to run alchemist-server
* **Python** _alchemist_client_ is the script that talks to _alchemist-server_

### Setting up
You can use your favourite VIM plugin mannger for installation, in this doc we use Vundle

Add this line to your `.vimrc`

```
Plugin 'slashmili/alchemist.vim'
```
## Omni completion 

### Short keys

* Auto completion: `<C-x><C-o>` while your are in INSERT mode.

### Optional plugin

* [deoplete](https://github.com/Shougo/deoplete.nvim)

### Demo

* [Vim Omni completion](https://asciinema.org/a/e7baviyz26ocd85w3c9ffwq6i)
* [deoplete auto completion](https://asciinema.org/a/9uupb79bp90p9ji4jbfolvzuk)


## ExDoc
By default the docs are shown as markdown.

### Short keys

*  Press `K` while cursor is under a module or function in NORMAL mode.

### Commands

* ExDoc: `ExDoc [module/function]` provides document (press TAB to get autocomplete).


### Optional plugin

* [AnsiEsc](https://github.com/powerman/vim-plugin-AnsiEsc) to see the docs in ansi color

### Demo
* [Document lookup](https://asciinema.org/a/0omvy1g34y942cnaw00djz6sd)

## Jump to definition 
For Jumping to Elixir/Erlang modules look at [g:alchemist#elixir_erlang_src](#configs) configs.

### Short keys

* Jump to the definition: Press `<C-]>` while cursor is under the keyword in NORMAL mode.
* Jump through tag stack: Press `<C-T>` to jump between tag stack in NORMAL mode.

### Commands

* ExDef: `ExDef [module/function]` jumps to the definition.

### Configs

* Disable short keys

In case you don't like `alchemist.vim` semi-tag functionality!
```vim
let g:alchemist_tag_disable = 1
```

* Change short keys bindings
```vim
let g:alchemist_tag_map = '<C-]>'
let g:alchemist_tag_stack_map = '<C-T>'
```

* Set source path for Elixir and Erlang

If you haven't build Elixir/Erlang from source, you need to set `g:alchemist#elixir_erlang_src` to be able to jump to Elixir/Erlang modules. 

```vim
let g:alchemist#elixir_erlang_src = "/usr/local/share/src"
```

This directory should contains two directories, elixir and otp
```
/usr/local/share/src
├── elixir
│ ├── CHANGELOG.md
│ ├── lib
│ ├── Makefile
│ ├── ...
├── otp
│ ├── AUTHORS
│ ├── lib
│ │ ├── asn1
│ │ ├── stdlib
│ │ ├── ...
│ ├── ...
```

### Demo

* [Jump to definition](https://asciinema.org/a/bwkrbbujrbfhpc8i81m5tfp10)
* [Jump for Elixir/Erlang definition](https://asciinema.org/a/f32bc29pky7s9eqkyjmb33gia)

## IEx