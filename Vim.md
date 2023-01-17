* Find each occurrence of 'foo' (in all lines), and replace it with 'bar': `:%s/foo/bar/g`
* Edit files inside a zip file: Just execute `vim file.zip` and you will be shown a list of files inside the zip archive. Choose the one you want to edit, change what you want, and exit with `:x`. If vim responds with: `Cannot make changes, 'modifiable' is off` run `:set modifiable` or `:set ma`. (source: https://superuser.com/a/751171)
* Delete all text: Use normal mode. If necessary, type `gg` to move the cursor to the first line. Then type `dG` to delete all the lines/text.

## Log Search with Vim 

Pipe to Vim: `yarn logs -applicationId <appId> | vim -`

Search in Vim: 
- Forward: `/` + pattern/word + `enter`
- Backward: `?` + pattern/word + `enter`

Once word is found, press
- `n` for next occurrence
- `N` for previous ocurence

Case insensitive search: 
- either `:set ignorecase`
- or use `\c` in pattern, e.g. `\cerror`

Finding this or that:
- `red\|green\|blue`
- `\cerror\|\cexception`

More info: https://vim.fandom.com/wiki/Search_patterns
