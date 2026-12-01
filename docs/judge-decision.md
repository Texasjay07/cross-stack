
### What a Judge's verdict leads to

```
 Judge's verdict
 ├── pass                           ▶  carry on
 ├── moved code                     ▶  a Verification Handler re-points that one Check ▶ new Judge
 │     a Check points at a file that was renamed
 ├── flaky Check                    ▶  a Verification Handler repairs that one Check   ▶ new Judge
 │     fails one run, passes the next
 ├── a Check contradicts the plan   ▶  stops and asks you
 └── problem                        ▶  fix from the verdict, commit                    ▶ new Judge

 After a new Judge:
 ├── pass                           ▶  carry on
 ├── same failures                  ▶  undo that fix, try something different          ▶ new Judge
 └── out of attempts                ▶  stops and asks you
```

Each verification point gets a fixed number of fix attempts (3 by default), and no attempt may repeat an earlier one. A Task that is stuck stops and waits for you, while the other Tasks keep running.