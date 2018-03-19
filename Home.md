Welcome to the pidginim wiki!


Branching Structure:

* The `master` branch always contains a git-mirror of the unmodified Pidgin source
    * To update the pidgin version:
        1. Check out the `master` branch
        2. Delete everything (`rm -r *`, not `git rm -r *`)
        3. Extract the latest pidgin source tar archive in there
        4. Add all changes (`git add .`)
        5. Commit following previous message conventions
        6. Push master branch
* The `pidginim` branch contains all of the pidgin improvements we've made
    * This is always based off of the `HEAD` of `master`
    * After updating the `master` branch, do the following:
        1. Rebase off master (`git rebase master`)
        2. Tag `HEAD` with the new pidginim version
        3. Force push this branch to replace it