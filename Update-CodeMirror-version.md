Let's assume that Notepadqq is currently using CodeMirror 4.7.0 and you want to upgrade it to CodeMirror 4.8.0.
From within our [CodeMirror fork](https://github.com/notepadqq/CodeMirror):

    git remote add upstream https://github.com/codemirror/CodeMirror.git # First time only
    git checkout master
    git pull upstream master
    git checkout 4.8.0
    git checkout -b 4.8.0-nqq
    git merge 4.7.0-nqq
    git push --all

Then, remember to update the submodule in Notepadqq to point to the new 4.8.0-nqq branch.