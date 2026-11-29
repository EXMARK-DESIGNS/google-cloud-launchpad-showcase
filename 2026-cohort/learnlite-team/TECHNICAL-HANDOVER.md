# LearnLite — Technical Handover

## Project Overview

LearnLite is an offline-first AI-powered learning
platform for students and teachers.

## Google Cloud Environment

- Project ID: learnlite-514514
- Region: africa-south1
- Environment: Staging
- Backend: FastAPI
- Compute: Google Cloud Run
- Authentication: Firebase Authentication
- Database: Cloud Firestore
- Credentials: Google Secret Manager
- Container Registry: Artifact Registry

## Live Backend

API:
https://learnlite-api-staging-2b3f7uky3q-bq.a.run.app

Health:
https://learnlite-api-staging-2b3f7uky3q-bq.a.run.app/health

API Documentation:
https://learnlite-api-staging-2b3f7uky3q-bq.a.run.app/docs

## Verified Release Snapshot

Date: 28 November 2026

- Backend version: 0.2.0
- Cloud Run revision: learnlite-api-staging-00004-pvb
- Traffic allocation: 100%
- Backend health: OK
- Frontend TypeScript validation: Passed
- Expo web compilation: Passed
- Frontend build size: 7.2 MB
- Bundled modules: 2,279
- Original missing files restored: 21
- TypeScript corrections: 2

## AI Evaluation

Reported by the AI Engineering team:

- Evaluated claims: 27
- Human-checker agreement: 23/27 (85.2%)
- Critical errors in evaluated sample: 0
- Exact evidence quotation: 26/27
- Evaluation target: 90%
- Teacher approval remains required.

## Source Repositories

Development:
https://github.com/LearnLite-Cloud-Build/LearnLite

Official MMC submission:
https://github.com/Mentor-Me-Collective/google-cloud-launchpad-showcase/pull/3

## Outstanding Release Dependencies

- Coordinate AI integration PR #20 deployment.
- Confirm permanent frontend hosting.
- Complete browser-based functional acceptance.
- Incorporate updated executive summary.
- Complete MMC review and approval.

## Operational Risks

- Firestore deletion protection is disabled.
- Firestore point-in-time recovery is disabled.
- AI checker agreement remains below the 90% target.
- Full native mobile acceptance is not confirmed.
- Production deployment parity requires verification.

## Security

Never commit API keys, Firebase service account
credentials, private keys or local environment files.

NVIDIA credentials are managed through Secret Manager.

## Engineering Handover

This document represents the verified staging snapshot,
not an assertion of full production readiness.

## Final Backend Release — 28 November 2026

- Development PR #22: merged.
- Active Cloud Run revision: `learnlite-api-staging-00010-xic`.
- Traffic allocation: 100%.
- Live health and AI route verification: passed.
- Gemini, Firestore and NVIDIA acceptance: passed.
- Final Android smoke test: pending.
- MMC official acceptance: pending.

[Final Release Documentation](FINAL-RELEASE.md)

<!-- WEB-RELEASE:START -->
## Public Web Application — Signature Edition

**Learn anywhere. Teach everywhere.**

LearnLite is an offline-first, AI-assisted educational
platform designed for students and educators facing
limited or unreliable internet connectivity.

### Official Application Access

- Primary website: https://learnlite-edu.web.app
- Alternative website: https://learnlite-edu.firebaseapp.com
- Legacy website: https://learnlite-514514.web.app
- Android application: Download from the official website.
- API documentation: https://learnlite-api-staging-2b3f7uky3q-bq.a.run.app/docs

### Deployment Infrastructure

- Google Cloud project: `learnlite-514514`
- Cloud region: `africa-south1`
- Frontend: Expo / React Native Web
- Hosting: Firebase Hosting
- Authentication: Firebase Authentication
- Database: Cloud Firestore
- Backend: Google Cloud Run / FastAPI
- Active backend revision at domain release: `learnlite-api-staging-00014-qek`

### Domain Migration

The professional Firebase Hosting address
`learnlite-edu.web.app` is the primary public website.

The legacy address remains operational to preserve
previously shared links.

Both website domains have been authorized in Firebase
Authentication and verified against the backend CORS
configuration.

The backend container image, service account and
non-CORS environment variables were preserved.

### Offline Learning

Downloaded educational content supports offline study
on supported devices. Educators can assign content
while connected for students to access offline.

Initial authentication, content downloads, AI generation
and server synchronization require connectivity.

### Release Verification

- Premium public website visually approved.
- Approved website assets verified.
- Public routes verified.
- Firebase Authentication domains authorized.
- Backend health and CORS checks passed.
- Anonymous access to protected API rejected.
- Full authenticated browser and Android acceptance
  remain separate verification activities.

<!-- WEB-RELEASE:END -->
