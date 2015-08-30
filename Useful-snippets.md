This is place to collect some useful snippets of code. These are things that are great to have for some people, but don't belong in utw proper. Some of these are just settings for unite. Unite is really powerful and I recommend browsing its documentation to find out what it can do. 

# Notes Source #

It is nice to have a full screen display of the notes window and have the notes preview as you scroll the list. To do this use:

```vim
" As a command
:Unite taskwarrior/notes -auto-preview -vertical-preview -no-split

" As a mapping
nnoremap <silent> <Leader>Tn :Unite taskwarrior/notes -auto-preview -vertical-preview -no-split
```

If you want the notes to appear on the right, add:

```vim
set splitright
```

in your vimrc. This will change the behavior of all vertical splits however. If you want to only have `splitright` for a this view, then a function like below is required:

```vim
function! NotesPreview() abort
  let split = &splitright
  Unite taskwarrior/notes -auto-preview -vertical-preview -no-split 
  let &l:splitright = split
endfunction
```

You can bind this using:

```vim
```

# Discovering Sources #

Since this provides so many sources it is useful to browse them to discover things. One way to do this is:

```vim
:Unite sources -input=taskwarrior
```

This will create a unite buffer of just taskwarrior sources and some descriptions for each. You can browse and then open each one.

# Custom Key Bindings #

You can modify the `ftplugin/unite.vim` to add bindings to the unite buffer. However, this will effect _all_ unite buffers. If you want the bindings to only be available in a taskwarrior source then you have to set a profile name when calling unite and check for it.  