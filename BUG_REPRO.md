# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

所有「从重到轻」的排行榜全都倒过来了：分区县损失板第一行打的是损失最小的石门县 518.00万元，最严重的海丰县 10302.00万元 反而在最后一行，帮我修掉。

台账里每张板的做法都一样：先用一个比较函数按从轻到重排好，再把整串倒过来，于是读起来是从重到轻。现在的表现（演示数据钉在 2026-08-16 18:00 +08:00，14 个区县、7 起事件、19 条上报）：

1. 把 [1 2 3 4 5] 倒过来得到 [1 2 3 4 5]，一点没变；
2. 长度从 0 到 12 逐个试，每一个长度倒过来都还是原来的顺序；
3. 长度 2 到 9 逐个试，没有一个被真正改变过——「倒过来」成了「什么都不做」；
4. 七个元素的那次，中间那个（第 4 位）确实是 4，两端却还是 1 和 7，本该是 7 和 1；
5. 拷贝版也一样：拷一份再倒，拷贝和原件都是 [1 2 3 4]；
6. 「从重到轻」直接反了：[30 10 50 20 40] 排出来是 [10 20 30 40 50]，本该是 [50 40 30 20 10]；40 行的长串同样，第一行是最小的 3，最后一行是最大的 120；
7. 「从重到轻」和「从轻到重」现在是同一个东西，两个方向排出来一模一样；
8. 并列的两行本该在倒完之后编号正读，现在也乱了；
9. 板的自检也跟着错：一串刚按「从重到轻」排好，问它「是不是从重到轻」答否；取板首、板尾、前三名全都取到相反的一端；
10. 倒两次还是原样——这一条反而是对的（原样倒两次当然还是原样）；
11. 命令行上 zaiqing counties / events / hazards / warnings / shelters / gaps 六张表整张头尾颠倒，数字一个都没变；zaiqing roll 与 checks 按区县编号排，完全正常；
12. 更实际的后果：安置点「余位最多的先装」变成了「余位最少的先装」，于是往一个区县安置 300 人时装进了几乎满的那个点，而不是最空的那个。

复现：把 [1 2 3 4 5] 倒过来，看是不是 [5 4 3 2 1]。

期望行为：
- 倒过来之后第一行变成最后一行：[1 2 3 4 5] 得到 [5 4 3 2 1]；
- 长度 0 到 12 每一个长度都要真的倒过来，奇数长度的中间那一位留在原处；
- 长度 2 以上倒过来必须与原串不同；
- 倒两次等于原串这一条不许变；
- 「从重到轻」把 [30 10 50 20 40] 排成 [50 40 30 20 10]，40 行长串第一行 120、最后一行 3，且整串不递增；
- 「从重到轻」与「从轻到重」必须是两个不同的方向；
- 并列的两行倒完之后编号正读；
- 板的自检、板首、板尾、前三名都要对得上；
- 空串与只有一行的串都不许出错，两行的串要真的换位。

仓库里已有覆盖这个行为的测试。修完请保证 go test ./... 全绿。

## 含 Bug 版本

- 仓库：vance1028/zaiqing-01
- 仓库地址：https://github.com/vance1028/zaiqing-01.git
- parent SHA：5e472ad56a1f3c49bf354842e68a4f08aacf8f2e

## 复现步骤

```bash
git clone -- https://github.com/vance1028/zaiqing-01.git bug-repro
cd bug-repro
git checkout --detach 5e472ad56a1f3c49bf354842e68a4f08aacf8f2e
go test ./internal/rank/ -run TestTurn -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/rank/ -run TestTurn -count=1 -v
=== RUN   TestTurnPutsTheRunTheOtherWayRound
    turn_behavior_test.go:26: turning [1 2 3 4 5] around gave [1 2 3 4 5], want [5 4 3 2 1]: only the first half of the run may be walked, or every pair is swapped twice and the run comes back as it started
--- FAIL: TestTurnPutsTheRunTheOtherWayRound (0.00s)
=== RUN   TestTurnOfEveryLength
    turn_behavior_test.go:46: a run of 2 turned around holds 1 at place 0, want 2 ([1 2])
    turn_behavior_test.go:46: a run of 3 turned around holds 1 at place 0, want 3 ([1 2 3])
    turn_behavior_test.go:46: a run of 4 turned around holds 1 at place 0, want 4 ([1 2 3 4])
    turn_behavior_test.go:46: a run of 5 turned around holds 1 at place 0, want 5 ([1 2 3 4 5])
    turn_behavior_test.go:46: a run of 6 turned around holds 1 at place 0, want 6 ([1 2 3 4 5 6])
    turn_behavior_test.go:46: a run of 7 turned around holds 1 at place 0, want 7 ([1 2 3 4 5 6 7])
    turn_behavior_test.go:46: a run of 8 turned around holds 1 at place 0, want 8 ([1 2 3 4 5 6 7 8])
    turn_behavior_test.go:46: a run of 9 turned around holds 1 at place 0, want 9 ([1 2 3 4 5 6 7 8 9])
    turn_behavior_test.go:46: a run of 10 turned around holds 1 at place 0, want 10 ([1 2 3 4 5 6 7 8 9 10])
    turn_behavior_test.go:46: a run of 11 turned around holds 1 at place 0, want 11 ([1 2 3 4 5 6 7 8 9 10 11])
    turn_behavior_test.go:46: a run of 12 turned around holds 1 at place 0, want 12 ([1 2 3 4 5 6 7 8 9 10 11 12])
--- FAIL: TestTurnOfEveryLength (0.00s)
=== RUN   TestTurnIsNotIdentity
    turn_behavior_test.go:73: a run of 2 came back in the order it started: [1 2]
    turn_behavior_test.go:73: a run of 3 came back in the order it started: [1 2 3]
    turn_behavior_test.go:73: a run of 4 came back in the order it started: [1 2 3 4]
    turn_behavior_test.go:73: a run of 5 came back in the order it started: [1 2 3 4 5]
    turn_behavior_test.go:73: a run of 6 came back in the order it started: [1 2 3 4 5 6]
    turn_behavior_test.go:73: a run of 7 came back in the order it started: [1 2 3 4 5 6 7]
    turn_behavior_test.go:73: a run of 8 came back in the order it started: [1 2 3 4 5 6 7 8]
    turn_behavior_test.go:73: a run of 9 came back in the order it started: [1 2 3 4 5 6 7 8 9]
--- FAIL: TestTurnIsNotIdentity (0.00s)
=== RUN   TestTurnTwiceIsTheOriginal
--- PASS: TestTurnTwiceIsTheOriginal (0.00s)
=== RUN   TestTurnKeepsTheMiddleOfAnOddRun
    turn_behavior_test.go:100: the ends of a run of seven are 1 and 7, want 7 and 1 ([1 2 3 4 5 6 7])
--- FAIL: TestTurnKeepsTheMiddleOfAnOddRun (0.00s)
=== RUN   TestTurnedLeavesTheCallersRunAlone
    turn_behavior_test.go:116: the copy is [1 2 3 4], want [4 3 2 1]
--- FAIL: TestTurnedLeavesTheCallersRunAlone (0.00s)
FAIL
FAIL	zaiqing/internal/rank	0.002s
FAIL

```

stderr：

```text
warning: internal/rank/turn_behavior_test.go has type 100755, expected 100644
warning: internal/rank/turn_behavior_test.go has type 100755, expected 100644

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/rank/ -run TestTurn -count=1 -v
=== RUN   TestTurnPutsTheRunTheOtherWayRound
    turn_behavior_test.go:26: turning [1 2 3 4 5] around gave [1 2 3 4 5], want [5 4 3 2 1]: only the first half of the run may be walked, or every pair is swapped twice and the run comes back as it started
--- FAIL: TestTurnPutsTheRunTheOtherWayRound (0.01s)
=== RUN   TestTurnOfEveryLength
    turn_behavior_test.go:46: a run of 2 turned around holds 1 at place 0, want 2 ([1 2])
    turn_behavior_test.go:46: a run of 3 turned around holds 1 at place 0, want 3 ([1 2 3])
    turn_behavior_test.go:46: a run of 4 turned around holds 1 at place 0, want 4 ([1 2 3 4])
    turn_behavior_test.go:46: a run of 5 turned around holds 1 at place 0, want 5 ([1 2 3 4 5])
    turn_behavior_test.go:46: a run of 6 turned around holds 1 at place 0, want 6 ([1 2 3 4 5 6])
    turn_behavior_test.go:46: a run of 7 turned around holds 1 at place 0, want 7 ([1 2 3 4 5 6 7])
    turn_behavior_test.go:46: a run of 8 turned around holds 1 at place 0, want 8 ([1 2 3 4 5 6 7 8])
    turn_behavior_test.go:46: a run of 9 turned around holds 1 at place 0, want 9 ([1 2 3 4 5 6 7 8 9])
    turn_behavior_test.go:46: a run of 10 turned around holds 1 at place 0, want 10 ([1 2 3 4 5 6 7 8 9 10])
    turn_behavior_test.go:46: a run of 11 turned around holds 1 at place 0, want 11 ([1 2 3 4 5 6 7 8 9 10 11])
    turn_behavior_test.go:46: a run of 12 turned around holds 1 at place 0, want 12 ([1 2 3 4 5 6 7 8 9 10 11 12])
--- FAIL: TestTurnOfEveryLength (0.00s)
=== RUN   TestTurnIsNotIdentity
    turn_behavior_test.go:73: a run of 2 came back in the order it started: [1 2]
    turn_behavior_test.go:73: a run of 3 came back in the order it started: [1 2 3]
    turn_behavior_test.go:73: a run of 4 came back in the order it started: [1 2 3 4]
    turn_behavior_test.go:73: a run of 5 came back in the order it started: [1 2 3 4 5]
    turn_behavior_test.go:73: a run of 6 came back in the order it started: [1 2 3 4 5 6]
    turn_behavior_test.go:73: a run of 7 came back in the order it started: [1 2 3 4 5 6 7]
    turn_behavior_test.go:73: a run of 8 came back in the order it started: [1 2 3 4 5 6 7 8]
    turn_behavior_test.go:73: a run of 9 came back in the order it started: [1 2 3 4 5 6 7 8 9]
--- FAIL: TestTurnIsNotIdentity (0.00s)
=== RUN   TestTurnTwiceIsTheOriginal
--- PASS: TestTurnTwiceIsTheOriginal (0.00s)
=== RUN   TestTurnKeepsTheMiddleOfAnOddRun
    turn_behavior_test.go:100: the ends of a run of seven are 1 and 7, want 7 and 1 ([1 2 3 4 5 6 7])
--- FAIL: TestTurnKeepsTheMiddleOfAnOddRun (0.00s)
=== RUN   TestTurnedLeavesTheCallersRunAlone
    turn_behavior_test.go:116: the copy is [1 2 3 4], want [4 3 2 1]
--- FAIL: TestTurnedLeavesTheCallersRunAlone (0.00s)
FAIL
FAIL	zaiqing/internal/rank	0.167s
FAIL

```

stderr：

```text
warning: internal/rank/turn_behavior_test.go has type 100755, expected 100644
warning: internal/rank/turn_behavior_test.go has type 100755, expected 100644

```

## 通过条件

通过标准：
1. 定向复现命令在修复后全部通过：go test ./internal/rank/ -run TestTurn -count=1 -v
2. 全量回归通过：go test ./... -count=1（本仓库全量可跑，未做范围收敛）
3. go build ./...、go vet ./... 与 go test ./... 均通过
4. 仓库自带的 Dockerfile 仍可 docker build --target runtime 成功并 docker run <image> overview 起来
5. 断言的是公开行为：五元素串倒过来的逐位结果、长度 0..12 的逐位结果、长度 2..9 「倒过来必须与原串不同」、奇数串中点与两端、拷贝版不动原件、「从重到轻」在短串与 40 行长串上的首尾与单调性、两个方向必须不同、并列行倒完后的编号次序、板自检与板首板尾前三名，以及空串、单元素串与两元素串三个边界
6. 不得通过修改或跳过测试、放宽断言使结果变绿
7. 不得靠「把比较函数反过来写」绕过：用例直接断言倒串本身的逐位结果，而且「从轻到重」那条路必须仍然是从轻到重
8. 不得给每个调用点各自再倒一次来掩盖：倒串是一个函数，用例断言的是它的返回值
