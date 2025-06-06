# 🛡 Branch Protection

The `main` branch is protected to ensure codebase integrity.

## 🪄 Enabled Rules

- Pull requests are required  
- Code review is mandatory  
- At least one approval is needed  
- GitHub Actions workflows must pass before merging  

## 🔧 How to Configure

1. Go to your repository on GitHub  
2. Navigate to *Settings > Branches*  
3. Click on **Add rule**  
4. Select `main` as the branch  
5. Check the following options:

- ✅ Require a pull request before merging  
- ✅ Require approvals  
- ✅ Require status checks to pass  

## 💡 Recommendations

- Never force push to `main`  
- Always use feature-named branches (`feat/`, `fix/`, `docs/`)  
