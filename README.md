<div align="center">

# 🎵 语音转文字 Skill

**录音变文字稿：先处理音频，再转写、校对、分段，最后交付能直接用的稿子。**

![触发词](https://img.shields.io/badge/触发词-帮我语音转文字-1f6feb?style=for-the-badge)
![Muse](https://img.shields.io/badge/Muse-Skill-8957e5?style=for-the-badge)
![License](https://img.shields.io/github/license/oaze-aigc/speech-to-text-skill?style=for-the-badge&color=07c160)
![Stars](https://img.shields.io/github/stars/oaze-aigc/speech-to-text-skill?style=for-the-badge&color=f0b429)

</div>

---

## 这是什么

一个给 Muse 用的**语音转文字标准 Skill**（百个 Skill 计划 · 音频音乐类）。触发词：**「帮我语音转文字」**。

它把流程写死成可复现的工作流：先讲边界、一次问清需求、按步骤执行、交付前逐项验收——不靠临场发挥，不硬承诺做不到的事。

## 安装

把仓库链接发给你的 Muse，说一句：

> 学这个 skill：https://github.com/oaze-aigc/speech-to-text-skill

或手动安装：

```bash
git clone https://github.com/oaze-aigc/speech-to-text-skill.git
cp -r speech-to-text-skill ~/workspace/custom-skills/speech_to_text
```

## 使用

装好后直接说触发词，例如：

- 「帮我语音转文字：1 小时会议录音，要逐字稿+待办清单。」
- 「帮我语音转文字：这段访谈转成字幕 srt，带时间戳。」
- 「帮我语音转文字：语音备忘整理成文章素材，口语顺一顺。」

## 工作流一览

- **第一步：音频预处理**：统一格式与采样率（常用 16kHz 单声道 wav 喂 ASR）；长音频按静音点切分段（避免超限与超时）；噪声大的先轻度降噪，过度降噪反而伤识别。
- **第二步：转写**：选合适引擎（本地 Whisper 类或云端 ASR，权衡隐私与准确率并说明）；带时间戳输出；多人场景开启说话人分离。
- **第三步：校对修正**：对照术语表改人名/专名；修多音字与同音错字；标点与分段按语义重排；听不清处标时间戳不硬猜。
- **第四步：按用途成稿**：逐字稿保留原话；会议纪要提炼决议/待办/负责人/期限（与逐字稿分开交付，不混）；字幕导出 srt/vtt 并检查时间轴对齐。

## 适合谁

- 要整理会议/访谈/课程录音的人
- 给视频配字幕的创作者
- 把语音备忘整理成文档的人

## 边界（实话版）

- **准确率如实说**：口音、噪声、多人抢话、专业术语都会降准确率；重要稿件必须人工校对，不承诺 100%。
- **隐私与授权**：转写他人录音前确认有权处理；敏感内容（会议机密、个人隐私）提醒用户注意存储与分享范围。
- **说话人区分有限**：多人对话的自动分人可能错位，关键发言要人工核对谁说的。
- **不编造听不清的内容**：听不清的段落标注 [听不清 00:12:34]，不猜、不补、不润色成没说过的话。

## 文件说明

- `SKILL.md`：Skill 本体（name: `speech_to_text`）
- `skills/speech-to-text/SKILL.md`：镜像，兼容按目录发现 Skill 的工具
- `skill.yaml`：元数据（版本 0.1.0）
- `CHANGELOG.md`：版本记录

## License

MIT © 2026 oaze-aigc（小羊）
