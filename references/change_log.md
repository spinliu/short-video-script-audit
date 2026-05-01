# 短视频内容脚本审核标准变更记录

## v2.3 - 2026-04-30

- 触发来源：用户要求将 GitHub 项目 `short-video-script-audit` 的 `release/v2.2` 分支 merge 回主版本，并将版本从 v2.2 升级到 v2.3，同时更新 README 与飞书文档《SH内容脚本审核标准》。
- 用户确认：用户原话：“确认，继续 merge 并升级到 v2.3”。
- 变更摘要：
  - 将 `release/v2.2` 中的审核标准细则优化和模板结构优化合并回 `main`。
  - 新增并主版本化【试用待审】爆款成交前置模块：内容类型判断、成交第一因、信任场强度、产品信息点功能、非广告感、主驱动力保护。
  - 强化真实成交变量优先级：信任/人设/原生关系/真实性/非广告感、场景与情绪、兴趣和认知钩子、商品证据与优惠机制、自然清晰即时行动指令。
  - 强化四层决策链诊断：兴趣是否留人、情绪是否峰值、认知是否低负担、行动是否自然涌现、链路是否最短有效。
  - 细化内容类型：明星/达人生活流、标准信息流口播、直播高表现力高转化率切片、剧情演绎、实验测评、专家科普访谈、用户见证等。
  - 补充语言与合规要求，明确女性用户表达、极致原生种草、女性私护禁忌/慎用表达、保健品/美妆/健康类合规边界。
  - 更新 `README.md`、`SKILL.md`、`references/standards.md`、`templates/audit-report.md` 与版本记录。
- 飞书同步文档：`https://zvrtjlmg40.feishu.cn/docx/Uy3Adh1QnoDG1Zx2XC2ckci3nzf`
- 对评分影响：主 12 要素评分逻辑保持不变；新增爆款成交前置模块作为试用判断，不并入主评分，每次审稿最多启用 3 项，并要求用 GMV、转化、点击、完播、评论等结果验证。
- 相关文件：
  - `~/.hermes/skills/marketing/short-video-script-audit/SKILL.md`
  - `~/.hermes/skills/marketing/short-video-script-audit/references/standards.md`
  - `~/.hermes/skills/marketing/short-video-script-audit/templates/audit-report.md`
  - `~/.hermes/skills/marketing/short-video-script-audit/references/change_log.md`
  - `README.md`
  - 飞书文档《SH内容脚本审核标准》

## v2.2 - 2026-04-27

- 触发来源：用户要求删除“五、旧标准观察项（备注待定，不计入主评分）”。
- 用户确认：用户原话：“五、旧标准观察项（备注待定，不计入主评分）可以从skill和飞书标准文档中删除了”。
- 变更摘要：
  - 从 `references/standards.md` 删除“五、旧标准观察项（备注待定，不计入主评分）”整节。
  - 从 `SKILL.md` 删除“旧标准处理方式（备注待定）”说明。
  - 从输出模板 `templates/audit-report.md` 删除“备注：旧标准观察项（待定，不计入主评分）”章节。
  - 将当前标准版本标记更新为 v2.2，并同步飞书文档《SH内容脚本审核标准》。
- 飞书同步文档：`https://zvrtjlmg40.feishu.cn/docx/Uy3Adh1QnoDG1Zx2XC2ckci3nzf`
- 对评分影响：不再在审核报告中输出旧标准观察项；主12要素评分逻辑不变。
- 相关文件：
  - `~/.hermes/skills/marketing/short-video-script-audit/SKILL.md`
  - `~/.hermes/skills/marketing/short-video-script-audit/references/standards.md`
  - `~/.hermes/skills/marketing/short-video-script-audit/templates/audit-report.md`
  - `~/.hermes/skills/marketing/short-video-script-audit/references/change_log.md`
  - 飞书文档《SH内容脚本审核标准》


## v2.1 - 2026-04-27

- 触发来源：用户要求为 `short-video-script-audit` 维护一份同步一致的飞书文档《SH内容脚本审核标准》，每次更新 Skill 都同步更新该飞书文档作为版本迭代记录；也允许根据修改《SH内容脚本审核标准》的要求反向更新 Skill。
- 用户确认：用户原话：“请为skill short-video-script-audit 维护一个同步一致的《SH内容脚本审核标准》的飞书文档，每次更新Skill就同步更新这份飞书文档作为版本迭代记录。也可以根据修改《SH内容脚本审核标准》要求你更新相应的Skill。”
- 变更摘要：
  - 新建飞书同步文档：《SH内容脚本审核标准》。
  - 新增 Skill ↔ 飞书文档双向同步治理规则。
  - 在 `SKILL.md` 和 `references/standards.md` 中记录飞书同步文档地址。
  - 补齐 `templates/audit-report.md` 的“0. 类型判断与真实赢点/风险”及【试用待审】爆款成交前置判断模板，使模板与 Skill 输出要求一致。
- 飞书同步文档：`https://zvrtjlmg40.feishu.cn/docx/Uy3Adh1QnoDG1Zx2XC2ckci3nzf`
- 对评分影响：不改变 v2.0 主12要素评分逻辑；只新增版本治理和同步要求，并修正输出模板一致性。
- 相关文件：
  - `~/.hermes/skills/marketing/short-video-script-audit/SKILL.md`
  - `~/.hermes/skills/marketing/short-video-script-audit/references/standards.md`
  - `~/.hermes/skills/marketing/short-video-script-audit/templates/audit-report.md`
  - `~/.hermes/skills/marketing/short-video-script-audit/references/change_log.md`
  - 飞书文档《SH内容脚本审核标准》

## v2.0 - 2026-04-26

- 触发来源：用户提供新的飞书基准文档《内容要素标准 V1.0（兴趣-情绪-认知-行动）》并明确要求“作为新的基准文档，全面修正 short-video-script-audit 这个 skill，将原要素标准列为备注待定”。
- 用户确认：用户原话：“用 https://zvrtjlmg40.feishu.cn/wiki/NAqzw8Z7ziZ5egk2Aescdml3njh?from=from_copylink 文档作为新的基准文档，全面修正short-video-script-audit 这个skill 将原要素标准列为备注待定。”
- 变更摘要：
  - 新增：12个内容要素主标准，按“兴趣-情绪-认知-行动”四层组织。
  - 新增：不要求一篇短视频脚本完整出现12要素的审核原则。
  - 新增：对已出现/应出现要素进行细则评分、原文证据引用和改进例文建议。
  - 新增：四层分布诊断，用于判断脚本在兴趣、情绪、认知、行动上的侧重与不足。
  - 新增：要素顺序与承接链路诊断，用于判断是否形成兴趣→情绪→认知→行动的层层递进。
  - 调整：原 v1.0 五项标准降级为“旧标准观察项（备注待定）”，不再作为主评分依据。
  - 更新：`SKILL.md`、`references/standards.md`、`templates/audit-report.md`。
- 变更原因：新基准更强调内容要素在用户决策链路中的作用，不适合继续用旧5项100分制机械评价。
- 对评分影响：主评分从旧5项100分制改为“出现/应出现要素的0～10分细则评分 + 四层分布诊断 + 顺序承接诊断”；不再因12要素未齐全而机械扣分。
- 相关文件：
  - `~/.hermes/skills/marketing/short-video-script-audit/SKILL.md`
  - `~/.hermes/skills/marketing/short-video-script-audit/references/standards.md`
  - `~/.hermes/skills/marketing/short-video-script-audit/templates/audit-report.md`
  - `~/Documents/cadmus/short-video-script-audit-standard.md`
  - `~/Library/Mobile Documents/com~apple~CloudDocs/hermes/short-video-script-audit-standard.md`

## v1.0 - 2026-04-25

- 触发来源：用户基于飞书文档《抖音内容要素框架V2.0》要求生成短视频内容脚本审核标准，并进一步要求沉淀为 skill。
- 用户确认：用户明确要求“以这个为标准生成一个skill”。
- 变更摘要：
  - 新增：短视频内容脚本审核 v1.0 标准，5大项、100分制。
  - 新增：逐项打分、原文证据、改进建议、范文输出模板。
  - 新增：候选新标准信号捕捉机制，候选信号不计入本次得分。
  - 新增：新专家基准引入与碰撞流程。
  - 新增：用户确认后才更新标准的版本治理规则。
- 变更原因：建立可复用的短视频脚本审核标准，并允许未来通过脚本样本和专家基准持续进化。
- 对评分影响：初始版本，总分100分；评分维度为“叫住人、停留外壳、核心卖点、信任证据、情绪与行动”。
- 相关文件：
  - `~/Documents/cadmus/short-video-script-audit-standard.md`
  - `~/Library/Mobile Documents/com~apple~CloudDocs/hermes/short-video-script-audit-standard.md`
  - `~/.hermes/skills/marketing/short-video-script-audit/SKILL.md`
  - `~/.hermes/skills/marketing/short-video-script-audit/references/standards.md`
