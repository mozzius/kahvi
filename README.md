# Kahvi benchmark results

Written by `.github/workflows/bench.yml` from `bench/run.py` (see `bench/README.md` on main). Times are medians of wall time on a GitHub-hosted runner; ratios compare each engine with quickjs measured in the same run, so lower is faster.

## Kahvi over time

Geometric mean of Kahvi's time relative to quickjs, across the workloads both ran. Lower is faster.

```mermaid
xychart-beta
  x-axis ["10-16", "10-18", "10-20", "10-21", "10-22", "10-23", "10-24", "10-25", "10-26", "10-27", "10-28", "10-30", "10-31", "11-01", "11-03", "11-04", "11-05", "11-06", "11-07", "11-09", "11-10", "11-11", "11-12", "11-13", "11-17", "11-18", "11-19", "11-22", "11-25", "11-26", "11-27", "11-29", "11-30", "12-03", "12-04", "12-05", "12-07", "12-09", "12-10", "12-12", "12-13", "12-18", "12-19", "12-20", "12-22", "12-25", "12-26"]
  y-axis "times quickjs"
  line [3.80, 3.11, 2.93, 3.07, 2.71, 2.89, 2.88, 2.91, 3.03, 2.95, 2.99, 2.95, 2.84, 2.85, 3.77, 3.35, 3.48, 3.65, 3.71, 3.44, 3.70, 3.71, 3.80, 3.75, 3.87, 3.64, 3.71, 3.96, 3.63, 3.81, 3.74, 3.44, 3.58, 3.39, 3.68, 3.77, 3.76, 3.75, 3.69, 3.76, 3.70, 3.70, 3.38, 3.54, 3.55, 3.74, 3.79]
```

## Latest run: 2026-12-26T08:44:23Z

Kahvi git 51b96bb, 3 runs each, on Linux-7.0.0-1021-aws-x86_64-with-glibc2.43, Linux-7.0.0-1024-azure-x86_64-with-glibc2.43.

| Workload | kahvi | node | node-jitless | quickjs | boa | hermes |
|---|---|---|---|---|---|---|
| startup/empty | 0.004s (2.923x) | 0.018s (13.143x) | 0.017s (12.286x) | 0.001s | 0.006s (4.571x) | 0.002s (1.214x) |
| octane/richards | 6.106s (4.463x) | 0.061s (0.034x) | 0.579s (0.423x) | 1.368s | 8.471s (4.65x) | 0.978s (0.537x) |
| octane/deltablue | 8.852s (4.687x) | 0.078s (0.044x) | 0.915s (0.485x) | 1.889s | 9.614s (5.405x) | 1.084s (0.609x) |
| octane/crypto | 12.788s (4.01x) | 0.168s (0.031x) | 2.414s (0.757x) | 3.189s | 25.641s (4.765x) | 2.624s (0.488x) |
| octane/raytrace | 12.290s (3.925x) | 0.128s (0.05x) | 1.089s (0.348x) | 3.131s | 14.511s (5.648x) | 1.835s (0.714x) |
| octane/earley-boyer | 19.874s (4.58x) | 0.341s (0.046x) | 1.684s (0.388x) | 4.339s | 53.773s (7.287x) | 4.684s (0.635x) |
| octane/regexp | 12.283s (3.871x) | 0.179s (0.054x) | 0.501s (0.158x) | 3.173s | 24.583s (7.386x) | 2.002s (0.601x) |
| octane/splay | 1.348s (2.285x) | 0.108s (0.261x) | 0.196s (0.475x) | 0.413s | 1.456s (3.526x) | 0.328s (0.795x) |
| octane/navier-stokes | 5.803s (4.139x) | 0.088s (0.093x) | 1.154s (1.217x) | 0.948s | 5.128s (5.409x) | 0.837s (0.883x) |
| realworld/acorn | 3.797s | 0.129s | 0.443s | – | – | – |
| realworld/marked | 1.171s | 0.076s | 0.091s | – | – | – |
| realworld/prettier | 10.063s | 0.337s | 0.971s | – | – | – |
| realworld/terser | 8.758s | 0.370s | 0.815s | – | – | – |

| Engine | Version |
|---|---|
| kahvi | git 51b96bb |
| node | v24.24.0 |
| node-jitless | v24.24.0 |
| quickjs | 0.19.0 |
| boa | boa 0.22.0 |
| hermes | LLVM (http://llvm.org/): |

## History

| Date | Kahvi commit | Kahvi vs quickjs (geomean) | Workloads | File |
|---|---|---|---|---|
| 2026-12-26T08:44:23Z | git 51b96bb | 3.79x | 9 | [json](results/20261226T084423Z-51b96bb0b2.json) |
| 2026-12-25T09:05:29Z | git 6b703dc | 3.74x | 9 | [json](results/20261225T090529Z-6b703dc49a.json) |
| 2026-12-22T09:00:12Z | git d207167 | 3.55x | 9 | [json](results/20261222T090012Z-d207167144.json) |
| 2026-12-20T08:16:40Z | git 19e9143 | 3.54x | 9 | [json](results/20261220T081640Z-19e9143d05.json) |
| 2026-12-19T07:58:55Z | git 6652e96 | 3.38x | 9 | [json](results/20261219T075855Z-6652e96467.json) |
| 2026-12-18T08:22:25Z | git e0b813c | 3.70x | 9 | [json](results/20261218T082225Z-e0b813cb18.json) |
| 2026-12-13T16:04:48Z | git 0a1a536 | 3.70x | 9 | [json](results/20261213T160448Z-0a1a5361e5.json) |
| 2026-12-12T16:57:52Z | git 0395e02 | 3.76x | 9 | [json](results/20261212T165752Z-0395e02590.json) |
| 2026-12-10T16:56:14Z | git 1da1916 | 3.69x | 9 | [json](results/20261210T165614Z-1da1916908.json) |
| 2026-12-09T14:57:53Z | git 709d185 | 3.75x | 9 | [json](results/20261209T145753Z-709d1854fd.json) |
| 2026-12-07T11:39:39Z | git 6213aa3 | 3.76x | 9 | [json](results/20261207T113939Z-6213aa3656.json) |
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
