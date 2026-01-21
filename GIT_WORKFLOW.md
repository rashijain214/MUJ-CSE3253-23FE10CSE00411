\# Git Workflow Documentation



\## GitFlow vs GitHub Flow



\### GitFlow

\- Multiple long-lived branches

\- Best for large or enterprise projects

\- Uses main, develop, feature, release, hotfix branches



\### GitHub Flow

\- Simple and lightweight

\- Uses main + feature branches

\- Best for small teams and continuous deployment



---



\## When to Use Rebase vs Merge



\### Use Merge:

\- For shared branches

\- To preserve full commit history

\- During feature integration



\### Use Rebase:

\- For local feature branches

\- To keep history linear

\- Before merging a feature



---



\## Commit Message Conventions



Format:

type(scope): description



Examples:

\- feat(auth): add login functionality

\- fix(ui): resolve button alignment

\- docs(readme): update documentation



---



\## Pull Request Template



\### Description

Explain what this PR does.



\### Changes

\- Feature added

\- Bug fixed



\### Checklist

\- Code tested

\- No conflicts

\- Ready to merge



