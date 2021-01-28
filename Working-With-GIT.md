This seems like as good a place as any to keep notes on my GIT/GITHUB discovery.

***
**_./.gitattributes_**<BR />
can be used to help git interpret files for processing
```
# disable end of line conversion on all files (act responsibly)
*       -text
*.inc   linguist-language=Assembly
*.fasm  linguist-language=Assembly
*.g     linguist-language=Assembly
```

***
./.git/info/exclude<BR />
.gitignore<BR />
takes patterns for files and folders to ignore. For example, it's a good idea to exclude object files, generated data/logs, etc.

***
I found a trick online to render math equations on github README page using Latex syntax. Something like this: *img src="https://render.githubusercontent.com/render/math?math=(P_{t+2} - P_{t+1})/P_{t+1}"*
<BR />
Doesn't work in wiki.

