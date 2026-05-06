Git hooks are scripts that run automatically when certain events happen in Git. They help automate tasks like code checks, formatting, testing, deployments, and commit validations.

Types of Git Hooks

Git hooks are mainly divided into:

1. Client-Side Hooks

Run on the developer’s local machine.

Common hooks:

Hook	Purpose
pre-commit	Runs before commit is created
prepare-commit-msg	Modifies default commit message
commit-msg	Validates commit message
post-commit	Runs after commit
pre-push	Runs before pushing code
post-checkout	Runs after branch checkout
2. Server-Side Hooks

Run on the Git server (like GitHub Enterprise, GitLab, Bitbucket, or self-hosted Git server).

Common hooks:

Hook	Purpose
pre-receive	Checks before accepting push
update	Validates branch updates
post-receive	Triggers deployment/CI