## Configure Git on Your Kali Machine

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

```
git add .
git commit -m "c"
git push
```

use the token as your password when prompted 

InaFricke (username)


Set up your identity: 

```
git config --global user.name "InaFricke"
git config --global user.email "your.email@example.com"
git config --list (to check)
git init
```

Check your configuration:
bashgit config --list


```
echo "# SEC-335-Wiki" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin git@github.com:InaFricke/SEC-335-Wiki.git
git push -u origin main
```