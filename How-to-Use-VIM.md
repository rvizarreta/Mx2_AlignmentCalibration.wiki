This instructions serve as a repository of the most important commands used in VIM, from [this source](https://opensource.com/article/19/3/getting-started-vim):

Once you open a file `vim file_name.opts` you are accessing NORMAL mode, which means you can only read and scroll. You can always verify that you are in normal mode by pressing ESC.

Then you can just write `:q!` to close VIM.

By pressing `I` you will be in the INSERT mode, allowing you to make changes. Then press ESC to go back to command line mode and then `:x!` will make you save your work.

One useful feature is when you are in normal mode and use `:set number`. This will display row numbers! In this mode you can do `:<NUMBER>` to jump to the line you want to work with. You can also do `:$` to jump to the last line.

You can press `u` while in NORMAL mode to undo a change.

You can also do `dd` to delete one line.

To highlight text use NORMAL mode, keep pressing v and use the arrows to copy the text you want. Then use `y` (yank mode) to copy it. Use `p` to paste it.

You can also create a new line by using `o`, but notice that will put you in INSERT mode. Press ESC to go back to NORMAL mode.

You can search by going to NORMAL mode and write `:/<WORD_TO_SEARCH>`. By pressing `n` you can navigate to each of the results.

 