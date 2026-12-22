# Git and GitHub Lab
Practice project connecting a local repository to GitHub
 
# Git and GitHub Connection - Hands-On Integration

Practice project showing how to connect a local Git repository to a remote GitHub repository using HTTPS and SSH.

## What I did
- Created a local repository with a README and committed it
- Created an empty repository on GitHub and linked it as `origin` over HTTPS
- Pushed the `main` branch and edited the README on GitHub
- Used `git pull` to bring the GitHub change into my local branch (fast-forward, no conflict)
- Generated an SSH key, added the public key to GitHub and tested the connection
- Switched the remote from HTTPS to SSH and pushed `CONTRIBUTING.md`
- Listed the remotes, renamed `origin` to `upstream`, and removed it

## Commands used
git init -b main
git remote add origin <https-url>
git push -u origin main
git pull origin main
ssh-keygen -t ed25519
ssh -T git@github.com
git remote set-url origin <ssh-url>
git remote -v
git remote rename origin upstream
git remote remove upstream

## Author
Prabhu Palle, Batch D30
