# ALL code

This page aims to describe functionalities which are common between all "code" modes.

## Magit

Git project management through emacs.

* Activate with **M-x magit-status**, it will open a new shell.

* in the new shell press **h** to get help about possible commands (e.g. **c** for commit, **s** for stage file...).

* in the new shell press **l** to get help about possible logs. For example, **l l** shows tree of branches/commits exactly as gitk.

Common commands:

* **stage** a file = **s**
* **unstage** a file = **u**
* **untrack/discard** a file from git revision = **k**

* **commit** = **c** then C-c C-c after commit message
* ...

NOTE: push (P) does not fully work on Windows due to login problems