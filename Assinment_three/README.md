# Assignment #3 — Network, Action & Location Analytics (20%)

**Goal:** Find out *who* holds NorthStar Coffee's online community together, *what* the v5.0 app update cost, and *where* the brand is leaving sales on the table. Then score the risks of using this data.

**Covers:** LO-7 to LO-9 (Sessions 8, 9, 10 and 12). **Due:** December 2, 2026 (Week 12). Discussion in class (mandatory).

---

## The scenario

You know NorthStar Coffee from Assignments 1 and 2. In Assignment 2 you found that customers started complaining about the app after the **v5.0 update on August 18**. Leadership now has three questions:

> 1. **Who** should we sponsor as a community ambassador?
> 2. **How much** did the v5.0 update actually cost us, and why?
> 3. **Where** in Canada are we under-performing, and what would fix it?

As before, **some things in this data nobody has told you about.** Finding them is part of the job.

### Your data

| File | Contents |
|---|---|
| `comments.csv` | Instagram comments on NorthStar's posts, Jun–Sep 2026: `comment_id, post_id, post_date, post_caption, user, user_city, commented_at`. `user_city` is self-reported and often blank. |
| `app_sessions.csv` | one row per mobile-app session: `session_id, started_at, province, os, app_version, viewed_product, added_to_cart, began_checkout, purchased, crashed, order_value` (flags are 0/1; `order_value` is blank when there was no purchase) |
| `search_volume.csv` | weekly search counts by province for two terms: `northstar coffee` and `café northstar` |
| `provinces.csv` | approximate population by province (rounded, for this assignment) |

---

## What to submit

- **Report as a Markdown file (`.md`)**, not PDF or Word. About 3–5 pages long, with figures — **and the Key Findings Table below, filled in.** Save your figures as image files in your repo and check that every one shows on GitHub.
- **Jupyter Notebook** (`A3_<lastname_firstname>.ipynb`) that runs top to bottom with fixed random seeds.
- **Push everything to your GitHub repo.** Pushing is part of the assignment. Your work must be up to date on the `main` branch before the deadline: that is the version that is marked.
- **Late work:** 5 marks off for the first day late, and 25% off after that.
- **Use of AI:** AI can be used for research and as an assistant only, not to do the work. You must be able to explain every step in the discussion.

---

## Key Findings Table — required, put this in your report

Fill every cell. This is checked first. Rows 1–4 depend on your edge-weight threshold: **state the threshold you used**.

| # | Finding | Your answer |
|---|---|---|
| 1 | Co-commenter network: nodes / edges / density / components (and your weight threshold) | |
| 2 | Number of communities, and what each one is about | |
| 3 | Account with the highest **degree** / account with the highest **betweenness** (excluding the brand) | |
| 4 | Largest component's share of nodes before / after removing the top-betweenness account | |
| 5 | Purchases per checkout: v4.9.2 vs v5.0.0, and Android vs iOS on v5.0.0 | |
| 6 | Estimated lost orders and revenue caused by v5.0.0 — and the baseline you compared against | |
| 7 | Province with the most sessions (raw) / most sessions per 100,000 residents | |
| 8 | The province that **under-converts**: which funnel step, its rate vs the rest, and the search evidence for why | |
| 9 | Your highest-scoring risk, its score, and its mitigation | |

---

## Suggested Report Structure

1. **Introduction** – The three questions and your data.
2. **Who: the community network** – Construction, centrality, communities, ambassador choice.
3. **What it cost: the app funnel** – Funnel by version and OS, lost orders and revenue.
4. **Where: location and search** – Raw vs per-capita, the under-converting province.
5. **Risks** – The risk register and the top mitigation.
6. **Recommendations** – One per question, each with a number.

---

## Tasks

### 1) Who holds the community together? — Network Analytics (Session 8)

The comments form a **two-mode network** (users × posts). Session 8 calls this an *implicit* network: it does not exist until you build it.

- **Project it to a one-mode co-commenter network**: two users are linked if they commented on the same post, and the edge **weight** is the number of posts they share. (`networkx.algorithms.bipartite.weighted_projected_graph` does the projection.)
- **Decide two things and justify them with a number:** (a) what to do with the brand's own account, and (b) the **minimum edge weight** to keep. Show how nodes, edges and density change for weight ≥ 1, 2 and 3.
- Report nodes, edges, density, components, and the **diameter** of the largest component.
- Find the top 5 accounts by **degree** and by **betweenness centrality**. Are they the same people? Explain the difference in plain words.
- **Remove the top-betweenness account** and recompute the largest component. Do the same for the top-degree account. What does this tell you?
- Detect **communities** (Louvain or greedy modularity) and report the modularity. Describe each community using the post captions and `user_city`.
- **Recommendation:** which account should NorthStar sponsor as a national ambassador, and why that one rather than the most-connected account?

### 2) What did the v5.0 update cost? — Action & App Analytics (Sessions 9–10)

Each session is a small **clickstream** (Session 9): open → view product → add to cart → checkout → purchase.

- Build the **funnel** (step-to-step conversion rates) for each `app_version`. Where does v5.0.0 break?
- Now split the funnel by **`os`**. Session 10 asks: *"Which application version leads to more sales?"* — answer it per platform. What does the overall number hide?
- Plot **purchases per checkout by day**, one line per OS, and mark Aug 18 (v5.0.0) and Sep 8 (v5.0.1).
- **Estimate the lost orders and revenue.** You need a **baseline**: what the broken sessions *would* have converted at. Pick one (e.g., the same OS on the previous version, or the other OS in the same weeks), justify it, and say what it assumes. If you have time, compare two baselines.

### 3) Where are we under-performing? — Location & Search Analytics (Sessions 9–10)

- Count sessions and purchases by province, then **per 100,000 residents** using `provinces.csv`. Show both and explain why the ranking changes.
- Compare the funnel across provinces. **Find the province that under-converts** at one step.
- Turn `search_volume.csv` into **searches per 100,000 residents, by term**, and use it to explain *why*: is the interest missing, or is something stopping people who are interested?
- **Recommendation:** what should NorthStar change, and how many extra orders a month could it be worth? State your assumption.

### 4) What could go wrong? — Risk Management (Session 12)

Apply the **identify → assess → mitigate → evaluate** loop from Session 12 to *this assignment's data and findings*.

- **Identify** three risks: at least one **privacy** risk (e.g., location data, or analyzing named Instagram commenters) and one **business/technical** risk.
- **Assess** each with probability (1–5) × impact (1–5). Show the table.
- **Mitigate** the top risk with one concrete step, and say how you would **evaluate** whether the step worked.
- Session 12 lists when it is acceptable to access social media data. Does your Task 1 analysis meet that test? One paragraph.

### Bonus — Girvan–Newman (optional, no marks)

Run **Girvan–Newman** on a small core of the network (e.g., the largest component at weight ≥ 3). Compare its first split with your Task 1 communities, and explain why Girvan–Newman is impractical on the full network.

---

## Justify your choices

Four choices in this assignment change your numbers: **the brand account, the edge-weight threshold, the community algorithm, and the lost-orders baseline.** For each one, state what you chose, what you rejected, and **one number showing how much it mattered**. A statement with a number is worth roughly double one without.

---

## Marking (20% of course)

- Task 1 — Network analytics – **25%**
- Task 2 — App funnel and lost revenue – **20%**
- Task 3 — Location and search – **10%**
- Task 4 — Risk management – **5%**
- Justification of your choices – **10%**
- Report quality – **5%**
- Presentation & discussion – **25%**
- Bonus: Girvan–Newman – optional, no marks

**The Key Findings Table is checked first.** Correct numbers you cannot explain in the presentation score less than wrong numbers you can reason about.

---

## Presentation & discussion (25%)

The discussion is **mandatory** and takes about 5 minutes. **No slides needed** — talk through your report and answer questions. Questions can be about any part of your work. Some examples:

- What happens to your network if you keep the brand's account in it? Why?
- Why is your ambassador a better choice than the most-connected account?
- How badly did v5.0.0 break the app? Show me the number that tells you.
- What does your lost-revenue baseline assume? What if it is wrong?
- Your under-converting province: is the interest missing, or is something else going wrong? How do you know?

---

## Getting started

- Use the **starter notebook**: `Assignment3_Starter.ipynb`. Keep all four CSV files in the same folder.
- `pip install pandas matplotlib networkx` (networkx 2.8 or newer has `louvain_communities`).
- Betweenness on the weight ≥ 1 network takes a few seconds. If it is slow, threshold first.
- Keep plots simple and readable. Label axes.
