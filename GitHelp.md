Git Command & its help.

**Mastering GIT.**

Git has four Area.

1. Stash
2. Working Area
3. Index### 
4. repository. 

The Repository is inside the .git folder under Working area. The .git folder has multiple folder inside one of them is objects which contains blob (Content Object), tree (directory) and commit related details.

Branches are references to commit. multiple branch can point different commit.
Head is special pointer which always pointing to current branch commit. The commit which are not tied up with any branch will be garbage collected.
Index: The index stands in between working area and repository. it also called staging area. By adding you stage your changes from working are to index that is why index is called staging area. 
git diff : compare the working are and Index.
git diff --cached : compares between Index and Repository.
git add : updated files copies  from working area to Index.
git commit: updated files gets copied from Index to repository.
git diff branch1 branch2 : This gives difference between two branch.
git checkout <branch name> : The head is moves and points from current branch to t branch we checkout inside repository. It also copies the content from repository to index and working area. It copies the content which is referenced by the checked out branch commit pointer.

Branches are references to commit. multiple branch can point diffrent commit.
Head is specical pointer which alwasy pointing to current branch commint. The commit which are not tied up with any branch will be garbage collected.
Index: The index stands in between working area and repository. it also callled staging area. By addint you stage your changes from working are to index that is why index is called staging area. 
git diff : compare the working are and Index.
git diff --cached : compares between Index and Repository.
git add : updated files copies  from working area to Index.
git commit: updated files gets copied from Index to repository.
git diff branch1 branch2 : This gives diffrences between two branch.
git checkout <branch name> : The head is moves and points from current branch to t branch we chekout inide repository. It also copies the content from repository to index and working area. It copies the content which is refenced by the checked out branch commit pointer.
git rm --cashed filename :remove the files from index and not removing from working area. 
mv filename1 filename2 in working area
then git add filename2 and then git commint finename2
git mv filesnamme1 filename2 : This rename the files in working aread in index. it dose above two operation mv and then git add. 
command that moves the branch : commit, merge, rebase, pull
git reset : moves the branch to current branch alogn with headc , you can pick the commit to point.
git reset --hard: resets copies from current (New) commit of repositories to index and working in current branch.
git reset --mixed: Resets copies from current commit in repository to index only
git reset --soft: reset means just move the branch in repository to current or new commit and dont touch anything inside the index and working area. in current branch
in short reset move the current brach and optionally copies data from the repository to other areas.
git reset --hard  <commit hash>: git move the branch to the given commit hasy in repository and copies the comint to index and working area.
git reset HEAD 
copies data from repositories to index
git reset --hard HEAS; Copies from repositories to index and working area to the current commit
in repositories
git stash --include-untracked : Copies data (uncommited) from index and working area to stash. It aslo checkout ( ie copy) current commit from repository to index and working area. 
git stash list : shows list of stuff have stashed
it store the changes you want ot placed inside.
git stash apply : to apply the changes from stash to working area and index.
git stash clear: to clean stash area.
git show <hash> : shows the details of that change
git reset HEAD filename: Copies the current ommit from repository to index
git checkout HEAD filename: copies current commit from repository to index and working area
git log: shows the history
git log --graph --decorate --oneline
git show <hash>: shows details informaiton about hash commit
git show branchname
git show HEAD
git show HEAD^^ : show second last commit
git show HEA^ : shows second last commint details
git show HEAD@{"1 month ago"}: wher the head was one month a go
git show HEAS~2: same as above
git show HEAD~2^2: when there is branch related 
git blame filename : to see from where file is coming
git diff HEAD~2 : diff between two commit in current branch
git diff branch1 branch2
git help log
git log --patch :details diff of each commit
git log --grep apple --oneline: to filter the commint message
git log -Gapple --patch: shows which commit reoved the apple word 
git grep :very helpful command
git log -n --oneline : shows last three commit
git log HEAD~5..HEAD^ --oneline : show commit 5 commit before HEAD to parent of HEAD
git log branch..master --online: branch comparision
Never use rebase command once you push shared repository
never rebase shared history
git commit --amend : changes the history 
of latest commit ...
git rebase --interactive or git rebase -i 
git rebase -i origin/master : above this commit we are rerighing the history
pick: Git will take the commit one after another and shows in history
reward 
squash
squash : means remove the history logs
squash: interactive meassageg ask which message you want to choose
reword: to fix bad renaming the message
git rebase --continue 
Everytime when reference move in git it logs that in reflog.
git reflog HEAD: This give movement of refence in git branch
git show HEAD@15: Show the reference with respect to that HEAD commit
git revert <HASH>: This will revert the commit, Git will create automatically oposit of the hash commit.
revert dosnt mean undo
git commit --amend: to modifiled very latest commit
git cherry-pick: get perticular commit from branch a to branch 2


### Training Two: Configuring GIT:
1. System level configuration: /etc/gitconfig
      git config --system
    
2. user level : user.home/.config
      git config --global
3. repository level: inside git project repository .git/config
      git config 

git config --global --list
git config --global help.autocorrect 1
git config --global core.editor notepad++
git config --global color.ui auto
git config --global core.autocrlf true|false|input

git config --unset 



============

Auto completion for git

wget https://github.com/git/git/blob/master/contrib/completion/git-completion.bash

and then edit to your bash profile
echo -e "\nsource ~/git-completion.bash" >> ~/.bash_profile

Alias

git config --global alias.cma "commit --all -m"

git config --global  alias.qm '!git checkout $1;git merge @{-1}'  

git config --global  alias.lg "log --pretty='%Cred%h%Creset |%C(blue)%d%Creset %s %Cgreen(%cr)%Creset %C(cyan)[%an]%Creset' --graph"

git log --decorate --graph --oneline --pretty
