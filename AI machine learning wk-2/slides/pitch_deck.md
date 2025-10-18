```markdown
# Pitch Deck — Learning-Gap Detector (Slide content)

Slide 1 — Title
- Learning-Gap Detector
- "Predict topic-level mastery to support SDG 4 — Quality Education"
- Author: michaellolivery94-web

Slide 2 — Problem
- Teachers and platforms lack timely signals about individual topic weaknesses.
- Result: inefficient remediation, slower learning gains.

Slide 3 — Opportunity
- Many platforms collect quiz logs; even simple logs can reveal learning gaps.
- Low-cost analytics can improve personalization and teacher efficiency.

Slide 4 — Solution
- Snapshot-based supervised model predicts mastery probability per (student, topic).
- Outputs top weak topics and links to targeted resources.

Slide 5 — Data & Model
- Inputs: student_id, timestamp, topic, correct, elapsed_time
- Features: recency-weighted accuracy, streaks, attempts, recent accuracy
- Models: Logistic Regression (baseline), Random Forest (production candidate)

Slide 6 — Demo / Results
- Show Streamlit screenshots: sample logs, predicted weak topics, resource suggestions
- Example metrics: AUC, F1 (from training script)

Slide 7 — Impact & SDG alignment
- Helps teachers triage interventions, personalizes learning, contributes to improved learning outcomes (SDG4).

Slide 8 — Roadmap & Ask
- Pilot with anonymized classroom logs, integrate curriculum links, evaluate learning gains (RCT/A-B).
- Ask: pilot partners, labeled datasets, mentorship for deployment.
```