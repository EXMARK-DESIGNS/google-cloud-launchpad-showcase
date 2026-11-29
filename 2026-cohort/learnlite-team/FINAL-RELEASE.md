# LearnLite — Final Engineering Release

## Release Date
28 November 2026

## Application
- Android version: v1.0.0-mvp
- APK: https://expo.dev/artifacts/eas/-hZjFNT_jJluGWwpOfZ4hYDqV72gs8L0Qn9a9-9SvV0.apk

## Backend
- Project: learnlite-514514
- Region: africa-south1
- Service: learnlite-api-staging
- Active revision: learnlite-api-staging-00010-xic
- Traffic allocation: 100%
- Source commit: c735ba1b903f40feada1b843c8bb90ca539de66e
- API: https://learnlite-api-staging-2b3f7uky3q-bq.a.run.app
- Swagger: https://learnlite-api-staging-2b3f7uky3q-bq.a.run.app/docs

## Live AI Acceptance
- Gemini model: gemini-3.8-flash
- Gemini location: global
- Live generation: HTTP 201, 11.95 seconds
- Firestore retrieval: HTTP 200
- NVIDIA Nemotron verification: HTTP 200, 9.99 seconds
- Generated blocks: 2
- Supported claim evaluations: 4/4
- Exact evidence matches: 4/4
- Mock mode: disabled
- Integration and regression tests: 7 passed
- GitHub CI checks: 2 passed

## Runtime Configuration
- Explicit Gemini client lifecycle
- Gemini SDK timeout: 60 seconds
- SDK attempts: 1
- Configurable output token limit: 2048
- Firestore draft persistence
- Firebase teacher authorization
- NVIDIA credentials via Secret Manager

## Release Limitations
- AI content builder demonstrated through REST API.
- AI content builder has no Android UI.
- iOS build is outside the current release.
- Live acceptance used a small two-block lesson.
- Teacher approval remains mandatory.
- The 27-claim evaluation achieved 23/27 agreement,
  below the 90 percent target.
- Global Gemini inference has no South African
  processing-location guarantee.
- Final post-promotion Android smoke test is pending.
- MMC reviewer approval remains pending.

## Rollback
Previous working revision: learnlite-api-staging-00004-pvb

## Repositories
- Development: https://github.com/LearnLite-Cloud-Build/LearnLite
- Submission: https://github.com/Mentor-Me-Collective/google-cloud-launchpad-showcase/pull/3
- Deployment fix: https://github.com/LearnLite-Cloud-Build/LearnLite/pull/22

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
