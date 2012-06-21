## (1)config user info

git config --global user.name "Firstname Lastname"

git config --global user.email "your_email@youremail.com"


## (2)checkout from repo

git clone git@github.com:ryanzhang5/Hello-World.git .

## (3)git pull ../remote-repository.git/

## (4)commit to remote repo

git remote add origin git@github.com:ryanzhang5/Hello-World.git

git push -u origin master

## (5)commit 
(Commit the changes, -a will commit changes for modified files but will not add automatically new files)

git commit -a -m "These are new changes

## (6)Delete files
(Create a file and put it under version control)

touch nonsense.txt

git add . && git commit -m "a new file has been created"

(Remove the file)

rm nonsense.txt

(Try standard way of committing -> will not work )

git add . && git commit -m "a new file has been created"

 (Now commit with the -a flag)

git commit -a -m "File nonsense.txt is now removed"

(Alternatively you could add deleted files to the staging index via)

git add -A . 

git commit -m "File nonsense.txt is now removed"

## (7)show config

git config --list
