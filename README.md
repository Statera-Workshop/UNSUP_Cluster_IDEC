# UNSUP_Cluster_IDEC

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `representation.feature_embedding (cluster assignment)` |
| Learning paradigm (method) | unsupervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36 (36 classes, labels only for the metric) |
| Verdict | **pass** - converged, NMI above random assignment + 0.05 |
| Metric | NMI = **0.6045** (reference: chance / trivial baseline = 0.0269) |
| Training loss, first 10 % → last 10 % | 0.21034 → 0.1128 |
| Compute | 0.005 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

ACC 0.489, 36 clusters used, test 6699 crops, pretrain 3000 + 3000 steps; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/deep_cluster.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/deep_cluster.py --model idec
python - <<'EOF'
import json; print(json.load(open("runs/ua_idec/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
