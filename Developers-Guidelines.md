# Developers Guidelines

# Code style

Use comments liberally.

Faster is usually preferred over simpler, although faster and wrong loses.

Writing tests is encouraged.  Writing failing test for other people's code is extra encouraged.

# Git Branches
`master` is where day-to-day development goes.

`release` is where public releases go.  Tag all releases with their version, like `v1.2.2`.

Feature branches come off `master` and return to `master`.  Name these whatever you like.

Release branches come off `master` and return to *both* `master` and `release` when they're done.  Name them `release-`xxx.  Only bugfixes go into release branches.

If needed. hotfixes can be created, coming off the `release` branch and merging back into it