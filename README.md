# agent-signal

AI 任务完成信号仓。

## 用途

- 本仓仅用于传递任务完成/状态变更的轻量信号，不存放任何报告正文、本地路径、密钥或业务数据。
- 每条信号为一次空提交（`git commit --allow-empty`），commit message 仅包含任务代号与状态。

## 格式

```text
task=<任务代号> status=<状态>
```

常见状态值：

- `setup`：初始化测试
- `done`：任务完成或停审
- `quota-interrupted`：额度中断
