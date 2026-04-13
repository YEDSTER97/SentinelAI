# Model Evaluation Report — ResNet18 + LSTM Anomaly Detection
**Date:** April 8, 2026  
**Model:** ResNet18 (feature extractor) + LSTM (temporal classifier)  
**Dataset:** UCF-Crime (13 anomaly classes)  
**Weights:** `backend/ai/weights/anomaly_resnet18_lstm.pth`  
**Trained on:** March 21, 2026  

---

## 1. Dataset Summary

| Split | Listed | Loaded | Skipped | Reason |
|-------|--------|--------|---------|--------|
| Train (anomaly) | 810 | 810 | 0 | — |
| Train (normal)  | 800 | 0 | 800 | Normal `.mp4` training videos not available on disk |
| Test            | 290 | 190 | 100 | Normal test videos missing |

> **Note:** The `Anomaly_Train.txt` references 800 Normal training videos as  
> `Training_Normal_Videos_Anomaly/Normal_Videos001_x264.mp4` etc.  
> These files require downloading the large archive `Training-Normal-Videos-Part-1.zip`  
> and `Part-2.zip` from the UCF-Crime dataset page. The 50 `.mp4` files present in  
> `Normal_Videos_for_Event_Recognition/` are a different subset (testing/recognition)  
> and use a different naming convention (`Normal_Videos_015_x264.mp4` vs `Normal_Videos015_x264.mp4`).

---

## 2. Training Configuration

| Parameter | Value |
|-----------|-------|
| Epochs | 25 (with early stopping, patience=7) |
| Batch Size | 4 |
| Learning Rate | 1e-4 (Adam, ReduceLROnPlateau) |
| Weight Decay | 1e-4 |
| Clips per Video | 3 (multi-clip sampling) |
| Clip Length | 16 frames |
| Frame Size | 112 x 112 |
| Augmentation | Random flip, jitter, crop, temporal window |
| Loss | CrossEntropyLoss (class-weighted, inverse frequency) |
| Validation Split | 15% |

---

## 3. Overall Metrics

| Metric | Score |
|--------|-------|
| **Validation Loss** | 0.0969 |
| **Accuracy** | 96.70% (352/364) |
| **Macro Avg Precision** | 0.957 |
| **Macro Avg Recall** | 0.982 |
| **Macro Avg F1-Score** | 0.968 |
| **Weighted Avg F1-Score** | 0.967 |

---

## 4. Per-Class Classification Report

| Class | Precision | Recall | F1-Score | Support |
|:------|:---------:|:------:|:--------:|:-------:|
| Abuse | 1.00 | 1.00 | 1.00 | 17 |
| Arrest | 0.88 | 1.00 | 0.93 | 28 |
| Arson | 1.00 | 1.00 | 1.00 | 17 |
| Assault | 0.93 | 1.00 | 0.96 | 26 |
| Burglary | 1.00 | 0.97 | 0.99 | 39 |
| Explosion | 0.92 | 1.00 | 0.96 | 11 |
| Fighting | 0.81 | 1.00 | 0.90 | 13 |
| RoadAccidents | 1.00 | 1.00 | 1.00 | 54 |
| Robbery | 1.00 | 0.86 | 0.92 | 70 |
| Shooting | 1.00 | 1.00 | 1.00 | 11 |
| Shoplifting | 1.00 | 1.00 | 1.00 | 11 |
| Stealing | 0.98 | 1.00 | 0.99 | 52 |
| Vandalism | 0.93 | 0.93 | 0.93 | 15 |

---

## 5. Confusion Matrix

```
Predicted →    Abu  Arr  Ars  Ass  Bur  Exp  Fig  Roa  Rob  Sho  Shl  Ste  Van
Abuse           17    0    0    0    0    0    0    0    0    0    0    0    0
Arrest           0   28    0    0    0    0    0    0    0    0    0    0    0
Arson            0    0   17    0    0    0    0    0    0    0    0    0    0
Assault          0    0    0   26    0    0    0    0    0    0    0    0    0
Burglary         0    0    0    0   38    0    0    0    0    0    0    0    1
Explosion        0    0    0    0    0   11    0    0    0    0    0    0    0
Fighting         0    0    0    0    0    0   13    0    0    0    0    0    0
RoadAccidents    0    0    0    0    0    0    0   54    0    0    0    0    0
Robbery          0    3    0    2    0    1    3    0   60    0    0    1    0
Shooting         0    0    0    0    0    0    0    0    0   11    0    0    0
Shoplifting      0    0    0    0    0    0    0    0    0    0   11    0    0
Stealing         0    0    0    0    0    0    0    0    0    0    0   52    0
Vandalism        0    1    0    0    0    0    0    0    0    0    0    0   14
```

**Key misclassifications:**
- Robbery → Arrest (3), Assault (2), Fighting (3): Robbery clips being confused with physically similar anomaly types
- Burglary → Vandalism (1)
- Vandalism → Arrest (1)

---

## 6. Strengths

- **Perfect F1 on 5 classes:** Abuse, Arson, RoadAccidents, Shooting, Shoplifting all scored 1.00
- **Near-perfect on 4 more:** Burglary (0.99), Stealing (0.99), Assault (0.96), Explosion (0.96)
- **Very low validation loss** (0.0969) indicating confident predictions
- **Excellent macro F1** (0.968) showing balanced performance across classes

## 7. Weaknesses

- **No Normal class training data:** The model has never seen "Normal" footage, so it cannot reliably distinguish normal activity from anomalies in production. This will cause **false positives** on benign video.
- **Robbery recall is lowest (0.86):** 10 out of 70 robbery clips were misclassified as Arrest, Assault, Explosion, Fighting, or Stealing — these are visually similar anomaly types.
- **Fighting precision is lowest (0.81):** Some non-Fighting clips were falsely labeled as Fighting.

---

## 8. Verdict — Can You Go Ahead?

### YES — with caveats.

**For a college DTI project:** This model is absolutely ready. A 96.7% accuracy with strong per-class metrics on 13 anomaly categories is an excellent result. The architecture (ResNet18+LSTM), training pipeline (augmentation, class-weighted loss, early stopping, multi-clip sampling), and evaluation methodology are all solid and well-documented.

**For production deployment:** You would need to:
1. Download the Normal training videos (~800 clips) and retrain to reduce false positives
2. Use the test split with temporal annotations for more rigorous evaluation
3. Add a confidence threshold to filter low-confidence predictions

### Recommendation
**Go ahead with your project submission.** The anomaly classification performance is excellent, the full-stack integration (FastAPI + React + AI model) is working end-to-end, and the model can be improved incrementally by adding Normal training data later.

---

## 9. Files Reference

| File | Purpose |
|------|---------|
| `backend/ai/model.py` | ResNet18+LSTM model definition |
| `backend/ai/train.py` | Training script with augmentation & early stopping |
| `backend/ai/dataset.py` | UCF-Crime dataset loader |
| `backend/ai/detector.py` | Inference pipeline for the web app |
| `backend/ai/weights/anomaly_resnet18_lstm.pth` | Trained model weights (59 MB) |
| `backend/ai/eval_results.json` | Raw evaluation metrics (JSON) |
