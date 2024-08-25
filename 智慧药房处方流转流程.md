# 智慧药房处方流转流程

## 流程图

```mermaid
stateDiagram-v2
    [*] --> init: 录入处方
    init --> audit: 提交审核
    audit --> Aborted: 作废
    audit --> pre_dispense: 审核通过
    audit --> init: 返回修改
    audit --> terminated: 拒绝通过
    pre_dispense --> dispense_pending: 请求调配
    dispense_pending --> dispensing: 开始调配
    dispensing --> review: 提交复核
    dispensing --> dispense_suspend: 挂起
    dispense_suspend --> dispensing: 恢复
    review --> sending: 复核通过
    review --> dispensing: 复核不通过(转人工调配)
    sending --> completed: 患者取药
    sending --> staged: 暂存
    staged --> completed: 患者取药
    completed --> [*]
    Aborted --> [*]
    terminated --> [*]
```

## 流程说明

- init: 初始状态
  - 动作: 提交审核, 目标状态: audit
- audit: 待审核
  - 动作: 作废, 目标状态: Aborted (审核之前可以作废)
  - 动作: 审核通过, 目标状态: pre-dispense
  - 动作: 返回修改, 目标状态: init
  - 动作: 拒绝通过, 目标状态: terminated
- pre-dispense: 预调配
  - 动作: 提交调配, 目标状态: dispense-pending
- dispense-pending: 等待调配
  - 动作: 作废, 目标状态: Aborted
  - 动作: 开始调配, 目标状态: dispensing
- dispensing: 调配中
  - 动作: 提交复核, 目标状态: review
  - 动作: 挂起, 目标状态: dispense-suspend
- dispense-suspend: 调配挂起
  - 动作: 恢复, 目标状态: dispensing
- review: 复核
  - 动作: 复核通过, 目标状态: sending
  - 动作: 复核不通过, 目标状态: dispensing, isManaul: true (转人工调配)
- sending: 发药
  - 动作: 患者取药, 目标状态:  completed
  - 动作: 暂存, 目标状态: staged
- staged: 暂存
  - 动作: 患者取药, 目标状态: completed
