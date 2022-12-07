# Interact with Github
## Globe Settings
```
git config --global user.name "samuelwusong"
git config --global user.email "samuelwusong@gmail.com"
```
## Create a new repository on the command line
```
echo "# wiki-notes" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/samuelwusong/wiki-notes.git
git push -u origin main
```
## Clone a new repository on the command line
```
git clone https://github.com/samuelwusong/json-scrubber-go.git
git add go.mod
git add README.md
git add main.go
git add service/
git commit -m "initial check in"
git push origin main
```
## Mirror a repository
```
git clone --bare https://github.com/form3tech-oss/interview-accountapi.git
cd interview-accountapi.git
git lfs fetch --all
git push --mirror git@github.com:samuelwusong/Account-Mananagement.git
```

