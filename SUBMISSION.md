# Remote Repositories Assignment

## Repository Links

### Open Source Contribution
- Original repository: https://github.com/dev-practic/awesome-calculator
- Fork repository: https://github.com/dev-practic/calculator-fork/tree/main
- Feature branch: feature/multiply

### Corporate Project  
- Main repository: https://github.com/dev-practic/techstart-api
- Backup repository: https://github.com/dev-practic/techstart-api-backup

## Verification Commands

Run these commands in techstart-api-local:
```
git remote -v:
backup	https://github.com/dev-practic/techstart-api (fetch)
backup	https://github.com/dev-practic/techstart-api (push)
origin	https://github.com/dev-practic/techstart-api (fetch)
origin	https://github.com/dev-practic/techstart-api-backup (push)
origin	https://github.com/dev-practic/techstart-api (push)
upstream	git@github.com:dev-practic/techstart-api.git (fetch)
upstream	git@github.com:dev-practic/techstart-api.git (push)
grep -c "push" 
4
git branch -r
  origin/HEAD -> origin/main
  origin/develop
  origin/hotfix/security
  origin/main
 | wc -l
4

Expected output: 
- First command: 4 or more (multiple push URLs)
- Second command: number of remote branches
