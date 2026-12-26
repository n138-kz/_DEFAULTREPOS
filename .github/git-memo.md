# Git Memo

## Delete All the Inactive Local Branch

```bash
(IFS=$'\n'; for i in $(git branch); do name=$(echo $i | tr -d ' '); if [[ "${name}" != "*"* ]]; then git branch -D "$name"; fi ;done)
```

```bash
git fetch --prune
```
