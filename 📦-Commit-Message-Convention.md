This project follows a **standardized commit message convention** to ensure consistency and improve collaboration.  
We use [`commitlint`](https://commitlint.js.org) along with [`simple-git-hooks`](https://github.com/toplenboren/simple-git-hooks) to automatically validate commit messages.

---

## 🤔 Why do we use it?

- 📚 Keep the Git history clean and easy to read  
- 🤖 Enable automation, like changelog generation and semantic versioning  
- 👥 Improve collaboration and code review by using consistent language  
- 🚨 Prevent poorly written or unclear commit messages

---

## ⚙️ How it's configured

We use [`commitlint`](https://commitlint.js.org) to enforce the [Conventional Commits](https://www.conventionalcommits.org/) specification and [`simple-git-hooks`](https://github.com/toplenboren/simple-git-hooks) to trigger validation automatically on every commit.

### 1. Install dependencies

```bash
npm install --save-dev @commitlint/{config-conventional,cli} simple-git-hooks
```

### 2. Create the commitlint configuration

In the root of your project, create a file named `commitlint.config.js` with the following content:

```
module.exports = { extends: ['@commitlint/config-conventional'] };
``` 

### 3. Add hook config to `package.json`

```
"simple-git-hooks": {
  "commit-msg": "commitlint -E HUSKY_GIT_PARAMS"
}
```

### 4. Install the Git hooks

```
npx simple-git-hooks install
```

## 🧪 How it works

After setup, every time you make a commit, `commitlint` checks if your message follows the proper format.  
If not, the commit will be blocked until the message is fixed ✅

## 📝 Example

A valid commit message follows this structure:

```<type>: <short description>```

Example:

feat: add user settings form validation

Common types include:

- `feat` – A new feature  
- `fix` – A bug fix  
- `docs` – Documentation only changes  
- `style` – Changes that do not affect the meaning of the code (formatting, etc.)  
- `refactor` – A code change that neither fixes a bug nor adds a feature  
- `test` – Adding or correcting tests  
- `chore` – Other changes that don’t modify src or test files

For more details, check out [Conventional Commits](https://www.conventionalcommits.org/).