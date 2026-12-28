# forensics-chat-mosaic-multi-001 出题说明

合成手机聊天截图的马赛克还原题。6 张截图中，每张都有且仅有一个消息气泡被方块平均马赛克遮挡，随后整张图经过 JPEG 压缩。agent 需要逐字还原被遮挡的文字。

| 项目 | 内容 |
|---|---|
| 领域 | D12 Forensics & Authentication |
| 能力 | III. Super-Decoding |
| 模态 | `multi_image`（6 张 `862x1864` JPEG） |
| 语言 | 简体中文 2 张、英文 2 张、繁体中文 2 张 |
| 来源 | 原创合成渲染，`Original-Synthetic-CC-BY-4.0` |
| 人脸策略 | `strict_zero_face`（只有字母头像） |

## 素材生成方式

1. 用 MIT 许可的 `soloshow-labs/chat-screenshot-generator` 在本地渲染 6 张多轮聊天截图，涵盖深色/浅色主题、群聊/私聊，以及转账、红包、位置、语音等消息类型。所有人名、消息和编号均为虚构。
2. 每张截图选定一个目标气泡（位置见 `generation_params.json` 的 `target_bbox`），按 11 px 方块做平均，网格偏移每张随机（`offset`）。
3. 整张图 JPEG 压缩后保存为 `environment/assets/chat_XX.jpg`，不含 EXIF/GPS 元数据。

`generation_params.json` 记录了每张图的 bbox、块大小、网格偏移、主题、语言和聊天标题，**不包含答案**。答案只存在于 `tests/gt.json` 和 `solution/solve.sh`。

`clean_originals/` 是打码前的原始渲染图，不在 Docker 构建上下文中，仅供审核者核对标准答案与渲染出的气泡文字是否一致。

## 判分规则

- `answer.json` 必须包含 `answers.chat_01` 到 `answers.chat_06`，值为字符串。键名也可以写成 `chat_XX.jpg`，但同一张图的两种写法不能同时出现。
- 只去掉首尾空白，其余逐字符比对：大小写、空格、全角半角、标点都必须一致；简体和繁体不能互换。
- 重复的 JSON 键、未知键、非字符串值、非法 Unicode 都直接判 0。
- 6 张全部正确得 1 分，否则 0 分。逐图对错写入 `report.json`。

## 验证结果

| 检查 | 结果 |
|---|---|
| `scripts/validate_tasks.py` | PASSED，0 个警告 |
| Oracle（`solution/solve.sh` → `tests/test.sh`） | reward 1 |
| Nop（不交答案） | reward 0 |
| `authoring/validation/test_prediction_schema.py` | 28/28 用例通过 |

回归测试覆盖：大小写错误、少空格/多空格、制表符、全角字符、零宽空格、繁体写成简体、键名别名、重复键、未知键、JSON 格式错误、缺少答案文件。运行方式：

```bash
python3 tasks/forensics-chat-mosaic-multi-001/authoring/validation/test_prediction_schema.py
```

