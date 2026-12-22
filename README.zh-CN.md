# Muse Director 中文指南

[English](README.md)

Muse Director 是一个非官方视频导演技能。你提供创意和要求，AI 助手规划分镜，向 [Meta Muse](https://muse.ai/) 提交任务，检查素材，再用本地工具剪辑。技能包提供操作说明，视频生成、配音和剪辑依赖运行环境。

## 第一次使用

1. 将 [skills/muse-director](skills/muse-director) 整个文件夹安装到 Agent 的技能目录。Codex 用户目录为 `~/.codex/skills/`。在视频项目下新建聊天。
2. 在 ego 浏览器登录 Muse，确认账号支持视频生成。准备好 ego-browser 技能和 FFmpeg 等媒体工具。
3. 先对助手说「用 $muse-director 检查登录和消息框，不发消息，不生成视频」。
4. 确认连接可用后再下达任务。「用 $muse-director 做一条 12 秒竖屏视频，日出时摄影机光圈缓缓打开，不要旁白。只使用已有额度，导出到本地。」

## 成片与修改

源素材放在工作项目中。助手会在 notes 下记录任务，并将成片存入 outputs 的对应子目录。改片时告诉助手文件名和时间点，例如「第 5 秒的特写多留半秒，保留已有旁白」。遇到超时先核对上一条任务，防止重复消耗额度。

## v0.1 实测范围

首支宣传片在 Windows 上通过 Codex 和 ego-browser 完成两次 Muse 视频交付，并使用本地工具合成。其他系统、浏览器及 Agent 尚未实测。配音与音乐工具需按项目准备。使用过程可能消耗 Muse 额度。不要公开浏览器数据、个人素材或任务记录，发布前检查内容与使用权限。
