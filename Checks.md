## LICENSE Check
This checks that a LICENSE.* file exists in the repository root or in a directory called LICENSE*. Names are not case-sensitive.

### Check Status
✅ : LICENSE file exists and is not empty in either the repository root or in a directory called LICENSE.

⚠ : Multiple LICENSE files found.

❌ : LICENSE file not found or it's empty.

## .gitignore Check
Checks that a .gitignore file exists in the repository root.

### Check Status
✅ : .gitignore file exists in the repository root.

⚠ : .gitignore is empty.

❌ : .gitignore file doesn't exist.

## README Check
Checks that a README file exists in the repository root.

### Check Status
✅ : README.* file exists in the repository root.

⚠ : README.* is empty.

❌ : README.* file doesn't exist.

## GitHub Workflows
Checks that the .github/workflows directory exists and it's not empty.

### Check Status
✅ : .github/workflows directory exists

⚠ : .github/workflows directory exists but is empty.

❌ : .github/workflows directory exists doesn't exist.