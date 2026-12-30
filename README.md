# yanxiang-weekly-meeting（验箱部每周双例会生成 Skill）

面向 **OpenAI Codex** 及支持开源 Agent Skills 标准的 AI 助手，用于一键生成广东柏亚顺鹏集装箱服务有限公司验箱部每周**业务操作会议（10 条）**与**安全生产会议（8 条）**内容。

## 目录结构

```text
yanxiang-weekly-meeting/
├── SKILL.md                  # 技能主定义与生成规则（含 YAML frontmatter）
├── README.md                 # 安装与使用说明
├── agents/
│   └── openai.yaml           # Codex UI 显示名称、配色与默认提示词配置
└── references/
    ├── ops-65.md             # 业务操作会议素材库（65条）
    ├── safety-45.md          # 安全生产会议素材库（45条）
    └── history.md            # 跨周避重与隔周回访记录表
```

## 在 Codex 中安装

### 方式一：使用 Codex 内置 `$skill-installer` 一键安装（推荐）
在 Codex 中直接输入：

```text
$skill-installer install https://github.com/yage-kai/yanxiang-weekly-meeting
```

### 方式二：手动克隆到 Codex 全局技能目录
```bash
git clone https://github.com/yage-kai/yanxiang-weekly-meeting.git ~/.codex/skills/yanxiang-weekly-meeting
```

## 日常使用

安装完成后，在 Codex 中直接输入：
- `给我发一份会议内容`
- `给我发一份会议内容，本周有台风`
- `给我发一份会议内容，本周春节高峰`

### 核心规则亮点
- **业务操作会议（10 条）**：从 65 条词库抽取，高频核心（1～13 条）至少占 3～4 条，打乱顺序、同义改写、每条约 45 字，强制数字序号 `1.`～`10.`。
- **安全生产会议（8 条）**：从 45 条词库抽取，高频核心（1～10 条）至少占 3～4 条，打乱顺序、同义改写、每条约 40 字，强制数字序号 `1.`～`8.`。
- **跨周自动避重 + 隔周回访**：常规项紧邻两周不重复，隔周（第 1 周 → 第 3 周）回抽 2～3 条换新说法强化巩固。
- **时令智能加权 + 双防跑偏护栏**：自动贴合当前月份/天气/节假日，锁定一线专词、杜绝已淘汰词回流。
