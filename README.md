# DNIN – Nursing Clinical Simulations

2.5D browser simulation games for Diploma in Nursing students. Students move a nurse around the ward with
the joystick or arrow keys, go to each task location and press **INTERACT**. Each task is a clinical decision
question with feedback and a rationale. Works on phones (touch joystick) and computers (arrow keys/WASD + E/Space).

| File | Content |
|---|---|
| `index.html` | Menu page listing all simulations |
| `hyperthermia.html` | Hyperthermia related to viral infection (Medical Ward 3, Mr Ali, 34) |
| `pain.html` | Acute pain related to physical injury agent – surgical incision (Surgical Ward 2, Mrs Siti, 45, post-op day 1 open appendicectomy) |
| `quiz.html` | Ward Quiz Challenge: 10/20/30 timed MCQs (DNIN 4113 Revision – 46 questions, Hyperthermia, Pain Management or Mixed) with points, streaks and rationales |

## Hyperthermia – tasks
| # | Task | Location | Type |
|---|---|---|---|
| 1 | Assess for signs of chills, sweating and general discomfort | Bed 5 | Independent |
| 2 | Monitor vital signs (especially temperature), respiration and pulse 3–4-hourly | Vital Signs Trolley → Bed | Independent |
| 3 | Tepid sponging only when appropriate, for comfort | Sink & Basin → Bed | Independent |
| 4 | Switch on fan / lower air-conditioner temperature | Air-con & Fan Panel | Independent |
| 5 | Light clothing / remove excessive clothing | Linen Cupboard → Bed | Independent |
| 6 | Antipyretic (paracetamol 1 g) as prescribed | Medication Trolley → Bed | Collaborative |
| 7 | Encourage adequate oral fluid intake if not contraindicated | Bedside Locker | Independent |
| 8 | Document the patient's response | Nurses' Station | Independent |
| 9 | Report abnormal findings to the doctor | Dr Kumar | Independent |

## Pain management – tasks
| # | Task | Location | Type |
|---|---|---|---|
| 1 | Assess location, duration, characteristics, aggravating/relieving factors | Bed 3 | Independent |
| 2 | Monitor vital signs (BP, pulse, respiratory rate) | Vital Signs Trolley → Bed | Independent |
| 3 | Assist the staff nurse to give IV Paracetamol 1 g TDS | Medication Trolley → Bed | Collaborative |
| 4 | Comfortable position (semi-Fowler's) | Linen Cupboard → Bed | Independent |
| 5 | Calm and comfortable environment | Light & Air-con Panel | Independent |
| 6 | Relaxation and slow breathing techniques | Bedside Locker | Independent |
| 7 | Document the patient's response | Nurses' Station | Independent |
| 8 | Report abnormal findings to the doctor | Dr Lee | Independent |

## Sharing with students (free)
**GitHub Pages:** repository **Settings → Pages → Source: Deploy from a branch → `main` / root → Save**.
Link: `https://sharifahmanaf91-gif.github.io/DNIN/`

## Editing the quiz questions
Questions are in the `BANK` list at the top of the script in `quiz.html`. Each question is
`{q:'question', o:['A','B','C','D'], a:INDEX_OF_CORRECT (0-3), e:'rationale'}`. Options are shuffled automatically.

## Editing the content
All questions, options, rationales and vital sign values are in the `M` list inside each game file
(search for `const M=[`). Each option is `['text', 1]` for correct or `['text', 0, 'why it is wrong']` for incorrect.
To add a new simulation, copy a game file, change the case and the `M` list, and add a card to `index.html`.

> Note: Doses and values are teaching examples. Always follow the doctor's prescription and hospital protocol.
