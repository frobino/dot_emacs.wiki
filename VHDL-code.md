#VHDL code 

## Autocomplete variables names/functions

## Source code navigation:
   * jump from function instantiation(s) och function definition and viceversa 
   * if possible, with SAME button combinations between the different languages (ex: M-, M-.)
   * specify which Backend for each mode (gtags, etags, or... and why)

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
M-. a.k.a. "classic" find-tag. 

* list component/function instantiation from a component/function declaration:  
I have not find yet a stable solution, depending on how VHDL is written.  
M-x ctags-search work.<entity name> then M-,
M-. M-,
M-x tags-apropos <entity name>

## Automatic indentation of code (t.ex. beautify)

## Narrowing 

## Flycheck and visualization of errors

## Debug possiblility (ex: gdb, gcc integration)
   * compile
   * breakpoint

## sr-speedbar with code browser