<p align="center">
  <strong>简体中文</strong> · <a href="./README.en.md">English</a>
</p>

<div align="center">

# high-confidence-mingli-skill · 三盘互参命理分析伴侣

<img src="./assets/hero.jpg" alt="high-confidence-mingli-skill 古典天文星象与浑天仪" width="880" />

**先由程序把八字、紫微斗数、七政四余三张盘面算准，再实实在在翻查历代古籍原典互相印证——用平和克制的语言，帮你把命盘读成能落地的现实参考。**

</div>

---

## 为什么值得信赖？

让普通 AI 直接聊命理，最常见的问题有两个：一是日子时辰一换就算错盘，二是张口就背出一串似是而非的“假古文”，甚至动辄吓唬人。

这个伴侣把“算准”和“讲透”拆开来做：

- **三盘互证，不靠单说**：同时排准**四柱八字**、**紫微斗数**和**七政四余**三套体系，先看各自说得通不通，再看三盘共同指向哪里、分歧在哪里，避免以偏概全。
- **引用的每句古文都查得到出处**：内置经过清洗校对的历代命理原典库（1,508 条实录，覆盖《穷通宝鉴》《子平真诠》《滴天髓阐微》《紫微斗数全书》《张果星宗》等），用到哪句就实查哪句，绝不凭印象编造。
- **克制、务实、不恐吓**：不搞神神秘秘的宿命论，也不吓唬人买转运物；把古人的话翻译成今天能听懂的节奏判断、性格盲区与现实选择建议。
- **你的出生信息只留在自己电脑上**：个人档案与历史复盘记录全存在本地专用目录，绝不跟着项目上传到网络。

---

## 你可以用来问什么？

- *“帮我排一下三盘做一次完整详批，重点看看未来两年的职业节奏”*
- *“2026 年我想换个城市和行业，三张盘各自怎么看利弊？”*
- *“网上常说某某格局很凶，帮我查查古书原话到底是不是这个意思”*
- *“用《穷通宝鉴》查一下‘庚金生在巳月’原典怎么讲”*

> **延伸阅读与搭配工具：**
> - 配套网页排盘平台：**[看运观测台 · fortune-observatory](https://github.com/solplum/fortune-observatory)**
> - 姊妹技能（纯传统占梦）：**[lzl-dream](https://github.com/solplum/lzl-dream)**
> - 传统命理属于文化与经验模型，不替代医疗建议，重大现实决策请结合客观事实独立判断。

---

<details>
<summary>安装方式与技术说明（点击展开）</summary>

### 安装

```bash
git clone https://github.com/solplum/high-confidence-mingli-skill.git ~/.claude/skills/high-confidence-mingli-skill

# 初始化紫微排盘引擎依赖（如本机无 Node.js，八字与七政仍可正常使用）
cd ~/.claude/skills/high-confidence-mingli-skill/scripts/pai_pan_ziwei && npm ci
```

### 核心组件与命令行

- **三盘精确排盘**：`scripts/build_chart.py`（八字 Meeus 节气、紫微 `iztro 2.6.1`、七政四余 `calibrated-v3` 恒星制 + 真太阳时/误差时间枚举）
- **原典实查工具**：`scripts/mingli_query.py`（支持 `stats` / `bazi-lookup` / `search` / `chart-lookup`）
- **本地档案隔离**：默认读写 `~/.claude/fortune-telling/`（Windows 为 `%USERPROFILE%\.claude\fortune-telling\`）

```bash
python3 -B -m unittest discover -s scripts -p 'test_*.py' -v
python3 -B -m unittest discover -s tests -p 'test_*.py' -v
```

### 许可协议

[MIT License](./LICENSE) · 第三方语料及依赖许可详见 [THIRD_PARTY_LICENSES.md](./THIRD_PARTY_LICENSES.md)。

</details>
