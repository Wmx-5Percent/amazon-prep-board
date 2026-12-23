# 看板：给 AI 看的更新规则

这是 Way 的面试刷题看板，**公开仓库**。用中文和 Way 交流，commit message 用英文。
网页：https://wmx-5percent.github.io/amazon-prep-board/ 。推送到 `main` 后一两分钟自动更新。

## 改哪个文件
| 要做什么 | 改哪里 |
|---|---|
| 记做完的题 | `data/done.json` |
| 改计划、顺序、每天几块、专题复盘 | `data/plan.json` |
| 改页面样子或功能 | `index.html`（平时不用动） |

## 记做完的题
Way 说"207 看了提示"，就在 `data/done.json` 加一条：
```json
"lc207": {"at": "2026-12-22T21:30:00.000Z", "day": "2026-12-22", "result": "hint"}
```
- 键是块 id，在 `data/plan.json` 里查：编程题是 `lc` 加题号，其他如 `ood1`、`intro`。
- `day` 是太平洋时间的日期；`at` 是现在的 UTC 时间，不要编旧时间：网页按时间新旧决定用谁的记录。
- `result`：`solo` 是自己做出来或念熟了；`hint` 是看了提示或写出来了；`fail` 是没做出来或只开了头。
- 重做过的题改原来那条，不新加。
- 只记 Way 说做完的。结果没说清楚就问。只练思路没写代码的，先问要不要记。

## 改计划
`data/plan.json`：`steps` 是顺序（每步有 `group` 和 `blocks`），`perDay` 每天几块，`light` 某天减量，`stages` 阶段条，`status` 一句现状，`reviews` 专题复盘。块的 `id` 不能改。网页每 3 块配 2 道题加 1 道行为题，模拟排最后。

## 怎么提交
1. 先拿最新版（`git pull --rebase`，或用 GitHub 连接器重新读文件和它的 sha），不用对话里记得的旧内容。
2. 只改需要的几行，保证还是合法 JSON：`python3 -m json.tool data/done.json`。
3. 直接提交到 `main` 并推送，不用开 PR，不强推。冲突就重新拿最新版再改。
4. 告诉 Way 记了什么。

## 不能写进来
仓库和历史记录任何人都能看，删了也还在历史里。不写：行为题底稿和公司数字、recruiter 或老师的名字、面试的具体时间和联系方式、签证、身体数据、私人谈话。底稿在 Way 的私人知识库里。

## 网页上点打卡
只存在那台设备的浏览器里，不同步，AI 读不到。`data/done.json` 才是正式记录。
