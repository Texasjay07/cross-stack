# Handle Plan

## When To Use
This Handler Playbook is run every time a `plan` entry is started from the Execution Queue: work that the plan's own `How` or `final verification` asks for, and that no Task covers.

## Description
A `plan` entry is carried out exactly like a `task` entry. The Execution Agent runs `./handle-task.md` from step 1, with these differences:
* the item of the plan's own `How` or `final verification` named in the entry's `covers` text takes the place of the Sub-plan;
* the branch is named `cross/plan-<id>-p<n>`;
* the file list is the entry's `files` from the queue.
