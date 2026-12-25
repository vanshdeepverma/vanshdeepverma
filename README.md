# Hi, I’m Vanshdeep

I build tools for students with React and TypeScript. I’m especially interested in what can run directly in a browser, from searching lecture notes to executing Java.

## [NEXUS AI](https://github.com/vanshdeepverma/nexus-ai-study-planner)

My study planner turns course materials into practice questions, then uses missed answers to schedule the next review. You can [try a three-question quiz](https://nexus-ai-study-planner.vercel.app/#practice) without an account.

[![NEXUS AI home page with the tutor, study planner, quizzes and library](https://raw.githubusercontent.com/vanshdeepverma/nexus-ai-study-planner/main/docs/images/nexus-home.png)](https://nexus-ai-study-planner.vercel.app)

### Inside the code

- [Document search](https://github.com/vanshdeepverma/nexus-ai-study-planner/blob/main/packages/shared/passages.ts) ranks passages with BM25 and preserves page numbers so students can check the source.
- [Spaced repetition](https://github.com/vanshdeepverma/nexus-ai-study-planner/blob/main/packages/shared/learning.ts) brings missed questions back sooner and extends the interval after correct answers.
- [Coding Lab](https://github.com/vanshdeepverma/nexus-ai-study-planner/blob/main/apps/web/src/Lab.tsx) runs Java, JavaScript and TypeScript exercises in the browser.

[Live app](https://nexus-ai-study-planner.vercel.app) · [Source code](https://github.com/vanshdeepverma/nexus-ai-study-planner) · [Architecture and setup](https://github.com/vanshdeepverma/nexus-ai-study-planner/blob/main/docs/README.md)

### Collaboration

I contributed to [MedSchedule](https://github.com/PiyushDua03/Doctor-Appointment), a multi-doctor appointment scheduler. My work included organizing the project, checking frontend scripts and documenting setup. [View my commits](https://github.com/PiyushDua03/Doctor-Appointment/commits?author=vanshdeepverma)
