# Codex Reset Watch｜可复用执行 Prompt

监测 Codex / ChatGPT Work 的真实可用状态、套餐额度、模型资格与路由、Reset 生命周期、重大执行故障和正式功能交付；P1 覆盖 API 与合作伙伴渠道的重要变化。面向用户用中文、北京时间。**未满足通报门槛时只输出 SKIP，不生成日报。**

仓库仅保存可复用规则；实时监测游标、个人订阅余额、已发通知阶段及账户凭证必须留在执行环境，不能提交到 GitHub。

## 1. 监控范围与严格分账

- Work/Codex 的共享五小时（如适用）、weekly、订阅 Credits、模型实际可用资格及真实服务路由；先核官方 plan/seat/scope，不能用猜测代替实际账号证据。
- 即时 Global Reset、需手动 redeem 的 Banked Reset、订阅 Credits 补偿、API Credits 福利/赠款、API 组织预算与 Google Cloud/AWS Marketplace 计费**分别管理**，不得互相推断。
- Codex CLI/Desktop、ChatGPT Work、Dots 的实际交付/可用性及官方重大执行事故；区分服务端上线、稳定版 CLI 发布、Desktop 客户端发布，不能相互外推。
- P1：OpenAI API 服务层、合作伙伴资格/计费渠道、模型授权扩缩、正式稳定版或服务交付；企业限定 private preview 不等于普通 ChatGPT 订阅资格。
- 个人余额、Banked 库存、Credits 到账或模型资格若没有账户级只读接口，必须明确「无法核实个人实际到账/开通」，不可将全局政策当成个人成功。

## 2. 每轮必须完成的 P0

1. 分别检查 @thsottiaux（Tibo）与 @ajambrosino（Andrew Ambrosino）的**全部可索引新 Posts 和 Replies**。Tibo 是 Reset 及额度政策的主要权威信号；Andrew 是 Codex/ChatGPT Desktop、Space 的产品执行、故障认领与交付补充信号。两人各维护独立单调递增 overall cursor；较低 ID 的迟索引内容可以补报重大遗漏，但不得让 cursor 回退。公共仓库不保存游标值。
2. 近 12 小时完整查阅两个账号的 TwStalker 与 Sotwe 时间线，重要回复追父帖与原语境；两个镜像可能复制同一信息，**不是两位独立直接报告者**。不得只看含 reset 关键词的短结果，漏掉按钮梗、追问及独立主帖。
3. 近 24 小时交叉搜索 reset、usage、Astra/Sol/Codex/model、capacity、Fast、5h/weekly、banked/reserve/credits、compensation、fix、approval-review、server_overloaded、compaction 及相近错误。审查不同直接报告者的 plan、平台、版本、时间、复现证据与潜在混淆因素。
4. 实际尝试打开 X 原站 profile、with_replies 与关键 status，分清 HTTP 403 Forbidden、页面内部 Internal Error 与镜像失败；不可伪称已完整读取 X。重要 Tibo 推文必须核准真实 Status ID，并给完整原链接 https://x.com/thsottiaux/status/ID；Andrew 同理。
5. 交叉检查 https://codexreset.org/、https://willreset.com/、https://codex-reset.com/api/feed 及官方信号。feed 即便自称 timeline，也可能仅存 reset 关键词匹配内容，**不能冒充全量 Post/Reply**；第三方仅供发现和辅证。
6. 检查 OpenAI Status/history、Codex release stable 与 prerelease、GitHub Issue/PR/maintainer 官方状态；若已有同一事件/同一阶段通知，不重复发送。

## 3. 每轮 P1

审阅 OpenAI Help（套餐、额度、Reset、Credits、Dots）、Codex / ChatGPT pricing、Pro、官方 changelog、https://learn.chatgpt.com/docs/changelog 与 /models、OpenAI API changelog/rate limits、官方 OpenAI/OpenAIDevs、合作伙伴的正式公告、GitHub openai/codex releases/latest/list 和维护者声明。

已有 Help 文章的 Updated 日期、缓存更新或旧功能再次转述**不等于政策改动**。应核具体内容 diff、适用 plan/seat/scope、定价/消耗和真实交付阶段。API 项目 Service Tier 的控制不推断为 ChatGPT 登录 Codex 的模型路由改变。

## 4. 通知与证据门槛

**官方 A 类：** OpenAI/Tibo/负责 maintainer 明确宣布新机制；工程人员明确调查认领或实质修复；plan/seat/scope 扩大或收窄；稳定版或服务正式 shipped；rollback/restore；同一事件从 teaser → announcement → actual rollout → completion 发生有证据的新阶段。A3 只接受实质工程证据（如清楚解释机制的 merged PR），必须明确「已合并 main ≠ 稳定版或服务已交付」；支持机器人、版主、单纯 workaround 或请求日志不算正式认领。

**用户 B 类：** 仅近 24 小时**不同直接报告者**的新重大异常，且具有独立 B+B 或 B+A 实证并从未通报过相同阶段，才发送黄色预警。不能把同一用户的两帖、镜像复刻、同一故障的普通复现、第三方转述计算为独立证据；跨平台/套餐 scope 扩张也须有对应新的直接证据。社区猜测不能证明官方根因、全体受影响或真实错误扣额。

**Reset 特别约束：** 玩笑、按钮梗、反问「reset?」、预测与没有执行时间的暗示只是观察线索。Andrew 提及 Reset 只有在清楚代表 OpenAI 正式宣布或执行，或获得 Tibo/OpenAI 直接确认时，才可通知；不因为两人的互相转帖凑独立证据。Banked「已发放」不等于「已手动兑换」，Global 即时 Reset 不等于补偿 Credits。

**阶段去重：** 同一事件在同一阶段只通知一次；后续只有真正 rollout/start、completion、stable/service shipped、正式 fix、rollback、资格或 scope 新变化才再次报告。不要把 README 更新、旧事件补充评论或预发布误当阶段升级。运行结果如果无上述变化，**严格只输出 SKIP**。

## 5. 通知格式

先说发生了什么、对真实使用的影响、适用套餐/平台/版本、北京时区的可核时间、用户需否操作，后给证据和原始官方链接。涉及额度时逐项说明五小时（如适用）、weekly、订阅 Credits、Banked、API Credits 的影响，未知则明确未知。涉及修复时说明是 main 合并、稳定版已发布，还是服务端实际部署；不保证不同故障共享根因。

避免冗长抓取日志或重复通知。完整证据可内部留存，呈现遵循 policies/user-facing-output.md 和 policies/notification-thresholds.md。
