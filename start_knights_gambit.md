# ♞ Knight's Gambit

*A getting-started framework for someone who loves the art of exploitation.*

> The knight is the only piece that jumps. It ignores what's in the way, arrives from an angle nobody's watching, and sees the board in moves other pieces can't make. That's the whole mindset. You don't go through the wall — you find the move that was always legal and nobody looked at.

This is not a syllabus. It's how I actually work, written down so that if you picked it up cold you'd understand how I think, and could start the same way yourself. Read it once end to end, then come back to whatever section you're living in.

---

## Rule zero: the board is yours or you don't touch it

Before anything else, because everything else depends on it.

- Play on machines you own or are **explicitly** authorized to attack: your own lab, Hack The Box, TryHackMe, PortSwigger, a scoped engagement with a signed statement of work.
- Real scan data, client data, production systems — **get it in writing**, even for a private repo, even on a local model. "It's just a test" is not consent.
- At work, if a control blocks you (Application Control kills `pip`, a WAF eats your request), you request access through the proper channel. You don't route around it. The restriction is somebody's decision, and it isn't yours to overrule.
- When you get help, keep the solve yours. Ask for a **nudge** before a walkthrough. The point is to be able to do it next time without anyone.

Skill without this is just a liability with good tooling. Keep it first.

---

## Opening: build the board (your lab)

You learn exploitation by running it, not reading it. Stand up a lab before you touch a single technique.

- **Hypervisor:** VirtualBox (free). Snapshot everything before you break it — a snapshot is an undo button for a whole operating system.
- **Attacker:** Kali Linux. Comes with the tools already: `nmap`, `masscan`, `gobuster`, `impacket`, `responder`, `hashcat`, `evil-winrm`, Burp Suite.
- **Targets:** a Windows box (a trial Server or client) and a vulnerable-by-design VM. Keep one target **deliberately weakened** so you have something that bites.
- **Networking:** a **host-only / internal** network so the lab can't reach the internet or your real LAN. Give Kali a second NAT adapter only when it needs updates, then take it away. Know the difference — a host-only `192.168.x.0/24` is a private copy, not a route out.
- Keep the host firewall up. The weakened box is on the same wire as you.

If you can't explain your own lab's network — who can reach whom, on what ports, and why — that's the first thing to fix. Map it.

---

## Middlegame: the attack loop

Every box, every engagement, is the same loop. Memorize the shape, not the commands.

```
Enumerate ─► Understand ─► Foothold ─► Escalate ─► Pivot ─► (repeat)
     ▲                                                        │
     └────────────────── enumerate again ────────────────────┘
```

**1. Enumerate.** You can't exploit what you haven't found. Full TCP sweep, then service detection on what's open.

```
sudo masscan -p1-65535 --rate=1000 -e tun0 <target>
sudo nmap -sC -sV -p <open-ports> <target>
```

Enumeration never really ends — every credential, hostname, and share sends you back to look again.

**2. Understand before you fire.** This is the part people skip and it's the part that matters. Don't run an exploit you can't explain. When you capture a Net-NTLMv2 hash, know *why* the box authenticated to you (it tried to list a UNC path, and SMB auths automatically). When you read about a CVE, chase the root cause: is it a use-after-free, an out-of-bounds write, an injection, a logic flaw? "It gets RCE" is not understanding. "An unchecked return value leaves the decoder in a bad state, so a later normal write lands outside its buffer" is understanding.

**3. Foothold.** Turn a finding into a shell. Usually it's not a fancy exploit — it's a found credential walked through a door that was already open (WinRM, SMB, RDP, SSH). The trick isn't the key, it's noticing which door the key fits.

**4. Escalate.** The account you land as is rarely the one you want. Look at *who you are* and *what that lets you touch*: service accounts, group memberships, misconfigurations, tokens, scheduled tasks. Two mediums chained can beat one critical.

**5. Pivot.** One box is a vantage point onto the next. Credentials get reused; trust relationships carry you sideways.

---

## The two colors: play both sides

I don't separate offense and defense, and you shouldn't either. Every attack is a detection waiting to be written; every control is a thing to understand well enough to get around in the lab.

- **Attacker's question:** how does this work, and how do I abuse it?
- **Defender's question:** what does it look like when someone does, and how do I catch it?

Run a home SOC alongside the lab. **Sysmon** into the Windows Event Log is the cheapest, highest-signal start:
- EID 1 (process create, with command line + parent) — the context for everything else
- EID 3 (network connect, with process) — what's talking out
- EID 22 (DNS query, with process) — your best egress signal

Baseline the noise for a couple of weeks before you alert on anything. You can't write a "rare domain" rule until you know what's common. Then write detections for the exact attacks you just ran. That loop — attack it, catch it — teaches more than either side alone.

### Prioritization is the defender's exploitation

On the defense side, the skill is the same lateral thinking: ignore the noise, find the move that matters. Most CVEs are never exploited, so severity alone is a bad guide.

```
Risk = Threat × Vulnerability × Impact
```

- **Threat** — is it being used? (CISA KEV = confirmed in the wild; EPSS = probability in the next 30 days)
- **Vulnerability** — is it reachable and unauthenticated? Internet-facing?
- **Impact** — what's lost if it goes, and how much does the asset matter?

Fix KEV first, then high-EPSS, then break ties with CVSS and your own asset context. Let code do the ranking (it's repeatable); use judgment for the context code can't see.

---

## The pieces: tooling (build, don't just run)

Reading other people's tools is fine. Being able to write your own is the level-up. You don't need to be a software engineer; you need to automate the boring parts and understand what the famous tools are doing.

- **Python** — your default. `requests` for APIs, `scapy` for packets, `impacket` for Windows protocols, plain scripts for parsing scan output. Most of Kali is Python you can read and modify.
- **Bash** — glue on Linux.
- **PowerShell** — the native language of Windows and Active Directory. Enumeration, remote management, collecting host state. If you attack Windows, you learn this.
- **A little C / how memory works** — not to ship C, but so memory-corruption bugs stop being magic. Know what the heap is, what a buffer is, what "freed" means.

A good rule for any tool, yours or a vendor's: *could a filter and a sort button do this?* If so, there's no real intelligence in it. Build the thing that needs the judgment.

**Modern note:** a small local model (Ollama + a Qwen-class model) is worth keeping around as a thinking partner over your own notes, logs, and findings — runs on your laptop, nothing leaves the machine. Let the code do the exact matching; let the model handle the "so what does this mean" over messy text. Never let it invent a CVE detail, and never feed it anything you don't have the right to.

---

## The squares: fundamentals you cannot skip

The flashy stuff fails without these. When you're stuck on a box, it's almost always a fundamental you waved past.

- **Networking** — TCP/IP, ports, and **subnetting by hand** (find the block size in the interesting octet, count up from zero). If you can't tell which subnet an address is in without a calculator, do this until you can.
- **Active Directory** — the terrain of most real networks. Security principals and SIDs, Kerberos (tickets, SPNs, why a user account with an SPN and a weak password is a prize), built-in accounts (why `krbtgt` is the whole kingdom).
- **How the stack actually runs** — what an interpreter vs a compiler does, what a runtime is, why a bug "beneath the application" can't be fixed by patching the app. Write a 30-line toy interpreter once; the whole stack demystifies.
- **Data structures** — a little algorithmic practice (two or three LeetCode-style problems). Not for interviews alone — it's how you reason about the tools you build.

---

## Endgame: a path to begin (first 90 days)

Rough, not rigid. Move when you're ready, not when the calendar says.

1. **Weeks 1–2 — Build the board.** Lab stood up, snapshots taken, network mapped. Kali reaching the targets, targets isolated from the world.
2. **Weeks 3–4 — Run the loop.** Easy retired HTB boxes. Enumerate → understand → foothold → escalate. Write a short note per box: what you found, what worked, what the root cause was. The notes are the point.
3. **Weeks 5–6 — Pick up both colors.** Sysmon on the Windows box. Re-run an attack, then write the detection that catches it.
4. **Weeks 7–8 — Build one tool.** Automate a step you've done by hand five times. A scan parser, an enumeration helper, a findings tracker.
5. **Weeks 9–12 — Go deep once.** Take one real vulnerability class — a memory-corruption CVE, a Kerberos attack, a web bug — and understand it to the root cause. Explain it to someone who doesn't know it. If you can teach it, you own it.

---

## How I actually learn (the real method)

- **I break it on purpose.** Snapshot, destroy, watch what happens, restore. Safe failure is the fastest teacher.
- **I refuse the analogy when it's in the way.** Analogies get you in the door; at some point you make me say it in plain technical terms, with no notebook-and-desk metaphor. Do that for yourself — push past the comfortable picture to the mechanism.
- **I say "wait, I don't get it" out loud.** Every time I've glossed over "close enough," it was hiding the one detail that mattered. Chase the thing that doesn't fit.
- **I tie threads together.** The SQL login, the service account, the captured hash, the reused password, the open WinRM port — none of them is the lesson. The lesson is how they connect into one move.
- **I keep notes like evidence.** What came from a source vs what I'm inferring. What's confirmed vs what's a guess. Dated. If I can't cite where a "fact" came from, I don't trust it yet.

---

## One line to remember

**Enumerate everything. Understand before you fire. Know how it's caught. Keep the board yours.**

That's the game. ♞
