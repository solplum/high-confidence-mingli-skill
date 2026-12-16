<p align="center">
  <a href="./README.md">简体中文</a> · <strong>English</strong>
</p>

<div align="center">

# high-confidence-mingli-skill · Cross-System Chinese Astrology Companion

<img src="./assets/hero.jpg" alt="high-confidence-mingli-skill Classical Armillary Sphere" width="880" />

**Calculate BaZi, Ziwei Doushu, and Qizheng Siyu charts accurately first, verify every quote against audited classical texts, and translate patterns into calm, grounded everyday guidance.**

</div>

---

## Why Use This Instead of Generic AI Readings?

Asking a general chatbot to read a birth chart usually breaks in two ways: the math drifts off by hours or solar terms, and the model invents impressive-sounding "ancient quotes" from thin air.

This companion separates **exact computation** from **calm interpretation**:

- **Three independent traditions, cross-checked**: Computes **BaZi (Four Pillars)**, **Ziwei Doushu**, and **Qizheng Siyu** side by side—looking for where the three charts agree, where they diverge, and why.
- **Every classical quote is looked up verbatim**: Draws from 1,508 cleaned passages across *Qiongtong Baojian*, *Ziping Zhenquan*, *Ditansui*, *Ziwei Doushu Quanshu*, and *Zhangguo Xingzong*—never fabricated from memory.
- **Stoic, practical, zero fear-mongering**: Avoids fatalism and superstition. Turns symbolic patterns into clear reflections on timing, blind spots, and real-world trade-offs.
- **Private birth data stays strictly local**: Your charts and notes live outside the repository on your own machine.

---

## Try Saying

- *"Give me a full three-chart reading and walk through career timing over the next two years."*
- *"I'm considering changing industries in 2026—compare what all three charts highlight."*
- *"People online say this chart pattern is unlucky; check what the classical texts actually say."*
- *"Look up what Qiongtong Baojian says about Geng Metal born in the Si month."*

> **Related Projects:**
> - Companion Web App: **[fortune-observatory](https://github.com/solplum/fortune-observatory)**
> - Sister Skill (Classical Dream Interpretation): **[lzl-dream](https://github.com/solplum/lzl-dream)**
> - Cultural & reflective framework only—never a substitute for medical advice or independent real-world decisions.

---

<details>
<summary>Installation &amp; Technical Details (click to expand)</summary>

### Installation

```bash
git clone https://github.com/solplum/high-confidence-mingli-skill.git ~/.claude/skills/high-confidence-mingli-skill

# Optional Node.js setup for Ziwei Doushu engine (BaZi & Qizheng run on Python stdlib alone)
cd ~/.claude/skills/high-confidence-mingli-skill/scripts/pai_pan_ziwei && npm ci
```

### Key Scripts &amp; Verification

- **Chart Builder**: `scripts/build_chart.py` (apparent/mean solar time, IANA timezones, uncertainty-window enumeration)
- **Classical Lookup**: `scripts/mingli_query.py` (`stats`, `bazi-lookup`, `search`, `chart-lookup`)
- **Local User Store**: `~/.claude/fortune-telling/` (`%USERPROFILE%\.claude\fortune-telling\` on Windows)

```bash
python3 -B -m unittest discover -s scripts -p 'test_*.py' -v
python3 -B -m unittest discover -s tests -p 'test_*.py' -v
```

### License

[MIT License](./LICENSE) · Third-party corpus attributions in [THIRD_PARTY_LICENSES.md](./THIRD_PARTY_LICENSES.md).

</details>
