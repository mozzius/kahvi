# Kahvi benchmark results

Written by `.github/workflows/bench.yml` from `bench/run.py` (see `bench/README.md` on main). Times are medians of wall time on a GitHub-hosted runner; ratios compare each engine with quickjs measured in the same run, so lower is faster.

## Kahvi over time

Geometric mean of Kahvi's time relative to quickjs, across the workloads both ran. Lower is faster.

```mermaid
xychart-beta
  x-axis ["10-16", "10-18", "10-20", "10-21", "10-22", "10-23", "10-24", "10-25", "10-26", "10-27", "10-28", "10-30", "10-31", "11-01", "11-03", "11-04", "11-05", "11-06", "11-07", "11-09", "11-10", "11-11", "11-12", "11-13", "11-17", "11-18", "11-19", "11-22", "11-25", "11-26", "11-27", "11-29", "11-30", "12-03", "12-04", "12-05"]
  y-axis "times quickjs"
  line [3.80, 3.11, 2.93, 3.07, 2.71, 2.89, 2.88, 2.91, 3.03, 2.95, 2.99, 2.95, 2.84, 2.85, 3.77, 3.35, 3.48, 3.65, 3.71, 3.44, 3.70, 3.71, 3.80, 3.75, 3.87, 3.64, 3.71, 3.96, 3.63, 3.81, 3.74, 3.44, 3.58, 3.39, 3.68, 3.77]
```

## Latest run: 2026-12-05T10:48:25Z

Kahvi git 9eb8fb9, 3 runs each, on Linux-7.0.0-1020-azure-x86_64-with-glibc2.43.

| Workload | kahvi | node | node-jitless | quickjs | boa | hermes |
|---|---|---|---|---|---|---|
| startup/empty | 0.004s (2.917x) | 0.025s (13.368x) | 0.027s (14.0x) | 0.002s | 0.011s (5.579x) | 0.003s (1.579x) |
| octane/richards | 6.132s (4.613x) | 0.082s (0.035x) | 0.594s (0.447x) | 1.329s | 10.774s (4.614x) | 1.258s (0.539x) |
| octane/deltablue | 8.655s (4.565x) | 0.094s (0.04x) | 0.887s (0.468x) | 1.896s | 12.166s (5.218x) | 1.376s (0.59x) |
| octane/crypto | 20.073s (3.701x) | 0.155s (0.028x) | 3.437s (0.634x) | 5.424s | 25.973s (4.747x) | 3.015s (0.551x) |
| octane/raytrace | 12.613s (3.95x) | 0.163s (0.045x) | 1.121s (0.351x) | 3.193s | 18.394s (5.125x) | 2.861s (0.797x) |
| octane/earley-boyer | 31.742s (4.31x) | 0.344s (0.047x) | 2.454s (0.333x) | 7.365s | 49.707s (6.817x) | 4.576s (0.628x) |
| octane/regexp | 12.358s (3.804x) | 0.293s (0.043x) | 0.492s (0.152x) | 3.248s | 43.603s (6.471x) | 3.429s (0.509x) |
| octane/splay | 1.335s (2.572x) | 0.164s (0.278x) | 0.282s (0.477x) | 0.590s | 2.269s (3.845x) | 0.440s (0.745x) |
| octane/navier-stokes | 7.012s (4.107x) | 0.121s (0.069x) | 1.695s (0.963x) | 1.761s | 8.527s (4.843x) | 1.487s (0.845x) |
| realworld/acorn | 3.788s | 0.198s | 0.615s | – | – | – |
| realworld/marked | 1.028s | 0.104s | 0.129s | – | – | – |
| realworld/prettier | 12.060s | 0.514s | 1.562s | – | – | – |
| realworld/terser | 10.770s | 0.602s | 1.263s | – | – | – |

| Engine | Version |
|---|---|
| kahvi | git 9eb8fb9 |
| node | v24.22.3 |
| node-jitless | v24.22.3 |
| quickjs | 0.18.0 |
| boa | boa 0.22.0 |
| hermes | LLVM (http://llvm.org/): |

## History

| Date | Kahvi commit | Kahvi vs quickjs (geomean) | Workloads | File |
|---|---|---|---|---|
| 2026-12-05T10:48:25Z | git 9eb8fb9 | 3.77x | 9 | [json](results/20261205T104825Z-9eb8fb9301.json) |
| 2026-12-04T03:15:56Z | git 81f440e | 3.68x | 9 | [json](results/20261204T031556Z-81f440e527.json) |
| 2026-12-03T00:35:27Z | git d9a47a1 | 3.39x | 9 | [json](results/20261203T003527Z-d9a47a1372.json) |
| 2026-11-30T11:43:15Z | git 5fb9b42 | 3.58x | 9 | [json](results/20261130T114315Z-5fb9b422e8.json) |
| 2026-11-29T10:30:28Z | git f2235ca | 3.44x | 9 | [json](results/20261129T103028Z-f2235cab82.json) |
| 2026-11-27T10:56:26Z | git 19aac9e | 3.74x | 9 | [json](results/20261127T105626Z-19aac9e164.json) |
| 2026-11-26T10:58:41Z | git fc7841d | 3.81x | 9 | [json](results/20261126T105841Z-fc7841da43.json) |
| 2026-11-25T11:23:45Z | git 1310445 | 3.63x | 9 | [json](results/20261125T112345Z-13104453ef.json) |
| 2026-11-22T09:50:55Z | git 862f020 | 3.96x | 9 | [json](results/20261122T095055Z-862f020270.json) |
| 2026-11-19T10:26:04Z | git 5e23fb5 | 3.71x | 9 | [json](results/20261119T102604Z-5e23fb5cde.json) |
| 2026-11-18T10:15:15Z | git c7424bf | 3.64x | 9 | [json](results/20261118T101515Z-c7424bf654.json) |
| 2026-11-17T10:47:26Z | git d48bd0d | 3.87x | 9 | [json](results/20261117T104726Z-d48bd0d693.json) |
| 2026-11-13T09:36:46Z | git 16a110e | 3.75x | 9 | [json](results/20261113T093646Z-16a110ed67.json) |
| 2026-11-12T09:54:03Z | git 966f56b | 3.80x | 9 | [json](results/20261112T095403Z-966f56bce0.json) |
| 2026-11-11T09:30:33Z | git deec975 | 3.71x | 9 | [json](results/20261111T093033Z-deec975782.json) |
| 2026-11-10T09:56:08Z | git d130077 | 3.70x | 9 | [json](results/20261110T095608Z-d13007748a.json) |
| 2026-11-09T09:53:46Z | git 0ee82a5 | 3.44x | 9 | [json](results/20261109T095346Z-0ee82a5dcc.json) |
| 2026-11-07T08:51:32Z | git bee1b4e | 3.71x | 9 | [json](results/20261107T085132Z-bee1b4ebd9.json) |
| 2026-11-06T09:28:43Z | git c91b8e8 | 3.65x | 9 | [json](results/20261106T092843Z-c91b8e8d8b.json) |
| 2026-11-05T09:34:11Z | git 663f862 | 3.48x | 9 | [json](results/20261105T093411Z-663f862552.json) |
| 2026-11-04T09:22:01Z | git 98ed7da | 3.35x | 9 | [json](results/20261104T092201Z-98ed7da385.json) |
| 2026-11-03T09:38:44Z | git b236288 | 3.77x | 9 | [json](results/20261103T093844Z-b236288e30.json) |
| 2026-11-01T09:20:36Z | git 100ced3 | 2.85x | 9 | [json](results/20261101T092036Z-100ced3d4d.json) |
| 2026-10-31T08:29:36Z | git a3dc6de | 2.84x | 9 | [json](results/20261031T082936Z-a3dc6de88e.json) |
| 2026-10-30T08:43:18Z | git b75ecfe | 2.95x | 9 | [json](results/20261030T084318Z-b75ecfe641.json) |
| 2026-10-28T08:39:01Z | git 1a1d9f0 | 2.99x | 9 | [json](results/20261028T083901Z-1a1d9f0872.json) |
| 2026-10-27T07:57:12Z | git ab18b24 | 2.95x | 9 | [json](results/20261027T075712Z-ab18b2476d.json) |
| 2026-10-26T07:52:02Z | git 006e586 | 3.03x | 9 | [json](results/20261026T075202Z-006e58682a.json) |
| 2026-10-25T07:38:52Z | git 0614530 | 2.91x | 9 | [json](results/20261025T073852Z-06145300cb.json) |
| 2026-10-24T07:22:14Z | git 965eed5 | 2.88x | 9 | [json](results/20261024T072214Z-965eed51be.json) |
| 2026-10-23T07:37:01Z | git 7071998 | 2.89x | 9 | [json](results/20261023T073701Z-707199806e.json) |
| 2026-10-22T07:39:32Z | git f9066d9 | 2.71x | 9 | [json](results/20261022T073932Z-f9066d9e0c.json) |
| 2026-10-21T07:43:58Z | git 6195d71 | 3.07x | 9 | [json](results/20261021T074358Z-6195d71ab0.json) |
| 2026-10-20T07:39:19Z | git 34ce57b | 2.93x | 9 | [json](results/20261020T073919Z-34ce57be6c.json) |
| 2026-10-18T07:16:59Z | git e8d4c59 | 3.11x | 9 | [json](results/20261018T071659Z-e8d4c59b8e.json) |
| 2026-10-16T07:15:56Z | git 36694ea | 3.80x | 9 | [json](results/20261016T071556Z-36694eab43.json) |
