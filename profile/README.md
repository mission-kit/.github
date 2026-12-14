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
<a href="https://agent.missionkit.io"><img src="projects/agent-kit.png" alt="Agent Kit CLI: plan, build, ship and maintain software from the terminal." width="100%"></a><br>
<b><a href="https://agent.missionkit.io">Agent Kit CLI</a></b> · <a href="https://github.com/mission-kit/agent-kit">repo</a><br>
Plans, human gates and memory for Claude Code, Codex or Cursor, installed into your repo from the terminal.
</td>
<td width="50%" valign="top">
<a href="https://colony.missionkit.io"><img src="projects/colony.png" alt="Colony: people and agents ship together." width="100%"></a><br>
<b><a href="https://colony.missionkit.io">Colony</a></b> · <a href="https://github.com/mission-kit/colony">repo</a><br>
A hybrid development environment for Linux, where people and agents work together. Rust core, Tauri 2, project management and DevOps built in.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<b><a href="https://agent.missionkit.io/#mission-control">Mission Control</a></b><br>
The plan board for your agents, in the browser or inside your IDE. Ships with the CLI.
</td>
<td width="50%" valign="top">
<b><a href="https://oligarchy.missionkit.io">Oligarchy</a></b><br>
Alpha. A turn-based game you play as you ship. Completed plans and deploys in Colony pay out in game resources.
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

Full setups built with Mission Kit, one repo each, written from scratch with placeholders. More under the [`mission-recipe`](https://github.com/topics/mission-recipe) topic.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/mission-kit/mini-runner"><img src="projects/mini-runner.png" alt="Mini Runner: stop paying for GitHub minutes." width="100%"></a><br>
<b><a href="https://github.com/mission-kit/mini-runner">Mini Runner</a></b><br>
Run CI on hardware you already own: an idle Android phone, a spare computer, a VPS.
</td>
<td width="50%" valign="top">
<a href="https://github.com/mission-kit/night-shift"><img src="projects/night-shift.png" alt="Night Shift: go to sleep with a backlog, wake up to green PRs and a morning report." width="100%"></a><br>
<b><a href="https://github.com/mission-kit/night-shift">Night Shift</a></b><br>
Agents work your repos overnight, inside a time window and a budget, with a morning report.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<b><a href="https://github.com/mission-kit/local-recipes">Local Recipes</a></b><br>
Run a local model on your own machine.
</td>
</tr>
</table>

## Community

Questions, ideas and show-and-tell for every project live in [Discussions](https://github.com/orgs/mission-kit/discussions). Bugs go to the issues of each repo. The code is free and sends no telemetry; if it saves you time, you can [sponsor the work](https://github.com/sponsors/agent-kit-startup).

<sub>Agent Kit and Colony are Apache-2.0; recipes are MIT. The Mission Kit name and mark are trademarks of Mission Kit.</sub>
