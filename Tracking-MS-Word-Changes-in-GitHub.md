The approach used to track changes here was inspired by this post:
http://blog.martinfenner.org/2014/08/25/using-microsoft-word-with-git/

The method is as follows:

1. Commit original file in MS Word format.
2. Install [pandoc](http://pandoc.org/README.html), a library that converts to/from markdown format. This will allow the text changes from MS Word to be more easily seen.
3. Add the following settings to the git repository:
```
# .gitattributes file in root folder of your git project
*.docx diff=pandoc
```
```
# .gitconfig file in your home folder
[diff "pandoc"]
  textconv=pandoc --to=markdown
  prompt = false
[alias]
  wdiff = diff --word-diff=color --unified=1
```
4. For each commit, add a title and explanation of the changes. Upon each new commit run:

    a. ```git wdiff 2012Rules.docx > changes.diff``` (Converts to pandoc and then runs a word-based diff)
    
    b. ```ansi-to-html -ntrue changes.diff>changes.html``` (Converts the changes.diff file to html)

5. To create a history of all changes run:
```git log -p --word-diff=color 2012Rules.docx```

As a next step, we can install Google's diff-match-patch library (with the Python extension by @JoshData, [here](https://github.com/JoshData/diff_match_patch-python) to run the diff.

