---
name: learning-video-editing
description: Code-driven video and post-production: stack selection, official-doc-first toolbox, reverse shot breakdown.
---

# 剪辑后期（WhatsApp 学习知识校准分装）

来源：2026-12-11～12-26 学习链接分类入库（12类索引），2026-12-26 校准修正版。
原则：只保留做法/开发方式/提示词结构/执行边界；作者收入、播放、星数、免费额度、效果宣称一律未核实，不作事实、不作承诺。

## 做法要点
- 代码视频选栈：按交付形态选 HyperFrames/Remotion/Motion Canvas/Manim，不叠库
- 工具箱以官方文档为准，链接逐个实查存活
- 逆向拉片：量时间轴、10%网格构图、换元素原创重构
- 长文转视频：章节化、分轨交付、时间码对齐、字幕质检
- 本地实测：ffmpeg 9.1 可用，1秒测试片生成成功（7628字节）

## 对应已有 skill（索引指向，不复制本体）
- `animation-stack-selector`
- `editor-toolchain-router`
- `ffmpeg-pro`
- `concat-editing`
- `jianying-editing`
- `video-replica-analysis`
- `subtitle-pro`

## 校准与边界
- Remotion 商用许可证交付前必须核
- 外部仓许可证逐仓审后才装；未装仓不声称可用
- 星数/免费宣称未核实
- 许可证未逐个核实的外部工具/仓库：标注未核，装前审计。
- 付费、注册、API key、收款、对外发布：停本人授权门。

联系：leishao251@gmail.com

## 闭环流程（2026-12-26 补足）
- 触发条件：用户给素材要求剪辑、转码、加字幕或选剪辑栈
- 输入：源视频/音频、目标时长画幅、字幕文本、交付平台
- 步骤：确认需求与边界 → 按「做法要点」执行 → 本地实测/自检 → 交付并记录结果
- 输出：成片+ffmpeg命令记录+质检结果
- 验收：ffprobe核时长/分辨率/音轨；抽帧查黑帧与字幕溢出
- 失败处理：素材损坏/编码不支持：先转码中间格式再剪；命令报错保留日志、修正参数重跑，不交付未验文件
- 授权：本 skill 专属权归权利方所有，仅授权使用，见 LICENSE-PROPRIETARY.md；二次/三次开发专利权利方享有 10% 份额。
