# LearnLite Submission Assets

- [Project Summary PDF](docs/PROJECT-SUMMARY.pdf)
- [Project Summary Markdown](docs/PROJECT-SUMMARY.md)
- [Presentation Video](presentation/LearnLite_presentation_video.mp4)
- [Module 1 Lesson Plan](docs/Module-1-Lesson-Plan.docx)
- [Technical Handover](TECHNICAL-HANDOVER.md)
- [Application Source](src/)
- [AI Evaluation Evidence](src/ai-verification/)

The Module 1 lesson plan was authored by Reshma Thomas
and retains its educator-review draft status.

The presentation video predates the latest live AI
acceptance. Updated acceptance results are recorded
in the written project summary.

The final enhanced backend candidate passed live
acceptance on 28 November 2026. PR #22 approval,
traffic promotion and final Android smoke testing
are tracked separately.

## Final Backend Release — 28 November 2026

- Development PR #22: merged.
- Active Cloud Run revision: `learnlite-api-staging-00010-xic`.
- Traffic allocation: 100%.
- Live health and AI route verification: passed.
- Gemini, Firestore and NVIDIA acceptance: passed.
- Final Android smoke test: pending.
- MMC official acceptance: pending.

[Final Release Documentation](FINAL-RELEASE.md)

- [Application Screenshots](screenshots/README.md)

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
