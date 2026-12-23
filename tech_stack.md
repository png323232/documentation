# Tech Stack — A Framework

*The slots a security practitioner's stack needs to fill, and the kinds of tools that go in each. Pick one per slot to start; swap and add as you grow. This is the shape of a stack, not a shopping list.*

---

## How to read this

Every capable setup covers the same **layers**. The specific products change by budget, job, and taste — what matters is that each layer is filled and that you understand *why* the slot exists. For each one below: what it's for, and a few options to choose from.

Fill the layers top to bottom. You don't need everything on day one — you need one working choice per slot and the judgment to swap it later.

---

## 1. A lab to break things in

**Why:** You learn exploitation by running it against systems you're allowed to touch. The lab is non-negotiable and comes first.

| Slot | What goes in it |
|---|---|
| **Virtualization** | A hypervisor to run disposable machines (desktop or type-1). Snapshots are the point — a one-click undo for a whole OS. |
| **Attack platform** | A security-focused Linux distro, or a plain Linux box you tool up yourself. |
| **Targets** | At least one machine you can wreck: a vulnerable-by-design VM, a spare OS install, or a deliberately weakened box. |
| **Isolation** | A private/host-only network so the lab can't reach the internet or your real network. Add outbound access only when a VM needs updates, then remove it. |

**The rule, not the tool:** snapshot before risk, keep targets isolated, and never point any of this at something you don't own or aren't authorized to test.

---

## 2. Operating system fluency

**Why:** You attack and defend what you understand. Depth in the OSes you'll actually face beats surface knowledge of many.

- A **Windows** line (client + server) — most enterprise terrain, and the home of directory services.
- A **Linux** line — servers, your tooling, and scripting.
- Comfort with each one's service model, package management, and permission model.

---

## 3. Languages & a place to write them

**Why:** Running other people's tools is fine; being able to automate the boring parts and read what the famous tools do is the level-up.

| Slot | What goes in it |
|---|---|
| **Primary scripting language** | A general-purpose, batteries-included language with strong networking/API/data libraries. This is your default. |
| **OS-native shell** | The scripting language native to each OS you work in, for administration and enumeration. |
| **A low-level language (reading depth)** | Enough of a systems language to understand memory — so corruption bugs stop being magic. You don't have to ship it. |
| **An editor / IDE** | One environment you're fast in, with debugging and version-control integration. |

---

## 4. Offensive toolkit

**Why:** The attack loop is always the same shape — *enumerate → understand → foothold → escalate → pivot.* Fill each stage with a tool you can explain.

| Capability | What it does for you |
|---|---|
| **Discovery / port & service scanning** | Find what's reachable and what's listening. You can't exploit what you haven't found. |
| **Content / directory discovery** | Enumerate web apps and hidden paths. |
| **Intercepting proxy** | See and manipulate web traffic request by request. |
| **Protocol & directory-service tooling** | Interact with network and authentication protocols directly. |
| **Credential attack** | Capture, crack, or reuse credentials and hashes. |
| **A practice ground** | A legal target platform to run the full chain end to end. |

**The skill isn't the tool — it's the loop.** Tools change; the sequence doesn't.

---

## 5. Vulnerability & exposure management

**Why:** The defender's version of the same lateral thinking — ignore the noise, find the one move that matters. Most findings never get exploited.

| Slot | What goes in it |
|---|---|
| **A scanner / VM platform** | Something that finds and tracks vulnerabilities across assets, with its own risk scoring. |
| **Threat-prioritization inputs** | Real-world signals layered over raw severity — is it being exploited, and how likely soon? |
| **A prioritization model** | A repeatable way to rank: roughly `Risk = Threat × Vulnerability × Impact`. Let code do the ranking; use judgment for the context code can't see. |
| **Compliance frame** | The standards and hardening baselines your environment answers to. |

---

## 6. Detection & response (the other color)

**Why:** Every attack is a detection waiting to be written. Run defense alongside offense — attack it in the lab, then catch it.

| Capability | What goes in it |
|---|---|
| **Endpoint telemetry** | Visibility into process, network, and DNS activity on hosts. |
| **Log aggregation / SIEM** | A place to collect, search, and alert on events. |
| **Response / orchestration** | A way to act on what you find — manually at first, automated as you mature. |
| **Workflow / ticketing** | Where findings become tracked, assigned work. |

**Method:** baseline the normal noise before alerting, then write detections for the exact techniques you just practiced.

---

## 7. Automation & local AI

**Why:** Automate anything you've done by hand more than a few times, and keep a thinking partner for your own messy data.

- **A local/offline model runner** — so sensitive data never leaves the machine.
- **The division of labor:** deterministic code does the exact work (ranking, matching, math); the model handles the "what does this *mean*" over unstructured text. Never let it invent facts, and never feed it data you don't have the right to.

---

## 8. Data, secrets & version control

**Why:** Your work compounds only if it's stored, secured, and recoverable.

| Slot | What goes in it |
|---|---|
| **A lightweight local database** | For the datasets your scripts and agents query. |
| **Version control** | Track everything you build; keep data files, databases, and secrets *out* of commits. |
| **Secret storage** | A password/credential manager — never hard-code secrets in scripts. |
| **Strong authentication** | MFA on accounts; dedicated service accounts for automation. |
| **Somewhere to host** | For anything you want to run beyond your own machine. |

---

## The rule that ties it together

**Enumerate everything. Understand before you fire. Know how it's caught. Keep the board yours.**

Fill every layer, understand why each slot exists, and you can swap any single tool out without losing the plot. The stack is the frame — the judgment is yours.
