
### What a Judge's verdict leads to

```mermaid
flowchart TD
    V[Judge's verdict] --> P[pass]
    V --> M[moved code:<br/>a Check points at a file that was renamed]
    V --> F[flaky Check:<br/>fails one run, passes the next]
    V --> C[a Check contradicts the plan]
    V --> X[problem]
    P --> N[Carry on]
    M --> VH[Verification Handler re-points<br/>or repairs that one Check]
    F --> VH
    VH --> RJ[New Judge]
    C --> HU[Stop and ask you]
    X --> FX[Fix from the verdict, commit]
    FX --> RJ
    RJ -- same failures --> UN[Undo that fix,<br/>try something different]
    UN --> FX
    RJ -- out of attempts --> HU
    RJ -- pass --> N
```

Each verification point gets a fixed number of fix attempts (3 by default), and no attempt may repeat an earlier one. A Task that is stuck stops and waits for you, while the other Tasks keep running.