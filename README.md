PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> 
PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> git init
Reinitialized existing Git repository in C:/Users/4518.SCHOOLS/Desktop/გამოცდა 1/.git/
PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> git config- global"tazo masurashvili"
git: 'config-' is not a git command. See 'git --help'.

The most similar command is
        config
PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> git status
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README
        index.html

nothing added to commit but untracked files present (use "git add" to track)
PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> 
PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> git add .   
PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> git branch
PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> git remote add
usage: git remote add [<options>] <name> <url>

    -f, --[no-]fetch      fetch the remote branches
    --[no-]tags           import all tags and associated objects when fetching
                          or do not fetch any tag at all (--no-tags)
    -t, --[no-]track <branch>
                          branch(es) to track
    -m, --[no-]master <branch>
                          master branch
    --[no-]mirror[=(push|fetch)]
                          set up remote as a mirror to push to or fetch from

PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> git push
fatal: No configured push destination.
Either specify the URL from the command-line or configure a remote repository using

    git remote add <name> <url>

and then push using the remote name

    git push <name>

To push to multiple remotes at once, configure a remote group using

    git config remotes.<groupname> "<remote1> <remote2>"

and then push using the group name

    git push <groupname>

PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> git.log
git.log : The term 'git.log' is not recognized as the name of a cmdlet, function, script file, or operable program. Check the spelling of the name, or if a path was included, 
verify that the path is correct and try again.
At line:1 char:1
+ git.log
+ ~~~~~~~
    + CategoryInfo          : ObjectNotFound: (git.log:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException
 
PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   README
        new file:   index.html

PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> git config --global user.name "Masurashvili Tazo"
PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> git status 
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   README
        new file:   index.html

PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> git log 
fatal: your current branch 'master' does not have any commits yet
PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> git branch 
PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> git commit -m "added Read Me and index.html"
[master (root-commit) 7b88eea] added Read Me and index.html
 Committer: Masurashvili Tazo <@schools.emis.ge>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly:

    git config --global user.name "Your Name"
    git config --global user.email you@example.com

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 2 files changed, 15 insertions(+)
 create mode 100644 README
 create mode 100644 index.html
PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> git remote add origin https://github.com/anameurmishvili45-bit/gamocda-1.git
PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> git branch
* master
PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> git push -u origin master 
remote: Permission to anameurmishvili45-bit/gamocda-1.git denied to ljiqidze435-tech.
fatal: unable to access 'https://github.com/anameurmishvili45-bit/gamocda-1.git/': The requested URL returned error: 403
PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> git push -u origin master
info: please complete authentication in your browser...
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 20 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (4/4), 581 bytes | 581.00 KiB/s, done.
Total 4 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/anameurmishvili45-bit/gamocda-1.git
 * [new branch]      master -> master
branch 'master' set up to track 'origin/master'.
PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> git log 
commit 7b88eea686e4fce2d964add92da0e0ee6d14f7ef (HEAD -> master, origin/master)
Author: Masurashvili Tazo <@schools.emis.ge>
Date:   Wed Dec 23 13:49:15 2026 +0400

    added Read Me and index.html
PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> git status 
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean
PS C:\Users\4518.SCHOOLS\Desktop\გამოცდა 1> 