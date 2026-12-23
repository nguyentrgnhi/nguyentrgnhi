
# Nhi (Ellie) Nguyen

Statistics + Computer Science at the University of Chicago. I like problems where
you can check whether the answer is actually right.

Currently building RL environments and training/evaluation infrastructure at Maingen (YC S26).

**[green-space-satellite](https://github.com/nguyentrgnhi/green-space-satellite)** —
NDVI over Landsat-8 and Sentinel-2 imagery across Vietnamese cities, 2016-2021. I validated
the pipeline on Seville, where the seasonal curve is known, before concluding that the
Vietnamese regions show no consistent seasonal pattern.

**[basketball-shot-form-analysis](https://github.com/nguyentrgnhi/basketball-shot-form-analysis)** —
Pose estimation plus a YOLOv8 ball detector fine-tuned on ~1,000 labeled frames and measured
against the generic COCO baseline. Output is skeleton-only: form without the person.

**[live-speaker-identification](https://github.com/nguyentrgnhi/live-speaker-identification)** —
MFCC and bidirectional LSTM embeddings trained with triplet loss. Enrollment, unknown-speaker
rejection, 8.2% EER at 10k steps.

**[home_credit_default_risk](https://github.com/nguyentrgnhi/home_credit_default_risk)** —
307k loan applications, 0.624 to 0.780 held-out AUC. Tuning the original 17 features changed
nothing; the columns I had skipped were worth +0.08.

**[fieldwork-app](https://github.com/nguyentrgnhi/fieldwork-app)** —
React Native and Supabase field-service app built for a client, with workflow and permission
rules enforced in Postgres rather than in the client.
