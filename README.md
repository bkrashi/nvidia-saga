# Follow the Chips: The NVIDIA Saga

**A 10-minute investigation into how the world's most valuable chip company ended up in a spy scandal, and how a Singapore shell-company network sits at the center of it.**

🌐 **Website (presentation version):** `https://bkrashi.github.io/nvidia-saga/`
📂 **Repo:** https://github.com/bkrashi/nvidia-saga
🔎 **Tools used:** [Sayari](https://sayari.com) for corporate records, ownership and trade data, and [Tavily](https://tavily.com) for news search and source extraction
📅 **Current as of:** November 30, 2026

---

## TL;DR (the 30-second version)

1. **Oct 29, 2026:** *The New York Times* reports that NVIDIA CEO **Jensen Huang** had a close relationship with **Alice Huang (Huang Le)**. She is a Chinese executive whom U.S. officials suspect of working with China's spy agency, the Ministry of State Security (MSS).
2. She used to run **Megaspeed**, a Singapore "cloud computing" company that bought **more than $4 billion of NVIDIA chips** and has been under U.S. investigation since 2024 for possibly sending them on to China.
3. Jensen Huang **resigned** (accepted Nov 11, announced Nov 12). After pressure from the White House, the board **reinstated him on Nov 23**.
4. The same day, the U.S. **blacklisted Megaspeed and 6 related companies** by adding them to the Entity List.
5. **Our angle:** we used Sayari to look *underneath* Megaspeed. It began as a Chinese video-game company, was renamed, and then set up a web of new companies across Singapore, Malaysia, Thailand and Indonesia. Customs records show NVIDIA GPUs flowing into them.

---

## Part 1: The story in 8 dates

| Date | What happened |
|---|---|
| **Oct 2022** | The U.S. restricts sales of advanced AI chips to China. |
| **Mar 2023** | Singapore's *7Road International*, a Chinese gaming company's subsidiary, renames itself **Megaspeed International**. |
| **Oct 2023** | Megaspeed is sold to a new Singapore company owned by **Tan Yong Pong**. Four days later it becomes an **NVIDIA Cloud Partner**. |
| **Sep 2024** | A Commerce Department official visits Megaspeed's Malaysian data center and finds NVIDIA gear **still in boxes**. |
| **Jun 2025** | NVIDIA puts Megaspeed on its internal **"no sell" list**. Shipments through server makers continue for months. |
| **Oct 29, 2026** | NYT: Jensen Huang seen as **target of a Chinese spy plot** through Alice Huang. |
| **Nov 12, 2026** | Huang **resigns**. CFO Colette Kress becomes interim CEO. NVIDIA loses about **$2.7 trillion** in value from its Oct 6 peak by Nov 20. |
| **Nov 23, 2026** | Huang **reinstated** "with input from senior levels of the U.S. government". **7 Megaspeed-linked firms put on the Entity List.** |

---

## Part 2: Following the money (the Sayari investigation)

News stories name Megaspeed. Sayari shows **what Megaspeed is made of.**

```
 Shenzhen 7Road Technology (China, video games)
        │  (former owner, via Hong Kong)
        ▼
 7Road International HK Ltd ──former 100%──┐
                                           ▼
 Tan Yong Pong ─100%→ Swiftdata Pte Ltd ─100%→ MEGASPEED INTERNATIONAL PTE LTD  (Singapore)
                      (set up Oct 31, 2023)     formerly "7Road International"
                                                former director: HUANG LE
                                                    │
                ┌───────────────┬───────────────────┼──────────────────┐
                ▼               ▼                   ▼                  ▼
          SpeedMatrix     Megaspeed Intl      MSFusion (MY)      PT Megaspeed
          (Malaysia)      Sdn Bhd (MY)        → now owned by     Indonesia
                                              a Cayman Islands
                                              holding company
```
⛔ = on the U.S. Entity List as of Nov 23, 2026: Megaspeed Pte, Swiftdata, SpeedMatrix, MSFusion, Megaspeed Sdn Bhd, Megaspeed (Thailand), and **Apex Enterprise Solutions**. Apex is registered at Lazada One, Alibaba's Singapore office.

### 🚩 Six shell-company red flags we found
1. **The rename.** A video-game publisher became an AI "cloud provider". Its registered business changed from *publishing games* to *data hosting*.
2. **New companies, fast.** Five new companies appeared in about 12 months (2023–24), right after U.S. chip rules tightened.
3. **Same people everywhere.** One company secretary for all three Malaysian companies, and one shared director.
4. **Next-door offices.** Two of the companies sit in **units B0341 and B0342** of the same building.
5. **Offshore layers.** Ownership moves into **Cayman Islands** holding companies, where owners don't have to be disclosed publicly.
6. **Nominee fingerprints.** Four directors are flagged for being registered at *many* companies, a sign of "rent-a-director" services.

### 📦 The receipts: what customs records actually say
Sayari's Malaysian and Indonesian import records include line items such as:
- `MODULE NV GPU B200 AIR SINGLE 4PCS`, Taiwan → Megaspeed, **Dec 10, 2025**
- `MODULE NVIDIA GPU H100 SINGLE`, Taiwan → PT Megaspeed Indonesia, **Dec 2025 – Jun 2026**
- **2,033 shipments** into SpeedMatrix (Malaysia). Its #1 supplier (1,294 shipments) is **AIVRES**, the U.S. arm of China's Inspur, which Sayari flags as tied to a U.S.-blacklisted, military-linked company.

👉 Those shipments came **after** NVIDIA's June 2025 "no sell" decision. They arrived from **server makers**, not NVIDIA itself. That is exactly the loophole the story is about.

---

## Part 3: This isn't the only case

| Case | Size | How it worked |
|---|---|---|
| **Supermicro** co-founder Wally Liaw (indicted Mar 19, 2026) | **$2.5B** of servers | A Southeast Asian front company, plus **thousands of fake "dummy" servers** staged for auditors |
| **NVIDIA manager in Taiwan** (indicted Aug 25, 2026) | 130 B300 servers | A fake Taiwan data center used as cover, the first case against an NVIDIA employee |
| **Earthmade Computer** / Greg Lui (charged Oct 2, 2026) | **$300M+** | Shipped through Malaysia → Singapore → Hong Kong. Sayari shows **one person as CEO, director *and* registered agent** |

The playbook in all three: **a front company → a third country → falsified "end user" paperwork → China.**

---

## Part 4: What we *can't* prove (read this part out loud)

- ❌ **No one in the Megaspeed story has been criminally charged.** The Entity List is a regulatory action, not a guilty verdict. Megaspeed denies wrongdoing.
- ❓ U.S. officials **publicly disagree** about whether Alice Huang was a spy. The Attorney General and the Director of National Intelligence say no conclusion has been reached.
- ❓ Sayari lists a **"HUANG LE"** as a former director. That is *probably* her, but the record has no birth date to confirm it.
- ❓ Her reported partner **Kang Wei** does **not** appear in Sayari. A director named **"Kang Kai"** does. Same surname is **not** the same person.
- ❓ Customs data shows chips arriving in Malaysia and Indonesia. It does **not** show them leaving for China.

> 💡 **The investigator's lesson:** a matching name is a lead, not proof. Good OSINT says exactly what the records show, and stops there.

---

## 💬 Discussion questions for class
1. Should a CEO's private relationship be a **national-security** issue? Where's the line?
2. NVIDIA said it checked that Megaspeed wasn't sending chips to China. **Whose job is it** to catch diversion: the chipmaker, the server maker, or the government?
3. The board removed Huang and then reinstated him after **the President weighed in**. What does that say about corporate governance?
4. The shell-company red flags were in public registries **before** the blacklist. Why didn't anyone act sooner?

---

## 🌐 The website: 8 pages
| Page | What you can do |
|---|---|
| [Home](https://bkrashi.github.io/nvidia-saga/) | The case file: key numbers, who's who, chapter links |
| [Timeline](https://bkrashi.github.io/nvidia-saga/timeline.html) | Step through 31 events (← → keys or autoplay) and filter by storyline |
| [Network](https://bkrashi.github.io/nvidia-saga/network.html) | Click the ownership map; switch "today" and "before Oct 2023"; light up shared people, addresses, offshore owners |
| [Chip journey](https://bkrashi.github.io/nvidia-saga/journey.html) | Move one GPU from California to Taiwan to Malaysia, until the trail goes cold |
| [Play](https://bkrashi.github.io/nvidia-saga/play.html) | Game 1: fact or just a story? Game 2: spot the shell company on a real Sayari profile |
| [Playbook](https://bkrashi.github.io/nvidia-saga/playbook.html) | Supermicro, the Taiwan insider and Earthmade compared |
| [Sources](https://bkrashi.github.io/nvidia-saga/sources.html) | Method, caveats, every link |
| [**Present ▶**](https://bkrashi.github.io/nvidia-saga/present.html) | 13 full-screen slides. ← → to move, **N** for speaker notes, **F** for fullscreen |

**To present in class:** open Present mode, press F, and use the arrow keys. Some speaker notes suggest when to switch to a live demo (the network map, the chip journey or the games).

## 📁 Repo contents
| File | What's in it |
|---|---|
| `index.html`, `timeline.html`, `network.html`, `journey.html`, `play.html`, `playbook.html`, `sources.html`, `present.html`, `style.css` | The website (plain HTML; no build step) |
| [`research/sayari-findings.md`](research/sayari-findings.md) | Full Sayari results: entity IDs, registration numbers, officers, trade records |
| [`research/sources.md`](research/sources.md) | Every news and primary source, with links |
| [`research/method.md`](research/method.md) | How we used Sayari and Tavily, step by step |

*This is a student research project. All claims about individuals are allegations or reporting, cited in [`research/sources.md`](research/sources.md).*
