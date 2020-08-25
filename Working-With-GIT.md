This seems like as good a place as any to keep notes on my GIT/GITHUB discovery.
<BR />
<BR />
**_./.gitattributes_**<BR />
can be used to help git interpret files for processing
```
# disable end of line conversion on all files (act responsibly)
*       -text
*.inc   linguist-language=Assembly
*.fasm  linguist-language=Assembly
*.g     linguist-language=Assembly
```
<BR />
./.git/info/exclude<BR />
takes patterns for files and folders to ignore. For example, it's a good idea to exclude object files, generated data/logs, etc.