<p align="center">
  <a href="README.md">English</a> &nbsp;·&nbsp; <b>简体中文</b>
</p>

<h1 align="center">SuperMegaSwarm</h1>

<p align="center">
  只给指定模型放开用量，其他模型照常调用。
</p>

<p align="center">
  <a href="https://github.com/yjcxyOrg/supermegaswarm/releases/latest/download/supermegaswarm.zip">下载技能</a>
  &nbsp;·&nbsp; <a href="#安装">安装方法</a>
  &nbsp;·&nbsp; <a href="skills/supermegaswarm/SKILL.md">查看完整规则</a>
  &nbsp;·&nbsp; <a href="LICENSE">MIT 许可证</a>
</p>

SuperMegaSwarm 适合需要逐项核对、独立验证的任务。选定一个模型后，它会以质量为先，不为节省额度而减少并行组数、抽样代替全查或跳过复核。设置只在本次任务和后续追问中生效。

```text
$supermegaswarm astra fast 逐一核对 30 个公开接口和文档。
不要修改代码。每个确认不一致的地方都给出一个能复现的失败示例。
```

这条指令让 Astra 承担全量核查。接口组核对文档，测试组检查边界条件，独立复核组重现可疑问题。主控根据证据汇总已确认的问题和待核实项。其他模型的职责、档位和调用频率保持不变。

> **这可能消耗较多额度。** 平台硬上限、原有权限和你明确指定的限制仍然有效。技能不会购买额度、开通付费服务或修改账号设置。

## 安装

**Codex** · 在可以使用技能安装器的对话里发送下面这条指令。

```text
$skill-installer 安装 https://github.com/yjcxyOrg/supermegaswarm/tree/main/skills/supermegaswarm
```

**手动安装** · [下载 ZIP](https://github.com/yjcxyOrg/supermegaswarm/releases/latest/download/supermegaswarm.zip)，把里面的 `supermegaswarm` 文件夹解压到对应的技能目录，然后新开对话。

| 使用环境 | 安装后的文件路径 |
| --- | --- |
| Codex | `~/.codex/skills/supermegaswarm/SKILL.md` |
| Antigravity | `~/.gemini/config/skills/supermegaswarm/SKILL.md` |

[技能目录](skills/supermegaswarm)包含中文指令、Codex 界面配置和 MIT 许可证副本，没有可执行脚本。实际并行需要当前环境支持子代理，并且可以调用指定模型。技能也写明了 T3 Code 下的委派方式。

## 试用

标准写法是 `$supermegaswarm model=<模型名> <任务>`。支持斜杠指令的环境也可写成 `/supermegaswarm <模型名> <任务>`。模型名可以用本机能唯一识别的别名，示例里的名称可替换为你有权限使用的模型。

**只看计划，先不派人**

```text
$supermegaswarm model=gemini-4-neon 规划如何评估四套迁移方案。
只给分组和验收标准，暂时不要启动子代理。
```

**执行全量核查，保留原稿**

```text
/supermegaswarm astra 对照原文逐条核验稿件中的引用。
不要改稿，给出来源页码，并标出无法核实的引用。
```

分组数量按任务决定，有空位就接着处理待办。各组意见不一致时回到原始证据，未回传的项目继续跟进。指定模型不可用时会说明缺口，不会擅自换模型。

指定 Astra 时，单写 `fast` 采用 Max 推理和优先速度，明确写 `High + Fast` 才使用 High 推理。指定 Neon 时，环境支持便使用 XHigh。任务完成、取消或切换到其他任务后恢复常规调用。
