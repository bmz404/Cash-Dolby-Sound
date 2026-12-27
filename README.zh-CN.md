# Cash-Dolby-Sound

[English](README.md) · [复制完整中文提示词](Cash-Dolby-Sound.md) · [MIT 许可证](LICENSE)

把一条视频静音，让 Codex 根据画面重新设计声音。用 OpenAI Sound 生成原创配乐和音效，让声源跟着镜头移动。先做出戴普通耳机就能听的版本，再尝试制作 ADM 对象母带和两份实验性 E-AC-3 JOC 视频。

## 三步开始

1. 上传你有权编辑的视频。**工作副本会移除全部原声，包括对白。** 请保留原片。
2. 打开 [完整提示词](Cash-Dolby-Sound.md)，复制整个文本框，粘贴到能看视频、调用 Sound、运行命令并导出文件的 Codex 会话。
3. 戴上耳机，先听 **Binaural.mp4**。第一次试听建议关闭播放器额外的空间音效，避免重复处理。打开 **QC.md** 查看实际完成了哪些步骤。

仓库只提供提示词和说明。处理脚本由 Codex 在你的任务中编写和运行。手机可以发起任务，实际制作取决于连接的执行环境。参考项目在 Linux 上完成，无需 Logic Pro 或另购编码器。Codex、Sound 和计算资源仍受账号权限、额度和费用限制。

## 拿到文件后怎么用

| 文件 | 用途 |
| --- | --- |
| Binaural.mp4 / .wav | 普通耳机试听，空间听感已经写进双声道 |
| Master-ADM.wav | 保留声床、对象和位置数据，供后续制作使用 |
| JOC.mov / Atmos-Strict.mov | 分别测试兼容与严格信令两种实验编码 |
| Stems.zip / CueSheet.csv / QC.md | 调整分轨、复核卡点、查看验证结果 |

如果某一步跑不通，提示词要求继续完成可行的试听版，并在报告里说明来源。测试设备时请保留原始 MOV，社交平台可能会重新编码音频。

## 我们实际测到了什么

一次 90 秒的制作使用了 48 kHz、24-bit 的 ADM 母带，包含 7.1.2 声床和 15 条对象轨。用 [JOCForge](https://github.com/chyinan/JOCForge) 1.2.1 编出两版后，[OpenJOC](https://github.com/chyinan/OpenJOC) 0.23.0 在两份成片中都检测到动态元数据，均接受了全部 2,813 个访问单元，并分别渲染出 7.1.4 音频。

| 编码设置 | OpenJOC 兼容检查 | OpenJOC 严格检查 | MediaInfo 25.04 显示 |
| --- | --- | --- | --- |
| 默认 flat7x | 通过 | 未通过 | Dolby Digital Plus with Dolby Atmos |
| flat7x 加 --etsi-strict | 通过 | 通过 | Dolby Digital Plus |

这个例子里，显示 Atmos 的那版没通过严格检查。判断结果时要结合码流检查和实际解码。OpenJOC 将空间渲染标为实验性，对象语义绑定仍未解析。上表只记录这一次制作，不能保证其他视频或设备得到相同结果。未取得 Dolby 官方认证，也未完成 Apple 设备实测。

## 许可与声明

[MIT 许可证](LICENSE) 适用于本仓库的提示词与说明。第三方工具、数据、服务及影音素材各自遵循其许可条款。Cash-Dolby-Sound 是独立项目，与 Dolby Laboratories 无隶属或合作关系。Dolby 和 Dolby Atmos 为 Dolby Laboratories 的商标。
