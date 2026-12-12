<div align="center">

```
╔═══════════════════════════════════════════════╗
║                                               ║
║        🛡️   PERSONAL THREAT MODEL   🛡️         ║
║                                               ║
║   Know what you protect. Know who's after it. ║
║   Know where your defenses are thin.          ║
║                                               ║
╚═══════════════════════════════════════════════╝
```

**A hands-on cybersecurity exercise: modelling the real risks to my own digital life, and building a 90-day plan to reduce them.**

📅 Written: 20 July 2026 &nbsp;·&nbsp; 🎯 Focus: Personal / Individual &nbsp;·&nbsp; 🧠 Frameworks: Threat Tiers · Kill Chain · Risk Matrix

</div>

---

## 📖 About

Most security advice is generic. A **threat model** asks sharper questions:

> **What am I protecting? Who realistically wants it? How would they get it? What stops them, and where does that fall short?**

This project applies that thinking to a real person: me. It is a complete walkthrough, from listing assets all the way to a dated, measurable action plan, using the same ideas professionals use for organisations.

---

## 🗂️ What's Inside

| # | Section | What it covers |
|:-:|---------|----------------|
| 1 | **Asset Inventory** | Everything worth protecting, ranked by how critical it is |
| 2 | **Threat Actor Profile** | Which kinds of attackers realistically apply, and which don't |
| 3 | **Attack Scenarios** | Three end-to-end attack stories mapped step by step |
| 4 | **Defense Maps** | A defense *and an honest gap* at every stage of every scenario |
| 5 | **Priority Matrix and 90-Day Plan** | What to fix first, why, and how I'll prove it worked |

---

## 🧭 The Method

```mermaid
flowchart LR
    A[1. Inventory<br/>assets] --> B[2. Profile<br/>threat actors]
    B --> C[3. Map attack<br/>scenarios]
    C --> D[4. Build<br/>defense maps]
    D --> E[5. Prioritize<br/>and plan]
    E --> F[6. Review<br/>and repeat]
    F -.-> A
```

---

## 1️⃣ Asset Inventory

Assets are sorted into three tiers so protection effort goes where it matters most.

| Tier | Meaning | Examples |
|------|---------|----------|
| 🔴 **Critical** | Losing it would hurt badly | Phone, laptop, money |
| 🟠 **Important** | Serious, but recoverable | Digital wallet account, national ID |
| 🟡 **Minor** | Annoying to lose | Social media, secondary accounts |

**🏆 Top three assets:** Phone · Laptop · Primary email

---

## 2️⃣ Threat Actor Profile

Not every attacker is a worry for every person. Each tier was checked honestly against my real situation.

| Tier | Actor | Applies to me? |
|:----:|-------|:--------------:|
| **A** | Opportunistic mass attackers | ✅ Yes |
| **B** | Opportunistic targeted criminals | ✅ Yes |
| **C** | Targeted criminals | ❌ No |
| **D** | Investigative or activist actors | ❌ No |
| **E** | State actors | ❌ No |

> **Conclusion:** My realistic threats are **Tier A and B**: mass phishing and scam campaigns, including ones aimed at students searching for scholarships and opportunities. Defending against nation-state attackers would waste effort I need elsewhere.

---

## 3️⃣ Attack Scenarios

Each scenario follows an attacker through the **7 stages of the cyber kill chain**:

```mermaid
flowchart LR
    S1[1<br/>Recon] --> S2[2<br/>Weaponize] --> S3[3<br/>Deliver] --> S4[4<br/>Exploit] --> S5[5<br/>Install] --> S6[6<br/>Command<br/>and Control] --> S7[7<br/>Actions on<br/>Objectives]
```

| Scenario | Target asset | Attacker | The story in one line |
|:--------:|:------------:|:--------:|-----------------------|
| **1** | 📱 Phone | Tier B | A phishing link on messaging apps leads to a stolen session, then impersonation and financial harm |
| **2** | 💻 Laptop | Tier A | A malicious link leads to hidden persistence, then lost or corrupted files and projects |
| **3** | 📧 Email | Tier A | A fake "verify your account" message leads to a hijacked mailbox that is then used to phish others |

---

## 4️⃣ Defense Maps

For **every stage** of **every scenario**, the model records two things:

| | |
|---|---|
| 🛡️ **Defense** | What I do to stop or slow the attacker |
| 🕳️ **Gap** | Where that defense honestly falls short |

> Listing the gaps is the point. A defense you never question is a defense you only *think* works.

**Recurring themes found across the scenarios:**

- 🎣 Well-made phishing pages and emails can look identical to the real thing
- 🔑 Some login protections can still be bypassed or outlived by stolen tokens
- ⏱️ There is always a delay between a compromise and noticing it
- 💾 Backups only help if they were made *before* the damage
- 🌐 Some public information can't be taken back once it's out

---

## 5️⃣ Priority Matrix

Risks were ranked by **likelihood** against my real threat profile and **impact** against my top assets.

|  | **High Likelihood** | **Low Likelihood** |
|:--|:--|:--|
| **High Impact** | 🔥 **DO FIRST**<br/>Phishing that impersonates trusted services or contacts | 📅 **Plan for later**<br/>Token persistence and SMS-based 2FA bypass |
| **Low Impact** | ⚡ **Quick fix**<br/>Easy-to-miss mail forwarding rules | 💤 **Defer**<br/>Nothing placed here, so effort isn't wasted |

**Why this ordering?** The "do first" risks are the most common Tier A and B tricks and lead straight to a top asset. The "plan for later" risks would be worse if they happened, but they need more sophistication or a prior compromise.

---

## 📆 The 90-Day Plan

**Three actions, not a wish list.** Each has a deadline and a way to prove it was done.

| # | Action | Deadline | Proof of success | Status |
|:-:|--------|:--------:|------------------|:------:|
| 1 | Move email two-step verification to an authenticator app and drop SMS as the main method | 4 Aug 2026 | Screenshot of security settings showing the authenticator as primary | ⬜ |
| 2 | Audit mail forwarding rules, filters and third-party app access; revoke anything unfamiliar | 20 Aug 2026 | Written list of every rule and connected app, with unknown ones revoked | ⬜ |
| 3 | Turn on messaging-app two-step verification and build a "pause and verify before clicking" habit | 4 Sep 2026 | Screenshot of the setting, plus a log of the next 5 unexpected links I verified | ⬜ |

🔁 **Review date:** 19 October 2026. Re-read the model, check off what's done, and update it.

---

## 🧰 Skills Demonstrated

| Area | What this project shows |
|------|-------------------------|
| 🎯 **Risk assessment** | Ranking assets and threats by real likelihood and impact |
| 🕵️ **Threat modelling** | Profiling attackers and mapping kill-chain scenarios |
| 🛡️ **Defense in depth** | Layered defenses, with honest gap analysis |
| 📊 **Prioritization** | Choosing what to fix first and justifying why |
| 📝 **Security communication** | Turning technical risk into a clear, measurable plan |

---

## 📚 Concepts Referenced

<details>
<summary><b>🔗 Cyber Kill Chain</b></summary>

<br>

A model describing the stages of an attack, from reconnaissance to achieving the attacker's goal. Breaking an attack at *any* stage stops it, which is why the defense maps cover every one.

</details>

<details>
<summary><b>🎭 Threat actor tiers</b></summary>

<br>

A way to sort attackers by skill, resources and motivation, from mass opportunistic scammers to state-level groups. It keeps defenses realistic.

</details>

<details>
<summary><b>📊 Likelihood / impact matrix</b></summary>

<br>

A simple grid for deciding what to tackle first: high-likelihood, high-impact risks come before everything else.

</details>

---

## ⚠️ Note

This is a personal learning exercise based on my own situation. Your assets, threats and priorities will differ, so build your own model rather than copying mine.

---

<div align="center">

**Built by [@70174381-web](https://github.com/70174381-web)**

📧 [vendelduver17@gmail.com](mailto:vendelduver17@gmail.com)

⭐ *If this helped you think about your own security, star the repo!* ⭐

</div>
