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
git remote -v | grep -c "push"
git branch -r | wc -l
```

Expected output: 
- First command: 4 or more (multiple push URLs)
- Second command: number of remote branches
