#C code 

## Autocomplete variables names/functions

1. **FRONTEND**: **company**; **BACKEND**: switchable between **cedet/semantics** and **clang**

* company-other-backend command used to switch between backends (e.g. (define-key company-active-map (kbd "C-e") #'company-other-backend) ). 

* the used backend is displayed in mode line when completion are proposed. 

OLD NOTES TO BE REMOVED:

Does not work yet with std library, trying to follow commit bff7b88eec9f33d5853a4cff6ee5061ec908ae49 5/1/2016 log. 

Crashing with company?

2. **Function args** 



## Source code navigation:

**Which backend?**

Source code navigation in C is implemented through gtags (a.k.a. ggtags or global).

Why such backend?

The main reason why ctags is that it seems that gtags is very good for C, and it provides super-cool functions (such as ggtags-find-tag-dwim).

Main shortcuts/commands

* create tags table:

* update tags table:

* find entity/function declaration from a component/function instantiation:

* list component/function instantiation from a component/function declaration:

## Automatic indentation of code (t.ex. beautify)

## Narrowing 

## Flycheck and visualization of errors

## Debug possiblility (ex: gdb, gcc integration)
   * compile
   * breakpoint

## sr-speedbar with code browser

Can be slow to update on startup. 
When required a quick refresh: 
M-x speedbar-update-contents

## Others

## Comments (to be removed)
CODE BROWSE:

M-.
C: ggtags-find-tag-dwim jump to tag base on context: 

* If the tag at point is a definition, ggtags jumps to a reference. If there is more than one reference, it displays a list of references.
* If the tag at point is a reference, ggtags jumps to tag definition.
* If the tag at point is an include header, it jumps to that header.
You can jump back to original location where you invoked ggtags-find-tag-dwim by M-,, which runs pop-tag-mark (if you follow my key bindings). 

You can also find arbitrary tag definition when invoking M-. on blank space. A prompt asks you for tag pattern, which is a regexp. 

If ggtags gives you a list of candidates, you can use M-n to move to next candidate and M-p to move back previous candidate. 

Use M-g s to invoke Isearch on candidate buffer list. 

M-,: pop-tag-mark, see up. It comes back from where we jumped last