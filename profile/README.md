<p align="center">
  <a href="https://missionkit.io"><img src="banner.jpg" alt="A person on the ground directs a large construction mech as it lowers a habitat module into a base." width="100%"></a>
</p>

<h1 align="center">Plan, build, ship, and keep shipping.</h1>

<p align="center">Develop and maintain long-term projects with your own coding agents.<br>Plans with human gates, one procedure from plan to production, and memory that carries across sessions.</p>

<p align="center">
  <a href="https://missionkit.io"><b>missionkit.io</b></a> ·
  <a href="https://github.com/orgs/mission-kit/discussions">Discussions</a> ·
  <a href="https://x.com/MissionKitAgent">X</a> ·
  <a href="https://github.com/sponsors/agent-kit-startup">Sponsor</a>
</p>

## The suite

<table>
<tr>
<td width="50%" valign="top">
<a href="https://colony.missionkit.io"><img src="screen-colony.png" alt="Colony window: file explorer, the current mission with its to-dos and progress bar, agent runs and a terminal." width="100%"></a>

**[Colony](https://colony.missionkit.io)** · [repo](https://github.com/mission-kit/colony)

A hybrid development environment for Linux, where people and agents work together. Rust core, Tauri 2, project management and DevOps built in.

</td>
<td width="50%" valign="top">
<a href="https://agent.missionkit.io"><img src="screen-agent-kit-cli.png" alt="A terminal running the Agent Kit slash commands next to Mission Control in a browser." width="100%"></a>

**[Agent Kit CLI](https://agent.missionkit.io)** · [repo](https://github.com/mission-kit/agent-kit)

Plans, human gates and memory for Claude Code, Codex or Cursor, installed into your repo from the terminal.

</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://agent.missionkit.io/#mission-control"><img src="screen-mission-control.png" alt="Mission Control: the current mission with previous, current and next step, the flight log and the checklist." width="100%"></a>

**[Mission Control](https://agent.missionkit.io/#mission-control)**

The plan board for your agents, in the browser or inside your IDE. Ships with the CLI.

</td>
<td width="50%" valign="top">
<a href="https://oligarchy.missionkit.io"><img src="screen-oligarchy.png" alt="Oligarchy: a hex map with colony structures, build timers and an incoming threat to respond to." width="100%"></a>

**[Oligarchy](https://oligarchy.missionkit.io)** · alpha

A turn-based game you play as you ship. Completed plans and deploys in Colony pay out in game resources.

</td>
</tr>
</table>

## Install

Colony, on Linux:

```sh
curl -fsSL https://colony.missionkit.io/install.sh | sh
```

Agent Kit CLI, inside your repo (Node.js 22.12+):

```sh
npx @dadado/agent-kit-cli@latest install
```

Mission Control, in your browser:

```sh
npx @dadado/agent-kit-cli dashboard
```

## Recipes

Full setups built with Mission Kit, one repo each, written from scratch with placeholders: [mini-runner](https://github.com/mission-kit/mini-runner) turns an idle Android phone into a CI runner, [night-shift](https://github.com/mission-kit/night-shift) lets agents work your repos overnight, and [local-recipes](https://github.com/mission-kit/local-recipes) runs a local model on your own machine. More under the [`mission-recipe`](https://github.com/topics/mission-recipe) topic.

## Community

Questions, ideas and show-and-tell for every project live in [Discussions](https://github.com/orgs/mission-kit/discussions). Bugs go to the issues of each repo. The code is free and sends no telemetry; if it saves you time, you can [sponsor the work](https://github.com/sponsors/agent-kit-startup).

<sub>Agent Kit and Colony are Apache-2.0; recipes are MIT. The Mission Kit name and mark are trademarks of Mission Kit.</sub>
