Marc Editor uses ACE as the text editor. 

Steps to build the MARC text mode in ACE:

## Build ACE with Marc Text

Make changes to the following

* `lib/ace/mode/marctext.js`
* `lib/ace/mode/marctext_worker.js`
* `lib/ace/mode/marctext_highlight_rules.js`

Build ACE: 

```
node ./Makefile.dryice.js -nc
```

Push changes to github

```
git push  # push to main repository
git push --recurse-submodules=on-demand  # push submodule
```


