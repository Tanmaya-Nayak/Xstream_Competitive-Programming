# Xstream_CF — Codeforces Practice for Quant Developers

**Goal:** Master competitive programming algorithms relevant to Quant Developer interviews at Jane Street, Citadel, HRT, Two Sigma.

---

## 🎯 Why This Repo?

Quant interviews test **algorithmic thinking under time pressure** — exactly what Codeforces trains. This repo structures practice around **quant-relevant topics** (binary search, sliding window, monotonic stack, segment tree, DP, graphs) organized by contest type and rating.

---

## 📁 Structure

```
codeforces/
├── div2/           # Division 2 contests (A–C priority)
├── div3/           # Division 3 contests (A–E)
├── educational/    # Educational rounds (standard algorithms)
├── practice/       # Practice problems by rating (800–3500)
└── virtual/        # Virtual contest attempts
```

---

## 🎯 Practice Strategy

| Priority | Focus | Target | Quant Relevance |
|----------|-------|--------|-----------------|
| **High** | Div 2 A–C, Div 3 A–E | Solve in 15–20 min | Speed, implementation accuracy |
| **Medium** | Educational rounds | Standard algorithms | Standard library mastery |
| **Low** | Div 2 D+ | Advanced techniques | Advanced data structures |

---

## 📋 Practice Rules

| Rule | Reason |
|------|--------|
| **Timebox:** 45 min max/problem | Builds interview speed |
| **No editorial first:** Struggle 20 min | Builds problem-solving muscle |
| **Rewrite next day:** From memory | Reinforces patterns |
| **Log in `tracking.md`:** Rating, time, topic, mistakes | Tracks progress, identifies gaps |

---

## 🧠 Topics Mastered (Quant Interview Mapping)

| CF Topic | Quant Interview Relevance |
|----------|---------------------------|
| **Binary Search / Two Pointers** | Search, optimization, calibration |
| **Sliding Window / Two Pointers** | Streaming analytics, time series windows |
| **Prefix Sum / Difference Array** | Cumulative P&L, rolling metrics |
| **Monotonic Stack/Queue** | Next greater element, max sliding window, orderbook depth |
| **Binary Search on Answer** | Capacity planning, risk limits, optimization |
| **Graph (BFS/DFS, Dijkstra)** | Dependency resolution, smart order routing |
| **DP (Knapsack, LIS, Grid)** | Portfolio optimization, strategy backtesting |
| **Segment Tree / BIT / Fenwick** | Range queries, orderbook snapshots, risk aggregation |
| **Heap / Priority Queue** | Top-k signals, order matching, scheduling |

---

## 📊 Tracking Template (`tracking.md`)

```markdown
| Date | Contest/Problem | Rating | Topic | Time | Status | Notes |
|------|-----------------|--------|-------|------|--------|-------|
| 2024-01-15 | 1800C | 1800 | Binary Search on Answer | 25m | ✅ | Missed edge case |
| 2024-01-16 | 1900B | 1900 | Segment Tree | 35m | ❌ | TLE → optimize build |
```

---

## 🛠️ Git Workflow

```bash
# After solving:
cd ~/Learn_Coding/Xstream_CF
git add .
git commit -m "CF: 1800C - Binary Search on Answer - <topic>"
git push
```

**Commit Format:** `CF: <problem_id> - <topic> - <contest_type>`

---

## 🔗 Remote

**Repository:** `git@github.com:Tanmaya-Nayak/Xstream_Competitive-Programming.git`

**URL:** https://github.com/Tanmaya-Nayak/Xstream_Competitive-Programming

---

## 🎯 Target Rating Progression

| Phase | Target | Focus |
|-------|--------|-------|
| **Month 1** | 1400–1600 | Div 2 A–B, Div 3 A–D, Educational |
| **Month 2** | 1700–1900 | Div 2 A–C, Educational, 1600–1800 practice |
| **Month 3** | 2000+ | Div 2 A–C consistent, 1900+ practice |

---

**Consistency > Intensity.** 1 problem daily > 10 problems weekly.
