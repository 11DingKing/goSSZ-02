# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

野外信号恢复补传之后，升级成严重级别的干扰事件没有上报到上级林草部门，帮我修一下。

复现：
1. 巡护员在有信号时先报了一条 medium 的人为干扰事件：POST /api/disturbances（severity=medium）
   → {"level":"station","inserted":true}
2. POST /api/events/route → {"routed":1}，事件被路由到 duty-room-001 保护站值班室，这一步是对的
3. 巡护员进无信号区后确认这其实是 critical 级别；信号恢复后终端补传：
   POST /api/sync，disturbance 里同一个 设备号+巡护员号+时间戳 的记录，severity 改成 critical
   → {"disturbance_merged":1}，合并是成功的
4. GET /api/plans/{id}/trajectory 看这条事件：severity 已经是 critical，
   但 "level":"station"、"routed_to":"duty-room-001"、"status":"routed"
5. 再 POST /api/events/route → {"routed":0}，这条 critical 事件永远不会送到 forestry-dept-001

期望：补传把事件严重级别升上去（high/critical）之后，这条事件要按新的严重级别重新定级、重新进入待路由状态，
下一次路由把它送到上级林草部门 forestry-dept-001。如果补传的级别没升高（相同或更低），已有的路由结果保持不变。

请修复，修复后 go test ./... -count=1 要全绿。

## 含 Bug 版本

- 仓库：11DingKing/goSSZ-02
- 仓库地址：https://github.com/11DingKing/goSSZ-02.git
- parent SHA：aca105f0c6e3b7792b16f579f7b3d99ffdf08412

## 复现步骤

```bash
git clone -- https://github.com/11DingKing/goSSZ-02.git bug-repro
cd bug-repro
git checkout --detach aca105f0c6e3b7792b16f579f7b3d99ffdf08412
go test ./internal/sync/ -run "^TestSyncBatchMergeEscalation$" -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/sync/ -run "^TestSyncBatchMergeEscalation$" -count=1 -v
=== RUN   TestSyncBatchMergeEscalation
    sync_test.go:112: level = station, want department for critical
--- FAIL: TestSyncBatchMergeEscalation (0.00s)
FAIL
FAIL	github.com/qilian/patrol-dispatch/internal/sync	0.028s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/sync/ -run "^TestSyncBatchMergeEscalation$" -count=1 -v
=== RUN   TestSyncBatchMergeEscalation
    sync_test.go:112: level = station, want department for critical
--- FAIL: TestSyncBatchMergeEscalation (0.00s)
FAIL
FAIL	github.com/qilian/patrol-dispatch/internal/sync	0.004s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

定向复现命令在修复前失败、修复后通过（exit 0）。
补传升级到 high/critical 后事件的 level 变为 department，并能被下一次路由送到 forestry-dept-001。
补传级别相同或更低时仍算重复记录，不得改变已有的路由结果。
go test ./... -count=1 -timeout=300s 与 go test -race ./... -count=1 -timeout=600s 全绿。
go build ./...、go vet ./... 通过，gofmt -l . 无输出。
只修改生产代码；不得新增、删除、改写或跳过任何 *_test.go 中的测试与断言。
linux/amd64 与 linux/arm64 两个架构上结果一致。
