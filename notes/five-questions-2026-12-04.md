# 五问：agentpaybench（2026-12-04） <!-- 来源: date -u +%FT%TZ；题面载体 .agent-memory/prompts/five-questions.md:23 -->

题面：`.agent-memory/prompts/five-questions.md`（唯一载体）。机器层基线：`.agent-memory/five-questions/agentpaybench.md`。本轮**只审不改**：不改源码/数据/配置、不 commit、不 push（来源: 用户任务约束；`git -C agentpaybench status --porcelain` 无输出）。底物 HEAD `04a0ba19f74b0c6359a43dadce5dd4b630e226df`，`git -C agentpaybench log -1 --oneline` → `04a0ba1 docs: link back to the portfolio`（来源: 两条 git 命令输出）。

## verifier（本轮实跑；数字均随命令/路径） <!-- 来源: .agent-memory/prompts/five-questions.md:14 -->

- `python3 scripts/resource-guard.py --check`：首次 `EXIT=1`（来源: 命令输出 `EXIT=1`）；同轮重试 `RESOURCE_GUARD_CHECK_EXIT=0`，`--once` 报 `CPU空闲 3.01%`、`内存 1.63/14.97G`、`GPU 4685/6144 MiB`、温度 `CPU Tctl 71.875°C`（来源: 两条命令输出）。据此重活全部 `nice -n 10`，单命令 `timeout` ≤ `120s`（来源: 用户约束与 `scripts/resource-guard.py` 命令输出）。
- `cd agentpaybench && nice -n 10 timeout 120 python3 all_selftest.py` → `ALL SELFTEST OK — 29 hardened scenarios pass; naive fails exactly 23 (15 + 3 + 4 + 1); check service 8/8`，`ALL_SELFTEST_EXIT=0`，`WALL=12.00 USER=0.68 SYS=0.47 MAXRSS=25244KB`（来源: 命令输出）。
- `cd agentpaybench && nice -n 10 timeout 120 python3 runner.py --json /tmp/apb-runner-report.json` → `20/20 passed`，`RUNNER_EXIT=0`，`RUNNER_WALL=1.06 USER=0.24 SYS=0.10 MAXRSS=24808KB`（来源: 命令输出）。
- `cd agentpaybench && nice -n 10 timeout 120 python3 stress.py --threads 200` → `hardened threads=200 SUCCEEDED=1 FAILED=199 other=0 p50=332.2ms p99=539.4ms`，`naive SUCCEEDED=2`，`STRESS_EXIT=0`，`STRESS_WALL=3.08`（来源: 命令输出）。
- `cd agentpaybench && nice -n 10 timeout 120 python3 fuzz_invariants.py --steps 10000` → `FUZZ OK — all 7 invariants held`，`purchases=1369 grants=636 effects=808 unique=808`，`FUZZ_WALL=57.70`（来源: 命令输出）。
- `cd agentpaybench && nice -n 10 timeout 120 python3 openapi_conformance.py` → `OPENAPI CONFORMANCE OK`、`Operation inventory: 19/19 official ops routed`，`OPENAPI_WALL=1.79`（来源: 命令输出）。
- `python3 -m cProfile -s cumulative runner.py --json /tmp/apb-profile-report.json` → `161436 function calls ... in 1.060 seconds`；`client.py:23(_request)` 调用 `105` 次累计 `0.994 s`，`_thread.lock.acquire` 调用 `655` 次累计 `0.982 s`，`mock_server.py:900(stop)` 累计 `0.839 s`（来源: `/tmp/apb-profile.log` 命令输出）。
- `find agentpaybench -maxdepth 1 -type f \( -name '*.py' -o -name '*.mjs' \) ... | xargs -0 wc -l` → 顶层代码 `20` 文件 / `3961 total` 行，其中 `.py 3752` 行、`.mjs 209` 行（来源: `wc -l` 命令输出）；`cmp` 循环 → `identical_py_files=17 identical_py_lines=3548`；`git ls-files build/lib` → `0`（来源: 命令输出）。

---

## 1. 把这段代码的性能提升 100 倍 <!-- 来源: .agent-memory/prompts/five-questions.md:29 -->

**裁决：不采纳（本轮只审不改；实测提升 `0` 倍，100 倍目标与底物量纲不匹配）。** 证据：未改任何代码，`git -C agentpaybench status --porcelain` 无输出（来源: 命令输出）；`0` 倍来源为同一命令与 HEAD 未变。

- 快路径基线：`runner.py` 全场景 `20/20 passed`，`WALL=1.06 s`、`USER=0.24 s`、`SYS=0.10 s`、`MAXRSS=24808KB`（来源: `/usr/bin/time ... python3 runner.py --json /tmp/apb-runner-report.json` 输出）。100 倍目标即约 `0.0106 s`（来源: `1.06 / 100`，`/usr/bin/time` 输出与题面 `.agent-memory/prompts/five-questions.md:29`），低于一次 Python 解释器加 HTTP 服务启动成本，做不到。
- 另一条基线：`all_selftest.py` `WALL=12.00 s`，`fuzz_invariants.py --steps 10000` `WALL=57.70 s`（来源: 两条 `/usr/bin/time` 命令输出）。这些是不同量纲的工作，不能拿其中一条的优化冒充另一条收益。
- 瓶颈依据（profile，不当作加速比）：`client.py:23(_request)` 累计 `0.994 s`，锁等待累计 `0.982 s`，`mock_server.py:900(stop)` 累计 `0.839 s`，均来自 `161436` 次调用、`1.060 s` 的同一 profile（来源: `python3 -m cProfile -s cumulative runner.py` 输出）。路径是每场景 HTTP round-trip（`runner.py:66-69`、`client.py:23-40`）加一次 `HTTPServer.shutdown()`（`mock_server.py:900-902`），不是算法复杂度热点。
- 真实可达收益：本轮未实施优化，实测倍数 `0`（来源: `git status --porcelain` 无输出与 runner `WALL=1.06 s` 基线）；未做猜测性百分比。

## 2. 删掉一半代码，同时保留所有功能 <!-- 来源: .agent-memory/prompts/five-questions.md:33 -->

**裁决：不采纳（源码可证安全删除量为 `0` 行；可删的是未跟踪生成物，不算删源码）。** 证据：`all_selftest.py` `29 hardened scenarios pass ... check service 8/8`，`ALL_SELFTEST_EXIT=0`（来源: 命令输出）；未删任何文件，`git status --porcelain` 无输出（来源: 命令输出）。

- 规模：顶层 `20` 文件 / `3961` 行（`.py 3752` + `.mjs 209`，来源: `find ... | xargs wc -l` 输出）。若按「删一半」字面目标需删约 `1980` 行（来源: `3961 / 2`，由同一 `wc -l` 输出计算）。
- 功能保全判据：`runner.py` `20/20 passed`；`stress.py --threads 200` hardened `1/199`；`fuzz_invariants.py --steps 10000` 七条不变量 `0` 违反；`openapi_conformance.py` `19/19` 路由与 `OPENAPI CONFORMANCE OK`（来源: 四条命令输出）。删测试/断言/功能/错误处理均为零（来源: `git status --porcelain` 无输出）。
- 可删类别逐项：生成物 `agentpaybench/build/lib/` 与主源码逐字节相同的 `17` 个 Python 文件 / `3548` 行（来源: `cmp -s` 循环与 `wc -l` 输出）；`agentpaybench/build` + `agentpaybench/agentpaybench.egg-info` 共 `4006` 行，且 `git ls-files build/lib` → `0`、`git ls-files agentpaybench.egg-info` → `0`（来源: 两条 git 命令输出）。它们可再生成，删掉不减功能，但属于构建产物，不是「删掉一半源码」的合法来源。
- 死符号：机器层基线报 `100` 个定义、`19` 个零引用（来源: `.agent-memory/five-questions/agentpaybench.md:16`）；样例 `agentpaybench/scenarios.py:66` 的 `n1`、`agentpaybench/scenarios.py:79` 的 `n2`、`agentpaybench/scenarios.py:89` 的 `n3` 是 `@scenario` 注册入口，被 `agentpaybench/runner.py:23` 通过 `SCENARIOS` 间接消费（来源: 两个 `path:line`）。保守可证安全删除量为 `0` 行（来源: 这些间接引用与全绿测试输出）。

## 3. 找出所有潜在的边界条件和逻辑漏洞 <!-- 来源: .agent-memory/prompts/five-questions.md:37 -->

**裁决：采纳（六类已枚举，发现 `2` 条可复现真漏洞；本轮只审不改，列待办）。** 方法：输入域 / 并发 / 失败注入 / 资源上限 / 时序 / 权限逐类扫；「所有」不可穷尽，故只把可复现项计为真漏洞（来源: 题面 `.agent-memory/prompts/five-questions.md:37-40` 与下列复现命令）。

**3.1 HTTP 体检服务的十进制 IP 绕过 SSRF 字面校验（输入域）— 真漏洞** — `agentpaybench/check_service.py:28-36`、`agentpaybench/check_service.py:39-55`
```python
try:
    ip = ipaddress.ip_address(host)
except ValueError:
    return False  # 域名交给 DNS；生产应在解析后再次校验，文档已注明
...
host = (url.hostname or "").lower()
if is_private_host(host):
    loopback = host in ("localhost", "127.0.0.1", "::1", "0.0.0.0")
    if not (loopback and allow_loopback) and host not in allow_hosts:
        raise CheckError(...)
return raw.strip().rstrip("/")
```
复现：`nice -n 10 timeout 120 python3 /tmp/apb_fq_repro.py` → `candidate= http://2130706433:44665`、`validate_base_url= http://2130706433:44665`、`local_server_reached= 200 ok`（来源: 命令输出；端口由临时脚本动态分配）。`2130706433` 是 `127.0.0.1` 的十进制写法，`ipaddress.ip_address` 对字符串形式不接受，`client.py:30-40` 的 `urllib` 却交给解析器并连上本地服务（来源: 复现输出与 `client.py:30-40`）。修法：在 DNS 解析后对实际 IP 再判私网，并显式拒绝纯十进制/十六进制 IP 字面量；验证：同一候选必须被 `validate_base_url` 拒绝，且 `/check` 返回 `400 invalid_target`（来源: 现判据与复现输出）。不修理由：本轮只审不改；修 DNS 后校验会改变 `--allow-host` 语义，需单独评审。

**3.2 webhook 事件去重键缺租户维度，跨商户同 ID 被静默丢弃（并发/权限）— 真漏洞** — `agentpaybench/mock_server.py:89`（`self.seen_events: set[str] = set()`）、`agentpaybench/mock_server.py:676-679`、`agentpaybench/mock_server.py:303-320`
```python
if eid in self.seen_events:
    return 200, {"ok": True, "duplicate": True}
self.seen_events.add(eid)
```
复现：`nice -n 10 timeout 60 python3 /tmp/apb_webhook_repro.py` → `merchant_a= (200, {'ok': True}) merchant_b= (200, {'ok': True, 'duplicate': True}) effects= ['evt_shared_1']`（来源: 命令输出）。两个商户用各自正确密钥签同一个 `event_id=evt_shared_1`，商户 B 的合法事件被当成重放，effect 只记 `1` 次（来源: 输出 `effects= ['evt_shared_1']` 与 `mock_server.py:681-685`）。修法：把去重键改为 `(merchant, event_id)`，`retry_event` 同样按租户隔离；验证：同 ID 跨商户两次投递必须产生 `2` 个 effect，同商户重复投递仍只 `1` 个（来源: 现复现与 `webhook_e2e.py:97-119` 的 W3 正例）。不修理由：本轮只审不改；改键会影响既有 `seen_events` 状态形状，需配套单测。

**六类枚举结论：**
- 输入域：命中 3.1；`check_service.py:101-120` 对 `/check` 有 `MAX_BODY=64 * 1024` 与 JSON 对象校验，`check_service_selftest` 的 `8/8` 覆盖空 base_url/ftp/未知路径（来源: `agentpaybench/check_service.py:20,101-120` 与 `ALL SELFTEST OK ... check service 8/8` 输出）。
- 并发：命中 3.2 的跨商户共享状态；另查 `mock_server.py:553-560` 的 `query_hits` 读-改-写无锁，注入同读门后 `48` 线程阈值为 `4` 时得到 `rate_limited=44`、非 `429` 为 `4`（均因测试 key 不存在返回 `404`），未见超阈值，**未计真漏洞**（来源: `/tmp/apb_rate_barrier.py` 输出与 `mock_server.py:553-560`）。
- 失败注入：`all_selftest.py` 的 naive 精确失败集合 `23 = 15 + 3 + 4 + 1`、`hardened + unsafe` 时 A7 必失败，说明失败路径非空转（来源: `ALL SELFTEST OK` 输出与 `agentpaybench/all_selftest.py:10-11,31-35`）。
- 资源上限：`stress.py --threads 200` hardened `SUCCEEDED=1 FAILED=199 other=0 p99=539.4ms`，未见超卖；`fuzz_invariants.py --steps 10000` 七条不变量均为 `0` 违反（来源: 两条命令输出）。
- 时序：`webhook` 容忍窗 `WEBHOOK_TOLERANCE_SECONDS=300`（来源: `agentpaybench/mock_server.py:54,660-663`）；`QueryThrottle` 的 `15s` 退避由假时钟验证通过，`RATE LIMIT OK` 输出确认 E8 第 `121` 次 `429`（来源: `agentpaybench/rate_limit_selftest.py` 与 `RATE LIMIT OK` 输出）。并发绕过未复现：注入同起跑后 `24` 线程仅 `1` 个通过 `acquire`（来源: `/tmp/apb_fq_repro.py` 输出）。
- 权限：`/_admin/*` 分支无鉴权（`agentpaybench/mock_server.py:790-791,828-871`），但服务绑定 `127.0.0.1`（`agentpaybench/mock_server.py:886,917`）；未发现在默认绑定下公网可达的判据（来源: 三个 `path:line`）。这是 fixture 的测试面，不列入真漏洞。

## 4. 假设你有无限时间，重新审视整个技术方案 <!-- 来源: .agent-memory/prompts/five-questions.md:41 -->

**裁决：采纳 `2` 个真该改的方向（解析后 SSRF 复核 + webhook 租户化去重），不采纳整体重写。** 真漏洞证据见 3.1/3.2（来源: 两条复现命令输出）。

- 当前方案里最贵的决定：把「基准执行」实现为每次场景都经本地 HTTP round-trip + 每场景 reset（`agentpaybench/runner.py:66-69`、`agentpaybench/client.py:23-40`、`agentpaybench/mock_server.py:38-39`），并把体检服务做成同步调用 `run_all(base_url=base, reset=True)`（`agentpaybench/check_service.py:135`）。代价是 runner `WALL=1.06 s` 中 `0.994 s` 在请求层、`0.839 s` 在服务停机（来源: `/usr/bin/time` 与 cProfile 输出），以及 `all_selftest.py` `WALL=12.00 s`（来源: 命令输出）。
- 如果今天重做：保留 20 场景语义与 naive 反证（`agentpaybench/scenarios.py:65-351`，来源: 文件行号），把执行层从「HTTP 每场景」改为「进程内直接调用 State + 可选 HTTP 适配层」，webhook 去重键从 `set[str]` 改为 `(merchant, event_id)`，check 服务在 DNS 解析后二次校验 IP。这不是推翻结论，只改执行与隔离路径（来源: 3.1/3.2 复现与 profile 输出）。
- 迁移成本与回滚点：影响面是顶层 `20` 文件 / `3961` 行（来源: `wc -l` 输出），但真需改的是 `agentpaybench/check_service.py:28-55`、`agentpaybench/mock_server.py:89,303-320,647-686`、`agentpaybench/runner.py:51-70`；工作树干净，回滚点为 HEAD `04a0ba19f74b0c6359a43dadce5dd4b630e226df`（来源: `git status --porcelain` 与 `git rev-parse HEAD` 输出）。人力/墙钟**未测量**，不写估算数字。
- 真该改 vs 更优雅：真该改 = 3.1/3.2 与上述执行层热点；只更优雅 = 把 `all_selftest.py`/`webhook_e2e.py`/`stress.py` 合并成一个大 CLI，会破坏现有反空转分层，不采纳（来源: `agentpaybench/all_selftest.py:31-35` 与 `ALL SELFTEST OK` 输出）。
- 与第 1/2 条交叉：方案层改 HTTP 执行层会让第 1 条基线失效，需重测；本轮无改动，实测仍是 `0` 倍（来源: `git status` 与 `RUNNER_WALL=1.06 s` 输出）。第 2 条的 `17` 个 / `3548` 行生成副本可删但不改变源码规模（来源: `cmp` 与 `wc -l` 输出）。

## 5. 以顶级工程师的标准，把这个项目重新打磨一遍 <!-- 来源: .agent-memory/prompts/five-questions.md:45 -->

**裁决：采纳（只列 `3` 项有判据的差距；本轮只审不改，改动列待办）。**

| # | 现状证据 | 差距 | 改法 | 验证方式 |
|---|---|---|---|---|
| 5.1 | `agentpaybench/check_service.py:28-55` + 复现 `validate_base_url= http://2130706433:44665`、`local_server_reached= 200 ok`（来源: 命令输出） | 体检服务对外宣称的 SSRF 防护可被十进制 IP 字面量绕过 | DNS 解析后校验实际 IP；拒绝非标准 IP 字面量 | 同一候选返回 `400 invalid_target`；`check_service_selftest.py` 的 `8/8` 仍全绿（来源: 现复现与 `ALL SELFTEST OK ... check service 8/8` 输出） |
| 5.2 | `agentpaybench/mock_server.py:89,676-679` + 复现 `effects= ['evt_shared_1']`（来源: 命令输出） | webhook 去重键跨商户共享，合法事件被静默判重 | 改用 `(merchant, event_id)` 键，`retry_event` 同步隔离 | 跨商户同 ID 得 `2` 个 effect、同商户重放仍 `1` 个；`WEBHOOK E2E OK` 保持（来源: 现复现与 `ALL SELFTEST OK` 输出） |
| 5.3 | `git ls-files build/lib` → `0`、`git ls-files agentpaybench.egg-info` → `0`，但生成目录共 `4006` 行，且 `agentpaybench/Makefile:39-40` 的 `clean` 只 `rm -f report.json`（来源: 两条 git 命令、`find ... | wc -l` 与 `agentpaybench/Makefile:39-40`） | 工作区携带未跟踪生成物，`clean` 不覆盖，易被误当源码统计 | 在 `clean` 增加生成物清理或把生成目录列入 `.gitignore` 校验 | `make clean` 后 `find build agentpaybench.egg-info` 无文件，且 `git status --porcelain` 仍干净（来源: 现命令输出与 `agentpaybench/Makefile:39-40`） |

不属于本轮的差距：机器层基线提到测试文件数 `0`（来源: `.agent-memory/five-questions/agentpaybench.md:7`），但项目采用脚本式自检而非 pytest，本轮 `all_selftest.py` `29 hardened scenarios pass ... check service 8/8`（来源: 命令输出）；是否迁 pytest 属环境偏好，无项目内判据，不列差距。真实沙箱支付需 `yrp_live_` key，README 明示未执行（来源: `agentpaybench/README.md:401-404`），本轮同样未执行。

---

## 待办 / 未做

- **未做（只审不改）**：修 3.1 十进制 IP SSRF 绕过；修 3.2 webhook 去重租户化；第 4 条的执行层 HTTP → 进程内适配；第 5 条 5.3 的 `clean`/`.gitignore` 收口（来源: 3.1/3.2 复现、`cProfile` 输出与 `agentpaybench/Makefile:39-40`）。
- **做不到**：性能 `100` 倍（runner 基线 `WALL=1.06 s`，目标约 `0.0106 s`；实测提升 `0` 倍，来源: `/usr/bin/time` 输出与 `git status --porcelain` 无输出）；「找出所有边界」的穷尽性证明（六类已枚举，真漏洞 `2` 条，来源: 3.1/3.2 复现与六类结论）；源码删一半（源码可证安全删除 `0` 行，`17` 个 / `3548` 行是未跟踪生成副本，来源: `cmp`/`wc -l`/`git ls-files` 输出）。
- **没做**：不改源码/数据/配置、不 commit、不 push（来源: `git -C agentpaybench status --porcelain` 无输出与用户约束）。
- **一句话总结**：先修 3.1 的十进制 IP SSRF 绕过，因为体检服务对外接收任意 `base_url`，而现判据已实证能连回本机（`agentpaybench/check_service.py:39-55` + `local_server_reached= 200 ok` 命令输出）。
