# Nima Chehreh (نیما چهره) · Frontend Developer

I build operational dashboards, multilingual portals, and customer-facing interfaces with **React, Next.js, and TypeScript**. I have 5+ years of professional frontend experience, from maintaining ASP.NET MVC/Razor and jQuery interfaces to building React features backed by REST APIs.

Based in Tehran, Iran · Open to relocation to Germany

[Portfolio](https://portfolio-phi-ruby-kor5gi6o1g.vercel.app/) · [Experience and education](https://portfolio-phi-ruby-kor5gi6o1g.vercel.app/resume) · [LinkedIn](https://www.linkedin.com/in/nima-chehreh/)

## Open Source Contributions

**Storybook — Merged upstream** · [PR #38327](https://github.com/storybookjs/storybook/pull/38327) · [Issue #21488 (resolved)](https://github.com/storybookjs/storybook/issues/21488)

Fixed a CSF 2 → CSF 3 codemod bug that could read a story or a later binding before initialization. Added regression tests and a control to ensure safe migrations still work. Both regression tests failed before the fix; all 33 focused tests passed afterward. Merged by the Storybook team on December 22, 2026.

**MDX — Issue-resolution contribution (PR closed without merge)** · [PR #2704](https://github.com/mdx-js/mdx/pull/2704) · [Issue #2701 (resolved)](https://github.com/mdx-js/mdx/issues/2701)

Proposed synchronous Node.js loader hooks for `module.registerHooks()`, including regression tests and documentation. All 271 workspace API tests passed; [Codecov reported 100% coverage](https://github.com/mdx-js/mdx/pull/2704#issuecomment-8124569766) on the proposed change. The maintainers [landed their own implementation](https://github.com/mdx-js/mdx/commit/4adb8d53ef59fff72122d3d45b1c68664a8fdf73) on December 27, 2026, explicitly referencing both proposed PRs and resolving the issue.

**Forge Dashboard — Accessibility testing contribution (maintainer fix merged)** · [Issue #5883 (completed)](https://github.com/alrayyes/forge-dashboard/issues/5883) · [Maintainer’s acknowledgement](https://github.com/alrayyes/forge-dashboard/issues/5883#issuecomment-7833759963)

Suggested testing distinct accessible descriptions for multiple locked actions using Playwright's `toHaveAccessibleDescription`, with a [small regression fixture](https://github.com/alrayyes/forge-dashboard/issues/5883#issuecomment-7819348272). The maintainer confirmed the test gap, found colliding DOM IDs during investigation, and merged their own [PR #7833](https://github.com/alrayyes/forge-dashboard/pull/7833) on December 18, 2026. Issue #5883 was marked completed on December 25. This was an issue-resolution contribution, not a pull request authored by me.

**FlashBoard — Browser regression test contribution (implemented by maintainer)** · [Next.js Discussion #104041](https://github.com/vercel/next.js/discussions/104041#discussioncomment-20956699) · [Maintainer's response](https://github.com/vercel/next.js/discussions/104041#discussioncomment-20969405)

Suggested a deterministic regression scenario in which an older successful response completes after a newer authorization failure. The maintainer adopted the scenario in SDK 0.7.0, adding [browser coverage for both HTTP 401 and 403](https://github.com/NexusFox88/FlashBoard/blob/899f26f16b1f4eeb64cad52f1e41e67dd6b1e5a6/integrations/sdk/browser.mjs#L333-L390) to ensure stale chart data stays cleared. This was a discussion contribution, not a pull request authored by me.

[Other open upstream pull requests (awaiting review)](https://github.com/pulls?q=is%3Apr+is%3Aopen+author%3Anima000006+-user%3Anima000006)

## Professional work

- **Samim Group:** I build student-service interfaces with React, Next.js, and Ant Design, including campus operations and multilingual admissions, and built a Persian landing page. These are isolated demos using sample data, not live university systems: [Admin Panel](https://adminpanel-mock.vercel.app/) · [F-Student](https://fstudent-mock.vercel.app/en) · [Landing Page](https://landing-nextjs-mock.vercel.app/fa).
- **Lubkim AI (Raymon):** I built a React/TypeScript admin panel and a responsive Next.js site for a property management platform. [Floorins](https://floorins.redroseai.com/home)
- **Yecomsoft:** I maintained existing interfaces and built React/TypeScript modules alongside the legacy stack. Public product pages: [Libra Books](https://libra-books.com/) · [Libra Collections](https://libra-collections.com/en/) · [KDR](https://kdrs.io/) ([overview](https://yecomsoft.com/solutions/kdr/)) · [Rodin365](https://rodin365.com/) · [YecomHelp](https://yecomhelp.ir/) · [YecomAI](https://yecomai.com/).

## Selected personal projects

| Project | What to explore | Links |
| --- | --- | --- |
| AISpace | Bilingual AI workspace with prompt management and usage views | [Project overview](https://aispace-umber.vercel.app/en) · [Source](https://github.com/nima000006/aispace) |
| IELTS Master Platform | Exercises and progress tracking for all four IELTS skills | [Demo](https://ielts-platform-blush.vercel.app/) · [Source](https://github.com/nima000006/ielts-platform) |
| JSMastery | Interactive JavaScript course with an in-browser editor | [Demo](https://jsmastery-murex.vercel.app/) · [Source](https://github.com/nima000006/jsmastery) |
| WorldWise | Travel journal with a Leaflet map and React Context | [Demo](https://usage-advance-context-leaflet-six.vercel.app/) · [Source](https://github.com/nima000006/usage-advance-context-leaflet) |
| Fast React Pizza | Sample ordering flow with React Router and Redux Toolkit | [Demo](https://usage-react-router-swart.vercel.app/) · [Source](https://github.com/nima000006/usage-react-router) |

## How I work

I use AI coding assistants to trace data flows in React and Next.js, debug REST API integrations, and draft TypeScript changes. I review diffs, run type checks, and smoke-test key flows in the browser. My Markdown READMEs cover local setup, API integration, and test steps.

**Core tools:** React, Next.js, TypeScript, REST APIs, Redux Toolkit, RTK Query, TanStack Query, Ant Design, Tailwind CSS, and Git.
