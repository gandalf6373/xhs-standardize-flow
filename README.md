# XHS Standardize Flow

`xhs-standardize-flow` 是一个用于小红书内容生产的标准化生成型 skill。

这是一个单 skill 仓库，所有内容都放在根目录下，方便直接上传 GitHub，也方便后续继续扩展成更多内容生产类 skill。

它的目标不是直接给出最终发布稿，而是根据你输入的领域和关键词，生成一套可以继续编辑的内容包：

- 选题方向
- 参考稿筛选提示词
- 正文洗稿提示词
- 图片洗稿提示词
- 标题候选
- 可编辑正文草稿

## 适用场景

当你已经知道大致方向，但还没有完整内容时，可以用这个 skill 快速起草一版结构化内容。

常见输入包括：

- 领域 + 关键词
- 目标动作
- 受众
- 语气要求
- 参考帖信息

例如：

- `儿童 牙齿 评论多`
- `宠物 驱虫 科普`
- `小红书 引流 口腔护理`
- `母婴 睡眠 经验分享`

## 输出结构

这个 skill 默认输出 8 个部分：

1. 推荐选题
2. 备选选题
3. 参考稿筛选提示词
4. 正文洗稿提示词
5. 图片洗稿提示词
6. 标题候选
7. 可编辑正文草稿
8. 编辑备注

其中正文会保留占位符，比如：

- `[补充案例]`
- `[补充数据]`
- `[更口语化表达]`

这样你可以继续交给别的模型或人工进行二次编辑。

## 文件结构

```text
.
├── README.md
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── example-output.md
    └── output-template.md
```

## 使用方式

在 Codex 中直接用 skill 名称触发即可，例如：

```text
$xhs-standardize-flow 儿童 牙齿 评论多
```

如果输入不完整，skill 会优先追问最关键的一项，比如：

- 目标受众
- 发文目的
- 内容语气

## 设计原则

- 以“可编辑草稿”为默认输出，不假装最终成稿
- 只借鉴参考帖的结构、节奏和表达方式，不直接复制
- 遇到信息不足时，优先补齐最重要的缺口，而不是展开多轮追问
- 输出保持短句、清晰、可复制、可二次加工

## 参考文件

- [SKILL.md](SKILL.md)
- [output-template.md](references/output-template.md)
- [example-output.md](references/example-output.md)

## 上传说明

如果你准备把这个仓库上传到 GitHub，通常只需要保留以下内容：

- `README.md`
- `SKILL.md`
- `agents/openai.yaml`
- `references/output-template.md`
- `references/example-output.md`

如果后续你要再加别的 skill，建议继续沿用同样的根目录风格，或者再单独拆成多个仓库。
