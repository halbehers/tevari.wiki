## Creating a Pull Request

### 1. Create a New Branch
To begin, create a new branch with a specific prefix based on the type of change:

- Use `chore/` for small improvements.
- Use `feat/` for new features.
- Use `bugfix/` for bug fixes.
- Use `deps/` for changes related to dependencies.

### 2. Generate a Changeset
Run the following command to generate a changeset:

```sh
pnpm changeset
```
You will be prompted to specify whether the changes should be included in a major, minor, or patch release. Additionally, provide a summary of the changes made.

### 3. Submit the Pull Request
Once your changes are committed and pushed to your branch, create a pull request targeting the main branch of the repository.