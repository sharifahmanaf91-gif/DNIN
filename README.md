# DNIN – Nursing Clinical Simulations

2.5D browser simulation games for Diploma in Nursing students. Students move a nurse around the ward with
the joystick or arrow keys, go to each task location and press **INTERACT**. Each task is a clinical decision
question with feedback and a rationale. Works on phones (touch joystick) and computers (arrow keys/WASD + E/Space).

| File | Content |
|---|---|
| `index.html` | Menu page listing all simulations |
| `hyperthermia.html` | Hyperthermia related to viral infection (Medical Ward 3, Mr Ali, 34) |
| `pain.html` | Acute pain related to physical injury agent – surgical incision (Surgical Ward 2, Mrs Siti, 45, post-op day 1 open appendicectomy) |

## Hyperthermia – tasks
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

## Pain management – tasks
| # | Task | Location | Type |
|---|---|---|---|
| 1 | Pain assessment: PQRST and numerical rating scale (0–10) | Bed 3 | Independent |
| 2 | Vital signs with pain as the fifth vital sign | Vital Signs Trolley → Bed | Independent |
| 3 | Hand hygiene and surgical wound inspection | Sink & Basin → Bed | Independent |
| 4 | IV Tramadol 50 mg PRN + regular paracetamol (multimodal) | Medication Trolley → Bed | Collaborative |
| 5 | Semi-Fowler's position, knees flexed, pillow splinting | Linen Cupboard → Bed | Independent |
| 6 | Quiet, dim, comfortable environment; cluster care | Light & Air-con Panel | Independent |
| 7 | Deep breathing, relaxation and distraction (music) | Bedside Locker | Independent |
| 8 | Re-evaluation, documentation, early mobilisation, escalation | Nurses' Station | Independent |

## Sharing with students (free)
**GitHub Pages:** repository **Settings → Pages → Source: Deploy from a branch → `main` / root → Save**.
Link: `https://sharifahmanaf91-gif.github.io/DNIN/`

## Editing the content
All questions, options, rationales and vital sign values are in the `M` list inside each game file
(search for `const M=[`). Each option is `['text', 1]` for correct or `['text', 0, 'why it is wrong']` for incorrect.
To add a new simulation, copy a game file, change the case and the `M` list, and add a card to `index.html`.

> Note: Doses and values are teaching examples. Always follow the doctor's prescription and hospital protocol.
