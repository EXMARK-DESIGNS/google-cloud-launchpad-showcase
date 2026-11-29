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

LearnLite provides browser access alongside its Android MVP.

- Public application: https://learnlite-514514.web.app
- Hosting: Firebase Hosting
- Frontend: Expo / React Native Web
- Backend: https://learnlite-api-staging-2b3f7uky3q-bq.a.run.app
- Active Cloud Run revision at web release: `learnlite-api-staging-00012-sow`
- Authentication: Firebase Authentication
- Branding: Custom educational logo
- Positioning: Learn anywhere. Teach everywhere.
- Android APK: Available through the public landing page

The public website includes responsive navigation,
student and educator product showcases, application
screenshots, technology information and contributor profiles.

Downloaded learning content supports offline study on
supported devices. Authentication, initial downloads,
AI generation and server synchronization require connectivity.

The landing page has been visually approved.
Full authenticated browser and native Android acceptance
remain separate verification activities.

<!-- WEB-RELEASE:END -->
