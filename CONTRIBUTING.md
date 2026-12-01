# Contributing

Codeberg is the source of truth. GitHub is a mirror.

## Cloning and mirroring

```bash
# 1. Clone from Codeberg over SSH
git c git@codeberg.org:kosperera/pages.git
cd pages

# 2. Point pushes at Codeberg only (fetch stays on Codeberg)
git rem set-url --push origin git@codeberg.org:kosperera/pages.git

# 4. Add GitHub as a second push target
git rem set-url --add --push origin git@github.com:kosperera/kosperera.github.io.git

# 5. Check the remotes
git rem
# Output:
# origin  git@codeberg.org:kosperera/pages.git (fetch)
# origin  git@codeberg.org:kosperera/pages.git (push)
# origin  git@github.com:kosperera/kosperera.github.io.git (push)
```

Fetching always comes from Codeberg. A single `git ps` sends to both Codeberg and GitHub.

## One-time force push

GitHub's history will be replaced by Codeberg's. Before running this:

- Run `git fetch` and confirm my local `main` matches Codeberg.
- Any commit that exists only on GitHub will be lost.

```bash
git ps -f
```

## Routine changes

```bash
git add .
git commit -m "sync: import via typora"
git ps
```

After the force push, both platforms share the same history, and `git ps` works without fetching from GitHub.

