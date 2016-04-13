#VHDL code 

## Autocomplete variables names/functions

At the moment, it is considered sufficient the one provided by vhdl-mode. 
Start writing and then just press TAB multiple times to get completions. 

## Source code navigation:

**Which backend?**

Source code navigation in VHDL is implemented through **ctags** (a.k.a. etags when customized for emacs). 

**Why such backend?**

The main reason why ctags is that it seems that gtags is not very good for VHDL (to be checked). 
Ctags can be integrated in gtags, but it looked difficult for Windows integration. 

**Main shortcuts/commands**

* create tags table:  
M-x ctags-create-tags-table or ctags -e -R --languages=vhdl ./<root folder>

* update tags table:  
M-x ctags-update-tags-table

* find entity/function declaration from a component/function instantiation:  
M-. a.k.a. "classic" [find-tag](https://www.gnu.org/software/emacs/manual/html_node/emacs/Find-Tag.html#Find-Tag). 

* list component/function instantiation from a component/function declaration:  
I have not find yet a stable solution, depending on how VHDL is written.  
M-x ctags-search work.<entity name> then M-,
M-. M-,
M-x [tags-apropos](https://www.gnu.org/software/emacs/manual/html_node/emacs/List-Tags.html#List-Tags) <entity name>

## Automatic indentation of code (t.ex. beautify)

At the moment, it is considered sufficient the one provided by vhdl-mode:  
C-c M-b for a portion of text  
C-c C-b for the whole buffer  

## Narrowing and/or folding

Folding with hs-minor-mode:

* C-c @ C-c Command: hs-toggle-hiding, Toggle hiding/showing of a block.
* C-c @ C-h Command: hs-hide-block, Select current block at point and hide.
* C-c @ C-l Command: hs-hide-level, Hide all block with indentation levels below this block.
* C-c @ C-s Command: hs-show-block, Select current block at point and show it.

* C-c @ C-M-h Command: hs-hide-all, Hide all top level blocks, displaying only first and last lines.
* C-c @ C-M-s Command: hs-show-all, Show everything.

Narrowing:

**TBD**

## Flycheck and visualization of errors

Configured by default flycheck with ghdl backend. It requires ghdl installed and present in the path. 
NOTE: errors about "non visible libraries" can occour, this is due to the fact that the compiler compiles the single file, not the whole project. However, if we provide a work folder with all project compiled the problem should not persist. However, we can live with that.

If ghdl is not in the path, the flycheck mode is disabled. 

[1] Flycheck for VHDL: https://gist.github.com/MasWag/4b74f9ac8f1014a73246

## Debug possiblility (ex: gdb, gcc integration)

* compile: compilation is included in vhdl-mode (C-c C-k). Ghdl is configured by default and expected in the path. Depending on the compilator used, we could be forced to create the "work" directory (for example, when using Modelsim, this can be achieved with the command "vlib work"). 

* breakpoint: not really needed in vhdl, used graphical tools to debug (gtkwave, Modelsim, etc.).

## sr-speedbar with code browser

At the moment, it is considered sufficient the browsing options provided by vhdl-mode when activating sr-speedbar.  

## Additional notes:

**Improve ctags VHDL parser**  

http://stackoverflow.com/questions/16814436/vhdl-tags-not-efficient-in-vim-with-ctagstaglist  
https://www.reddit.com/r/emacs/comments/3pni17/ctags_etags_or_gtags/
https://www.gnu.org/software/emacs/manual/html_node/emacs/Etags-Regexps.html
