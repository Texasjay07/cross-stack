# New Branch

# TODO (undecided): this playbook is still to be written. Other files call it `./new-branch.md` (in `playbooks/`), but it lives in `playbooks/todo/`: decide where it lives.
#
# Decided so far:
# - The Plan Branch `cross/plan-<id>` starts from the branch the user is on and is checked out in the project root.
# - Every other branch (`cross/plan-<id>-task-<n>`, `-p<n>`, `-e<n>`) starts from the tip of the Plan Branch, in a worktree at `<project root>/.cross-worktrees/<branch name with every "/" replaced by "-">`. The hook finds the entry's file list by that folder name.
# - With `Task merge approval` set to `hands-on`, the Plan Branch is also pushed, so each Task's PR can go into it.
#
# Still open:
# - What happens when the project root has uncommitted changes when the run starts.
# - How a new worktree is prepared (installing dependencies, copying `.env` files).
# - Whether `.cross-worktrees/` is added to `.gitignore`.
