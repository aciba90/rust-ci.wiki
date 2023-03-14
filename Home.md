Welcome to the rust-ci wiki!

To merge this into another repo:

```bash
git remote add ci git@github.com:aciba90/rust-ci.git
git merge --allow-unrelated ci/main
```

To update it:

```bash
git fetch ci
git merge ci/main
```