#C code 

## Autocomplete variables names/functions

## Source code navigation:
   * jump from function instantation(s) och function definition and viceversa 
   * if possible, with SAME button combinations between the different languages (ex: M-, M-.)
   * specify which Backend for each mode (gtags, etags, or... and why)

## Automatic indentation of code (t.ex. beautify)

## Narrowing 

## Flycheck and visualization of errors

## Debug possiblility (ex: gdb, gcc integration)
   * compile
   * breakpoint

## sr-speedbar with code browser

## Others

## Comments (to be removed)
CODE BROWSE:

M-.
C: ggtags-find-tag-dwim jump to tag base on context: 
o	If the tag at point is a definition, ggtags jumps to a reference. If there is more than one reference, it displays a list of references.
o	If the tag at point is a reference, ggtags jumps to tag definition.
o	If the tag at point is an include header, it jumps to that header.
You can jump back to original location where you invoked ggtags-find-tag-dwim by M-,, which runs pop-tag-mark (if you follow my key bindings). 
You can also find arbitrary tag definition when invoking M-. on blank space. A prompt asks you for tag pattern, which is a regexp. 
If ggtags gives you a list of candidates, you can use M-n to move to next candidate and M-p to move back previous candidate. Use M-g s to invoke Isearch on candidate buffer list. 
Used both to find function declaration and where it is used (both M-. and ctags-search of ctags VHDL)


VHDL: classic find-tag. It is used to find entity from a component instantiation, or a constant, etc.

M-,
C: pop-tag-mark, see up. It comes back from where we jumped last
VHDL: continue find-tag

In VHDL, to find component instantiations from entity, we can: 
Ctags-search work.<entity name> and then continue with M-,
Or
M-x tags-apropos RET regexp RET
Display a list of all tags matching regexp. 
Similar to C.
Source: https://www.gnu.org/software/emacs/manual/html_node/emacs/List-Tags.html#List-Tags


WHY ctags for vhdl and gtags for C?

http://stackoverflow.com/questions/16814436/vhdl-tags-not-efficient-in-vim-with-ctagstaglist
https://www.reddit.com/r/emacs/comments/3pni17/ctags_etags_or_gtags/

HOWTO vhdl ctags emacs
https://www.gnu.org/software/emacs/manual/html_node/emacs/Etags-Regexps.html

Flycheck for VHDL:
https://gist.github.com/MasWag/4b74f9ac8f1014a73246
