# It's Jen AI GCP Organization Audit & Winddown

**Organization ID:** 989534284115  
**Status:** Full audit backup & decommission planning  
**Date:** 2026-06-14  
**Owner:** vikas@itsjen.ai  

## Projects

| Status | Project | ID |
|--------|---------|-----|
| ✅ ACTIVE | Forefam | forefam-490413 |
| ⏸️ INACTIVE | sk-myworkspace | sk-myworkspace-mq9hwpp2 |
| ⏸️ INACTIVE | Confide-Insights | confide-insights-platform |
| ⏸️ INACTIVE | itsjenai-web | itsjenai-web |
| ⏸️ INACTIVE | itsjenai-hitsquad | gen-lang-client-0920002709 |
| ⏸️ INACTIVE | Default Gemini | gen-lang-client-0972939202 |
| ⏸️ INACTIVE | itsjenai-org | gleaming-orbit-489018-j6 |

## Audit Contents (per project)

- `*-01-metadata.json` — Project config, labels, billing account
- `*-02-iam.json` — IAM roles & service accounts
- `*-03-sa.json` — Service account details
- `*-04-apis.json` — Enabled/disabled APIs
- `*-05-storage.txt` — Cloud Storage inventory
- `*-06-billing.json` — Billing allocation
- `*-07-resources.json` — All GCP resources

## Decommission Plan

### Phase 1: Backup (in progress)
- [ ] Complete full audit export
- [ ] Verify all data captured
- [ ] Push to GitHub

### Phase 2: Documentation
- [ ] Identify data dependencies
- [ ] Document service integrations
- [ ] Create RFC for each inactive project

### Phase 3: Shutdown
- [ ] Disable APIs
- [ ] Archive/delete resources
- [ ] Monitor billing stop
- [ ] Close projects

## Timeline

- **2026-06-14:** Audit backup
- **2026-06-15:** RFC review
- **2026-06-20:** Begin decommission (coordinated with Vikunja plan)

---

This repo is the compliance record for itsjen.ai GCP organization consolidation & decommission.
