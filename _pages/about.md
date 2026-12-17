---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

Hi! I am **Sizhe Tang**, a third-year Ph.D. candidate at [The George Washington University](https://www.gwu.edu/), advised by Prof. [Tian Lan](https://www2.seas.gwu.edu/~tlan/).

My research focuses on **reinforcement learning**, **multi-agent systems**, and **self-evolving agents**, with an emphasis on tree-search and planning for multi-agent decision-making (the *Zero* series), computer-use agents, and multi-turn agent policy optimization.

You can find my publications on <a href='https://scholar.google.com/citations?user=XrAl4vgAAAAJ'>Google Scholar</a>.
<!-- 引用数徽章：等自动抓取工作流跑出 google-scholar-stats 分支后，把下面这行的注释去掉即可显示实时引用数：
<a href='https://scholar.google.com/citations?user=XrAl4vgAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>
-->


# 🔥 News
- *2026.12*: &nbsp;🎉 [**Beyond Next-Screen Prediction**](https://arxiv.org/abs/2610.24372) <span class="first-author">first author</span> accepted to **ICLR 2027**.
- *2026.12*: &nbsp;🎉 I will join <img class="org-logo org-logo-google" src="/images/logos/google.svg" alt="Google">**Google Cloud AI** as a Student Researcher (Jan – Apr 2027, Sunnyvale, CA).
- *2026.08*: &nbsp;🎉 I joined <img class="org-logo org-logo-amd" src="/images/logos/amd.svg?v=2" alt="AMD">**AMD GenAI** as a Research Intern.
- *2026.06*: &nbsp;🎉 [**Agent Alpha**](https://arxiv.org/abs/2602.02995) <span class="first-author">first author</span> accepted to **COLM 2026** (score: <span style="color:red">778</span>).
- *2026.05*: &nbsp;🎉 [**NonZero**](https://arxiv.org/abs/2605.00751) <span class="first-author">first author</span> accepted to **ICML 2026** (<span style="color:red">Spotlight</span>).
- *2026.05*: &nbsp;🎉 [**HFPS**](https://arxiv.org/abs/2602.06939) accepted to **ICML 2026**.
- *2026.04*: &nbsp;🎉 I will join <img class="org-logo org-logo-aws" src="/images/logos/aws.svg?v=2" alt="AWS">**Amazon AWS AI** as an Applied Scientist Intern (Summer 2026, Santa Clara, CA).
- *2026.03*: &nbsp;🎉 [**T-STAR**](https://arxiv.org/abs/2604.07165) accepted to **ACL 2026 Findings**.
- *2025.09*: &nbsp;🎉 [**MALinZero**](https://proceedings.neurips.cc/paper_files/paper/2025/hash/6cd8644fab1f7837acd8298f6360864c-Abstract-Conference.html) <span class="first-author">first author</span> accepted to **NeurIPS 2025**.
<!-- TODO: News 日期是按惯例估的，请按实际录用/起始时间调整 -->

# 📝 Selected Publications

<!-- 作者顺序已逐篇核对自 arXiv / NeurIPS 官方页面（含 citation_author 元数据），非推断。一句话描述可自行润色。 -->

<style>
.pub-card {
  border: 1px solid #e8e8e8;          /* 浅灰边框，避免视觉杂乱 */
  border-radius: 10px;
  padding: 10px 18px;
  margin-bottom: 14px;
  background: #ffffff;
}
.pub-card p { margin: 0.35em 0; }
.pub-desc { color: #666; font-size: 0.9em; }
.tag {
  display: inline-block;
  padding: 1px 11px;
  border-radius: 12px;
  font-size: 0.75em;
  font-weight: 600;
  letter-spacing: 0.3px;
  margin-right: 5px;
}
.tag-cua { background: #fdf3c0; color: #7a6500; }   /* 淡黄 · Computer-Use Agent */
.tag-pt  { background: #d6e9fb; color: #1d5390; }    /* 淡蓝 · Post-training */
.tag-rl  { background: #e9dcfb; color: #5a39a0; }    /* 淡紫 · RL */
.tag-ts  { background: #d6f3dd; color: #1d6b34; }    /* 淡绿 · Tree search */

.org-logo {               /* News 里公司名前的小 logo（SVG 已裁掉留白） */
  width: auto;
  margin-right: 0.3em;
}
.org-logo-amd { height: 0.9em;  vertical-align: -0.05em; }
.org-logo-aws { height: 1.18em; vertical-align: -0.44em; }
.org-logo-google { height: 1em; vertical-align: -0.14em; }

/* News 里的「一作」标记 */
.first-author {
  display: inline-block;
  padding: 0 7px;
  border-radius: 8px;
  font-size: 0.7em;
  font-weight: 600;
  background: #f2f2f2;
  color: #555;
  border: 1px solid #e4e4e4;
  vertical-align: 0.12em;
  white-space: nowrap;
}

/* 加宽正文列：清零 Susy gutter 外边距，两列宽度之和=99% 保证并排不掉行（仅大屏生效） */
@media (min-width: 1200px) {
  #main .sidebar { width: 13%; margin: 0; }
  #main .page    { width: 86%; margin: 0; padding-left: 1.25em; }
}
</style>

<div class="pub-card" markdown="1">

<span class="tag tag-cua">Computer-Use Agent</span>

**Sizhe Tang**, Hanhan Zhou, Jeffrey Svajlenko, Rashmi Gangadharaiah. [*Beyond Next-Screen Prediction: The Decision Value of GUI World Models*](https://arxiv.org/abs/2610.24372). **ICLR 2027**.

<span class="pub-desc">Measures the decision value of GUI world models and introduces Direct Action Ranking (DAR), which beats world-model lookahead on AndroidWorld.</span>
</div>

<div class="pub-card" markdown="1">

<span class="tag tag-rl">RL</span> <span class="tag tag-ts">Tree search</span>

**Sizhe Tang**, Zuyuan Zhang, Mahdi Imani, Tian Lan. [*NonZero: Interaction-Guided Exploration for Multi-Agent Monte Carlo Tree Search*](https://arxiv.org/abs/2605.00751). **ICML 2026** (<span style="color:red">Spotlight</span>).

<span class="pub-desc">An interaction-guided exploration rule that scales Monte Carlo Tree Search to multi-agent planning.</span>
</div>

<div class="pub-card" markdown="1">

<span class="tag tag-rl">RL</span> <span class="tag tag-ts">Tree search</span>

**Sizhe Tang**, Jiayu Chen, Tian Lan. [*MALinZero: Efficient Low-Dimensional Search for Mastering Complex Multi-Agent Planning*](https://proceedings.neurips.cc/paper_files/paper/2025/hash/6cd8644fab1f7837acd8298f6360864c-Abstract-Conference.html). **NeurIPS 2025**.

<span class="pub-desc">A low-dimensional linear-bandit (LinUCT) search that makes joint-action MCTS efficient for complex multi-agent planning.</span>
</div>

<div class="pub-card" markdown="1">

<span class="tag tag-cua">Computer-Use Agent</span> <span class="tag tag-ts">Tree search</span>

**Sizhe Tang**, Rongqian Chen, Tian Lan. [*Agent Alpha: Tree Search Unifying Generation, Exploration and Evaluation for Computer-Use Agents*](https://arxiv.org/abs/2602.02995). **COLM 2026**.

<span class="pub-desc">A tree-search framework unifying generation, exploration, and evaluation for computer-use agents.</span>
</div>

<div class="pub-card" markdown="1">

<span class="tag tag-rl">RL</span>

Zuyuan Zhang, **Sizhe Tang**, Tian Lan. [*Cochain Perspectives on Temporal-Difference Signals for Learning Beyond Markov Dynamics*](https://arxiv.org/abs/2602.06939). **ICML 2026**.

<span class="pub-desc">A cochain view of temporal-difference signals that extends RL to non-Markovian dynamics.</span>
</div>

<div class="pub-card" markdown="1">

<span class="tag tag-pt">Post-training</span>

Yu Li, **Sizhe Tang**, Tian Lan. [*Reason in Chains, Learn in Trees: Self-Rectification and Grafting for Multi-turn Agent Policy Optimization*](https://arxiv.org/abs/2604.07165). **ACL 2026 Findings**.

<span class="pub-desc">Multi-turn agent policy optimization that self-rectifies reasoning chains and grafts good branches via tree search.</span>
</div>

# 💼 Experience
- *2026.08 - Present*, Research Intern, **AMD GenAI**, San Jose, CA.
<!-- TODO: 可补充 AMD 地点和工作内容 -->
- *2026.05 - 2026.08*, Applied Scientist Intern, **Amazon AWS AI**, Santa Clara, CA.
  - Working on web and coding agents (LLM-based autonomous agents).
<!-- TODO: 把上面这行实习描述换成你真实做的工作 -->

# 📖 Educations
- *2024 - 2028 (expected)*, Ph.D. in Computer Engineering, The George Washington University, Washington, D.C.
<!-- TODO: 确认读博院系；如需展示本科经历，按同样格式再加一行 -->

<!-- 需要时可取消注释以下章节，并到 _data/navigation.yml 把对应导航项加回来：

# 🎖 Honors and Awards
- *Year*: Award / scholarship name.

# 💬 Invited Talks
- *Year*: Talk title, venue.
-->
