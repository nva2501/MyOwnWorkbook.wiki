Git Command & its help.


Mastering GIT.

Git has four Area.

1. Stash
2. Working Area
3. Index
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
