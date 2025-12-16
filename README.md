# 5
mkdir Git5
cd Git5
git clone "Repo url"
ls
cd reponame
git branch

echo "f1 added" > f1.txt
git add .
git commit -m "Initial commit"

echo "f2 added" > f2.txt
git add .
git commit -m "Second commit"

git log
git checkout branchname
git remote set-url origin "https://tokenlink@repolink"
git push origin branchname
