---
name: growth-os-deployer
description: Build, verify, and deploy Talking Avatar Studio v1.4.0 (AI Business Growth OS, 5-Agent Content Factory, MuseTalk GPU, Android app) to Server-11 and Google Cloud.
---

# Growth OS & Talking Avatar Studio Deployer

Follow this exact procedure whenever asked to build, fix, test, or deploy Talking Avatar Studio:

1. **Inspect & Verify Python 3.9+ Compatibility:**
   - Never use PEP 604 `X | Y` type unions; use `typing.Optional` / `typing.Union`.
   - Run `python3 -m py_compile $(find backend musetalk-service tests -name '*.py')`
   - Run `python3 tests/run_unit_checks.py` and `python3 tests/run_checks.py`.
2. **Deploy Main Backend (`liyans-creator-studio`):**
   - Cloud Run: `gcloud run deploy talking-avatar-studio --source . --region asia-south1 --allow-unauthenticated`
   - Server-11: `uvicorn backend.app.main:app --host 127.0.0.1 --port 8931`
3. **Deploy MuseTalk GPU (`musetalk-service/`):**
   - Create `n1-standard-4` + `nvidia-tesla-t4` VM on GCP, run `bash musetalk-service/GCP-GPU-SETUP.sh`, then set `MUSETALK_ENDPOINT` in `.env`.
4. **Honesty Rule:**
   - Only report `PASS` for checks actually executed after the final edit; mark unrun steps `NOT TESTED` with the exact reason.
