# DOT_EMACS PROJECT GOAL:

Create a cross-OS .emacs file which enables to use the same editor (Emacs) with similar functionalities to browse/edit code written in different languages (mainly VHDL, C, C++, C#, Haskell).

The main required functionalities are:

1. Autocomplete variables names/functions
2. Source code navigation:
   * jump from function instantation(s) och function definition and viceversa 
   * if possible, with SAME button combinations between the different languages (ex: M-, M-.)
   * specify which Backend for each mode (gtags, etags, or... and why)
3. Automatic indentation of code (t.ex. beautify)
4. Narrowing 
5. Flycheck and visualization of errors
6. Debug possiblility (ex: gdb, gcc integration)
   * compile
   * breakpoint
7. sr-speedbar with code browser

The look of the editor for all languages should be 2 columns, one for code, one for browsing (sr-speedbar)

NOTE:
This project is developed to be as less intrusive as possible, i.e. it does NOT install automatically any package in your emacs. If missing packages are detected, a message will appear in the *Message* buffer. The user can then decide if to install manually the specific package or not. However, if not all required packages are installed, we cannot ensure that all functionalities are supported.

NOTE2:
Windows users (but also Linux users) should check that some tools are specified in PATH.
Especially Windows users should modify in the .el files the paths to some tools indicating where they are installed on their local PCs. 