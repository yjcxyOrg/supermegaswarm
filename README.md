<p align="center">
  <b>English</b> &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a>
</p>

<h1 align="center">SuperMegaSwarm</h1>

<p align="center">
  Give one model the full workload. Keep every other model on its usual settings.
</p>

<p align="center">
  <a href="https://github.com/yjcxyOrg/supermegaswarm/releases/latest/download/supermegaswarm.zip">Download skill</a>
  &nbsp;·&nbsp; <a href="#install">Install</a>
  &nbsp;·&nbsp; <a href="skills/supermegaswarm/SKILL.md">Read the instructions</a>
  &nbsp;·&nbsp; <a href="LICENSE">MIT License</a>
</p>

SuperMegaSwarm is a multi-agent skill for work where a missed detail matters. Pick one model to explore alternatives, check every item, and investigate disagreements without cutting corners to conserve its quota. The choice lasts for one task, including follow-ups.

```text
$supermegaswarm astra fast Audit all 30 public interfaces against their docs.
Keep the code unchanged. Return a failing example for each confirmed mismatch.
```

In this example, Astra takes the full audit. Separate groups compare the interfaces, test edge cases, and reproduce suspected failures. The coordinator checks the evidence and delivers one list of confirmed mismatches and unresolved questions. Other models keep their regular roles, settings, and usage limits.

> **Usage can be high.** Provider limits, permissions, and your explicit constraints still apply. The skill does not buy credits, enable paid services, or change account settings.

## Install

**Codex** · Paste this into a chat with the skill installer available.

```text
$skill-installer Install https://github.com/yjcxyOrg/supermegaswarm/tree/main/skills/supermegaswarm
```

**Manual install** · [Download the ZIP](https://github.com/yjcxyOrg/supermegaswarm/releases/latest/download/supermegaswarm.zip) and extract the enclosed `supermegaswarm` folder into the skills directory for your host. Start a fresh chat after installing.

| Host | Expected file after installation |
| --- | --- |
| Codex | `~/.codex/skills/supermegaswarm/SKILL.md` |
| Antigravity | `~/.gemini/config/skills/supermegaswarm/SKILL.md` |

The [skill folder](skills/supermegaswarm) contains instructions in Chinese, Codex interface metadata, and a copy of the MIT License. It has no executable scripts. Actual parallel work requires a host with delegation enabled and access to the selected model. The instructions include routing for T3 Code.

## Try it

Use `$supermegaswarm model=<model-id> <task>` or `/supermegaswarm <model-id> <task>` where supported. A unique local alias also works. Replace the example model names with ones your host provides.

**Preview the plan without launching workers**

```text
$supermegaswarm model=gemini-4-neon Plan a review of four migration options.
Show the work groups and acceptance tests only. Do not start any workers.
```

**Run a review with a clear boundary**

```text
/supermegaswarm astra Check every citation in this draft against its source.
Leave the draft untouched. List page numbers and flag sources you could not verify.
```

The skill sizes groups to the work and refills available slots as tasks finish. It checks competing claims against primary evidence. Missing results stay open for follow-up. If the selected model is unavailable, the coordinator reports the gap before any substitution.

For Astra, `fast` selects priority service while retaining Max reasoning. Specify `High + Fast` to request that combination. For Neon, the skill requests XHigh where available. To return to normal usage, finish or cancel the task, or start a different one.
