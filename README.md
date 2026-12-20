# LJD BandChart

[English](README.en.md) · [示范谱 PDF](band-chart/references/example.pdf) · [版本记录](CHANGELOG.md)

把指定录音整理成乐队能按小节排练的首调功能谱。这个 Codex Skill 规定听辨、记谱和校对流程。音频解码、听辨和 PDF 导出取决于运行环境。演出前请对照录音复核问号标记和关键进拍。

## 安装

下载并解压仓库，复制整个 `band-chart` 目录，保留 references 子目录。以下位置任选一个，已有同名版本时请先备份。

| 范围 | 安装后的文件位置 |
| --- | --- |
| 当前项目 | `.agents/skills/band-chart/SKILL.md` |
| 当前用户 | `~/.agents/skills/band-chart/SKILL.md` |

在目标项目打开 Codex，输入 `$band-chart`。若没有出现，检查是否多套了一层目录，然后重启 Codex。[官方安装说明](https://developers.openai.com/codex/skills/)

## 第一次使用

附上 WAV 或 MP3。可同时提供分轨，剪过的轨道请注明起点并保留完整混音。只需要改谱时附上旧谱，指出小节范围。

> $band-chart 请按这版录音扒出整首演出谱，输出 PDF。重点核对贝斯转位、主歌踩镲和副歌弱起，听不清的地方标问号。

> $band-chart 只复核第 9–12 小节的鼓组，保留其他声部和原来的换行。

## 看谱示例

《末班渡轮》是为本项目编写的排版示范。每行四小节，红字指示段落，黑色数字下方是歌词，蓝绿色小谱标出 EP、EG，底部为五线鼓谱。第 8 小节第 4 拍提前唱「你听」，第 9 小节正拍唱「船」。可用这两小节检查排版是否把弱起挪到了下一行。

![末班渡轮，十六小节乐队演出谱](preview.png)

## 反馈与许可

反馈请注明版本、小节号、预期及实际结果。请勿在公开 Issue 上传未获授权的录音、分轨或歌词。项目采用 [MIT](LICENSE)，包含随附原创示例。用户另行提供的歌曲和录音不在本项目授权范围内。
