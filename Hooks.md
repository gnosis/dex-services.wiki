At this time, the project has a pre- and post- commit hook which lint and run unit tests respectively.

## Quick Start

```
[optional] rm .git/hooks/pre-commit
cp hooks/pre-commit .git/hooks/ && chmod +x .git/hooks/pre-commit
[optional] rm .git/hooks/pre-push
cp hooks/pre-push .git/hooks/ && chmod +x .git/hooks/pre-push
```