**Git Aliases: Workflow Optimization**

Configure global shortcuts to replace repetitive Git commands with quick keystrokes, drastically speeding up your daily workflow.

**The Shortcuts**

`git s` ➔ `git status`

`git a` ➔ `git add .`

`git c` ➔ `git commit -m`

`git co` ➔ `git switch`

**How to Configure**
Run the following commands in your terminal to set these shortcuts globally across all your repositories:


`git config --global alias.s "status"`

`git config --global alias.a "add ."`

`git config --global alias.c "commit -m"`

`git config --global alias.co "switch"`


**How to Revert**
If you need to remove a shortcut and restore the default behavior, use the `--unset` flag followed by the alias name:


`git config --global --unset alias.s`

