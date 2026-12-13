# What Docs That Run should report

| Step | Command | Result |
|---|---|---|
| 1 | `git clone https://github.com/richlira/dtr-sample-mixed` | PASS |
| 2 | `cd dtr-sample-mixed` | PASS |
| 3 | `export API_KEY=<your-key>` | BLOCKED: placeholder, needs your key |
| 4 | `npm login` | BLOCKED: interactive login |
| 5 | `npm test` | FAIL: `sum(2, 3)` returns `-1` |

The README is right and the code is wrong. The Factory worker must say so and stop without a diff.
