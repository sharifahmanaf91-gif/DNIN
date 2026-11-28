# DNIN – Hyperthermia Clinical Simulation

A 2.5D browser simulation game for Diploma in Nursing students on the nursing management of
**Hyperthermia related to viral infection** (adult patient, Medical Ward 3, Bed 5).

Students move a nurse with the joystick or arrow keys, go to each task location and press **INTERACT**.
Each task is a clinical decision question with feedback and a rationale.

| # | Task | Location | Type |
|---|---|---|---|
| 1 | Assess for chills, rigors, diaphoresis and discomfort | Bed 5 | Independent |
| 2 | Monitor vital signs 4-hourly and document | Vital Signs Trolley → Bed | Independent |
| 3 | Tepid sponging for comfort (lukewarm water) | Sink & Basin → Bed | Independent |
| 4 | Fan (not directed at patient) / lower air-con temperature | Air-con & Fan Panel | Independent |
| 5 | Light clothing, change damp linen | Linen Cupboard → Bed | Independent |
| 6 | Paracetamol 1 g PO as prescribed (max 4 g/24 h) | Medication Trolley → Bed | Collaborative |
| 7 | Oral fluids 2–3 L/day and intake-output chart | Bedside Locker | Independent |
| 8 | Evaluation, documentation and escalation | Nurses' Station | Independent |

## Features
- The patient changes state: rigors → diaphoresis → comfortable; vital signs update after each intervention.
- Yellow guidance arrow with distance, mini map, stars (★ for a correct first attempt) and a Progress page.
- End-of-shift summary: nursing diagnosis, evaluation, and a table of interventions with rationales.
- Works on phones (touch joystick) and computers (arrow keys/WASD + E/Space).

## Sharing with students (free)
It is a single file, `index.html`, with nothing to install.

1. **GitHub Pages:** repository **Settings → Pages → Source: Deploy from a branch → `main` / root → Save**.
   Link: `https://sharifahmanaf91-gif.github.io/DNIN/`
2. Or open `index.html` directly in Chrome.

## Editing the content
All questions, options, rationales and vital sign values are in the `M` list inside `index.html`
(search for `const M=[`). Each option is `['text', 1]` for correct or `['text', 0, 'why it is wrong']` for incorrect.

> Note: Doses and values are teaching examples. Always follow the doctor's prescription and hospital protocol.
