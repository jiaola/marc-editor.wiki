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

## Build the changes into brace

After changes made in ACE are pushed to the ace-builds submodule, we can update brace with the new changes. 

```
cd brace
node build/update.js
```

Commit changes to github

```
git add .
git commit -a -m 'A commit message'
git push
```

## Update brace in marc-editor

```
cd marc-editor
npm update brace
```