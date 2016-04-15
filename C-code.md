#C code 

## Autocomplete variables names/functions

1. **FRONTEND**: **company**; **BACKEND**: switchable between **cedet/semantics** and **clang**

  * company will use semantic by default to complete names. We decided to use semantic because it is the "smartest" autocomplete (when it works). So starting to write a name and then pressing tab will activate company to autocomplete looking in the "semantic database". If semantic cannot complete properly, we can try using another backend (see next point).

  * company-other-backend command used to switch between backends shift-tab (a.k.a. <backtab>). Tries to autocomplete using other backends, mainly clang and gtags. 

  * the used backend is displayed in mode line when completion are proposed. 

2. **Function args**: C-tab

**NOTE**: the autocomplete databases (both for semantic and clang) can be extended using the following custom functions (one time only): 
  * "**ede-new-project**" (for semantic): create the cedet-projects.el file in the root of the project. The user should modify this file with the real paths of the include folders, then **M-x load-file** to expand the semantic autocomplete database. 
  * "**company-clang-project**" (for clang): create the .dir-locals.el file in the root of the project. The user should modify this file with the real paths of the include folders, then **reload the buffer** to expand the clang autocomplete database. 

## Source code navigation:

**Which backend?**

Source code navigation in C is implemented through gtags (a.k.a. ggtags or global).

Why such backend?

The main reason why gtags is that it seems that gtags is very good for C, and it provides super-cool functions (such as ggtags-find-tag-dwim).

Main shortcuts/commands

* create tags table: M-. then follow instructions

* update tags table:

* find entity/function declaration from a component/function instantiation: M-.

* list component/function instantiation from a component/function declaration: M-.

## Automatic indentation of code (t.ex. beautify)

**TBD**

## Narrowing and/or folding

Folding with hs-minor-mode:

* C-c @ C-c Command: hs-toggle-hiding, Toggle hiding/showing of a block
* C-c @ C-h Command: hs-hide-block, Select current block at point and hide it
* C-c @ C-l Command: hs-hide-level, Hide all block with indentation levels below this block
* C-c @ C-s Command: hs-show-block, Select current block at point and show it.

* C-c @ C-M-h Command: hs-hide-all, Hide all top level blocks, displaying only first and last lines.
* C-c @ C-M-s Command: hs-show-all, Show everything

Narrowing:

**TBD**

## Flycheck and visualization of errors

To work properly, Flycheck requires a flycheck-clang-include-path in dir-locals.el (created thorugh **company-clang-project** command) to solve headers. If this is not done, Flycheck will be stuck on non finding headers.

## Debug possiblility (ex: gdb, gcc integration)

   * **compile**: **f5**, requires compilator in PATH. This is accomplished in Windows thanks to 

     (when mswindows-p
        (setenv "PATH" (concat "E:\\cygwin64\\bin;" (getenv "PATH")))) 

   * **breakpoint/gdb** 

  **TBD**

## sr-speedbar with code browser

Can be slow to update on startup. When required a quick refresh: M-x speedbar-update-contents

## Others

## Comments (to be removed)

CODE BROWSE:

M-.
ggtags-find-tag-dwim jump to tag base on context: 

* If the tag at point is a definition, ggtags jumps to a reference. If there is more than one reference, it displays a list of references.
* If the tag at point is a reference, ggtags jumps to tag definition.
* If the tag at point is an include header, it jumps to that header.
You can jump back to original location where you invoked ggtags-find-tag-dwim by M-,, which runs pop-tag-mark (if you follow my key bindings). 

You can also find arbitrary tag definition when invoking M-. on blank space. A prompt asks you for tag pattern, which is a regexp. 

If ggtags gives you a list of candidates, you can use M-n to move to next candidate and M-p to move back previous candidate. 

Use M-g s to invoke Isearch on candidate buffer list. 

M-,: pop-tag-mark, see up. It comes back from where we jumped last