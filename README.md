# GIT_GITHUB_Course

git --version
git init -->> 
git status - to see the status of files

// set username and mail id
git config --global user.name "subodh"
git config --global user.mail "subodh.chouhan@irissoftware.com"


git add index.css ->>> save the chages and move the changes from working directory to staging Area
git add . >>> all files move to staging area.

#we can also change the status of multiple files in one command like
git add index.css index.html

git commit -m "initial website is ready" -->>>  save changes locally 

git log ->>> to check changes histroy

git log --oneline  -->> The git log --oneline command displays Git commit history in a single-line format.

git status >>> to see the status of files

#if any file/s goes to staging area by mistake then we can also rollback by using 
git restore --staged index.css

#now to commit
git commit -m "fixed bug"

then we can check by using >>> git log --oneline
