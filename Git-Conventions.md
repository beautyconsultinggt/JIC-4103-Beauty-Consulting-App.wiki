## Pre-commit Hooks
We use Husky to run the following git commit hooks before every commit 
1. Prettier - automatically apply formatter to staged files

To commit without the hook, see [Husky docs](https://typicode.github.io/husky/how-to.html#skipping-git-hooks).

## Branch Naming
1. Use hyphens for multi-word phrases
2. Adhere to the format `<group>/<descriptive-branch-name>` i.e. `feature/login-page`
- The current groups we are using: `feature`, `hotfix`, `refactor`
