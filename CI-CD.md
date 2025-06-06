# 🤖 CI/CD with GitHub Actions

This project uses GitHub Actions to automate build, test, and validation processes for every pull request.

## 🔄 Automated Workflow

- Installs dependencies using `npm ci`  
- Runs linter with `npm run lint`  
- Builds the production version using `npm run build`  
- Verifies if the project is ready for deployment  

## 🧪 Tests and Validations

You can configure additional steps, such as:

```yaml
- name: Run ESLint
  run: npm run lint

- name: Build
  run: npm run build

## 📁 Workflow File

Below is a basic example of a workflow file located at .github/workflows/main.yml:

name: CI/CD

on:
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: 22.2.0
      - run: npm ci
      - run: npm run lint
      - run: npm run build
