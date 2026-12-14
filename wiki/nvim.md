```text
#  _   ___     _____ __  __
# | \ | \ \   / /_ _|  \/  |
# |  \| |\ \ / / | || |\/| |
# | |\  | \ V /  | || |  | |
# |_| \_|  \_/  |___|_|  |_|
#
```

## NeoVIM

Wow! I find it hard to believe I have allowed this page to remain incomplete for such a long time. If anything, it is a
testament to how little this page was needed for reference. 

### Background History of VI. 

Strap in kids, because this is pretty neat in a nerdy sort of way. 

"vi" was actually originally just an operating "mode" written for a much earlier editor `ex` by Bill Joy
in 1976. Therefore the "v" in "vi" stood for "visual mode", and the "i" stood for "insert". Joy changed the program so
it would begin in "visual mode", which is how it earned it’s name. Therefore, "ex" and "vi" are synonymous, and are in
fact the same program, just in a different mode. It took till the early 1980’s before finally "vi" became referrenced
over "ex" in official documentation and pathway calls. The first operating system to do this was FreeBSD. (i.e. Linux is
not the end all everything.)

"Vim" is another child of the eighties, which stands for "vi improved", and is also another variation on the vi
archetype. Interestingly, it is not derived from the original "vi", but from the Stevie text editor for the Amiga
Operating System. Vim continues to be one of the most popular text editors today.

"Nvim" or "NeoVIM" is a continuation to improve upon the improved. It is a complete refactoring of the already
refactored, further extension of feature-fulness by the additional support of LUA scripting, native support of the Tree
Sitter syntax highlighting system, and the Language Server Protocol. All of which makes NeoVIM one of the most
definitive, if not the definitive, modern text editor for the twenty-first century.

### Status of NeoVIM & Tree-Sitter --- Summer 2026

A long experienced bug in nvim led to the discovery of shocking news that nvim’s native support for treesitter had waned,
grinded to a halt, and considered by many to currently be broken or unsupported. This is quite an unexpected surprise
since NeoVIM has boasted native support of treesitter as a foundational feature for a very very long time. The word on
the street is the developer in charge of maintaining NVIM’s treesitter support abruptly ceased working on the project,
dropped everything, performed a disappearing act, and abandoned the repository. 

The official NeoVIM project has had to do more than just a little scrambling to regain native feature level support for
tree-sitter functionality, it has had to perform a complete feature critical rewrite of the nvim-treesitter
project. Which itself was a subproject of the NeoVIM project, and by every means is no small feat to accomplishment. The
fact they had to perform a full rewrite at this stage in tree-sitter’s development cycle lends witness to the condition
of the code base upon take over. In other words, either the code base was in such disrepair it was deemed unusable, the
project was so unnecessarily complex it needed simplification, or most likely, the prior developer neglected to document
all aspects of project developement thoroughly.

Whatever the reasons were for the rewrite, it is important to note since it is a full rewrite the API has changed, and
is not fully backwards-compatible. This also means, however you had tree-sitter configured in your NeoVIM configuration,
you more than likely will need to completely reconfigure it. 

#### (Re)Configuring Tree-Sitter for Neovim

Below we will go through all the required steps to configure tree-sitter on NeoVIM.

##### Install the CLI

There is both the node.js package and the rust package for this. For some reason we have always preferred the rust
version.

For some reason, cargo cannot find where the clang libraries are held, so we have to designate them with an environment
variable in front of the command to install the tree-sitter-cli.

```bash
LIBCLANG_PATH=/usr/local/llvm22/lib cargo install --locked tree-sitter-cli
```



#### Impact on Wiki Maintenance

This wiki was created in NeoVIM, was maintained in NeoVIM, and uses Jake Vincent’s brilliant
[mkdnflow](https://www.github.com/jakewvincent/mkdnflow.nvim) package to aid in link navigation and maintaining a
compatible directory structure with the github wiki. 

The current [standing bug](https://github.com/neovim/neovim/issues/39032) in how tree-sitter parses markdown files has
made upkeep of this wiki a going concern. It does not break functionality, but ejects several iritating error messages
in the editor when markdown files are first opened, causes tree-sitter to completely crash, and subsequently strips the
buffer of all syntax highlighting. 

As of the summer of 2026, the current version of NeoVIM is 12, and the reccommended fix is unfortunately to revert
NeoVIM back to version 11, which still maintains full compatibility with tree-sitter. It is uncertain when this is going
to change.

### Insert a Section symbol

To insert a section symbol in either vim or neovim: `Ctrl+k⇧ Shift+S⇧ Shift+E (a Vim digraph)`

### Links

*I reccommended everything and anything written by Von Heikemen*

* [nvim-starter](https://github.com/VonHeikemen/nvim-starter)
* [init.lua](https://gist.github.com/VonHeikemen/8fc2aa6da030757a5612393d0ae060bd)
* [Build your own](https://vonheikemen.github.io/devlog/tools/build-your-first-lua-config-for-neovim/)
* [Which Key for nvim](https://github.com/folke/which-key.nvim)
