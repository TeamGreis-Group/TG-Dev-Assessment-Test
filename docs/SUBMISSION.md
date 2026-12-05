# Submission Guide

Follow these steps to submit your TeamGreis Developer Assessment.

## 1. Get the repository

Use the candidate-specific repository or fork supplied by the recruitment team.

```bash
git clone <repository-url>
cd <repository-directory>
```

If you are working from a fork, make sure your fork is the remote you can push to.

## 2. Create a feature branch

```bash
git switch -c feature/developer-assessment
```

Use a descriptive branch name. Do not work directly on the default branch.

## 3. Organize your submission

Suggested structure:

```text
submission/
├── README.md
├── implementation/
│   └── ...
├── tests/
│   └── ...
├── answers/
│   ├── programming-logic.md
│   ├── sql.md
│   ├── debugging.md
│   ├── architecture-security.md
│   └── communication.md
└── decisions.md
```

Adapt this structure to your chosen language and project. Do not add generated build output, dependencies or secrets.

Your README should explain:
- Chosen language and version
- How to install dependencies
- How to run the implementation
- How to run tests
- Any assumptions or known limitations

## 4. Commit your work

```bash
git add .
git commit -m "feat: submit developer assessment"
git push -u origin feature/developer-assessment
```

Use clear, meaningful commit messages. Smaller logical commits are welcome.

## 5. Open a Pull Request

Open a Pull Request from your feature branch into the target repository's default branch.

Use the repository's Pull Request template. Do not merge your own Pull Request.

## 6. AI and external tools

Official language documentation is permitted. If you use AI assistants, code generators or other external help, disclose:
- Which tool you used
- What you used it for
- Which parts you wrote or modified yourself
- How you verified the result

You must be able to explain and defend your submitted implementation.

## 7. Security and privacy

- Never commit API keys, passwords, access tokens or private credentials.
- Do not include personal or confidential data.
- Do not upload unrelated files.
- If you accidentally commit a secret, notify the recruitment contact immediately. Removing it in a later commit does not invalidate the exposed credential; it must be rotated.

## 8. Final check

Before submitting, verify:

```bash
git status
git log --oneline -5
```

Confirm that the latest changes are pushed and that your Pull Request contains the correct branch and files.

Thank you for taking the time to complete the TeamGreis assessment.