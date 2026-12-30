# Seetal-store

SEETAL ka **model + artifact storage** (main repo `seetal-llm-2` ko halka rakhne ke liye).

## Kya yahan rehta hai
- **bade trained models** — GitHub release assets (repo commit limit 100 MB, release asset 2 GB tak)
- `kaggle-big-model.pt` — big model (13.75M + SFT)

## Kaise laayein
```bash
python3 scripts/fetch_model.py          # seetal-llm-2 repo se -> reports/kaggle-big-model.pt
```

## Flow
1. `kaggle-check` workflow (seetal-llm-2) bada model dekh kar usi repo ke release me stage karta hai (tag `big-model-YYYYMMDD`)
2. `scripts/mirror_model_to_store.py` usko yahan (Seetal-store) mirror karta hai aur staging release delete kar deta hai
3. `reports/model-release-tag.txt` me tag record hota hai
