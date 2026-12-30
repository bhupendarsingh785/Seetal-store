# Seetal-store

SEETAL ka **model + artifact storage** (main repo `seetal-llm-2` halka rehta hai).

## Kya yahan rehta hai
- **bade trained models** — GitHub release assets (`big-model-YYYYMMDD` / `kaggle-big-model.pt`)

## Automatic flow (koi haath nahi lagana padta)
1. `seetal-llm-2` ka `kaggle-check` workflow bada model dekh kar **staging release** banata hai (seetal-llm-2 me, tag `big-model-YYYYMMDD`)
2. **is repo ka `mirror-model` workflow** (har 30 min cron) staging release ko yahan mirror karta hai
3. `seetal-llm-2` ka `kaggle-check` (agla run) staging release delete kar deta hai — storage duplicate nahi hoti
4. `reports/model-release-tag.txt` me tag record hota hai

## Kaise laayein
```bash
python3 scripts/fetch_model.py          # seetal-llm-2 repo -> reports/kaggle-big-model.pt (Seetal-store release se)
```
Manual fallback: `python3 scripts/mirror_model_to_store.py` (jab turant mirror karna ho)
