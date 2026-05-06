# Git Branch Merging Task Commands

Source converted from the attached text file. [file:1]

```bash
mkdir Git-branch-merging
cd Git-branch-merging/
git init
git status
touch m1
git add .
git status
git commit -m "1st file in master" m1
git status
git tag 0.1
ls
git tag
git checkout -b Develop
git branch
touch d1 d2 d3
ls
git add .
git status
git commit -m "1st file in Develop" d1
git status
git commit -m "2nd file in Develop" d2
git commit -m "3rd file in Develop" d3
git status
git checkout -b fb1
git branch
touch fb1.f1 fb1.f2
git add .
git status
git commit -m "1st file in fb1" fb1.f1
git commit -m "2nd file in fb1" fb1.f2
git status
git checkout Develop
git checkout -b fb2
touch fb2.f1 fb2.f2 fb2.f3
ls
git status
git add .
git commit -m "1st file in fb2" fb2.f1
git commit -m "2nd file in fb2" fb2.f2
git commit -m "3rd file in fb2" fb2.f3
git status
git switch master
ls
git checkout -b hotfix
git branch
touch h1
git add .
git commit -m "1st file in hotfix" h1
git status
git switch master
git merge hotfix -m "Merging hotfix into master branch"
touch m2
git status
git add .
git commit -m "2nd file in master" m2
git status
git tag 0.2
git switch Develop
git merge hotfix -m "Merging hotfix into Develop branch"
ls
touch d4 d5 d6
git add .
git status
git commit -m "4th file in Develop" d4
git commit -m "5th file in Develop" d5
git commit -m "6th file in Develop" d6
git status
git branch
git merge fb2 -m "Merging fb2 into Develop branch"
git checkout -b Release
git branch
touch r1 r2
git add .
git commit -m "1st file in Release" r1
git commit -m "2nd file in Release" r2
git checkout Develop
ls
touch d7
git add .
git commit -m "7th file in Develop" d7
git merge Release -m "Merging Release into Develop branch"
git checkout fb2
git merge Develop -m "Merging Develop into fb2 branch"
ls
touch fb2.f4 fb2.f5 fb2.f6
ls
git status
git add .
git commit -m "4th file in fb2" fb2.f4
git commit -m "5th file in fb2" fb2.f5
git commit -m "6th file in fb2" fb2.f6
git status
git checkout Release
ls
touch r3 r4
git add .
git commit -m "3rd file in Release" r3
git commit -m "4th file in Release" r4
git checkout master
git merge Release -m "Merging Release into Master branch"
ls
touch m3
git add .
git commit -m "3rd file in master" m3
git tag 1.0
git checkout Develop
ls
touch d8
git add .
git commit -m "8th file in Develop" d8
git merge Release -m "Merging Release into Develop branch"
git checkout fb1
ls
touch fb1.f3 fb1.f4
git add .
git commit -m "3rd file in fb1" fb1.f3
git commit -m "4th file in fb1" fb1.f4
git checkout Develop
git merge fb1 -m "Merging fb1 into Develop branch"
git merge fb2 -m "Merging fb2 into Develop branch"
ls
touch d9
git add .
git commit -m "9th file in Develop"
git checkout Release
ls
touch r5
git add .
git commit -m "5th file in Release" r5
git merge Develop -m "Merging Develop into Release"
git checkout master
git merge Release -m "Merging Release into master branch"
touch m4
git add .
git commit -m "4th file in master"
git tag 1.1
git checkout Develop
git merge Release -m "Merging Release into Develop branch"
touch d10
git add .
git commit -m "10th file in Develop" d10
git checkout master
git remote -v
git remote add origin https://github.com/saichander2311/Git-branches.git
git push -u origin master
git push --all origin
git push origin --tags
```
