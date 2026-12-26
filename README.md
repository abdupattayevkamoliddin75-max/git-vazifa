# git-vazifamkdir git-vazifa && cd git-vazifa
git init
echo "# Git vazifa" > README.md
git add README.md
git commit -m "Birinchi commit"
git branch -M main
git remote add origin https://github.com/abdupattayevkamoliddin75-max/git-vazifa.git
git remote -v
git push -u origin main
git switch -c dev
echo "dev branchdagi fayl" > dev.txt
git add dev.txt
git commit -m "dev.txt qo'shildi"
git push -u origin dev
git switch main
git fetch origin
cat README.md                      # hali o'zgarmagan
git log main..origin/main --oneline   # yangi commit ko'rinadi
git pull origin main
cat README.md                      # endi o'zgargan
