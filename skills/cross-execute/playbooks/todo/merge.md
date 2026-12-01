# Merge

# TODO (undecided): this playbook is still to be written.
#
# Decided so far:
# - A Task Branch merges into the Plan Branch only by fast-forward, after its own verification passed with the latest Plan Branch taken in (`../handle-task.md` step 5).
# - Every commit is kept. Nothing is squashed or rebased while merging, so the commits a judge verified stay in the Plan Branch's history.
#
# Still open:
# - How a merge conflict is handled: to be replaced with pstack's merge-conflict logic (M5).
# - Whether this playbook is needed beyond that.
