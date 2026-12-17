---
layout: verified_genplan
title: "How to Solve Entire Planning Domains: Provably Complete Generalized Planning with LLMs"
description: "We use LLMs to generate generalized plans for PDDL domains together with Lean proofs that they solve every valid instance. Proofs were obtained for all 17 benchmark domains we tested."
keywords: "generalized planning, PDDL, Lean, formal verification, theorem proving, large language models, LLM"
authors:
- name: Katharina Stein
  homepage: https://kastein.github.io/
  affiliation: 1
- name: Chaahat Jain
  homepage: https://fai.cs.uni-saarland.de/jain/
  affiliation: 1
- name: Daniel Fišer
  homepage: https://www.danfis.cz/
  affiliation: 2
- name: Jörg Hoffmann
  homepage: https://fai.cs.uni-saarland.de/hoffmann/
  affiliation: "1,3"
- name: Alexander Koller
  homepage: https://www.coli.uni-saarland.de/~koller/
  affiliation: 1
affiliations:
- id: 1
  name: Saarland Informatics Campus, Saarland University
- id: 2
  name: Aalborg University, Denmark
- id: 3
  name: German Research Center for Artificial Intelligence (DFKI)
paper: static/papers/provably_complete_generalized_planning.pdf
#code: https://github.com/coli-saar/genplan_lean
materials: "#lean"   # placeholder: hides the "Proof files" button; replace with a URL to show it

# Per-domain results from the paper (Tables 1, 11 and 12), mean over 3 runs.
#   calls / time            LLM calls and minutes for the full pipeline (original domain names)
#   calls_anon / time_anon  the same for the anonymized domains
#   test, lama_solved       number of test instances, and how many LAMA solved (the verified plans solve all)
#   gp_time / lama_time     mean complete time in seconds (PDDL in, plan out) on instances both solve
#   time_ratio, len_ratio   geometric mean of per-instance ratios (verified plan / LAMA)
# To link the Lean file of a domain, add a line like
#   proof: static/materials/verifiedgenplan/lean-proofs/spanner/solve_complete.lean
# A "Lean file" column appears in the results table as soon as one domain has a proof link.
domains:
- name: Beluga*
  calls: 93
  time: 105
  calls_anon: 109
  time_anon: 121
- name: Blocksworld
  calls: 50
  time: 41
  calls_anon: 55
  time_anon: 54
  test: 191
  lama_solved: 191
  gp_time: 0.067
  lama_time: 0.160
  time_ratio: 0.42
  len_ratio: 0.87
- name: Delivery
  calls: 18
  time: 11
  calls_anon: 20
  time_anon: 11
  test: 30
  lama_solved: 30
  gp_time: 0.076
  lama_time: 0.290
  time_ratio: 0.26
  len_ratio: 0.84
- name: Ferry
  calls: 25
  time: 20
  calls_anon: 25
  time_anon: 23
  test: 275
  lama_solved: 275
  gp_time: 0.158
  lama_time: 0.465
  time_ratio: 0.38
  len_ratio: 0.95
- name: Goldminer
  calls: 52
  time: 45
  calls_anon: 56
  time_anon: 59
  test: 115
  lama_solved: 114
  gp_time: 0.083
  lama_time: 0.149
  time_ratio: 0.56
  len_ratio: 0.97
- name: Gripper
  calls: 19
  time: 20
  calls_anon: 19
  time_anon: 17
  test: 53
  lama_solved: 53
  gp_time: 0.030
  lama_time: 0.442
  time_ratio: 0.08
  len_ratio: 0.98
- name: Grippers
  calls: 16
  time: 24
  calls_anon: 17
  time_anon: 27
  test: 131
  lama_solved: 131
  gp_time: 0.032
  lama_time: 2.858
  time_ratio: 0.04
  len_ratio: 1.04
- name: Heavy
  calls: 17
  time: 23
  calls_anon: 17
  time_anon: 25
  test: 34
  lama_solved: 34
  gp_time: 2.390
  lama_time: 2.373
  time_ratio: 0.74
  len_ratio: 1.00
- name: Hiking
  calls: 35
  time: 31
  calls_anon: 36
  time_anon: 36
  test: 28
  lama_solved: 28
  gp_time: 0.146
  lama_time: 0.151
  time_ratio: 0.94
  len_ratio: 1.94
- name: Logistics
  calls: 45
  time: 59
  calls_anon: 45
  time_anon: 63
  test: 147
  lama_solved: 147
  gp_time: 0.085
  lama_time: 0.437
  time_ratio: 0.33
  len_ratio: 1.20
- name: Miconic
  calls: 31
  time: 37
  calls_anon: 35
  time_anon: 38
  test: 34
  lama_solved: 34
  gp_time: 0.121
  lama_time: 0.191
  time_ratio: 0.61
  len_ratio: 0.90
- name: Minigrid
  calls: 51
  time: 52
  calls_anon: 47
  time_anon: 47
  test: 74
  lama_solved: 74
  gp_time: 0.091
  lama_time: 0.163
  time_ratio: 0.56
  len_ratio: 2.80
- name: Rovers
  calls: 73
  time: 61
  calls_anon: 77
  time_anon: 71
  test: 90
  lama_solved: 69
  gp_time: 5.215
  lama_time: 99.978
  time_ratio: 0.19
  len_ratio: 8.78
- name: Satellite
  calls: 29
  time: 25
  calls_anon: 30
  time_anon: 24
  test: 90
  lama_solved: 89
  gp_time: 0.539
  lama_time: 35.010
  time_ratio: 0.11
  len_ratio: 2.72
- name: Spanner
  calls: 45
  time: 47
  calls_anon: 51
  time_anon: 49
  test: 34
  lama_solved: 19
  gp_time: 0.073
  lama_time: 394.589
  time_ratio: "<0.01"
  len_ratio: 1.03
- name: Transport
  calls: 65
  time: 51
  calls_anon: 70
  time_anon: 48
  test: 90
  lama_solved: 66
  gp_time: 0.539
  lama_time: 38.562
  time_ratio: 0.07
  len_ratio: 5.58
- name: Visitall
  calls: 57
  time: 49
  calls_anon: 30
  time_anon: 21
  test: 193
  lama_solved: 193
  gp_time: 0.074
  lama_time: 0.144
  time_ratio: 0.50
  len_ratio: 1.52
---

{% assign has_proofs = false %}{% for d in page.domains %}{% if d.proof and d.proof != "" %}{% assign has_proofs = true %}{% endif %}{% endfor %}

<div class="vg-assets">
<style>
@import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;600&display=swap');

/* ---------- Tokens ---------- */
.vgp-page {
  --vg-ink: #10243e;
  --vg-text: #273747;
  --vg-muted: #5a6776;
  --vg-line: #dce3e8;
  --vg-paper: #f6f8f5;
  --vg-proof: #0e8f6b;
  --vg-proof-bright: #36c793;
  --vg-proof-wash: #e3f5ed;
  --vg-proof-ink: #0a6a50;
  --vg-llm: #7a4f00;
  --vg-llm-mark: #e0a12a;
  --vg-llm-wash: #fff2d6;
  --vg-fixed: #3d5470;
  --vg-fixed-wash: #e7edf4;
  --vg-lama: #257de0;
  --vg-mono: "JetBrains Mono", ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
}

/* ---------- Overrides of the shared layout ---------- */
/* The layout always shows a "Proof files" button linking to page.materials.
   While materials is "#lean" (no proof files published yet), hide it.
   Set materials to the URL of the proof files and the button reappears. */
.vgp-actions a[href="#lean"] { display: none !important; }
.vgp-hero .publication-title {
  max-width: 940px;
  font-size: clamp(2rem, 4.3vw, 3.35rem);
  line-height: 1.12;
  text-wrap: balance;
}
.vgp-page main strong { color: inherit; }
.vgp-page main :not(pre) > code {
  padding: 0.08em 0.35em;
  border-radius: 4px;
  background: #edf1f3;
  color: var(--vg-ink);
  font-family: var(--vg-mono);
  font-size: 0.85em;
  font-weight: 400;
}
.vgp-page main :not(pre) > code { -webkit-box-decoration-break: clone; box-decoration-break: clone; }
.vgp-section-dark :not(pre) > code,
.vg-gloss :not(pre) > code,
.vg-panel :not(pre) > code { background: rgba(255,255,255,0.1) !important; color: #e8f0f5 !important; }
.vgp-page main section[id] { scroll-margin-top: 4.25rem; }
.vgp-page main a:focus-visible,
.vgp-page main button:focus-visible,
.vgp-page main summary:focus-visible,
.vgp-page main [tabindex]:focus-visible {
  outline: 2px solid var(--vg-proof);
  outline-offset: 2px;
  border-radius: 4px;
}
.vgp-page main h2 { font-weight: 500; }
.vgp-page main h3 { font-weight: 600; }
.vg-prose { max-width: 68ch; }
.vg-prose p + p { margin-top: 0.9rem; }
.vg-h2 { margin-bottom: 1.1rem !important; }
.vg-sub { margin: -0.4rem 0 1.6rem; color: var(--vg-muted); font-size: 1.08rem; max-width: 68ch; }
.vgp-section-dark .vg-sub { color: #aebfcc; }

/* ---------- Teaser card ---------- */
.vg-card {
  padding: 2.6rem 2.8rem 2rem;
  border: 1px solid rgba(16, 36, 62, 0.08);
  border-radius: 20px;
  background: #fff;
  box-shadow: 0 24px 60px rgba(16, 36, 62, 0.12);
}
.vg-lead {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0 2.4rem;
  align-items: start;
}
.vg-lead h2 {
  grid-column: 1 / -1;
  margin-bottom: 0.9rem !important;
}
.vg-lead p { margin: 0; }

/* Spanner demo */
.vg-demo {
  margin-top: 2rem;
  padding-top: 1.6rem;
  border-top: 1px solid var(--vg-line);
}
.vg-demo-head { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 0.5rem 1rem; }
.vg-demo-head h3 { font-size: 1.05rem !important; margin: 0 !important; }
.vg-demo-summary { margin: 0.35rem 0 0; color: var(--vg-muted); font-size: 0.9rem; }
.vg-demo svg { display: block; width: 100%; height: auto; margin: 0.8rem 0 0.6rem; overflow: visible; }
.vg-demo-bottom { display: grid; grid-template-columns: minmax(0, 1fr) 360px; gap: 1.8rem; align-items: start; }
.vg-demo-controls { display: flex; flex-wrap: wrap; align-items: center; gap: 0.6rem; }
.vg-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  height: 2.3rem;
  padding: 0 1rem;
  border: 1px solid var(--vg-ink);
  border-radius: 999px;
  background: var(--vg-ink);
  color: #fff;
  font: 600 0.92rem 'Noto Sans', sans-serif;
  cursor: pointer;
}
.vg-btn:hover { background: #1c3a5e; }
.vg-btn[disabled] { opacity: 0.45; cursor: default; }
.vg-btn-ghost { background: #fff; color: var(--vg-ink); border-color: #b9c4ce; }
#vg-run { min-width: 8.6rem; justify-content: center; }
.vg-btn-ghost:hover { background: #f1f4f6; }
.vg-demo-status { min-height: 1.6em; margin: 0.7rem 0 0; color: var(--vg-text); font-size: 0.95rem; }
.vg-demo-info { display: grid; grid-template-columns: max-content 1fr; gap: 0.35rem 0.9rem; margin: 0.9rem 0 0; font-size: 0.9rem; line-height: 1.5; }
.vg-demo-info dt { color: var(--vg-ink); font-weight: 700; }
.vg-demo-info dd { margin: 0; color: var(--vg-text); }
.vg-log-wrap h4 { margin: 0 0 0.45rem; padding: 0 !important; color: var(--vg-muted); font: 600 0.82rem 'Noto Sans', sans-serif; }
.vg-log {
  position: relative;
  height: 196px;
  margin: 0;
  padding: 0.7rem 0.75rem 0.7rem 2.3rem;
  overflow-y: auto;
  border-radius: 10px;
  background: #0c1c30;
  color: #9fb3c3;
  font: 0.72rem/1.75 var(--vg-mono);
  list-style: decimal;
}
.vg-log li { padding-left: 0.2rem; white-space: nowrap; }
.vg-log li::marker { color: #5f7488; }
.vg-log li.is-done { color: #dce8ef; }
.vg-log li.is-now { color: #8ff0c6; }
.vg-log-empty { color: #6f8597; list-style: none; margin-left: -1.5rem; }

/* SVG parts of the demo */
.vg-svg-label { fill: var(--vg-muted); font: 500 13px 'Noto Sans', sans-serif; text-anchor: middle; }
.vg-svg-label.is-end { fill: var(--vg-ink); font-weight: 700; }
.vg-ground { fill: #f2f6f4; }
.vg-road { stroke: #d5dde3; stroke-width: 8; stroke-linecap: round; fill: none; }
.vg-trail { stroke: var(--vg-proof-bright); stroke-width: 8; stroke-linecap: round; fill: none; stroke-dasharray: var(--len) var(--len); stroke-dashoffset: var(--len); transition: stroke-dashoffset 0.42s cubic-bezier(.4,0,.2,1); }
.vg-trail.is-walked { stroke-dashoffset: 0; }
.vg-chev { stroke: #fff; stroke-width: 1.8; fill: none; stroke-linecap: round; stroke-linejoin: round; }
.vg-loc circle.ring { fill: #fff; stroke: #b3c1cc; stroke-width: 2.5; transition: stroke 0.3s ease; }
.vg-loc circle.dot { fill: #b3c1cc; transition: fill 0.3s ease; }
.vg-loc.is-visited circle.ring { stroke: var(--vg-proof); }
.vg-loc.is-visited circle.dot { fill: var(--vg-proof); }
.vg-shadow { fill: #dfe7ec; }
.vg-wrench path { stroke: #3d5470; stroke-width: 2.6; fill: #fff; stroke-linecap: round; stroke-linejoin: round; }
.vg-spanner { transition: opacity 0.3s ease; }
.vg-spanner.is-taken { opacity: 0; }
.vg-board { fill: #fff; stroke: #cdd7de; stroke-width: 1.5; }
.vg-nut polygon { fill: #e8b65a; stroke: #8a5a12; stroke-width: 1.8; stroke-linejoin: round; transition: fill 0.3s ease, stroke 0.3s ease; }
.vg-nut circle { fill: #fff; stroke: #8a5a12; stroke-width: 1.4; transition: stroke 0.3s ease; }
.vg-nut.is-tight polygon { fill: var(--vg-proof); stroke: var(--vg-proof-ink); }
.vg-nut.is-tight circle { stroke: var(--vg-proof-ink); }
.vg-man { transition: transform 0.42s cubic-bezier(.4,0,.2,1); }
.vg-leg, .vg-arm { transform-box: fill-box; transform-origin: 50% 0; }
.vg-man.is-walking .vg-leg-l, .vg-man.is-walking .vg-arm-r { animation: vg-swing 0.42s ease-in-out; }
.vg-man.is-walking .vg-leg-r, .vg-man.is-walking .vg-arm-l { animation: vg-swing-b 0.42s ease-in-out; }
@keyframes vg-swing { 0%, 100% { transform: rotate(0deg); } 25% { transform: rotate(16deg); } 75% { transform: rotate(-16deg); } }
@keyframes vg-swing-b { 0%, 100% { transform: rotate(0deg); } 25% { transform: rotate(-16deg); } 75% { transform: rotate(16deg); } }
.vg-bubble { fill: #fff; stroke: #cdd7de; stroke-width: 1.5; }
.vg-tray-wrench path { stroke: #3d5470; stroke-width: 3; fill: #fff; stroke-linecap: round; stroke-linejoin: round; }
.vg-tray-wrench.is-used { opacity: 0.25; }
.vg-goal-mark { opacity: 0; transition: opacity 0.4s ease; }
.vg-goal-mark.is-on { opacity: 1; }

/* Logistics scene */
.vg-route { stroke: #c3cfd8; stroke-width: 2; stroke-dasharray: 4 6; stroke-linecap: round; }
.vg-route-dot { fill: #c3cfd8; }
.vg-veh, .vg-pkg { transition: transform 0.5s cubic-bezier(.4,0,.2,1); }
.vg-pkg text { fill: #fff; font: 700 9.5px 'Noto Sans', sans-serif; }
.vg-tag rect { fill: #fff; stroke: var(--c); stroke-width: 1.6; stroke-dasharray: 3 2.5; transition: fill 0.3s ease; }
.vg-tag text { fill: var(--vg-ink); font: 700 10px 'Noto Sans', sans-serif; }
.vg-tag.is-done rect { fill: var(--c); stroke-dasharray: none; }
.vg-tag.is-done text { fill: #fff; }

/* ---------- Section nav ---------- */
.vg-nav {
  position: sticky;
  top: 0;
  z-index: 30;
  border-top: 1px solid var(--vg-line);
  border-bottom: 1px solid var(--vg-line);
  background: rgba(246, 248, 245, 0.94);
  -webkit-backdrop-filter: blur(8px);
  backdrop-filter: blur(8px);
}
.vg-nav ul {
  display: flex;
  gap: 1.75rem;
  margin: 0 auto;
  padding: 0.75rem 0;
  overflow-x: auto;
  list-style: none;
  scrollbar-width: none;
}
.vg-nav a {
  color: var(--vg-muted);
  font: 600 0.92rem 'Google Sans', 'Noto Sans', sans-serif;
  text-decoration: none;
  white-space: nowrap;
}
.vg-nav a:hover { color: var(--vg-ink); }
.vg-nav a[aria-current="true"] { color: var(--vg-ink); box-shadow: inset 0 -2px 0 var(--vg-proof); }

/* ---------- Idea: tests vs proof ---------- */
.vg-idea {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
  gap: 3rem;
  align-items: center;
}
.vg-space-small-fig { margin: 0; }
.vg-space-small-fig svg { display: block; width: 100%; height: auto; }
.vg-space-small-fig figcaption { margin-top: 0.6rem; color: var(--vg-muted); font-size: 0.9rem; }
.vg-space-key { display: flex; flex-wrap: wrap; gap: 0.3rem 1.1rem; margin: 0.5rem 0 0; padding: 0; list-style: none; color: var(--vg-muted); font-size: 0.82rem; }
.vg-space-key li { display: flex; align-items: center; gap: 0.4rem; }
.vg-space-key .k { display: inline-block; width: 11px; height: 11px; border-radius: 50%; }
.k-ok { background: #0e8f6b; }
.k-fail { background: #d64545; }
.k-unknown { background: #fff; border: 1.5px dashed #8a9aa8; }
.k-invalid { background: #dfe5ea; }
.vg-more { margin-top: 2.2rem; }
.vg-more > summary {
  display: inline-flex;
  align-items: center;
  gap: 0.55rem;
  padding: 0.5rem 1rem;
  border: 1px solid #b9c4ce;
  border-radius: 999px;
  background: #fff;
  color: var(--vg-ink);
  font: 600 0.92rem 'Noto Sans', sans-serif;
  cursor: pointer;
  list-style: none;
}
.vg-more > summary::-webkit-details-marker { display: none; }
.vg-more > summary::before { content: ""; width: 0.45rem; height: 0.45rem; border-right: 2px solid currentColor; border-bottom: 2px solid currentColor; transform: rotate(-45deg); transition: transform 0.2s ease; }
.vg-more[open] > summary::before { transform: rotate(45deg); }
.vg-more > summary:hover { background: #f1f4f6; }
.vg-more-open { display: none; }
.vg-more[open] .vg-more-open { display: inline; }
.vg-more[open] .vg-more-closed { display: none; }
.vg-more-body { margin-top: 1.2rem; padding: 1.3rem 1.4rem 1.2rem; border: 1px solid var(--vg-line); border-radius: 16px; background: #fafbfa; }
.vg-more-body > p { margin: 0 0 1rem; font-size: 0.95rem; }
.vg-bugplan { margin: 0 0 1.3rem; overflow: hidden; border-radius: 12px; background: #0c1c30; }
.vg-bugplan-head { padding: 0.65rem 1rem; border-bottom: 1px solid rgba(255,255,255,0.08); color: #fff; font: 600 0.9rem 'Noto Sans', sans-serif; }
.vg-bugplan-head span { display: block; margin-top: 0.15rem; color: #f2c96d; font-weight: 500; font-size: 0.82rem; }
.vg-bugplan pre { margin: 0; padding: 0.8rem 1rem; overflow-x: auto; background: transparent; color: #cfdde6; font: 0.78rem/1.75 var(--vg-mono); white-space: pre-wrap; }
.vg-bugplan pre .bug { display: block; margin: 0 -1rem; padding: 0 1rem 0 calc(1rem - 3px); border-left: 3px solid #e26464; background: rgba(214, 69, 69, 0.22); color: #fff; }
.vg-bugplan-note { margin: 0; padding: 0.6rem 1rem 0.8rem; border-top: 1px solid rgba(255,255,255,0.08); color: #b5c6d2; font-size: 0.86rem; }
.vg-space3 { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 1rem; }
.vs-panel { margin: 0; }
.vs-panel h4 { margin: 0 0 0.3rem; padding: 0 !important; color: var(--vg-ink); font: 700 1rem 'Google Sans', 'Noto Sans', sans-serif; }
.vs-panel svg { display: block; width: 100%; height: auto; }
.vs-panel figcaption { margin-top: 0.35rem; color: var(--vg-text); font-size: 0.86rem; line-height: 1.5; }
.vg-space-example { margin-top: 1rem; padding: 0.7rem 0.9rem 0.85rem; border: 1px solid var(--vg-line); border-radius: 12px; background: #fff; }
.vg-space-example svg { display: block; width: 100%; max-width: 640px; height: auto; margin: 0 auto; }
.vg-space-example p { margin: 0.35rem 0 0; color: var(--vg-text); font-size: 0.9rem; line-height: 1.5; }
.vs-status { display: flex; flex-wrap: wrap; gap: 0.4rem; margin-top: 0.55rem; }
.vs-chip { display: inline-flex; gap: 0.3rem; padding: 0.15rem 0.6rem; border-radius: 999px; background: #eef2f4; color: var(--vg-muted); font-size: 0.82rem; }
.vs-chip b { font-weight: 700; }
.vs-chip.is-ok b { color: #0a6a50; }
.vs-chip.is-fail b { color: #b3261e; }
.vs-chip.is-unknown b { color: #4b5d6e; }
.vs-chip.is-invalid b { color: #7b8794; }
.vm-count { fill: var(--vg-muted); font: 600 10px 'Noto Sans', sans-serif; }
.vm-count.is-odd { fill: #b3261e; font-size: 11px; }
.vs-all { fill: #f6f8f7; stroke: #d5dde3; stroke-width: 1.5; }
.vs-label { fill: var(--vg-muted); font: 600 13px 'Noto Sans', sans-serif; paint-order: stroke; stroke: #f6f8f7; stroke-width: 4px; stroke-linejoin: round; }
.vs-label-region { stroke: #e7f6ef; }
.vs-region { fill: #e7f6ef; stroke: #0e8f6b; stroke-width: 2; opacity: 0; }
.vs-label-region { fill: var(--vg-proof-ink); opacity: 0; }
.vs-test { fill: rgba(37, 125, 224, 0.07); stroke: #257de0; stroke-width: 2; stroke-dasharray: 6 5; opacity: 0; }
svg .vs-on { opacity: 1; }
svg .vs-faint { opacity: 0.3; }
.vs-title { fill: var(--vg-ink); font: 700 15px 'Google Sans', 'Noto Sans', sans-serif; stroke: none; }
.vs-big { font-size: 17px; }
.vs-label-test { fill: #1f5fae; opacity: 0; }
.vs-dot { cursor: pointer; }
.vs-hit { fill: transparent; }
.vs-core { fill: #8fa3b5; stroke: #fff; stroke-width: 1.5; transition: fill 0.3s ease, stroke 0.3s ease; }
.vs-ring { fill: none; stroke: var(--vg-ink); stroke-width: 2.2; pointer-events: none; }
.vg-space-example { margin-top: 0.8rem; padding: 0.7rem 0.9rem 0.8rem; border: 1px solid var(--vg-line); border-radius: 12px; background: #fff; }
.vg-space-example svg { display: block; width: 100%; height: auto; margin: 0; }
.vg-space-example p { margin: 0.35rem 0 0; color: var(--vg-text); font-size: 0.88rem; line-height: 1.5; }
.vm-road { stroke: #d5dde3; stroke-width: 5; stroke-linecap: round; }
.vm-node { fill: #fff; stroke: #b3c1cc; stroke-width: 2; }
.vm-cycle { fill: none; stroke: #d64545; stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; }
.vm-nut polygon { fill: #e8b65a; stroke: #8a5a12; stroke-width: 1.8; }
.vm-nut circle { fill: #fff; stroke: #8a5a12; stroke-width: 1.4; }
.vm-faded { opacity: 0.35; }
.vm-dup path { stroke: #d64545; }
.vs-mark { fill: none; stroke: #fff; stroke-width: 1.7; stroke-linecap: round; stroke-linejoin: round; opacity: 0; transition: opacity 0.3s ease; }
.vs-dot.is-invalid .vs-core { fill: #dfe5ea; }
.vs-dot.is-ok .vs-core { fill: #0e8f6b; }
.vs-dot.is-ok .vs-check { opacity: 1; }
.vs-dot.is-fail .vs-core { fill: #d64545; }
.vs-dot.is-fail .vs-cross { opacity: 1; }
.vs-dot.is-unknown .vs-core { fill: #fff; stroke: #8a9aa8; stroke-dasharray: 2.6 2.2; }
.vg-aside {
  margin-top: 2.6rem;
  padding: 1.25rem 1.4rem;
  border-left: 3px solid var(--vg-fixed);
  background: var(--vg-fixed-wash);
  border-radius: 0 10px 10px 0;
  max-width: 78ch;
}
.vg-aside h3 { font-size: 1.02rem !important; margin-bottom: 0.3rem !important; }
.vg-aside p { margin: 0; font-size: 0.96rem; }

/* ---------- Method ---------- */
.vg-method { display: grid; grid-template-columns: 4fr 7fr; gap: 3rem; align-items: start; }
.vg-method-side { position: sticky; top: 5rem; }
.vg-legend { margin: 1.4rem 0 0; padding: 0; list-style: none; }
.vg-legend li { display: flex; gap: 0.7rem; align-items: baseline; margin-bottom: 0.7rem; font-size: 0.94rem; color: #c6d4de; }
.vg-chip {
  display: inline-flex;
  align-items: center;
  flex: none;
  padding: 0.05rem 0.55rem;
  border-radius: 999px;
  font: 700 0.74rem/1.6 'Noto Sans', sans-serif;
  white-space: nowrap;
}
.vg-chip.c-fixed { background: #d6e1ec; color: #1d3550; }
.vg-chip.c-llm { background: #ffe3a6; color: #5c3b00; }
.vg-chip.c-check { background: #aeeed2; color: #064a37; }
.vg-trust {
  margin-top: 1.8rem;
  padding: 1.2rem 1.3rem;
  border: 1px solid rgba(54, 199, 147, 0.45);
  border-radius: 12px;
  background: rgba(54, 199, 147, 0.07);
}
.vg-trust h3 { font-size: 1.02rem !important; margin-bottom: 0.45rem !important; }
.vg-trust p { margin: 0; font-size: 0.94rem; color: #c6d4de; }
.vg-trust p + p { margin-top: 0.6rem; }
.vg-steps { margin: 0; padding: 0; list-style: none; counter-reset: vgstep; }
.vg-step2 {
  position: relative;
  padding: 0 0 2rem 3.4rem;
  counter-increment: vgstep;
}
.vg-step2::before {
  content: counter(vgstep);
  position: absolute;
  left: 0;
  top: -0.1rem;
  display: grid;
  place-items: center;
  width: 2.15rem;
  height: 2.15rem;
  border: 2px solid var(--vg-proof-bright);
  border-radius: 50%;
  color: #fff;
  font: 700 0.95rem 'Google Sans', 'Noto Sans', sans-serif;
}
.vg-step2::after {
  content: "";
  position: absolute;
  left: calc(1.075rem - 1px);
  top: 2.3rem;
  bottom: 0.25rem;
  width: 2px;
  background: rgba(255, 255, 255, 0.16);
}
.vg-step2:last-child { padding-bottom: 0; }
.vg-step2:last-child::after { display: none; }
.vg-step2 h3 { font-size: 1.14rem !important; margin-bottom: 0.35rem !important; }
.vg-step2 .vg-chips { display: flex; flex-wrap: wrap; gap: 0.4rem; margin-bottom: 0.55rem; }
.vg-step2 p { margin: 0; color: #c6d4de; }
.vg-loop { margin-top: 0.5rem !important; color: #92a8b8 !important; font-size: 0.9rem; }

/* ---------- Step-through ---------- */
.vg-walk { display: grid; grid-template-columns: minmax(0, 1.12fr) minmax(0, 1fr); gap: 1.6rem; align-items: start; }
.vg-walk-code { overflow: hidden; border-radius: 14px; background: #0c1c30; }
.vg-walk-code-head { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 0.5rem; padding: 0.65rem 0.8rem 0.65rem 1rem; border-bottom: 1px solid rgba(255,255,255,0.08); color: #9fb3c3; font-size: 0.84rem; }
.vg-seg-dark { background: rgba(255,255,255,0.06); border-color: rgba(255,255,255,0.14); }
.vg-seg-dark button { color: #b5c6d2; }
.vg-seg-dark button[aria-pressed="true"] { background: #fff; color: var(--vg-ink); }
.vg-walk-pre { margin: 0; padding: 0.7rem 0; background: transparent; color: #b9cad6; font: 0.74rem/1.7 var(--vg-mono); white-space: pre-wrap; overflow-wrap: anywhere; }
.vg-walk-pre[hidden] { display: none; }
.vg-walk-pre .wl-wrap { display: block; }
.vg-walk-pre .wl { display: block; min-height: 1.7em; padding: 0.05rem 1rem 0.05rem calc(0.8rem + (var(--ind, 0) + 2) * 1ch); text-indent: -2ch; border-left: 3px solid transparent; transition: background 0.25s ease, border-color 0.25s ease, color 0.25s ease; }
.vg-walk-pre .wl { transition: background 0.25s ease, border-color 0.25s ease, color 0.25s ease, opacity 0.25s ease; }
.vg-walk-pre.has-hl .wl:not(.is-hl) { opacity: 0.72; }
.vg-walk-pre .wl.is-hl { border-left: 5px solid var(--vg-proof-bright); padding-left: calc(0.8rem - 2px + (var(--ind, 0) + 2) * 1ch); background: rgba(54, 199, 147, 0.3); color: #fff; }
.vg-walk-pre .wl.is-hl .cm { color: #c3d3df; }
.vg-walk-pre .wl.is-flash { animation: vg-hl-flash 0.7s ease-out; }
@keyframes vg-hl-flash { 0% { background: rgba(54, 199, 147, 0.75); } 100% { background: rgba(54, 199, 147, 0.3); } }
.vg-walk-pre .cm { color: #7f93a5; }
.vg-walk-pre .kw { color: #7ddde0; }
.vg-walk-pre .fn { color: #c9b8ff; }
.vg-walk-run { position: sticky; top: 4.5rem; padding: 1.1rem 1.2rem 1.2rem; border: 1px solid var(--vg-line); border-radius: 14px; background: #fff; }
.vg-walk-run svg { display: block; width: 100%; height: auto; overflow: visible; }
.vg-walk-run .vg-demo-controls { gap: 0.45rem; }
.vg-walk-run .vg-btn { height: 2.1rem; padding: 0 0.8rem; font-size: 0.86rem; }
.vg-walk-progress { margin: 0.6rem 0 0; color: var(--vg-muted); font-size: 0.82rem; font-weight: 600; }
.vg-walk-now { min-height: 4.8em; margin: 0.25rem 0 0.8rem; font-size: 0.95rem; line-height: 1.6; }
.vg-walk-state { display: grid; grid-template-columns: max-content 1fr; gap: 0.25rem 1rem; margin: 0 0 1rem; padding: 0.75rem 0.95rem; border-radius: 10px; background: #f3f6f5; font-size: 0.86rem; }
.vg-walk-state dt { color: var(--vg-muted); }
.vg-walk-state dd { margin: 0; color: var(--vg-ink); font-family: var(--vg-mono); font-size: 0.8rem; line-height: 1.75; }

/* ---------- Guarantee ---------- */
.vg-gloss {
  margin: 1.6rem 0 0;
  overflow: hidden;
  border: 1px solid #253c57;
  border-radius: 14px;
  background: #0c1c30;
  box-shadow: 0 18px 45px rgba(16, 36, 62, 0.14);
}
.vg-gloss-row {
  display: grid;
  grid-template-columns: minmax(0, 1.08fr) minmax(0, 1fr);
}
.vg-gloss-row + .vg-gloss-row { border-top: 1px solid rgba(255, 255, 255, 0.06); }
.vg-gloss-group {
  display: flex;
  align-items: center;
  gap: 0.7rem;
  padding: 0.6rem 1.1rem;
  background: #1a3352;
  color: #dce8ef;
  font-size: 0.9rem;
}
.vg-gloss-group + .vg-gloss-row { border-top: 0; }
.vg-gloss-row + .vg-gloss-group { border-top: 1px solid rgba(255, 255, 255, 0.12); }
.vg-gloss-code {
  margin: 0;
  padding: 0.55rem 1rem 0.55rem 1.1rem;
  overflow-x: auto;
  color: #dce8ef;
  background: transparent;
  font: 0.86rem/1.6 var(--vg-mono);
  white-space: pre;
}
.vg-gloss-text {
  padding: 0.55rem 1.2rem;
  border-left: 1px solid rgba(255, 255, 255, 0.08);
  background: #102540;
  color: #c3d2dd;
  font-size: 0.92rem;
  line-height: 1.55;
}
.vg-gloss .kw { color: #7ddde0; }
.vg-gloss .fn { color: #c9b8ff; }
.vg-gloss .ty { color: #8ed7ae; }
.vg-gloss .cm { color: #8295a7; font-style: italic; }

.vg-two { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); gap: 3rem; margin-top: 3.2rem; }
.vg-two h3, .vg-h3 { font-size: 1.3rem !important; margin-bottom: 0.6rem !important; }
.vg-constraints { margin: 1rem 0 0; display: grid; grid-template-columns: max-content 1fr; gap: 0.55rem 1rem; }
.vg-constraints dt { color: var(--vg-ink); font-weight: 700; font-size: 0.94rem; }
.vg-constraints dd { margin: 0; font-size: 0.94rem; }
.vg-small { color: var(--vg-muted); font-size: 0.9rem; }

.vg-tabs { margin-top: 3.2rem; }
.vg-panel { margin: 0; border-radius: 0 12px 12px 12px; background: #0c1c30; }
.vg-panel[hidden] { display: none; }
.vg-panel-solo { margin-top: 1rem; border-radius: 12px; }
.vg-panel pre {
  margin: 0;
  padding: 1.2rem 1.3rem;
  overflow-x: auto;
  background: transparent;
  color: #dce8ef;
  font: 0.8rem/1.65 var(--vg-mono);
  white-space: pre;
}
.vg-panel .cm { color: #8295a7; }
.vg-panel .kw { color: #7ddde0; }
.vg-panel .fn { color: #c9b8ff; }
.vg-panel-note { margin: 0; padding: 0.75rem 1.3rem 1rem; border-top: 1px solid rgba(255,255,255,0.08); color: #9fb3c3; font-size: 0.86rem; }
.vg-files-note { margin-top: 0.9rem; color: var(--vg-muted); font-size: 0.9rem; }

.vg-honest { margin-top: 3.4rem; }
.vg-honest-table { width: 100%; margin-top: 1rem; border-collapse: collapse; font-size: 0.95rem; }
.vg-honest-table th, .vg-honest-table td { padding: 0.85rem 1rem 0.85rem 0; border-bottom: 1px solid var(--vg-line); vertical-align: top; text-align: left; }
.vg-honest-table thead th { color: var(--vg-muted); font-size: 0.84rem; font-weight: 600; padding-top: 0; }
.vg-honest-table tbody th { width: 42%; color: var(--vg-ink); font-weight: 600; }
.vg-honest-table tr:last-child th, .vg-honest-table tr:last-child td { border-bottom: 0; }

/* ---------- Results ---------- */
.vg-panelbox {
  margin-top: 2.2rem;
  padding: 1.8rem 1.9rem 1.5rem;
  border: 1px solid var(--vg-line);
  border-radius: 16px;
  background: #fff;
}
.vg-panelbox-head { display: flex; flex-wrap: wrap; align-items: flex-start; justify-content: space-between; gap: 0.8rem 1.5rem; }
.vg-panelbox-head h3 { font-size: 1.25rem !important; margin: 0 !important; }
.vg-panelbox-head p { margin: 0.25rem 0 0; color: var(--vg-muted); font-size: 0.93rem; max-width: 62ch; }
.vg-seg { display: inline-flex; padding: 3px; border: 1px solid var(--vg-line); border-radius: 999px; background: #f3f6f5; }
.vg-seg button {
  padding: 0.3rem 0.85rem;
  border: 0;
  border-radius: 999px;
  background: transparent;
  color: var(--vg-muted);
  font: 600 0.84rem 'Noto Sans', sans-serif;
  cursor: pointer;
}
.vg-seg button[aria-pressed="true"] { background: #fff; color: var(--vg-ink); box-shadow: 0 1px 3px rgba(16,36,62,0.15); }
.vg-cost { width: 100%; margin-top: 1.3rem; border-collapse: collapse; font-size: 0.92rem; }
.vg-cost th, .vg-cost td { padding: 0.3rem 0.6rem 0.3rem 0; text-align: left; vertical-align: middle; }
.vg-cost thead th { padding-bottom: 0.6rem; color: var(--vg-muted); font-size: 0.82rem; font-weight: 600; }
.vg-cost tbody th { width: 8.5rem; color: var(--vg-ink); font-weight: 600; white-space: nowrap; }
.vg-cost td.num, .vg-cost th.num { width: 5.5rem; text-align: right; font-variant-numeric: tabular-nums; padding-right: 0; }
.vg-cost td.file, .vg-cost th.file { width: 6rem; text-align: right; padding-right: 0; }
.vg-cost tfoot th, .vg-cost tfoot td { padding-top: 0.75rem; border-top: 1px solid var(--vg-line); color: var(--vg-ink); font-weight: 700; }
.vg-track { display: flex; align-items: center; gap: 0.5rem; height: 1.35rem; }
.vg-bar { flex: none; height: 14px; border-radius: 0 4px 4px 0; background: var(--vg-proof); transition: width 0.4s ease; }
.vg-bar-val { color: var(--vg-text); font-variant-numeric: tabular-nums; font-size: 0.86rem; white-space: nowrap; }
.vg-cost .vg-muted-cell { color: #9aa6b1; }

.vg-chart-legend { display: flex; flex-wrap: wrap; gap: 0.4rem 1.4rem; margin: 1.2rem 0 0.2rem; padding: 0; list-style: none; font-size: 0.9rem; color: var(--vg-text); }
.vg-chart-legend li { display: flex; align-items: center; gap: 0.45rem; }
.vg-dot { display: inline-block; width: 10px; height: 10px; border-radius: 50%; }
.vg-chart { position: relative; margin-top: 0.4rem; }
.vg-chart svg { display: block; max-width: 100%; height: auto; }
.vg-chart .ax-label { fill: #666; font: 12px 'Noto Sans', sans-serif; }
.vg-chart .row-label { fill: #191919; font: 600 13px 'Noto Sans', sans-serif; }
.vg-chart .row-note { fill: #666; font: 12px 'Noto Sans', sans-serif; }
.vg-chart .grid { stroke: #e7e7e7; stroke-width: 1; }
.vg-chart .link { stroke: #c9d1d8; stroke-width: 2; stroke-linecap: round; }
.vg-chart .hit { fill: transparent; cursor: default; }
.vg-chart .hit:hover, .vg-chart .hit:focus { fill: rgba(16,36,62,0.045); outline: none; }
.vg-tip {
  position: absolute;
  z-index: 5;
  min-width: 13rem;
  padding: 0.65rem 0.8rem;
  border: 1px solid rgba(11,11,11,0.1);
  border-radius: 8px;
  background: #fff;
  box-shadow: 0 8px 24px rgba(16,36,62,0.14);
  color: #191919;
  font-size: 0.84rem;
  line-height: 1.5;
  pointer-events: none;
}
.vg-tip[hidden] { display: none; }
.vg-tip strong { display: block; margin-bottom: 0.2rem; font-size: 0.9rem; }
.vg-tip .tip-row { display: flex; justify-content: space-between; gap: 1rem; }
.vg-tip .tip-row span:first-child { display: inline-flex; align-items: center; gap: 0.4rem; color: #666; }
.vg-tip .tip-row span:last-child { font-variant-numeric: tabular-nums; }
.vg-caption { margin-top: 1rem; color: var(--vg-muted); font-size: 0.9rem; max-width: 80ch; }
.vg-details { margin-top: 1rem; }
.vg-details summary { color: var(--vgp-link, #1769aa); font-weight: 600; font-size: 0.9rem; cursor: pointer; }
.vg-datatable { width: 100%; margin-top: 0.8rem; border-collapse: collapse; font-size: 0.86rem; font-variant-numeric: tabular-nums; }
.vg-datatable th, .vg-datatable td { padding: 0.4rem 0.6rem; border-bottom: 1px solid #eceff1; text-align: right; }
.vg-datatable th:first-child, .vg-datatable td:first-child { text-align: left; }
.vg-datatable thead th { color: var(--vg-muted); font-weight: 600; font-size: 0.8rem; vertical-align: bottom; }
.vg-table-scroll { overflow-x: auto; }

/* ---------- Limits ---------- */

/* ---------- FAQ ---------- */
.vg-faq { max-width: 78ch; margin-top: 1rem; }
.vg-faq details { border-bottom: 1px solid var(--vg-line); }
.vg-faq details:first-child { border-top: 1px solid var(--vg-line); }
.vg-faq summary {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
  padding: 1rem 0;
  color: var(--vg-ink);
  font: 600 1.04rem 'Google Sans', 'Noto Sans', sans-serif;
  cursor: pointer;
  list-style: none;
}
.vg-faq summary::-webkit-details-marker { display: none; }
.vg-faq summary::after { content: "+"; flex: none; color: var(--vg-proof); font-size: 1.3rem; line-height: 1; transition: transform 0.2s ease; }
.vg-faq details[open] summary::after { transform: rotate(45deg); }
.vg-faq details > div { padding: 0 0 1.1rem; }
.vg-faq details > div p + p { margin-top: 0.7rem; }

/* ---------- BibTeX ---------- */
.vg-bib-head { display: flex; align-items: center; justify-content: space-between; gap: 1rem; margin-bottom: 0.8rem; }
.vg-bib-head h2 { margin: 0 !important; }

/* ---------- Responsive ---------- */
@media (max-width: 1023px) {
  .vg-nav ul { padding-left: 1.5rem; padding-right: 1.5rem; }
}
@media (max-width: 900px) {
  .vg-walk { grid-template-columns: 1fr; }
  .vg-space3 { grid-template-columns: 1fr; gap: 1.4rem; }
  .vg-more-body { padding: 1rem 0.9rem; }
  .vg-walk-run { position: static; order: -1; }
  .vg-method { grid-template-columns: 1fr; gap: 2rem; }
  .vg-method-side { position: static; }
}
@media (max-width: 820px) {
  .vg-card { padding: 1.8rem 1.4rem 1.4rem; border-radius: 16px; }
  .vg-lead, .vg-idea, .vg-two { grid-template-columns: 1fr; gap: 1.6rem; }
  .vg-lead { gap: 0.9rem; }
  .vg-demo-bottom { grid-template-columns: 1fr; gap: 1rem; }
  .vg-log { height: 170px; }
  .vg-gloss-row { grid-template-columns: 1fr; }
  .vg-gloss-code { font-size: 0.8rem; }
  .vg-gloss-text { border-left: 0; padding-top: 0; background: transparent; color: #9fb3c3; font-size: 0.86rem; }
  .vg-panelbox { padding: 1.3rem 1.1rem 1.1rem; }
}
@media (max-width: 560px) {
  .vg-cost tbody th { width: 6.6rem; }
  .vg-cost td.num, .vg-cost th.num { width: 3.4rem; }
  .vg-constraints { grid-template-columns: 1fr; gap: 0.1rem; }
  .vg-constraints dd { margin-bottom: 0.6rem; }
  .vg-honest-table thead { display: none; }
  .vg-honest-table tbody th, .vg-honest-table td { display: block; width: auto; padding: 0.2rem 0; border: 0; }
  .vg-honest-table tr { display: block; padding: 0.7rem 0; border-bottom: 1px solid var(--vg-line); }
}
@media (prefers-reduced-motion: reduce) {
  .vg-leg, .vg-arm { animation: none !important; }
  .vs-region, .vs-test, .vs-core, .vs-mark, .vg-man, .vg-spanner, .vg-nut polygon, .vg-trail, .vg-loc circle, .vg-veh, .vg-pkg, .vg-tag rect, .vg-walk-pre .wl, .vg-bar, .vg-goal-mark, .vg-faq summary::after { transition: none !important; }
  html { scroll-behavior: auto; }
}
</style>
</div>

<section class="vgp-section vgp-teaser" id="overview">
  <div class="container is-max-desktop">
    <div class="vg-card">
      <div class="vg-lead">
        <h2>Overview</h2>
        <p>LLMs have shown strong performance on <em>generalized planning</em>, i.e. the generation of programs that solve the instances of a given PDDL planning domain. However, LLM-generated code does not come with a guarantee that it is correct on arbitrary instances. We show for the first time how to generate generalized plans with LLMs in a way that guarantees the <em>completeness</em> of the plans, i.e. that the generalized plan solves all instances of the specific domain.</p>
        <p>We achieve this by using the LLM to synthesize generalized plans as Lean programs, together with completeness proofs that are then automatically checked by Lean. We evaluate the method on 17 planning domains. For all of them, it produces a generalized plan with a Lean-checked completeness proof in each of three runs, taking 41 minutes per domain on average. For 16 of the domains, the proof covers all solvable instances that the domain’s instance generator can produce.</p>
      </div>

      <div class="vg-demo" id="vg-demo">
        <div class="vg-demo-head">
          <h3>Example of a generalized plan on domain instances</h3>
          <div class="vg-seg" id="vg-domain" role="group" aria-label="Planning domain">
            <button type="button" aria-pressed="true" data-domain="spanner">Spanner</button>
            <button type="button" aria-pressed="false" data-domain="logistics">Logistics</button>
          </div>
        </div>
        <p class="vg-demo-summary" id="vg-demo-summary"></p>
        <svg id="vg-demo-svg" viewBox="0 0 760 232" role="img" aria-labelledby="vg-demo-title">
          <title id="vg-demo-title">A Spanner instance.</title>
        </svg>
        <div class="vg-demo-bottom">
          <div>
            <div class="vg-demo-controls">
              <button type="button" class="vg-btn" id="vg-run">Run the plan</button>
              <button type="button" class="vg-btn vg-btn-ghost" id="vg-step">Next step</button>
              <button type="button" class="vg-btn vg-btn-ghost" id="vg-new">New instance</button>
            </div>
            <p class="vg-demo-status" id="vg-status" aria-live="polite"></p>
            <dl class="vg-demo-info">
              <dt>Domain</dt><dd id="vg-demo-domain"></dd>
              <dt>Plan</dt><dd id="vg-demo-plan"></dd>
              <dt>Controls</dt><dd><em>Run the plan</em> plays all actions, <em>Next step</em> carries out one action at a time, and <em>New instance</em> draws another random instance.</dd>
            </dl>
          </div>
          <div class="vg-log-wrap">
            <h4 id="vg-log-title">Plan computed by the program</h4>
            <ol class="vg-log" id="vg-log" aria-labelledby="vg-log-title"></ol>
          </div>
        </div>
      </div>

    </div>
  </div>

</section>

<nav class="vg-nav" aria-label="Sections on this page">
  <ul class="container is-max-desktop">
    <li><a href="#idea">Motivation</a></li>
    <li><a href="#method">Method</a></li>
    <li><a href="#example">Example</a></li>
    <li><a href="#guarantee">Guarantee</a></li>
    <li><a href="#results">Results</a></li>
    <li><a href="#limits">Scope</a></li>
    <li><a href="#faq">FAQ</a></li>
    <li><a href="#bibtex">Cite</a></li>
  </ul>
</nav>

<section class="vgp-section vgp-section-white" id="idea">
  <div class="container is-max-desktop">
    <div class="vg-idea">
      <div class="vg-prose">
        <h2 class="vg-h2">Why proofs instead of tests</h2>
        <p>Recent work has used LLMs to generate generalized plans as Python programs (<a href="https://doi.org/10.1609/aaai.v38i18.30006">Silver et al., 2024</a>; <a href="genplanstrategyrefine">Stein et al., 2026</a>). In our own previous work, the generated programs solved all test instances in 14 domains, and we then proved by hand that they are complete, i.e. that they solve every instance of the domain. Such manual proofs do not scale, since every newly generated program would have to be analysed again. Testing does not solve this problem either. A test set only contains finitely many instances, so passing all tests never tells you whether a program also works on the instances that were not tested.</p>
        <p>We therefore let the LLM prove completeness and have Lean check the proof automatically. The set of instances that a generalized plan has to solve is specified by <em>domain constraints</em> written in Lean. For Spanner, for example, they state that the path has no cycles and that there are at least as many spanners as nuts. The LLM then has to prove that its program returns a valid plan for every instance that satisfies exactly these constraints.</p>
      </div>
      <figure class="vg-space-small-fig">
        <svg id="vg-space-small" viewBox="0 0 460 246" role="img" aria-label="Two panels. Testing: the generalized plan solves the instances in the test set, and its behaviour on all other valid instances is unknown. Proof: the plan solves every instance inside the domain constraints."></svg>
        <figcaption>Each dot is an instance of the domain, and the green area contains the instances that satisfy the domain constraints. Testing shows that the plan solves the instances in the test set (dashed), but nothing about the others. A completeness proof covers every instance inside the constraints.</figcaption>
        <ul class="vg-space-key" aria-hidden="true">
          <li><span class="k k-ok"></span>solved</li>
          <li><span class="k k-unknown"></span>unknown</li>
          <li><span class="k k-invalid"></span>outside the constraints</li>
        </ul>
      </figure>
    </div>

    <details class="vg-more">
      <summary><span class="vg-more-closed">Show a detailed example for Spanner</span><span class="vg-more-open">Hide the detailed example</span></summary>
      <div class="vg-more-body">
        <p class="vg-prose">This example follows a generalized plan for Spanner with a bug. Each dot is a Spanner instance; hover over or click a dot to see the instance and its status in the three views.</p>
        <div class="vg-bugplan">
          <div class="vg-bugplan-head">Example strategy with a bug <span>Illustrative only. The LLM never generated this strategy in our experiments, and the instances are not from our datasets.</span></div>
<pre>Let current be the man’s initial location.
Repeat while there is a link from current to a next location:
<span class="bug">    If there are spanners at current, pick up one of them.</span>    Walk to the next location and set current to it.
For each nut, tighten it with a carried spanner that has not been used yet.</pre>
          <p class="vg-bugplan-note">The highlighted line is the bug: the strategy leaves spanners behind if several lie at the same location. A correct strategy picks up every spanner at current.</p>
        </div>
        <div class="vg-space3">
          <figure class="vs-panel">
            <h4>Testing</h4>
            <svg viewBox="0 0 460 306" role="img" aria-label="Testing view"></svg>
            <figcaption>The plan solves all instances in the test set. How it behaves on the other valid instances is unknown.</figcaption>
          </figure>
          <figure class="vs-panel">
            <h4>What the tests miss</h4>
            <svg viewBox="0 0 460 306" role="img" aria-label="View with a hidden bug"></svg>
            <figcaption>In the red instances, two spanners lie at the same location and every spanner is needed. The plan picks up only one of them and cannot tighten all nuts. None of the test instances has two spanners at the same location, so the tests do not reveal this.</figcaption>
          </figure>
          <figure class="vs-panel">
            <h4>Proof</h4>
            <svg viewBox="0 0 460 306" role="img" aria-label="Proof view"></svg>
            <figcaption>For this plan, Lean cannot accept a completeness proof, since the plan fails on the red instances. Only after the bug is fixed can completeness be proven, and the proof then covers every instance inside the domain constraints, as shown here. It makes no statement about the instances outside them.</figcaption>
          </figure>
        </div>
        <div class="vg-space-example">
          <svg id="vg-space-mini" viewBox="0 0 440 68" role="img" aria-labelledby="vg-space-ex-text"><title>Selected instance</title></svg>
          <p id="vg-space-ex-text" aria-live="polite"></p>
          <div class="vs-status" id="vg-space-status">
            <span class="vs-chip" data-p="0">Testing: <b></b></span>
            <span class="vs-chip" data-p="1">What the tests miss: <b></b></span>
            <span class="vs-chip" data-p="2">Proof, after the fix: <b></b></span>
          </div>
        </div>
        <ul class="vg-space-key" aria-hidden="true">
          <li><span class="k k-ok"></span>solved</li>
          <li><span class="k k-fail"></span>not solved</li>
          <li><span class="k k-unknown"></span>unknown</li>
          <li><span class="k k-invalid"></span>outside the constraints</li>
        </ul>
      </div>
    </details>

    <div class="vg-aside">
      <h3>Relation to earlier work</h3>
      <p>Previous methods for guaranteeing completeness automatically have only succeeded on simple domains or instance sets, such as finding the last item in a list, clearing a single block in Blocksworld, Logistics with a single vehicle, or Gripper. Our approach obtains completeness proofs for all 17 benchmark domains we tested.</p>
    </div>
  </div>
</section>

<section class="vgp-section vgp-section-dark" id="method">
  <div class="container is-max-desktop vg-method">
    <div class="vg-method-side">
      <h2 class="vg-h2">Method</h2>
      <p class="vg-sub" style="margin-top:0">The input is a PDDL domain together with its domain constraints. The pipeline consists of five steps, each of which runs only if the previous one succeeded.</p>
      <ul class="vg-legend" aria-label="Who does what">
        <li><span class="vg-chip c-fixed">Our code</span><span>fixed in advance and identical for all domains</span></li>
        <li><span class="vg-chip c-llm">LLM</span><span>generated by the language model and accepted only if it passes the checks</span></li>
        <li><span class="vg-chip c-check">Check</span><span>automatic check by Lean or by the plan validator VAL</span></li>
      </ul>
      <div class="vg-trust">
        <h3>Trusted components</h3>
        <p>The guarantee relies on our translation from PDDL to Lean, on the domain constraints and the theorem statement, which we write ourselves, and on Lean’s kernel, a small program designed to be checked by humans. Nothing produced by the LLM has to be trusted.</p>
      </div>
    </div>

    <ol class="vg-steps">
      <li class="vg-step2">
        <h3>Translate the domain into Lean</h3>
        <div class="vg-chips"><span class="vg-chip c-fixed">Our code</span></div>
        <p>A domain-independent Python program encodes the states, goals and actions of the PDDL domain in Lean, including the precondition and effect of each action. The translation preserves the semantics of PDDL, so that plans in Lean correspond one-to-one to plans in PDDL.</p>
      </li>
      <li class="vg-step2">
        <h3>Generate debugging instances</h3>
        <div class="vg-chips"><span class="vg-chip c-llm">LLM</span><span class="vg-chip c-check">Check</span></div>
        <p>The LLM generates six small PDDL instances. For each of them, a Lean proof has to confirm that it satisfies the domain constraints. Most of these proofs are found by standard proof tactics and the remaining ones by the LLM. In earlier work, such instances had to be selected by hand.</p>
        <p class="vg-loop">Instances that violate the constraints are repaired based on feedback or discarded.</p>
      </li>
      <li class="vg-step2">
        <h3>Generate the generalized plan</h3>
        <div class="vg-chips"><span class="vg-chip c-llm">LLM</span><span class="vg-chip c-check">Check</span></div>
        <p>The LLM first describes a strategy in pseudocode and then implements it as a Lean function <code>solve</code>, which maps an instance to a sequence of actions. The prompt asks for a strategy that does not use search.</p>
        <p class="vg-loop">The plans for the debugging instances are validated with VAL, and errors are reported back to the LLM.</p>
      </li>
      <li class="vg-step2">
        <h3>Prove completeness</h3>
        <div class="vg-chips"><span class="vg-chip c-llm">LLM</span><span class="vg-chip c-check">Check</span></div>
        <p>The LLM first writes a sketch of the proof, which may still contain gaps. Lean then checks the declarations in order, and the LLM repairs the first one that Lean rejects, based on Lean’s error message. This is repeated until the entire proof is accepted or a fixed budget is used up.</p>
      </li>
      <li class="vg-step2">
        <h3>Run the final checks</h3>
        <div class="vg-chips"><span class="vg-chip c-fixed">Our code</span><span class="vg-chip c-check">Check</span></div>
        <p>Finally, everything is checked again from scratch. Comparator, Lean’s tool for validating untrusted proofs, rebuilds the code in a sandbox. It only accepts the result if the theorem is exactly the one we specified, if the proof uses no axioms beyond Lean’s three standard ones, and if Lean’s kernel and five independent kernels all accept it. A separate check ensures that <code>solve</code> terminates and that the executed code is the verified one.</p>
      </li>
    </ol>
  </div>
</section>

<section class="vgp-section" id="example">
  <div class="container is-max-desktop">
    <h2 class="vg-h2">Stepping through a generalized plan</h2>
    <p class="vg-sub">The figure shows the strategy and the Lean program that the LLM generated for Spanner next to an instance of the domain. At each step, the lines of the program that are responsible are highlighted, and the resulting action is carried out in the scene.</p>
    <div class="vg-walk">
      <div class="vg-walk-code">
        <div class="vg-walk-code-head">
          <span>Generated by the LLM</span>
          <div class="vg-seg vg-seg-dark" id="vg-walk-view" role="group" aria-label="Show the generalized plan as">
            <button type="button" aria-pressed="true" data-view="strategy">Strategy</button>
            <button type="button" aria-pressed="false" data-view="lean">Lean program</button>
          </div>
        </div>
{% raw %}
<pre class="vg-walk-pre" data-view="strategy"><span class="wl-wrap"><span class="wl" style="--ind:0">Let m be the only man, and let current be his initial location.</span><span class="wl" style="--ind:1"></span><span class="wl" style="--ind:0">Repeat:</span><span class="wl" style="--ind:4">For each spanner s initially at current:</span><span class="wl" style="--ind:8">Append (pickup_spanner current s m) to the plan.</span><span class="wl" style="--ind:1"></span><span class="wl" style="--ind:4">If there is no outgoing link from current:</span><span class="wl" style="--ind:8">Stop traversing the path.</span><span class="wl" style="--ind:1"></span><span class="wl" style="--ind:4">Let next be the unique location with (link current next).</span><span class="wl" style="--ind:4">Append (walk current next m) to the plan.</span><span class="wl" style="--ind:4">Set current to next.</span><span class="wl" style="--ind:1"></span><span class="wl" style="--ind:0">For each nut n, in any order:</span><span class="wl" style="--ind:4">Choose any carried spanner s not yet used in a tighten_nut action.</span><span class="wl" style="--ind:4">Append (tighten_nut current s m n) to the plan.</span><span class="wl" style="--ind:1"></span><span class="wl" style="--ind:0">Return the plan.</span></span></pre>
<pre class="vg-walk-pre" data-view="lean" hidden><span class="wl-wrap"><span class="wl" style="--ind:0"><span class="cm">-- Traverse the path, returning the pickup and walk actions and the final location.</span></span><span class="wl" style="--ind:0"><span class="kw">def</span> <span class="fn">spannerPathPlan</span> (s : State) (m : Obj) (spanners : List Obj) :</span><span class="wl" style="--ind:4">Nat → Obj → List PlanAction × Obj</span><span class="wl" style="--ind:2">| 0, current =&gt; ([], current)</span><span class="wl" style="--ind:2">| Nat.succ fuel, current =&gt;</span><span class="wl" style="--ind:4"><span class="kw">let</span> pickups :=</span><span class="wl" style="--ind:6">(spanners.filter (fun sp =&gt; s.dynamic.at_p sp current)).map</span><span class="wl" style="--ind:8">(fun sp =&gt; PlanAction.pickup_spanner current sp m)</span><span class="wl" style="--ind:4"><span class="kw">match</span> s.static.objects.find? (fun loc =&gt; s.static.link_p current loc) <span class="kw">with</span></span><span class="wl" style="--ind:4">| none =&gt; (pickups, current)</span><span class="wl" style="--ind:4">| some next =&gt;</span><span class="wl" style="--ind:6"><span class="kw">let</span> rest := spannerPathPlan s m spanners fuel next</span><span class="wl" style="--ind:6">(pickups ++ (PlanAction.walk current next m :: rest.1), rest.2)</span><span class="wl" style="--ind:1"></span><span class="wl" style="--ind:0"><span class="kw">def</span> <span class="fn">solve</span> (s : State) (_g : Goal) : List PlanAction :=</span><span class="wl" style="--ind:2"><span class="kw">let</span> objects := s.static.objects</span><span class="wl" style="--ind:2"><span class="kw">match</span> objects.find? (fun o =&gt; s.static.man_t o) <span class="kw">with</span></span><span class="wl" style="--ind:2">| none =&gt; []</span><span class="wl" style="--ind:2">| some m =&gt;</span><span class="wl" style="--ind:4"><span class="kw">match</span> objects.find? (fun loc =&gt; s.static.location_t loc &amp;&amp; s.dynamic.at_p m loc) <span class="kw">with</span></span><span class="wl" style="--ind:4">| none =&gt; []</span><span class="wl" style="--ind:4">| some start =&gt;</span><span class="wl" style="--ind:6"><span class="kw">let</span> spanners := objects.filter (fun o =&gt; s.static.spanner_t o)</span><span class="wl" style="--ind:6"><span class="kw">let</span> nuts := objects.filter (fun o =&gt; s.static.nut_t o)</span><span class="wl" style="--ind:6"><span class="cm">-- The acyclic path visits at most one location per object.</span></span><span class="wl" style="--ind:6"><span class="kw">let</span> traversal := spannerPathPlan s m spanners objects.length start</span><span class="wl" style="--ind:6"><span class="cm">-- The traversal collects every spanner; zip assigns a distinct one to each nut.</span></span><span class="wl" style="--ind:6"><span class="kw">let</span> tightening := (List.zip nuts spanners).map</span><span class="wl" style="--ind:8">(fun pair =&gt; PlanAction.tighten_nut traversal.2 pair.2 m pair.1)</span><span class="wl" style="--ind:6">traversal.1 ++ tightening</span></span></pre>
{% endraw %}
      </div>
      <div class="vg-walk-run">
        <svg id="vg-walk-svg" viewBox="0 0 430 232" role="img" aria-labelledby="vg-walk-title">
          <title id="vg-walk-title">The Spanner instance that the program is run on.</title>
        </svg>
        <p class="vg-walk-progress" id="vg-walk-progress"></p>
        <p class="vg-walk-now" id="vg-walk-now" aria-live="polite"></p>
        <dl class="vg-walk-state" aria-label="State of the program">
          <dt>Current location</dt><dd id="vg-ws-current">–</dd>
          <dt>Carried spanners</dt><dd id="vg-ws-carried">–</dd>
          <dt>Used spanners</dt><dd id="vg-ws-used">–</dd>
          <dt>Plan so far</dt><dd id="vg-ws-plan">–</dd>
        </dl>
        <div class="vg-demo-controls">
          <button type="button" class="vg-btn" id="vg-walk-next">Next step</button>
          <button type="button" class="vg-btn vg-btn-ghost" id="vg-walk-play">Play</button>
          <button type="button" class="vg-btn vg-btn-ghost" id="vg-walk-restart">Start over</button>
          <button type="button" class="vg-btn vg-btn-ghost" id="vg-walk-new">New instance</button>
        </div>
      </div>
    </div>
  </div>
</section>

<section class="vgp-section vgp-section-white" id="guarantee">
  <div class="container is-max-desktop">
    <h2 class="vg-h2">The completeness theorem</h2>
    <p class="vg-sub">The generalized plan is a Lean function with the fixed signature <code>solve (s : State) (g : Goal) : List PlanAction</code>. Its completeness is expressed by a single theorem. We generate the statement of this theorem, and the LLM only writes the proof.</p>

    <div class="vg-gloss" role="group" aria-label="The completeness theorem, line by line">
      <div class="vg-gloss-group"><span class="vg-chip c-fixed">Our code</span><span>Theorem statement, generated by our code in the same way for every domain</span></div>
      <div class="vg-gloss-row"><pre class="vg-gloss-code"><span class="kw">theorem</span> <span class="fn">solveComplete</span></pre><div class="vg-gloss-text">The theorem about the generated program <code>solve</code> states that</div></div>
      <div class="vg-gloss-row"><pre class="vg-gloss-code">  (s : <span class="ty">State</span>) (g : <span class="ty">Goal</span>)</pre><div class="vg-gloss-text">for every initial state <i>s</i> and every goal <i>g</i></div></div>
      <div class="vg-gloss-row"><pre class="vg-gloss-code">  (hinit : <span class="ty">ValidInit</span> s)</pre><div class="vg-gloss-text">such that <i>s</i> satisfies the domain constraints on initial states</div></div>
      <div class="vg-gloss-row"><pre class="vg-gloss-code">  (hgoal : <span class="ty">ValidGoal</span> s g) :</pre><div class="vg-gloss-text">and <i>g</i> is a valid goal for <i>s</i>,</div></div>
      <div class="vg-gloss-row"><pre class="vg-gloss-code">  <span class="ty">ApplicablePlan</span> (<span class="fn">solve</span> s g) s ∧</pre><div class="vg-gloss-text">the actions returned by <code>solve</code> can be executed in sequence, starting in <i>s</i>,</div></div>
      <div class="vg-gloss-row"><pre class="vg-gloss-code">  <span class="ty">SatisfiesGoal</span> (<span class="fn">runPlan</span> (<span class="fn">solve</span> s g) s) g := <span class="kw">by</span></pre><div class="vg-gloss-text">and executing them leads to a state in which the goal holds.</div></div>
      <div class="vg-gloss-group"><span class="vg-chip c-llm">LLM</span><span>Proof, written by the LLM and checked by Lean</span></div>
      <div class="vg-gloss-row"><pre class="vg-gloss-code">  <span class="cm">-- proof written by the LLM</span></pre><div class="vg-gloss-text">The proof is only accepted if Lean’s kernel can check it.</div></div>
    </div>

    <div class="vg-two">
      <div>
        <h3>Why the LLM cannot change what is proved</h3>
        <p>The theorem statement, the Lean encoding of the domain (<code>State</code>, <code>Goal</code>, and the precondition and effect of every action) and the functions <code>ApplicablePlan</code> and <code>runPlan</code> are all generated by our code. The final check compares the proven statement with a fresh copy of these definitions. Since <code>solve</code> is also checked to terminate, a proof of the theorem means that <code>solve</code> returns a plan for every valid instance.</p>
      </div>
      <div>
        <h3>What counts as a valid instance</h3>
        <p>PDDL itself has no way of specifying which instances are allowed. We therefore state the domain constraints as Lean definitions. For Spanner, they include the following:</p>
        <dl class="vg-constraints">
          <dt>Parameters</dt><dd>every fact uses objects of the right type (generated automatically)</dd>
          <dt>Structure</dt><dd>the links between locations form one path without cycles</dd>
          <dt>Initial state</dt><dd>all nuts are loose and all spanners usable</dd>
          <dt>Goal</dt><dd>the goal asks for nuts to be tightened, and is not empty</dd>
          <dt>Solvability</dt><dd>there are at least as many spanners as nuts</dd>
        </dl>
        <p class="vg-small" style="margin-top:0.9rem">We wrote the constraints to match the instance generators of the benchmarks. In some domains they allow more instances than the generator does, for example arbitrary connected maps instead of grids in Visitall.</p>
      </div>
    </div>

    <div class="vg-tabs" id="lean">
      <h3 class="vg-h3">The domain constraints in Lean</h3>
      <p class="vg-small">An excerpt of the Spanner constraints, taken from the paper. The strategy and the program that the LLM generated for Spanner are shown in the <a href="#example">step-through example</a> above.</p>
{% raw %}
      <div class="vg-panel vg-panel-solo">
<pre><span class="cm">-- Parameter constraints (automatically generated)</span>
<span class="cm">-- Applies to both a State and a Goal</span>
<span class="kw">def</span> <span class="fn">ValidAtParam</span> {α : Type} [Truthy α]
    (s : StaticState) (d : DynamicStateGen α) : Prop :=
  ∀ var_m var_l, Truthy.isTrue (d.at_p var_m var_l) →
    s.locatable_t var_m = true ∧ s.location_t var_l = true

<span class="cm">-- Structural constraints</span>
<span class="kw">def</span> <span class="fn">LinkAcyclic</span> (s : StaticState) : Prop :=
  ∀ l, ¬ Relation.TransGen (fun a b =&gt; s.link_p a b = true) l l

<span class="cm">-- Initial-state constraints</span>
<span class="kw">def</span> <span class="fn">InitNutsLoose</span> (s : State) : Prop :=
  ∀ n, s.static.nut_t n = true → s.dynamic.loose_p n = true

<span class="cm">-- Goal constraints</span>
<span class="kw">def</span> <span class="fn">GoalAllNutsTightened</span> (initial : State) (g : Goal) : Prop :=
  ∀ n, initial.static.nut_t n = true →
    g.dynamic.tightened_p n = some true

<span class="cm">-- Solvability constraint</span>
<span class="kw">def</span> <span class="fn">AtLeastAsManySpannersAsNuts</span> (s : StaticState) : Prop :=
  (s.objects.filter (fun x =&gt; s.nut_t x)).length ≤
    (s.objects.filter (fun x =&gt; s.spanner_t x)).length</pre>
        <p class="vg-panel-note"><code>ValidInit</code> and <code>ValidGoal</code> are conjunctions of definitions like these. For Spanner there are 34 such definitions, 9 of which are generated automatically.</p>
      </div>
{% endraw %}
      <p class="vg-files-note">{% if has_proofs %}The complete Lean files, including the proofs, are linked per domain in the <a href="#results">results table</a>.{% else %}All code and the input data will be released soon. The LLM-generated outputs, including the complete Lean files with the proofs, are available upon request.{% endif %}</p>
    </div>

    <div class="vg-honest">
      <h3 class="vg-h3">Preventing the LLM from cheating</h3>
      <p class="vg-prose">LLMs that write Lean code are known to find workarounds that make a proof appear to be accepted without establishing the intended result. We check for each of the following cases.</p>
      <table class="vg-honest-table">
        <thead><tr><th scope="col">Possible problem</th><th scope="col">How we exclude it</th></tr></thead>
        <tbody>
          <tr><th scope="row">The proof relies on an additional axiom or leaves a gap (<code>sorry</code>).</th><td>Only Lean’s three standard axioms are allowed, and all dependencies of the proof are checked for other axioms.</td></tr>
          <tr><th scope="row">The theorem or one of the definitions it uses has been changed.</th><td>The statement is compared with one generated from our templates, never with LLM output.</td></tr>
          <tr><th scope="row">Code is accepted without actually being checked by the kernel.</th><td>Comparator rebuilds everything from scratch in a sandbox and replays it through six kernels. Commands that execute code or change how code is parsed during checking are not allowed.</td></tr>
          <tr><th scope="row">The executed program differs from the verified one or does not terminate.</th><td>A separate check rejects <code>partial</code> and <code>unsafe</code> definitions, <code>while</code> and <code>repeat</code> loops, and replaced implementations.</td></tr>
        </tbody>
      </table>
    </div>
  </div>
</section>

<section class="vgp-section" id="results">
  <div class="container is-max-desktop">
    <h2 class="vg-h2">Results</h2>
    <div class="vg-prose">
      <p>We ran the complete pipeline three times on each of the 17 benchmark domains, using GPT-6.2-Sol. All 51 runs produced a generalized plan whose completeness proof passed the final checks. For 16 of the domains, the proof covers at least all solvable instances with a non-empty goal that the domain’s instance generator can produce. For Beluga, our constraints impose a sufficient condition for solvability and therefore exclude some solvable instances. We refer to this restricted version as Beluga*.</p>
      <p>To check whether the LLM relies on knowing the benchmark domains, we also ran the pipeline on anonymized versions in which all names are replaced by generic ones such as <code>action1</code> or <code>predicate1</code>. All 51 of these runs succeeded as well, at almost the same cost.</p>
    </div>

    <div class="vg-panelbox">
      <div class="vg-panelbox-head">
        <div>
          <h3>Cost of generating a verified plan</h3>
          <p>Wall-clock time and number of LLM calls for the complete pipeline, averaged over three runs. This cost arises only once per domain. A single run over all 17 domains cost about $30 in API fees.</p>
        </div>
        <div class="vg-seg" id="vg-cost-seg" role="group" aria-label="Domain names">
          <button type="button" aria-pressed="true" data-mode="orig">Original names</button>
          <button type="button" aria-pressed="false" data-mode="anon">Anonymized</button>
        </div>
      </div>
      <div class="vg-table-scroll">
        <table class="vg-cost" id="vg-cost">
          <thead><tr><th scope="col">Domain</th><th scope="col">Time</th><th scope="col" class="num">LLM calls</th>{% if has_proofs %}<th scope="col" class="file">Lean</th>{% endif %}</tr></thead>
          <tbody>
            {% for d in page.domains %}
            <tr data-time="{{ d.time }}" data-time-anon="{{ d.time_anon }}" data-calls="{{ d.calls }}" data-calls-anon="{{ d.calls_anon }}">
              <th scope="row">{{ d.name }}</th>
              <td><div class="vg-track"><span class="vg-bar" style="width: {{ d.time | times: 100.0 | divided_by: 125 | round: 1 }}%"></span><span class="vg-bar-val">{{ d.time }} min</span></div></td>
              <td class="num">{{ d.calls }}</td>
              {% if has_proofs %}<td class="file">{% if d.proof and d.proof != "" %}<a href="{{ d.proof }}">Lean file</a>{% else %}<span class="vg-muted-cell">–</span>{% endif %}</td>{% endif %}
            </tr>
            {% endfor %}
          </tbody>
          <tfoot>
            <tr data-time="41" data-time-anon="43" data-calls="43" data-calls-anon="44"><th scope="row">Average</th><td><span class="vg-bar-val">41 min</span></td><td class="num">43</td>{% if has_proofs %}<td></td>{% endif %}</tr>
          </tfoot>
        </table>
      </div>
      <p class="vg-caption">Almost half of the LLM calls and more than half of the time are spent on generating and verifying the debugging instances. On average, the LLM’s first proof sketch consists of 26 declarations, about half of which Lean accepts without any repair.</p>
    </div>

    <div class="vg-panelbox">
      <div class="vg-panelbox-head">
        <div>
          <h3>Running the verified plans</h3>
          <p>As a proof of concept, we compiled the verified plans to native code and compared them with the classical planner LAMA on the test sets from our earlier work. The generalized plans solve all 1609 test instances, while LAMA solves 1547 within the limits of 30 minutes and 8 GB. These numbers depend strongly on the particular test sets.</p>
        </div>
      </div>
      <ul class="vg-chart-legend" aria-hidden="true">
        <li><span class="vg-dot" style="background:#0e8f6b"></span>Verified generalized plan</li>
        <li><span class="vg-dot" style="background:#257de0"></span>LAMA</li>
      </ul>
      <div class="vg-chart" id="vg-runtime">
        <div class="vg-tip" id="vg-tip" hidden></div>
      </div>
      <p class="vg-caption">Mean time per instance, from reading the PDDL files to returning a plan, on the instances solved by both (log scale). The verified plans are faster on 98.6% of these instances, with the largest difference in Spanner (0.07 s compared to 395 s). The averages leave out 62 large instances in Spanner, Rovers, Transport, Satellite and Goldminer on which LAMA exceeded the time or memory limit. However, the resulting plans are longer, overall 1.4 times as long as those of LAMA (geometric mean). They are at most 5% longer in 9 domains and considerably longer in Rovers, Satellite, Transport and Minigrid. Beluga* is not included because no test set matches its constraints.</p>
      <details class="vg-details">
        <summary>Show table</summary>
        <div class="vg-table-scroll">
          <table class="vg-datatable">
            <thead><tr><th scope="col">Domain</th><th scope="col">Test instances</th><th scope="col">Solved by LAMA</th><th scope="col">Verified plan (s)</th><th scope="col">LAMA (s)</th><th scope="col">Time ratio</th><th scope="col">Plan length ratio</th></tr></thead>
            <tbody>
              {% for d in page.domains %}{% if d.test %}
              <tr><td>{{ d.name }}</td><td>{{ d.test }}</td><td>{{ d.lama_solved }}</td><td>{{ d.gp_time }}</td><td>{{ d.lama_time }}</td><td>{{ d.time_ratio | escape }}</td><td>{{ d.len_ratio }}</td></tr>
              {% endif %}{% endfor %}
              <tr><td><strong>All instances</strong></td><td>1609</td><td>1547</td><td>0.415</td><td>13.467</td><td>0.26</td><td>1.39</td></tr>
            </tbody>
          </table>
        </div>
        <p class="vg-caption">Times are means over the instances solved by both planners. Ratios are geometric means of the per-instance ratios between the verified plan and LAMA, so values below 1 mean faster or shorter.</p>
      </details>
    </div>
  </div>
</section>

<section class="vgp-section vgp-section-white" id="limits">
  <div class="container is-max-desktop">
    <div>
      <h2 class="vg-h2">Scope of the guarantee</h2>
      <div class="vg-prose">
        <p>The guarantee holds relative to the domain constraints, which we write by hand to match the instance generators of the benchmarks. Unsolvable instances are excluded by these constraints, so the generalized plans do not have to recognize them. Recognizing unsolvable instances automatically is left for future work.</p>
        <p>The polynomial runtime of the generated plans is not part of the proof either. We checked it manually for all generated plans, and proving it automatically is another direction for future work.</p>
      </div>
    </div>
  </div>
</section>

<section class="vgp-section" id="faq">
  <div class="container is-max-desktop">
    <h2 class="vg-h2">Questions</h2>
    <div class="vg-faq">
      <details>
        <summary>What is a planning domain, and what is a generalized plan?</summary>
        <div>
          <p>A planning domain, written in the language PDDL, describes the types of objects in a world and the actions that change it. In Spanner, for example, there is a man who walks between locations, picks up spanners and tightens nuts. An instance of the domain specifies the concrete objects, the initial state and the goal.</p>
          <p>A classical planner searches for a plan for one instance at a time. A generalized plan, in contrast, is a single program that directly computes a plan for every instance of the domain, using loops and case distinctions instead of search.</p>
        </div>
      </details>
      <details>
        <summary>What is Lean, and why write the plan in it?</summary>
        <div>
          <p>Lean is a functional programming language and proof assistant. It can be used to write programs and to state and prove theorems about them. All proofs are checked by Lean’s kernel, a small program that is much easier to trust than the LLM that wrote the proof. Writing the generalized plan in Lean means that the program and the proof of its completeness are expressed in the same language.</p>
        </div>
      </details>
      <details>
        <summary>Do I have to trust the LLM?</summary>
        <div>
          <p>No. You only have to trust our translation from PDDL to Lean, the domain constraints and the theorem statement, and Lean’s kernel. Everything the LLM produces is checked, and attempts to change the theorem, add axioms or bypass the checks are rejected (see <a href="#guarantee">Preventing the LLM from cheating</a>).</p>
        </div>
      </details>
      <details>
        <summary>Is the LLM just recognizing well-known benchmarks?</summary>
        <div>
          <p>We tested this by anonymizing all domains, giving all types, predicates, actions, constants and constraints generic names such as <code>predicate1</code> or <code>InitConstraint6</code>. All 51 runs on the anonymized domains also produced a proven generalized plan, with 44 instead of 43 LLM calls and 43 instead of 41 minutes on average.</p>
        </div>
      </details>
      <details>
        <summary>How expensive is it?</summary>
        <div>
          <p>On average, the pipeline needs 43 LLM calls and 41 minutes per domain, ranging from 11 minutes for Delivery to 105 minutes for Beluga*. One run over all 17 domains cost about $30. This cost arises only once per domain. Compiling a verified plan then takes about 30 seconds, after which it solves new instances in a fraction of a second on average.</p>
        </div>
      </details>
      <details>
        <summary>Where can I get the code and the Lean files?</summary>
        <div>
          <p>{% if page.code %}The code is on <a href="{{ page.code }}">GitHub</a>.{% else %}All code and the input data will be released soon. The LLM-generated outputs, such as the generalized plans and proofs in Lean, are available upon request.{% endif %} The appendix of the <a href="{{ page.paper }}">paper</a> contains all prompts and example strategies and programs for Spanner, Blocksworld and Visitall.</p>
        </div>
      </details>
    </div>
  </div>
</section>

<section class="vgp-bibtex" id="bibtex">
  <div class="container is-max-desktop">
    <div class="vg-bib-head">
      <h2>Cite this paper</h2>
      <button type="button" class="vg-btn vg-btn-ghost" id="vg-copy">Copy BibTeX</button>
    </div>
    <pre><code id="vg-bibtex">@misc{stein2026solving,
  title  = {How to Solve Entire Planning Domains: Provably Complete
            Generalized Planning with {LLMs}},
  author = {Katharina Stein and Chaahat Jain and Daniel Fi{\v{s}}er
            and J{\"o}rg Hoffmann and Alexander Koller},
  year   = {2026},
  note   = {Manuscript}
}</code></pre>
  </div>
</section>

<div class="vg-assets">
<script type="application/json" id="vg-data">{{ page.domains | jsonify }}</script>
{% raw %}
<script>
(function () {
  'use strict';
  var reduceMotion = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  var NS = 'http://www.w3.org/2000/svg';

  function el(tag, attrs, parent) {
    var e = document.createElementNS(NS, tag);
    for (var k in attrs) { e.setAttribute(k, attrs[k]); }
    if (parent) { parent.appendChild(e); }
    return e;
  }
  function randInt(a, b) { return a + Math.floor(Math.random() * (b - a + 1)); }

  /* ---------------- Shared drawing helpers ---------------- */
  var WRENCH = 'M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z';
  function clearSvg(svgEl) {
    for (var i = svgEl.childNodes.length - 1; i >= 0; i--) {
      var n = svgEl.childNodes[i];
      if (n.nodeName !== 'title') { svgEl.removeChild(n); }
    }
  }
  function wrench(parent, x, y, scale) {
    var g = el('g', { 'class': 'vg-wrench', transform: 'translate(' + x + ' ' + y + ') rotate(-15) scale(' + scale + ') translate(-12 -12)' }, parent);
    el('path', { d: WRENCH }, g);
    return g;
  }
  function label(parent, x, y, text, cls, narrow) {
    var t = el('text', { x: x, y: y, 'class': 'vg-svg-label' + (cls ? ' ' + cls : '') }, parent);
    if (narrow) { t.style.fontSize = '15px'; }
    t.textContent = text;
    return t;
  }
  function pick(list) { return list[Math.floor(Math.random() * list.length)]; }
  var SKIN = '#f1cfa9';
  function drawMan(g) {
    el('ellipse', { cx: 0, cy: 6, rx: 12, ry: 3, 'class': 'vg-shadow' }, g);
    [[-6, -7.6, 'l'], [1, 0.6, 'r']].forEach(function (d) {
      var leg = el('g', { 'class': 'vg-leg vg-leg-' + d[2] }, g);
      el('rect', { x: d[0], y: -16, width: 5, height: 19, rx: 2.5, fill: '#1d3a5c' }, leg);
      el('rect', { x: d[1], y: 1.2, width: 7, height: 3.6, rx: 1.8, fill: '#10243e' }, leg);
    });
    [[-12.5, -10.2, 'l'], [7.9, 10.2, 'r']].forEach(function (d) {
      var arm = el('g', { 'class': 'vg-arm vg-arm-' + d[2] }, g);
      el('rect', { x: d[0], y: -29.5, width: 4.6, height: 15, rx: 2.3, fill: '#24507a' }, arm);
      el('circle', { cx: d[1], cy: -14, r: 2.4, fill: SKIN }, arm);
    });
    el('rect', { x: -8.5, y: -31, width: 17, height: 18, rx: 5, fill: '#2f6496' }, g);
    el('rect', { x: -5, y: -29, width: 10, height: 6.5, rx: 1.5, fill: '#3c78b0' }, g);
    el('rect', { x: -8.5, y: -18.5, width: 17, height: 2.2, fill: '#10243e', opacity: 0.5 }, g);
    el('circle', { cx: 0, cy: -37.5, r: 6.6, fill: SKIN }, g);
    el('circle', { cx: -2.3, cy: -36.8, r: 0.95, fill: '#10243e' }, g);
    el('circle', { cx: 2.3, cy: -36.8, r: 0.95, fill: '#10243e' }, g);
    el('path', { d: 'M-7,-40 A7,6.6 0 0 1 7,-40 Z', fill: '#36c793' }, g);
    el('rect', { x: -9, y: -41.2, width: 18, height: 2.6, rx: 1.3, fill: '#0e8f6b' }, g);
  }
  function clone(o) { return JSON.parse(JSON.stringify(o)); }

  /* ================= Spanner ================= */
  var SP_Y = 120;

  function spannerInstance(narrow) {
    var VW = narrow ? 430 : 760;
    var nLoc = randInt(2, narrow ? 3 : 5);
    var nSp = randInt(2, narrow ? 3 : 5);
    var nNut = randInt(1, Math.min(3, nSp));
    var x0 = 52, x1 = VW - 52;
    var locs = [{ name: 'shed', x: x0 }];
    for (var i = 1; i <= nLoc; i++) {
      locs.push({ name: 'loc' + i, x: x0 + i * ((x1 - x0) / (nLoc + 1)) });
    }
    locs.push({ name: 'gate', x: x1 });
    var spanners = [];
    for (var j = 1; j <= nSp; j++) { spanners.push({ name: 'spanner' + j, at: randInt(1, nLoc) }); }
    var nuts = [];
    for (var n = 1; n <= nNut; n++) { nuts.push({ name: 'nut' + n }); }
    return { kind: 'spanner', locs: locs, spanners: spanners, nuts: nuts, VW: VW, narrow: narrow };
  }

  /* The Spanner strategy the LLM generated (shown on this page), as a program.
     Returns the plan and a trace of the program's steps for the step-through figure. */
  function spannerSolve(I) {
    var steps = [], trace = [], carried = [], used = [], cur = 0, last = I.locs.length - 1;
    function snap() {
      return {
        current: I.locs[cur].name,
        carried: carried.map(function (k) { return I.spanners[k].name; }),
        used: used.map(function (k) { return I.spanners[k].name; }),
        plan: steps.length
      };
    }
    trace.push({ k: 'init', state: snap() });
    while (true) {
      I.spanners.forEach(function (sp, idx) {
        if (sp.at === cur) {
          var st = { type: 'pickup', loc: cur, sp: idx, text: '(pickup_spanner ' + I.locs[cur].name + ' ' + sp.name + ' bob)' };
          steps.push(st);
          carried.push(idx);
          trace.push({ k: 'pickup', step: st, state: snap() });
        }
      });
      if (cur === last) { trace.push({ k: 'stop', state: snap() }); break; }
      var w = { type: 'walk', from: cur, to: cur + 1, text: '(walk ' + I.locs[cur].name + ' ' + I.locs[cur + 1].name + ' bob)' };
      steps.push(w);
      cur += 1;
      trace.push({ k: 'walk', step: w, state: snap() });
    }
    I.nuts.forEach(function (nut, k) {
      var sp = carried[k];
      var t = { type: 'tighten', nut: k, sp: sp, slot: k, text: '(tighten_nut gate ' + I.spanners[sp].name + ' bob ' + nut.name + ')' };
      steps.push(t);
      used.push(sp);
      trace.push({ k: 'tighten', step: t, state: snap() });
    });
    trace.push({ k: 'return', state: snap() });
    return { steps: steps, trace: trace };
  }

  function SpannerView(svgEl) {
    var I, refs;
    var Y = SP_Y;
    function manX(i) {
      var L = I.locs, last = L.length - 1;
      return i === 0 ? L[0].x + 44 : (i === last ? L[last].x - 52 : L[i].x);
    }
    function layoutTray() {
      var n = refs.tray.length;
      refs.tray.forEach(function (g, i) {
        var dx = (i - (n - 1) / 2) * 15;
        g.setAttribute('transform', 'translate(' + dx + ' 0) rotate(-15) scale(0.55) translate(-12 -12)');
      });
      var w = n * 15 + 12;
      refs.bubble.setAttribute('x', -w / 2);
      refs.bubble.setAttribute('width', w);
      refs.bubble.setAttribute('opacity', n ? 1 : 0);
    }
    function draw(inst) {
      I = inst;
      clearSvg(svgEl);
      svgEl.setAttribute('viewBox', '0 0 ' + I.VW + ' 232');
      refs = { spanners: [], nuts: [], tray: [], trails: [], locs: [] };
      var L = I.locs, last = L.length - 1, i;

      el('rect', { x: 8, y: Y - 62, width: I.VW - 16, height: 142, rx: 22, 'class': 'vg-ground' }, svgEl);
      el('line', { x1: L[0].x, y1: Y, x2: L[last].x, y2: Y, 'class': 'vg-road' }, svgEl);
      for (i = 0; i < last; i++) {
        var tr = el('line', { x1: L[i].x, y1: Y, x2: L[i + 1].x, y2: Y, 'class': 'vg-trail' }, svgEl);
        tr.style.setProperty('--len', String(L[i + 1].x - L[i].x));
        refs.trails.push(tr);
      }
      for (i = 0; i < last; i++) {
        var mx = (L[i].x + L[i + 1].x) / 2;
        el('polyline', { points: (mx - 2.5) + ',' + (Y - 3.5) + ' ' + (mx + 1.5) + ',' + Y + ' ' + (mx - 2.5) + ',' + (Y + 3.5), 'class': 'vg-chev' }, svgEl);
      }

      var shed = el('g', { transform: 'translate(' + L[0].x + ' ' + (Y + 8) + ')' }, svgEl);
      el('ellipse', { cx: 0, cy: 2, rx: 28, ry: 5, 'class': 'vg-shadow' }, shed);
      el('rect', { x: -20, y: -30, width: 40, height: 32, rx: 2, fill: '#fff', stroke: '#10243e', 'stroke-width': 2 }, shed);
      el('path', { d: 'M-26,-28 L0,-50 L26,-28 Z', fill: '#10243e', stroke: '#10243e', 'stroke-width': 2, 'stroke-linejoin': 'round' }, shed);
      el('rect', { x: -7, y: -16, width: 14, height: 18, rx: 1.5, fill: '#0e8f6b' }, shed);
      el('circle', { cx: 4, cy: -7, r: 1.2, fill: '#fff' }, shed);
      el('rect', { x: -16, y: -25, width: 7, height: 7, rx: 1, fill: '#e3f5ed', stroke: '#10243e', 'stroke-width': 1.3 }, shed);

      var gate = el('g', { transform: 'translate(' + L[last].x + ' ' + (Y + 8) + ')' }, svgEl);
      el('ellipse', { cx: 0, cy: 2, rx: 30, ry: 5, 'class': 'vg-shadow' }, gate);
      el('path', { d: 'M-21,-20 Q0,-34 21,-20 M-21,-6 H21 M-14,-24 V2 M-7,-27 V2 M0,-28 V2 M7,-27 V2 M14,-24 V2', stroke: '#10243e', 'stroke-width': 2, fill: 'none', 'stroke-linecap': 'round' }, gate);
      el('rect', { x: -28, y: -34, width: 7, height: 36, rx: 2, fill: '#10243e' }, gate);
      el('rect', { x: 21, y: -34, width: 7, height: 36, rx: 2, fill: '#10243e' }, gate);
      el('circle', { cx: -24.5, cy: -37, r: 4, fill: '#10243e' }, gate);
      el('circle', { cx: 24.5, cy: -37, r: 4, fill: '#10243e' }, gate);

      var mark = el('g', { 'class': 'vg-goal-mark', transform: 'translate(' + L[last].x + ' ' + (Y - 58) + ')' }, svgEl);
      el('circle', { r: 11, fill: '#0e8f6b' }, mark);
      el('path', { d: 'M-5,0 L-1.5,3.5 L5.5,-4', stroke: '#fff', 'stroke-width': 2.4, fill: 'none', 'stroke-linecap': 'round', 'stroke-linejoin': 'round' }, mark);
      refs.goal = mark;

      for (var k = 1; k < last; k++) {
        var lg = el('g', { 'class': 'vg-loc', transform: 'translate(' + L[k].x + ' ' + Y + ')' }, svgEl);
        el('circle', { r: 12, 'class': 'ring' }, lg);
        el('circle', { r: 3.5, 'class': 'dot' }, lg);
        refs.locs[k] = lg;
      }
      L.forEach(function (loc, idx) { label(svgEl, loc.x, 222, loc.name, (idx === 0 || idx === last) ? 'is-end' : '', I.narrow); });

      var byLoc = {};
      I.spanners.forEach(function (sp, idx) { (byLoc[sp.at] = byLoc[sp.at] || []).push(idx); });
      Object.keys(byLoc).forEach(function (key) {
        var list = byLoc[key], x0 = L[key].x;
        list.forEach(function (idx, j) {
          var dx = (j - (list.length - 1) / 2) * 22;
          var g = el('g', { 'class': 'vg-spanner' }, svgEl);
          el('ellipse', { cx: x0 + dx, cy: Y + 54, rx: 8, ry: 2.5, 'class': 'vg-shadow' }, g);
          wrench(g, x0 + dx, Y + 40, 0.92);
          refs.spanners[idx] = g;
        });
      });

      var nN = I.nuts.length, bw = nN * 24 + 12;
      el('rect', { x: L[last].x - bw / 2, y: Y + 28, width: bw, height: 26, rx: 6, 'class': 'vg-board' }, svgEl);
      I.nuts.forEach(function (nut, j) {
        var dx = (j - (nN - 1) / 2) * 24;
        var g = el('g', { 'class': 'vg-nut', transform: 'translate(' + (L[last].x + dx) + ' ' + (Y + 41) + ') scale(1.15)' }, svgEl);
        el('polygon', { points: '8,0 4,6.93 -4,6.93 -8,0 -4,-6.93 4,-6.93' }, g);
        el('circle', { r: 2.8 }, g);
        refs.nuts[j] = g;
      });

      var outer = el('g', { 'class': 'vg-man' }, svgEl);
      outer.style.transform = 'translate(' + manX(0) + 'px, ' + (Y - 6) + 'px)';
      drawMan(outer);
      refs.man = outer;
      refs.bubble = el('rect', { x: -12, y: -72, width: 24, height: 22, rx: 11, 'class': 'vg-bubble', opacity: 0 }, outer);
      refs.trayG = el('g', { transform: 'translate(0 -61)' }, outer);
    }
    function apply(st) {
      if (st.type === 'walk') {
        refs.man.style.transform = 'translate(' + manX(st.to) + 'px, ' + (Y - 6) + 'px)';
        refs.man.classList.remove('is-walking');
        void refs.man.getBoundingClientRect();
        refs.man.classList.add('is-walking');
        refs.trails[st.from].classList.add('is-walked');
        if (refs.locs[st.to]) { refs.locs[st.to].classList.add('is-visited'); }
      } else if (st.type === 'pickup') {
        refs.spanners[st.sp].classList.add('is-taken');
        var g = el('g', { 'class': 'vg-tray-wrench' }, refs.trayG);
        el('path', { d: WRENCH }, g);
        refs.tray.push(g);
        layoutTray();
      } else if (st.type === 'tighten') {
        refs.nuts[st.nut].classList.add('is-tight');
        if (refs.tray[st.slot]) { refs.tray[st.slot].classList.add('is-used'); }
      }
    }
    function done() { refs.goal.classList.add('is-on'); }
    return { draw: draw, apply: apply, done: done };
  }

  /* ================= Logistics ================= */
  var LG = { cargo: 26, sky: 50, top: 72, h: 138, tag: 86, bld: 132, road: 163, pkg: 186, plabel: 206, clabel: 228 };
  var PKG_COLORS = ['#257de0', '#f47230', '#6a4ce2', '#e24d8b'];

  function logisticsInstance(narrow) {
    var VW = narrow ? 380 : 760;
    var nC = narrow ? 2 : randInt(2, 3);
    var gap = 14, bw = (VW - 16 - gap * (nC - 1)) / nC;
    var cities = [], places = [];
    for (var c = 0; c < nC; c++) {
      var x0 = 8 + c * (bw + gap);
      var nLoc = narrow ? 1 : randInt(1, 2);
      var nP = nLoc + 1, idxs = [];
      for (var k = 0; k < nP; k++) {
        places.push({
          name: k === 0 ? 'airport' + (c + 1) : 'loc' + (c + 1) + 'abc'.charAt(k - 1),
          x: x0 + bw * (k + 0.5) / nP,
          city: c,
          airport: k === 0
        });
        idxs.push(places.length - 1);
      }
      cities.push({ name: 'city' + (c + 1), x0: x0, w: bw, places: idxs, airport: idxs[0] });
    }
    var trucks = cities.map(function (city, c) { return { name: 't' + (c + 1), city: c }; });
    var nPkg = narrow ? randInt(2, 3) : randInt(2, nC === 3 ? 3 : 4);
    var pkgs = [];
    for (var p = 0; p < nPkg; p++) {
      var from = randInt(0, places.length - 1), to;
      do { to = randInt(0, places.length - 1); } while (to === from);
      pkgs.push({ name: 'p' + (p + 1), from: from, goal: to, color: PKG_COLORS[p] });
    }
    /* make sure at least one package needs the airplane */
    if (!pkgs.some(function (q) { return places[q.from].city !== places[q.goal].city; })) {
      var q = pkgs[pkgs.length - 1];
      var other = cities[(places[q.from].city + 1) % nC];
      q.goal = pick(other.places);
    }
    var init = {
      trucks: cities.map(function (city) { return pick(city.places); }),
      truckDir: cities.map(function () { return 1; }),
      plane: pick(cities).airport,
      pkgAt: pkgs.map(function (q) { return q.from; }),
      pkgIn: pkgs.map(function () { return null; }),
      truckCargo: cities.map(function () { return []; }),
      planeCargo: []
    };
    return { kind: 'logistics', VW: VW, narrow: narrow, cities: cities, places: places, trucks: trucks, pkgs: pkgs, init: init };
  }

  /* A package-by-package Logistics strategy of the kind the LLM generated:
     truck to the airport, fly to the target city, truck to the target. */
  function logisticsSolve(I) {
    var st = clone(I.init), steps = [];
    function P(i) { return I.places[i].name; }
    function push(text, extra) {
      var s = { text: text, after: clone(st) };
      for (var k in extra || {}) { s[k] = extra[k]; }
      steps.push(s);
    }
    function truckTransfer(p, src, dst, c) {
      if (src === dst) { return; }
      var tn = I.trucks[c].name, cn = I.cities[c].name, pn = I.pkgs[p].name;
      if (st.trucks[c] !== src) {
        var from = st.trucks[c];
        st.trucks[c] = src;
        st.truckDir[c] = I.places[src].x > I.places[from].x ? 1 : -1;
        push('(drive-truck ' + tn + ' ' + P(from) + ' ' + P(src) + ' ' + cn + ')');
      }
      st.pkgAt[p] = -1; st.pkgIn[p] = 't' + c; st.truckCargo[c].push(p);
      push('(load-truck ' + pn + ' ' + tn + ' ' + P(src) + ')');
      st.trucks[c] = dst;
      st.truckDir[c] = I.places[dst].x > I.places[src].x ? 1 : -1;
      push('(drive-truck ' + tn + ' ' + P(src) + ' ' + P(dst) + ' ' + cn + ')');
      st.truckCargo[c] = st.truckCargo[c].filter(function (x) { return x !== p; });
      st.pkgAt[p] = dst; st.pkgIn[p] = null;
      push('(unload-truck ' + pn + ' ' + tn + ' ' + P(dst) + ')');
    }
    function airTransfer(p, a1, a2) {
      if (a1 === a2) { return; }
      var pn = I.pkgs[p].name;
      if (st.plane !== a1) {
        var from = st.plane;
        st.plane = a1;
        push('(fly-airplane plane1 ' + P(from) + ' ' + P(a1) + ')', { dir: I.places[a1].x > I.places[from].x ? 1 : -1 });
      }
      st.pkgAt[p] = -1; st.pkgIn[p] = 'plane'; st.planeCargo.push(p);
      push('(load-airplane ' + pn + ' plane1 ' + P(a1) + ')');
      st.plane = a2;
      push('(fly-airplane plane1 ' + P(a1) + ' ' + P(a2) + ')', { dir: I.places[a2].x > I.places[a1].x ? 1 : -1 });
      st.planeCargo = st.planeCargo.filter(function (x) { return x !== p; });
      st.pkgAt[p] = a2; st.pkgIn[p] = null;
      push('(unload-airplane ' + pn + ' plane1 ' + P(a2) + ')');
    }
    I.pkgs.forEach(function (q, p) {
      var src = st.pkgAt[p], dst = q.goal;
      if (src === dst) { return; }
      var sc = I.places[src].city, dc = I.places[dst].city;
      if (sc === dc) {
        truckTransfer(p, src, dst, sc);
      } else {
        var sa = I.cities[sc].airport, da = I.cities[dc].airport;
        truckTransfer(p, src, sa, sc);
        airTransfer(p, sa, da);
        truckTransfer(p, da, dst, dc);
      }
    });
    return steps;
  }

  function LogisticsView(svgEl) {
    var I, refs;
    function drawPlace(pl) {
      var g = el('g', { transform: 'translate(' + pl.x + ' ' + LG.bld + ')' }, svgEl);
      el('ellipse', { cx: 0, cy: 1, rx: 18, ry: 3.5, 'class': 'vg-shadow' }, g);
      if (pl.airport) {
        el('rect', { x: -3, y: -27, width: 6, height: 18, fill: '#10243e' }, g);
        el('rect', { x: -15, y: -10, width: 30, height: 10, rx: 1.5, fill: '#fff', stroke: '#10243e', 'stroke-width': 1.8 }, g);
        el('polygon', { points: '-9.5,-34 9.5,-34 6.5,-26 -6.5,-26', fill: '#10243e' }, g);
        el('rect', { x: -6, y: -32.2, width: 12, height: 3.2, rx: 1, fill: '#7ddde0' }, g);
      } else {
        el('rect', { x: -12, y: -18, width: 24, height: 18, rx: 1.5, fill: '#fff', stroke: '#10243e', 'stroke-width': 1.8 }, g);
        el('path', { d: 'M-16,-17 L0,-29 L16,-17 Z', fill: '#10243e', stroke: '#10243e', 'stroke-width': 1.5, 'stroke-linejoin': 'round' }, g);
        el('rect', { x: -3.5, y: -10, width: 7, height: 10, rx: 1, fill: '#3d5470' }, g);
      }
    }
    function draw(inst) {
      I = inst;
      clearSvg(svgEl);
      svgEl.setAttribute('viewBox', '0 0 ' + I.VW + ' 234');
      refs = { trucks: [], truckBodies: [], pkgs: [], tags: [] };

      /* flight route between the airports */
      var apts = I.cities.map(function (c) { return I.places[c.airport].x; });
      el('line', { x1: Math.min.apply(null, apts), y1: LG.sky, x2: Math.max.apply(null, apts), y2: LG.sky, 'class': 'vg-route' }, svgEl);
      apts.forEach(function (x) { el('circle', { cx: x, cy: LG.sky, r: 3.5, 'class': 'vg-route-dot' }, svgEl); });

      I.cities.forEach(function (city) {
        el('rect', { x: city.x0, y: LG.top, width: city.w, height: LG.h, rx: 18, 'class': 'vg-ground' }, svgEl);
        var xs = city.places.map(function (i) { return I.places[i].x; });
        el('line', { x1: xs[0], y1: LG.road, x2: xs[xs.length - 1], y2: LG.road, 'class': 'vg-road' }, svgEl);
        label(svgEl, city.x0 + city.w / 2, LG.clabel, city.name, 'is-end', I.narrow);
      });
      I.places.forEach(function (pl) {
        drawPlace(pl);
        var t = label(svgEl, pl.x, LG.plabel, pl.name, '', false);
        t.style.fontSize = I.narrow ? '14px' : '12px';
      });

      /* goal tags above each target location */
      I.places.forEach(function (pl, pi) {
        var here = [];
        I.pkgs.forEach(function (q, p) { if (q.goal === pi) { here.push(p); } });
        here.forEach(function (p, j) {
          var x = pl.x + (j - (here.length - 1) / 2) * 27;
          var g = el('g', { 'class': 'vg-tag', transform: 'translate(' + x + ' ' + LG.tag + ')' }, svgEl);
          g.style.setProperty('--c', I.pkgs[p].color);
          el('rect', { x: -12, y: -8, width: 24, height: 16, rx: 4 }, g);
          var tx = el('text', { x: 0, y: 3.8, 'text-anchor': 'middle' }, g);
          tx.textContent = I.pkgs[p].name;
          refs.tags[p] = g;
        });
      });

      I.trucks.forEach(function (tr, c) {
        var g = el('g', { 'class': 'vg-veh' }, svgEl);
        var body = el('g', {}, g);
        el('rect', { x: -22, y: -1.5, width: 44, height: 4, rx: 1.5, fill: '#10243e' }, body);
        el('rect', { x: -22, y: -20, width: 30, height: 19.5, rx: 2.5, fill: '#fff', stroke: '#10243e', 'stroke-width': 1.8 }, body);
        el('rect', { x: -21.1, y: -5.6, width: 28.2, height: 3, fill: '#36c793' }, body);
        el('path', { d: 'M8.5,-1 V-14 Q8.5,-15.5 10,-15.5 H16 L22,-8.5 V-1 Z', fill: '#10243e' }, body);
        el('path', { d: 'M11,-13.3 H15.2 L19.4,-8.6 H11 Z', fill: '#cfe9f2' }, body);
        el('rect', { x: 20.3, y: -6.2, width: 1.9, height: 2.3, rx: 0.6, fill: '#f2c96d' }, body);
        [-13, 13].forEach(function (wx) {
          el('circle', { cx: wx, cy: 3, r: 4.3, fill: '#10243e', stroke: '#fff', 'stroke-width': 1.2 }, body);
          el('circle', { cx: wx, cy: 3, r: 1.5, fill: '#c9d4dc' }, body);
        });
        refs.trucks[c] = g;
        refs.truckBodies[c] = body;
      });

      var plane = el('g', { 'class': 'vg-veh' }, svgEl);
      var body = el('g', {}, plane);
      el('rect', { x: -18, y: -3.8, width: 34, height: 7.6, rx: 3.8, fill: '#10243e' }, body);
      el('polygon', { points: '-5,-3 4,-3 -3,-18 -9,-18', fill: '#10243e' }, body);
      el('polygon', { points: '-5,3 4,3 -3,18 -9,18', fill: '#10243e' }, body);
      el('polygon', { points: '-16,-2 -12,-2 -15,-9 -19,-9', fill: '#10243e' }, body);
      el('polygon', { points: '-16,2 -12,2 -15,9 -19,9', fill: '#10243e' }, body);
      refs.plane = plane;
      refs.planeBody = body;

      I.pkgs.forEach(function (q) {
        var g = el('g', { 'class': 'vg-pkg' }, svgEl);
        el('rect', { x: -7, y: -7, width: 14, height: 14, rx: 2.5, fill: q.color }, g);
        el('path', { d: 'M-7,-1.5 H7', stroke: 'rgba(255,255,255,0.45)', 'stroke-width': 1.2 }, g);
        var tx = el('text', { x: 0, y: 3.4, 'text-anchor': 'middle' }, g);
        tx.textContent = q.name.slice(1);
        refs.pkgs.push(g);
      });
      render(I.init, 1);
    }
    function render(st, dir) {
      I.trucks.forEach(function (tr, c) {
        refs.trucks[c].style.transform = 'translate(' + I.places[st.trucks[c]].x + 'px, ' + (LG.road - 4) + 'px)';
        refs.truckBodies[c].setAttribute('transform', 'scale(' + st.truckDir[c] + ' 1)');
      });
      var px = I.places[st.plane].x;
      refs.plane.style.transform = 'translate(' + px + 'px, ' + LG.sky + 'px)';
      if (dir) { refs.planeBody.setAttribute('transform', 'scale(' + dir + ' 1)'); }
      var ground = {};
      I.pkgs.forEach(function (q, p) { if (st.pkgAt[p] >= 0) { (ground[st.pkgAt[p]] = ground[st.pkgAt[p]] || []).push(p); } });
      I.pkgs.forEach(function (q, p) {
        var x, y, s;
        if (st.pkgIn[p] === 'plane') {
          var j = st.planeCargo.indexOf(p), n = st.planeCargo.length;
          x = px + (j - (n - 1) / 2) * 12; y = LG.cargo; s = 0.8;
        } else if (st.pkgIn[p]) {
          var c = Number(st.pkgIn[p].slice(1)), cargo = st.truckCargo[c], jj = cargo.indexOf(p);
          x = I.places[st.trucks[c]].x + st.truckDir[c] * (-14 + jj * 8.5); y = LG.road - 16.5; s = 0.65;
        } else {
          var list = ground[st.pkgAt[p]], k = list.indexOf(p);
          x = I.places[st.pkgAt[p]].x + (k - (list.length - 1) / 2) * 17; y = LG.pkg; s = 1;
        }
        refs.pkgs[p].style.transform = 'translate(' + x + 'px, ' + y + 'px) scale(' + s + ')';
        var done = !st.pkgIn[p] && st.pkgAt[p] === q.goal;
        refs.tags[p].classList.toggle('is-done', done);
      });
    }
    function apply(step) { render(step.after, step.dir); }
    function done() {}
    return { draw: draw, apply: apply, done: done };
  }

  /* ================= Demo at the top ================= */
  var demoSvg = document.getElementById('vg-demo-svg');
  if (demoSvg) {
    var runBtn = document.getElementById('vg-run');
    var newBtn = document.getElementById('vg-new');
    var statusEl = document.getElementById('vg-status');
    var summaryEl = document.getElementById('vg-demo-summary');
    var domainEl = document.getElementById('vg-demo-domain');
    var planEl = document.getElementById('vg-demo-plan');
    var titleEl = document.getElementById('vg-demo-title');
    var logEl = document.getElementById('vg-log');
    var views = { spanner: SpannerView(demoSvg), logistics: LogisticsView(demoSvg) };
    var TEXT = {
      spanner: {
        domain: 'A man walks along a one-way path from the shed to the gate. On the way, he picks up spanners, which he needs to tighten the loose nuts at the gate. Each spanner can only be used once.',
        plan: 'The program follows the strategy that the LLM generated for Spanner. You can step through this strategy and the Lean program in detail further down.',
        title: 'A Spanner instance: a man walks along a one-way path from the shed to the gate, picks up spanners on the way and tightens the nuts at the gate.'
      },
      logistics: {
        domain: 'Packages have to be brought to their target locations, which are marked by dashed tags. Each city has a truck that drives between its locations, and an airplane flies between the airports.',
        plan: 'The program follows the strategy that the LLM generated for Logistics. It transports one package at a time: by truck to the airport of its city, by plane to the airport of the target city, and from there by truck to the target location.',
        title: 'A Logistics instance: cities with an airport and other locations, one truck per city, an airplane, and packages that must reach their target locations.'
      }
    };
    var domain = 'spanner', view = views.spanner;
    var inst, plan, timer = null, played = false;

    function isNarrow() { return demoSvg.getBoundingClientRect().width < 520; }
    function resetLog() {
      logEl.innerHTML = '';
      plan.forEach(function (st) {
        var li = document.createElement('li');
        li.textContent = st.text;
        logEl.appendChild(li);
      });
      logEl.scrollTop = 0;
    }
    function highlight(i) {
      var items = logEl.children;
      for (var j = 0; j < items.length; j++) { items[j].className = j < i ? 'is-done' : (j === i ? 'is-now' : ''); }
      var now = items[i];
      if (now) { logEl.scrollTop = Math.max(0, now.offsetTop - logEl.clientHeight / 2); }
    }
    /* pos: index of the last action carried out (-1: initial state). */
    var pos = -1;
    function stop() { if (timer) { clearTimeout(timer); timer = null; } }
    function delay(i) {
      if (inst.kind === 'logistics') { return 900; }
      return plan[i].type === 'walk' ? 560 : 420;
    }
    function isDone() { return pos >= plan.length - 1; }
    function setButtons() {
      if (timer) { runBtn.textContent = 'Pause'; }
      else if (isDone()) { runBtn.textContent = 'Run again'; }
      else if (pos >= 0) { runBtn.textContent = 'Continue'; }
      else { runBtn.textContent = 'Run the plan'; }
    }
    function reset() {
      stop();
      view.draw(inst);
      resetLog();
      pos = -1;
      demoSvg.getBoundingClientRect(); /* show the initial state before the first move */
    }
    function finish() {
      stop();
      view.done();
      highlight(plan.length);
      var what = inst.kind === 'spanner'
        ? (inst.nuts.length === 1 ? 'The nut is tightened' : 'All nuts are tightened')
        : 'All packages are at their target locations';
      statusEl.textContent = what + ' after ' + plan.length + ' actions.';
      setButtons();
    }
    function advance() {
      pos += 1;
      view.apply(plan[pos]);
      highlight(pos);
      statusEl.textContent = 'Action ' + (pos + 1) + ' of ' + plan.length + ': ' + plan[pos].text;
    }
    function tick() {
      advance();
      if (isDone()) { timer = setTimeout(finish, 500); }
      else { timer = setTimeout(tick, delay(pos)); }
      setButtons();
    }
    function run() {
      played = true;
      if (timer) { stop(); setButtons(); statusEl.textContent = 'Paused after action ' + (pos + 1) + ' of ' + plan.length + '.'; return; }
      if (isDone() || pos < 0) { reset(); }
      if (reduceMotion) {
        while (!isDone()) { advance(); }
        finish();
        return;
      }
      timer = setTimeout(tick, pos < 0 ? 450 : 150);
      setButtons();
    }
    function stepOnce() {
      played = true;
      stop();
      if (isDone()) { reset(); }
      advance();
      if (isDone()) { finish(); } else { setButtons(); }
    }
    function fresh() {
      stop();
      var narrow = isNarrow();
      if (domain === 'spanner') {
        inst = spannerInstance(narrow);
        plan = spannerSolve(inst).steps;
        var nl = inst.locs.length - 2, ns = inst.spanners.length, nn = inst.nuts.length;
        summaryEl.textContent = nl + ' locations, ' + ns + ' spanners, ' + nn + (nn === 1 ? ' nut' : ' nuts');
      } else {
        inst = logisticsInstance(narrow);
        plan = logisticsSolve(inst);
        summaryEl.textContent = inst.cities.length + ' cities, ' + inst.places.length + ' locations, ' + inst.pkgs.length + ' packages';
      }
      view = views[domain];
      reset();
      domainEl.textContent = TEXT[domain].domain;
      planEl.textContent = TEXT[domain].plan;
      titleEl.textContent = TEXT[domain].title;
      statusEl.textContent = 'New instance generated. The program computes a plan with ' + plan.length + ' actions for it.';
      setButtons();
    }

    runBtn.addEventListener('click', run);
    newBtn.addEventListener('click', fresh);
    document.getElementById('vg-step').addEventListener('click', stepOnce);
    var domBtns = document.querySelectorAll('#vg-domain button');
    Array.prototype.forEach.call(domBtns, function (b) {
      b.addEventListener('click', function () {
        domain = b.getAttribute('data-domain');
        Array.prototype.forEach.call(domBtns, function (o) { o.setAttribute('aria-pressed', o === b ? 'true' : 'false'); });
        played = true;
        fresh();
      });
    });
    fresh();

    if (!reduceMotion && 'IntersectionObserver' in window) {
      var io = new IntersectionObserver(function (entries) {
        entries.forEach(function (e) {
          if (e.isIntersecting && !played) { setTimeout(function () { if (!played) { run(); } }, 500); io.disconnect(); }
        });
      }, { threshold: 0.6 });
      io.observe(demoSvg);
    }
  }

  /* ================= Step-through figure ================= */
  var walkSvg = document.getElementById('vg-walk-svg');
  if (walkSvg) {
    var LINES = {
      strategy: { init: [0], pickup: [3, 4], stop: [6, 7], walk: [9, 10, 11], tighten: [13, 14, 15], 'return': [17] },
      lean: { init: [16, 18, 19, 21, 22, 23, 25], pickup: [5, 6, 7], stop: [8, 9], walk: [8, 10, 11, 12], tighten: [27, 28], 'return': [29] }
    };
    var wView = SpannerView(walkSvg);
    var wNow = document.getElementById('vg-walk-now');
    var wProg = document.getElementById('vg-walk-progress');
    var wNext = document.getElementById('vg-walk-next');
    var wPlay = document.getElementById('vg-walk-play');
    var wRestart = document.getElementById('vg-walk-restart');
    var wNew = document.getElementById('vg-walk-new');
    var wState = {
      current: document.getElementById('vg-ws-current'),
      carried: document.getElementById('vg-ws-carried'),
      used: document.getElementById('vg-ws-used'),
      plan: document.getElementById('vg-ws-plan')
    };
    var pres = document.querySelectorAll('.vg-walk-pre');
    var wInst, wTrace, wPos = -1, wTimer = null;

    function code(text) { return '<code>' + text + '</code>'; }
    function describe(t) {
      var s = t.state;
      switch (t.k) {
        case 'init': return 'The program finds the man and his starting location, so ' + code('current') + ' is the ' + s.current + '.';
        case 'pickup': return 'There is a spanner at ' + s.current + ', so the program adds ' + code(t.step.text) + ' to the plan.';
        case 'walk': return 'There is a link to the next location, so the program adds ' + code(t.step.text) + (s.current === 'gate' ? ' and reaches the gate.' : ' and continues from ' + s.current + '.');
        case 'stop': return 'No link leads away from the gate, so the program stops following the path.';
        case 'tighten': return 'For the next nut, the program chooses a carried spanner that has not been used yet and adds ' + code(t.step.text) + '.';
        default: return 'The program returns the plan, which consists of ' + s.plan + ' actions. All nuts are now tightened.';
      }
    }
    function setHighlight(k) {
      Array.prototype.forEach.call(pres, function (pre) {
        var lines = k ? LINES[pre.getAttribute('data-view')][k] : [];
        var spans = pre.querySelectorAll('.wl');
        pre.classList.toggle('has-hl', lines.length > 0);
        Array.prototype.forEach.call(spans, function (sp, i) {
          var on = lines.indexOf(i) >= 0;
          sp.classList.toggle('is-hl', on);
          sp.classList.remove('is-flash');
          if (on && !reduceMotion) { void sp.offsetWidth; sp.classList.add('is-flash'); }
        });
      });
    }
    function showState(s) {
      wState.current.textContent = s ? s.current : '–';
      wState.carried.textContent = s && s.carried.length ? s.carried.join(', ') : '–';
      wState.used.textContent = s && s.used.length ? s.used.join(', ') : '–';
      wState.plan.textContent = s ? s.plan + (s.plan === 1 ? ' action' : ' actions') : '–';
    }
    function stopPlay() {
      if (wTimer) { clearInterval(wTimer); wTimer = null; }
      wPlay.textContent = 'Play';
    }
    function update() {
      var t = wTrace[wPos];
      wNow.innerHTML = t ? describe(t) : 'Click <strong>Next step</strong> to start the program on this instance.';
      wProg.textContent = 'Step ' + (wPos + 1) + ' of ' + wTrace.length;
      setHighlight(t ? t.k : null);
      showState(t ? t.state : null);
      var end = wPos >= wTrace.length - 1;
      wNext.disabled = end;
      wPlay.disabled = end;
      if (end) { stopPlay(); }
    }
    function step() {
      if (wPos >= wTrace.length - 1) { return; }
      wPos += 1;
      var t = wTrace[wPos];
      if (t.step) { wView.apply(t.step); }
      if (t.k === 'return') { wView.done(); }
      update();
    }
    function restart() {
      stopPlay();
      wView.draw(wInst);
      wPos = -1;
      update();
    }
    function freshWalk() {
      wInst = spannerInstance(true);
      wTrace = spannerSolve(wInst).trace;
      restart();
    }
    wNext.addEventListener('click', function () { stopPlay(); step(); });
    wPlay.addEventListener('click', function () {
      if (wTimer) { stopPlay(); return; }
      wPlay.textContent = 'Pause';
      step();
      wTimer = setInterval(step, reduceMotion ? 1600 : 1300);
    });
    wRestart.addEventListener('click', restart);
    wNew.addEventListener('click', freshWalk);

    var viewBtns = document.querySelectorAll('#vg-walk-view button');
    Array.prototype.forEach.call(viewBtns, function (b) {
      b.addEventListener('click', function () {
        var v = b.getAttribute('data-view');
        Array.prototype.forEach.call(viewBtns, function (o) { o.setAttribute('aria-pressed', o === b ? 'true' : 'false'); });
        Array.prototype.forEach.call(pres, function (pre) { pre.hidden = pre.getAttribute('data-view') !== v; });
      });
    });
    freshWalk();
  }

  /* ---------------- Testing versus proof: figures ---------------- */
  /* All instances in this figure are illustrative. */
  function spaceLayout(o) {
    var seed = o.seed, dots = [];
    function rnd() { seed = (seed * 16807) % 2147483647; return (seed - 1) / 2147483646; }
    function nd(e, x, y) { var dx = (x - e.cx) / e.rx, dy = (y - e.cy) / e.ry; return Math.sqrt(dx * dx + dy * dy); }
    for (var r = 0; r < o.rows; r++) {
      for (var c = 0; c < o.cols; c++) {
        var x = o.x0 + c * o.dx + (rnd() - 0.5) * o.dx * 0.4 + (r % 2 ? o.dx * 0.25 : 0);
        var y = o.y0 + r * o.dy + (rnd() - 0.5) * o.dy * 0.35;
        if (x > o.xmax) { continue; }
        if ((o.free || []).some(function (b) { return x > b[0] - 7 && x < b[2] + 7 && y > b[1] - 7 && y < b[3] + 7; })) { continue; }
        var dr = nd(o.reg, x, y), dt = nd(o.test, x, y);
        if (dr > 0.88 && dr < 1.12) { continue; }
        if (dr < 1 && dt > 0.8 && dt < 1.24) { continue; }
        dots.push({ x: x, y: y, valid: dr < 1, tested: dr < 1 && dt < 1 });
      }
    }
    return dots;
  }
  function drawDot(parent, d, r) {
    var g = el('g', { 'class': 'vs-dot', transform: 'translate(' + d.x.toFixed(1) + ' ' + d.y.toFixed(1) + ')' }, parent);
    el('circle', { r: r * 1.9, 'class': 'vs-hit' }, g);
    el('circle', { r: r, 'class': 'vs-core' }, g);
    var s = r / 6;
    el('path', { d: 'M' + (-2.6 * s) + ',' + (0.2 * s) + ' L' + (-0.8 * s) + ',' + (2.1 * s) + ' L' + (2.8 * s) + ',' + (-2 * s), 'class': 'vs-mark vs-check' }, g);
    el('path', { d: 'M' + (-2.3 * s) + ',' + (-2.3 * s) + ' L' + (2.3 * s) + ',' + (2.3 * s) + ' M' + (2.3 * s) + ',' + (-2.3 * s) + ' L' + (-2.3 * s) + ',' + (2.3 * s), 'class': 'vs-mark vs-cross' }, g);
    return g;
  }
  function vsText(parent, x, y, text, cls, anchor) {
    var t = el('text', { x: x, y: y, 'class': 'vs-label' + (cls ? ' ' + cls : ''), 'text-anchor': anchor || 'start' }, parent);
    t.textContent = text;
    return t;
  }

  /* ---- compact figure next to the text ---- */
  var smallSvg = document.getElementById('vg-space-small');
  if (smallSvg) {
    var PW = 222;
    [['Testing', 0], ['Proof', 1]].forEach(function (p) {
      var g = el('g', { transform: 'translate(' + (p[1] * 238) + ' 0)' }, smallSvg);
      var reg = { cx: PW / 2, cy: 140, rx: 92, ry: 72 }, test = { cx: 76, cy: 132, rx: 36, ry: 30 };
      vsText(g, 4, 18, p[0], 'vs-title');
      el('rect', { x: 2, y: 30, width: PW - 4, height: 214, rx: 14, 'class': 'vs-all' }, g);
      el('ellipse', { cx: reg.cx, cy: reg.cy, rx: reg.rx, ry: reg.ry, 'class': 'vs-region vs-on' }, g);
      if (p[1] === 0) { el('ellipse', { cx: test.cx, cy: test.cy, rx: test.rx, ry: test.ry, 'class': 'vs-test vs-on' }, g); }
      spaceLayout({ seed: 5, rows: 9, cols: 10, x0: 16, y0: 46, dx: 20.5, dy: 22.5, xmax: PW - 12, reg: reg, test: test }).forEach(function (d) {
        var st = !d.valid ? 'invalid' : (p[1] === 1 || d.tested ? 'ok' : 'unknown');
        drawDot(g, d, 5).setAttribute('class', 'vs-dot is-' + st);
      });
    });
  }

  /* ---- detailed example: three views of the same instances ---- */
  var panels = document.querySelectorAll('.vs-panel svg');
  if (panels.length === 3) {
    var REG = { cx: 236, cy: 168, rx: 160, ry: 98 }, TEST = { cx: 172, cy: 160, rx: 64, ry: 50 };
    var RL = { x: REG.cx, y: REG.cy + REG.ry - 22 }, TL = { x: TEST.cx, y: TEST.cy - TEST.ry - 9 };
    var dots = spaceLayout({ seed: 11, rows: 10, cols: 17, x0: 24, y0: 54, dx: 25.5, dy: 24.5, xmax: 444, reg: REG, test: TEST,
      free: [[RL.x - 78, RL.y - 15, RL.x + 78, RL.y + 5], [TL.x - 34, TL.y - 15, TL.x + 34, TL.y + 5]] });
    var seed2 = 3;
    function rnd2() { seed2 = (seed2 * 16807) % 2147483647; return (seed2 - 1) / 2147483646; }
    function ri(a, b) { return a + Math.floor(rnd2() * (b - a + 1)); }
    function synthValid(small, dup) {
      var nLoc = small ? ri(2, 4) : ri(4, 9), nNut, nSp, spat = [], free = [], i;
      if (dup) { nSp = ri(2, 3); nNut = nSp; nLoc = Math.max(nLoc, nSp); }      /* every spanner is needed */
      else { nNut = small ? ri(1, 2) : ri(1, 4); nSp = Math.min(nLoc, nNut + ri(0, 2)); }
      for (i = 1; i <= nLoc; i++) { free.push(i); }
      for (i = 0; i < nSp; i++) {
        if (dup && i === 1) { spat.push(spat[0]); continue; }                   /* two spanners at one location */
        var k = ri(0, free.length - 1); spat.push(free[k]); free.splice(k, 1);
      }
      return { kind: dup ? 'fail' : 'synth', nLoc: nLoc, spat: spat, nuts: nNut };
    }
    var INVALID = [
      ['fewer', 'there are fewer spanners than nuts, so the instance cannot be solved'],
      ['cycle', 'the links between the locations form a cycle'],
      ['empty', 'the goal is empty']
    ];
    var ti = 0, fi = 0, oi = 0, ii = 0;
    var untested = dots.filter(function (d) { return d.valid && !d.tested; });
    untested.forEach(function (d, k) { if (k % 5 === 2 && fi < 8) { d.inst = synthValid(false, true); fi++; } });
    dots.forEach(function (d) {
      if (d.inst) { return; }
      if (d.tested) { d.inst = synthValid(true, false); d.inst.kind = 'test'; }
      else if (d.valid) { d.inst = synthValid(false, false); }
      else {
        var inv = INVALID[ii++ % 3], base = synthValid(false, false);
        if (inv[0] === 'fewer') { base.nuts = base.spat.length + ri(1, 2); }
        if (inv[0] === 'cycle') { base.nLoc = Math.max(base.nLoc, 3); base.cycle = [base.nLoc, ri(1, base.nLoc - 2)]; }
        if (inv[0] === 'empty') { base.emptyGoal = true; }
        base.kind = 'invalid'; base.reason = inv[1];
        d.inst = base;
      }
    });
    function status(d, p) {
      if (!d.valid) { return 'invalid'; }
      if (p === 2) { return 'ok'; }
      if (d.tested) { return 'ok'; }
      if (p === 1 && d.inst.kind === 'fail') { return 'fail'; }
      return 'unknown';
    }
    var rings = [], dotEls = [[], [], []];
    Array.prototype.forEach.call(panels, function (svgP, p) {
      el('rect', { x: 6, y: 36, width: 448, height: 262, rx: 16, 'class': 'vs-all' }, svgP);
      vsText(svgP, 20, 25, 'All Spanner instances', 'vs-big');
      el('ellipse', { cx: REG.cx, cy: REG.cy, rx: REG.rx, ry: REG.ry, 'class': 'vs-region vs-on' }, svgP);
      vsText(svgP, RL.x, RL.y, 'Domain constraints', 'vs-big vs-label-region vs-on', 'middle');
      el('ellipse', { cx: TEST.cx, cy: TEST.cy, rx: TEST.rx, ry: TEST.ry, 'class': 'vs-test ' + (p < 2 ? 'vs-on' : 'vs-faint') }, svgP);
      vsText(svgP, TL.x, TL.y, 'Test set', 'vs-big vs-label-test ' + (p < 2 ? 'vs-on' : 'vs-faint'), 'middle');
      rings.push(el('circle', { r: 11.5, 'class': 'vs-ring' }, svgP));
      dots.forEach(function (d, i) {
        var g = drawDot(svgP, d, 6.2);
        g.setAttribute('class', 'vs-dot is-' + status(d, p));
        g.addEventListener('mouseenter', function () { select(i); });
        g.addEventListener('click', function () { select(i); });
        dotEls[p].push(g);
      });
    });

    var mini = document.getElementById('vg-space-mini');
    var exText = document.getElementById('vg-space-ex-text');
    var chips = document.querySelectorAll('#vg-space-status [data-p]');
    function drawMini(inst) {
      clearSvg(mini);
      var Ym = 30, x0 = 34, x1 = 406, n = inst.nLoc, i;
      var xs = [x0]; for (i = 1; i <= n; i++) { xs.push(x0 + i * (x1 - x0) / (n + 1)); } xs.push(x1);
      el('line', { x1: x0, y1: Ym, x2: x1, y2: Ym, 'class': 'vm-road' }, mini);
      if (inst.cycle) {
        var a = xs[inst.cycle[0]], b = xs[inst.cycle[1]];
        el('path', { d: 'M' + a + ',' + (Ym - 8) + ' Q' + ((a + b) / 2) + ',' + (Ym - 30) + ' ' + b + ',' + (Ym - 8), 'class': 'vm-cycle' }, mini);
        el('polyline', { points: (b + 6) + ',' + (Ym - 16) + ' ' + b + ',' + (Ym - 8) + ' ' + (b + 9) + ',' + (Ym - 9), 'class': 'vm-cycle' }, mini);
      }
      var shed = el('g', { transform: 'translate(' + x0 + ' ' + (Ym + 6) + ') scale(0.55)' }, mini);
      el('rect', { x: -20, y: -30, width: 40, height: 32, rx: 2, fill: '#fff', stroke: '#10243e', 'stroke-width': 2.8 }, shed);
      el('path', { d: 'M-26,-28 L0,-50 L26,-28 Z', fill: '#10243e' }, shed);
      var gate = el('g', { transform: 'translate(' + x1 + ' ' + (Ym + 6) + ') scale(0.55)' }, mini);
      el('rect', { x: -28, y: -34, width: 7, height: 36, rx: 2, fill: '#10243e' }, gate);
      el('rect', { x: 21, y: -34, width: 7, height: 36, rx: 2, fill: '#10243e' }, gate);
      el('path', { d: 'M-21,-20 Q0,-34 21,-20 M-21,-6 H21 M-10,-26 V2 M0,-28 V2 M10,-26 V2', stroke: '#10243e', 'stroke-width': 2.8, fill: 'none' }, gate);
      var r = n > 16 ? 3.5 : 6;
      for (i = 1; i <= n; i++) { el('circle', { cx: xs[i], cy: Ym, r: r, 'class': 'vm-node' }, mini); }
      var byLoc = {};
      inst.spat.forEach(function (l) { byLoc[l] = (byLoc[l] || 0) + 1; });
      Object.keys(byLoc).forEach(function (l) {
        var cnt = byLoc[l];
        for (var j = 0; j < cnt; j++) {
          var w = wrench(mini, xs[l] + (j - (cnt - 1) / 2) * 15, Ym + 21, 0.62);
          if (cnt > 1 && inst.kind === 'fail') { w.setAttribute('class', 'vg-wrench vm-dup'); }
        }
      });
      for (var q = 0; q < inst.nuts; q++) {
        var ng = el('g', { 'class': 'vm-nut' + (inst.emptyGoal ? ' vm-faded' : ''), transform: 'translate(' + (x1 + (q - (inst.nuts - 1) / 2) * 15) + ' ' + (Ym + 22) + ') scale(0.75)' }, mini);
        el('polygon', { points: '8,0 4,6.93 -4,6.93 -8,0 -4,-6.93 4,-6.93' }, ng);
        el('circle', { r: 2.8 }, ng);
      }
    }
    function pl(n, w) { return n + ' ' + w + (n === 1 ? '' : 's'); }
    function describe(inst) {
      var size = pl(inst.nLoc, 'location') + ' between the start and the goal location, ' + pl(inst.spat.length, 'spanner') + ' and ' + pl(inst.nuts, 'nut');
      if (inst.kind === 'invalid') { return 'An instance outside the domain constraints, because ' + inst.reason + '.'; }
      if (inst.kind === 'test') { return 'In the test set: ' + size + ', with at most one spanner per location.'; }
      if (inst.kind === 'fail') { return 'Not in the test set: ' + size + '. Two spanners lie at the same location and every spanner is needed, so the plan with the bug fails here.'; }
      return 'Not in the test set: ' + size + '.';
    }
    var STATUS = {
      ok: ['solved', 'is-ok'], fail: ['fails', 'is-fail'], unknown: ['unknown', 'is-unknown'], invalid: ['not required', 'is-invalid']
    };
    function select(i) {
      var d = dots[i];
      rings.forEach(function (rg) { rg.setAttribute('cx', d.x.toFixed(1)); rg.setAttribute('cy', d.y.toFixed(1)); });
      drawMini(d.inst);
      exText.textContent = describe(d.inst);
      Array.prototype.forEach.call(chips, function (ch) {
        var p = Number(ch.getAttribute('data-p')), st = status(d, p);
        if (p === 2 && st === 'ok') { st = 'ok'; }
        ch.querySelector('b').textContent = STATUS[st][0];
        ch.className = 'vs-chip ' + STATUS[st][1];
      });
    }
    var first = 0;
    dots.some(function (d, i) { if (d.inst.kind === 'fail') { first = i; return true; } return false; });
    select(first);
  }

  /* ---------------- Data ---------------- */
  var data = [];
  try { data = JSON.parse(document.getElementById('vg-data').textContent) || []; } catch (err) { data = []; }

  /* ---------------- Cost table toggle ---------------- */
  var seg = document.querySelectorAll('#vg-cost-seg button');
  Array.prototype.forEach.call(seg, function (b) {
    b.addEventListener('click', function () {
      var anon = b.getAttribute('data-mode') === 'anon';
      Array.prototype.forEach.call(seg, function (o) { o.setAttribute('aria-pressed', o === b ? 'true' : 'false'); });
      var rows = document.querySelectorAll('#vg-cost tbody tr, #vg-cost tfoot tr');
      Array.prototype.forEach.call(rows, function (r) {
        var t = r.getAttribute(anon ? 'data-time-anon' : 'data-time');
        var c = r.getAttribute(anon ? 'data-calls-anon' : 'data-calls');
        var bar = r.querySelector('.vg-bar');
        if (bar) { bar.style.width = (100 * Number(t) / 125).toFixed(1) + '%'; }
        r.querySelector('.vg-bar-val').textContent = t + ' min';
        r.querySelector('td.num').textContent = c;
      });
    });
  });

  /* ---------------- Runtime dot plot ---------------- */
  var chart = document.getElementById('vg-runtime');
  var tip = document.getElementById('vg-tip');
  function fmt(v) { return v < 1 ? v.toFixed(v < 0.1 ? 3 : 2) : (v < 10 ? v.toFixed(2) : v.toFixed(1)); }
  function drawChart() {
    var old = chart.querySelector('svg');
    if (old) { chart.removeChild(old); }
    tip.hidden = true;
    var rows = data.filter(function (d) { return d.lama_time != null && d.gp_time != null; })
                   .sort(function (a, b) { return b.lama_time - a.lama_time; });
    var W = Math.max(300, Math.round(chart.clientWidth || 720));
    var narrow = W < 560;
    var top = 8, rowH = 30, left = narrow ? 94 : 112, right = narrow ? W - 30 : W - 94;
    var H = top + rows.length * rowH + 34;
    var lo = -2, hi = 3;
    function sx(v) { return left + (Math.log10(v) - lo) / (hi - lo) * (right - left); }
    var c = el('svg', { viewBox: '0 0 ' + W + ' ' + H, width: W, height: H, role: 'img', 'aria-label': 'Mean time per instance in seconds for the verified generalized plans and for LAMA, per domain, on a log scale. The numbers are in the table below the chart.' });
    chart.insertBefore(c, tip);
    var axisY = top + rows.length * rowH + 6;
    for (var p = lo; p <= hi; p++) {
      var gx = sx(Math.pow(10, p));
      el('line', { x1: gx, y1: top, x2: gx, y2: axisY, 'class': 'grid' }, c);
      var lab = el('text', { x: gx, y: axisY + 18, 'text-anchor': 'middle', 'class': 'ax-label' }, c);
      var txt = p < 0 ? Math.pow(10, p).toFixed(-p) : String(Math.pow(10, p));
      lab.textContent = (narrow && p < hi) ? txt : txt + ' s';
    }
    rows.forEach(function (d, i) {
      var cy = top + i * rowH + rowH / 2;
      var name = el('text', { x: left - 12, y: cy + 4.5, 'text-anchor': 'end', 'class': 'row-label' }, c);
      name.textContent = d.name;
      var xa = sx(d.gp_time), xb = sx(d.lama_time);
      el('line', { x1: Math.min(xa, xb), y1: cy, x2: Math.max(xa, xb), y2: cy, 'class': 'link' }, c);
      var close = Math.abs(xa - xb) < 9, dy = close ? 4.5 : 0;
      el('circle', { cx: xb, cy: cy - dy, r: 5.5, fill: '#257de0', stroke: '#fff', 'stroke-width': 2 }, c);
      el('circle', { cx: xa, cy: cy + dy, r: 5.5, fill: '#0e8f6b', stroke: '#fff', 'stroke-width': 2 }, c);
      if (!narrow && d.lama_solved < d.test) {
        var note = el('text', { x: right + 14, y: cy + 4, 'class': 'row-note' }, c);
        note.textContent = 'LAMA ' + d.lama_solved + '/' + d.test;
      }
      var hit = el('rect', { x: 0, y: cy - rowH / 2, width: W, height: rowH, 'class': 'hit', tabindex: 0,
        'aria-label': d.name + ': verified plan ' + fmt(d.gp_time) + ' seconds, LAMA ' + fmt(d.lama_time) + ' seconds' }, c);
      function show() {
        tip.innerHTML = '<strong>' + d.name + '</strong>' +
          '<div class="tip-row"><span><i class="vg-dot" style="background:#0e8f6b"></i>Verified plan</span><span>' + fmt(d.gp_time) + ' s</span></div>' +
          '<div class="tip-row"><span><i class="vg-dot" style="background:#257de0"></i>LAMA</span><span>' + fmt(d.lama_time) + ' s</span></div>' +
          '<div class="tip-row"><span>Time vs LAMA (geo. mean)</span><span>' + (typeof d.time_ratio === 'number' ? d.time_ratio.toFixed(2) : d.time_ratio) + '×</span></div>' +
          '<div class="tip-row"><span>Solved by LAMA</span><span>' + d.lama_solved + ' of ' + d.test + '</span></div>' +
          '<div class="tip-row"><span>Plan length vs LAMA</span><span>' + d.len_ratio.toFixed(2) + '×</span></div>';
        tip.hidden = false;
        var tx = Math.min(Math.max(xa, xb) + 16, W - tip.offsetWidth - 4);
        if (tx < 0) { tx = 4; }
        var ty = cy + rowH / 2 + 4;
        if (ty + tip.offsetHeight > H) { ty = cy - rowH / 2 - tip.offsetHeight - 4; }
        tip.style.left = tx + 'px';
        tip.style.top = ty + 'px';
      }
      function hide() { tip.hidden = true; }
      hit.addEventListener('mouseenter', show);
      hit.addEventListener('mouseleave', hide);
      hit.addEventListener('focus', show);
      hit.addEventListener('blur', hide);
    });
  }
  if (chart && data.length) {
    drawChart();
    var lastW = chart.clientWidth, rt = null;
    window.addEventListener('resize', function () {
      clearTimeout(rt);
      rt = setTimeout(function () { if (chart.clientWidth !== lastW) { lastW = chart.clientWidth; drawChart(); } }, 150);
    });
  }

  /* ---------------- Section nav highlight ---------------- */
  var navLinks = Array.prototype.slice.call(document.querySelectorAll('.vg-nav a'));
  if ('IntersectionObserver' in window && navLinks.length) {
    var byId = {};
    navLinks.forEach(function (a) { byId[a.getAttribute('href').slice(1)] = a; });
    var spy = new IntersectionObserver(function (entries) {
      entries.forEach(function (e) {
        if (e.isIntersecting) {
          navLinks.forEach(function (a) { a.removeAttribute('aria-current'); });
          var a = byId[e.target.id];
          if (a) { a.setAttribute('aria-current', 'true'); }
        }
      });
    }, { rootMargin: '-45% 0px -50% 0px' });
    Object.keys(byId).forEach(function (id) { var s = document.getElementById(id); if (s) { spy.observe(s); } });
  }

  /* ---------------- Copy BibTeX ---------------- */
  var copyBtn = document.getElementById('vg-copy');
  if (copyBtn) {
    copyBtn.addEventListener('click', function () {
      var text = document.getElementById('vg-bibtex').textContent;
      function done() { copyBtn.textContent = 'Copied'; setTimeout(function () { copyBtn.textContent = 'Copy BibTeX'; }, 1800); }
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).then(done, function () { copyBtn.textContent = 'Select the text to copy'; });
      } else {
        var r = document.createRange();
        r.selectNodeContents(document.getElementById('vg-bibtex'));
        var sel = window.getSelection();
        sel.removeAllRanges();
        sel.addRange(r);
        copyBtn.textContent = 'Press Ctrl+C to copy';
      }
    });
  }
})();
</script>
{% endraw %}
</div>
