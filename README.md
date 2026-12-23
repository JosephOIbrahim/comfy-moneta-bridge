<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/wordmark-dark.svg">
    <img src="assets/readme/wordmark.svg" alt="comfy-moneta-bridge" width="480">
  </picture>
</p>

# Memory for Comfy-Cozy sessions.

This bridge saves what worked in [Comfy-Cozy](https://github.com/JosephOIbrahim/Comfy-Cozy) to [Moneta](https://github.com/JosephOIbrahim/Moneta), then loads it back next time.

<br>

<a href="#01-install"><img src="assets/readme/set-up-the-bridge.svg" alt="Set up the bridge" height="64"></a>

<sub>v0.2.0 · Needs Python 3.11 or newer, <code>git</code>, and a Comfy-Cozy checkout. Moneta v1.2.0-rc2 installs with it, which is older than v1.3.0, so use a separate environment if you have both.</sub>

<br>

| Go to | When you want to |
|:---|:---|
| **[01 Install](#01-install)** | Connect the two and run it |
| **[02 How it works](#02-how-it-works)** | See how a memory travels |
| **[03 Agents, if you want them](#03-agents-if-you-want-them)** | Let an agent change workflows |
| **[04 Limits](#04-limits)** | Know its limits |
| **[05 Reference](#05-reference)** | Read the rules, the design and the license |

<img src="assets/readme/section-1.svg" alt="Section 1 of 5" width="100%" height="80">

## 01 Install

**1. Install the bridge**

```bash
git clone https://github.com/JosephOIbrahim/comfy-moneta-bridge.git
cd comfy-moneta-bridge
pip install -e .
```

<br>

**2. Start saving**

Leave this running while you work in Comfy-Cozy:

```bash
bridge tail --comfy-cozy-root path/to/Comfy-Cozy
```

<br>

**3. Bring a session back**

Wait until the bridge has saved at least one result. This step replaces the saved session file, even when there is nothing to restore.

```bash
bridge hydrate default --comfy-cozy-root path/to/Comfy-Cozy --launch
```

`default` is the session name. `--launch` starts Comfy-Cozy with that session loaded.

<br>

If Comfy-Cozy is at `G:/Comfy-Cozy`, you can leave out `--comfy-cozy-root`. Memories are kept in `~/.comfy-moneta-bridge/`.

<img src="assets/readme/section-2.svg" alt="Section 2 of 5" width="100%" height="80">

## 02 How it works

```mermaid
flowchart TD
    accTitle: How a memory travels
    accDescr: You work in Comfy-Cozy. The bridge reads each outcome and saves it to Moneta. When you ask, it rebuilds the session, and you carry on.
    A["You work in<br/>Comfy-Cozy"] --> B["Outcome<br/>read"]
    B --> C["Saved to<br/>Moneta"]
    C --> D["Session<br/>rebuilt"]
    D --> E["You carry on"]
    classDef default fill:#CFCFCF,stroke:#0A0A0A,stroke-width:1.5px,color:#0A0A0A
    classDef software fill:#FF7759,stroke:#0A0A0A,stroke-width:2.5px,color:#0A0A0A
    class B,C,D software
    linkStyle default stroke:#808080,stroke-width:2px
```

<sub>Orange is the bridge. Gray is you. It never changes the code of either project.</sub>

<br>

| Command | What it does |
|:---|:---|
| **`bridge tail`** | Watches for new outcomes and saves each one |
| **`bridge hydrate`** | Rebuilds one session for Comfy-Cozy |
| **`bridge recall`** | Searches every session |

<br>

<details>
<summary><strong>Search by meaning</strong></summary>

<br>

By default, `bridge recall` can't match by meaning. To turn that on, install the extra and set the mode **before you start saving**, and set it again in every terminal you use. `tail`, `recall` and `hydrate` must all use the same mode, or `hydrate` can replace your session with an empty one.

```bash
pip install -e ".[embeddings]"
export BRIDGE_EMBEDDER_MODE=bge
bridge recall "soft portrait lighting"
```

In PowerShell, the second line is `$env:BRIDGE_EMBEDDER_MODE = "bge"`.

</details>

<img src="assets/readme/section-3.svg" alt="Section 3 of 5" width="100%" height="80">

## 03 Agents, if you want them

An optional layer lets an AI agent load, change, check and run ComfyUI workflows.

```bash
pip install -e ".[agents]"
```

| Command | Use it when |
|:---|:---|
| **`bridge mcp`** | You have an agent already, such as Claude Code |
| **`bridge orchestrate "your goal"`** | You want the built-in Claude loop. It uses your Anthropic API key |

<br>

**Add `--interactive` to approve the plan first.** Without it, `orchestrate` goes ahead by itself.

**Run one at a time.** Stop `bridge tail` before you start either command. They share the same memory store.

It only talks to ComfyUI on your own computer unless you set `BRIDGE_ALLOW_REMOTE_COMFY=1`.

<img src="assets/readme/section-4.svg" alt="Section 4 of 5" width="100%" height="80">

## 04 Limits

| Limit | What it means for you |
|:---|:---|
| **It slows down as it grows** | A save took 76 ms at 100 memories and 685 ms at 1,000 |
| **Success only** | Failed runs may never reach the bridge |
| **Don't delete `cursor.json`** | Without it, old outcomes are saved again as duplicates |
| **Notes, not workflows** | A rebuilt session brings back your notes. The workflow comes back only if an agent saved a copy of it |
| **Restart to load** | A running Comfy-Cozy won't pick up a rebuilt session |

**[Report a problem](https://github.com/JosephOIbrahim/comfy-moneta-bridge/issues)**

<img src="assets/readme/section-5.svg" alt="Section 5 of 5" width="100%" height="80">

## 05 Reference

| Page | What it holds |
|:---|:---|
| **[Full guide](docs/guide.md)** | Every step, diagram, benchmark and file |
| **[Architecture](docs/architecture.md)** | Longer design notes |
| **[Agent rules](AGENTS.md)** | What each agent role may do |
| **[v0.2 scope](BRIDGE_BUILD_MISSION_v3_2.md)** | The rules added with the agent layer |

<br>

### License

**Proprietary.** There is no license file in the repo.
