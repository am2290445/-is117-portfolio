# IS117 Review 2 — Portfolio Plan
**Owner:** Aryanna Mason (@am2290445)  
**Plan date:** November 13, 2026; revised December 2, 2026  
**Status:** Two static comparison builds prepared; GitHub Pages is enabled from main/root and both live URLs were verified on Dec 2; classmate check pending  
**Career reflection:** Kept private in Canvas; this public plan records project evidence only.

## Purpose, reader and evidence
**Primary reader:** Recruiter or internship hiring manager evaluating an early-career candidate for enterprise data, software and related roles roles.  
**Reader goal:** Within a short visit, identify relevant skills, and find ways to learn more about Aryanna Mason
**Owner's goal:** To allow people to understand the basis of who Aryanna Mason is. 

## Compare two short approaches
**Layout A:** Project-First

This layout begins with a short introduction, followed by featured projects, skills and experience, and résumé/contact information. It allows recruiters to find evidence of my work quickly without reading through a lengthy biography.

**Layout B:** Story-First

This layout begins with a longer personal introduction and background, followed by experience, projects, and contact information. It provides more personal context but requires visitors to scroll further before reaching my projects.

I chose Layout A because recruiters should be able to identify my technical interests and explore my work within a short visit.

The submitted Build A and Build B comparison pages are static HTML prototypes. The Next.js and React discussion later in this plan records a future implementation option; those tools are not used by these current builds. GitHub Pages now serves the static previews from the main branch at the repository root.

The visual design will use neutral colors, clean typography, and a simple navigation system. My website will include Home, About Me, Projects, Technical Skills, Education, Professional Experience, and Contact.

This design will communicate professionalism, organization, and technical ability while allowing my projects to demonstrate my experience rather than relying only on descriptions.

**Decision:** Prefer **Build A, project-first**, because evidence and links appear earlier. The classmate comparison is pending, so this is my current choice rather than a tested user preference.

**Build links:** [Build A](https://am2290445.github.io/-is117-portfolio/build-a/) · [Build B](https://am2290445.github.io/-is117-portfolio/build-b/) · [Repository and setup](https://github.com/am2290445/-is117-portfolio) · [Résumé](RESUME.md).

## Four user stories and observable acceptance checks

**User Story 1: Understanding My Background**
- **As a recruiter**, I want to understand Aryanna's educational background and career interests so I can determine whether her experience aligns with an internship opportunity.
- **Check:** The homepage introduces my Business and Information Systems background, identifies my technology career interests, and features at least one project without requiring visitors to read lengthy paragraphs.
   
**User Story 2: Exploring My Individual Project**
- **As a hiring manager**, I want to explore the Elsewhere T-shirt brand project so I can understand my experience with web development, branding, and design decisions.
- **Check:** The project includes a description of my contributions, relevant screenshots, and a working GitHub repository link that allows visitors to inspect the source code.

**User Story 3: Accessing My Professional Information**
- **As a hiring manager**, I want to access Aryanna's résumé, GitHub, and LinkedIn profiles so I can learn more about her qualifications and professional development.
- **Check:** The résumé is accessible as a readable document, and the GitHub and LinkedIn links lead to my actual profiles

**User Story 4: Using the Portfolio on a Phone**
- **As a visitor using a mobile device,** As a visitor using a mobile device, I want to navigate the portfolio easily so I can explore projects and open their repositories without difficulty.

- **Check:** At approximately 375px screen width, the navigation, text, project cards, and links remain readable and usable. Keyboard navigation and visible focus indicators also work correctly.


## Essential pages / features and destinations
| Page or component | Must provide | Destination / current status |
|---|---|---|
| Home / About | 1–2 sentence introduction; Business and Information student at NJIT; concise purpose | Planned |
| Projects | 2–4 cards with role, outcome and links; honest descriptions | Planned |
| GitHub profile | Link to own profile | https://github.com/am2290445 |
| LinkedIn profile | Link to own profile, no guessed URL | www.linkedin.com/in/aryanna-mason/ (user-provided; link functionality not independently checked) |
| Résumé | Downloadable/readable PDF or accessible page, no invented credentials | [Public résumé](RESUME.md) — readable Markdown version, personal phone and email removed |
| Project repository 1 — Elsewhere (individual T-shirt project) | Repository, code, and project documentation | [Repository](https://github.com/am2290445/is117-brand-studio) — core site and demo interactions built; final review and publishing planned |
| Project repository 2 — Tastee Cafe (group project, in progress) | Shared repository and my documented contribution | [Shared repo](https://github.com/mishkhurshid/is117-group-business) · [My merged PR #4](https://github.com/mishkhurshid/is117-group-business/pull/4) · [Team contribution record](https://github.com/mishkhurshid/is117-group-business/blob/main/docs/team-and-review.md) |
| Project repository 3 — Portfolio (this project) | Repository, plan/setup, and two comparison builds | [Repository](https://github.com/am2290445/-is117-portfolio) · [Build A](https://am2290445.github.io/-is117-portfolio/build-a/) · [Build B](https://am2290445.github.io/-is117-portfolio/build-b/) — both live previews verified on Dec 2, 2026 |
| Contact | Approved professional contact method, no invented address | GitHub and LinkedIn links are included in both builds |

## Brand, visual style and professional identity

- **Tone:** Keep the writing professional, friendly, and confident. Make the content easy to understand while showing my interests, skills, and career goals.
- **Visuals:** Use a simple and modern design with neutral colors, clean fonts, and an organized layout. The website should reflect my interest in both business and technology without looking too crowded.
- **Navigation:** Home, About Me, Projects, Technical Skills, Education, Professional Experience, and Contact.
- **Professional Identity:** Present my background as a Business and Information Systems student with career interests in Data Engineering, Software Engineering, and technology.
- **Portfolio Content:** Include my academic projects, technical skills, education, and experience. Provide links to my GitHub projects so visitors can see the work I have completed.
- **Honest Presentation:** Make sure all information accurately represents my background and abilities. Only include skills and experience I have actually gained through coursework, projects, or professional opportunities.

## Verification plan and current results
| Planned check | Pass condition | Evidence location |
|---|---|---|
| Link audit | GitHub, LinkedIn, all 3 course project repositories and résumé open correct destinations | Record observed links, date, results in GitHub issue |
| Content truth check | Every claimed experience/award/outcome is supported by résumé, repository or original evidence | Review issue and source link |
| Mobile + keyboard | 375 px width readable, keyboard navigable, focus visible | Reviewer observations/screenshot after building |
| Story acceptance | Reviewer can identify field and locate 3 project repo links within a short visit | Actual reviewer comment with outcome; pending |
| Live Build A/B pages | Both preview URLs render the submitted pages | Opened both links on Dec 2, 2026; updated content visible |

## Feedback → decision → revision → verification
**Instructor feedback received:** The Elsewhere story gives a hiring manager something concrete to inspect; Tastee Cafe pointed to the Elsewhere repository. Replace it with the shared repository, add a link to Aryanna’s contribution, ask a peer to try the links on a phone, then resubmit the revised plan.

**Response:** Both builds and the README now link to the shared Tastee Cafe repository and Aryanna’s verified merged PR #4. The builds label finished and planned work. Both live Pages previews opened and showed the updated builds on Dec 2, 2026. The classmate phone comparison is still pending; no peer results are claimed.  
For each incoming issue: record **implement / investigate / defer / decline** with reason → reference issue number in documentation/code commit → link change → record actual check → ask reviewer to retry → only close if resolved.

## Immediate open work
- Ask a classmate to complete the same uncoached phone tasks in Build A and Build B: find both projects, Aryanna’s contribution, and résumé; open profiles and code. Record outcomes, obstacles, and preferred version.
- Complete the reviewer retry and record its outcome; do not mark pending checks complete until observed.
- Verify AI-assisted text and project claims against originals.

**AI disclosure:** AI helped organize and draft this plan. Owner must validate accuracy, decisions, links and any claimed check before submission.

## December 1 checkpoint — proposed decisions for owner review
- Career reflection and career exploration details remain private in Canvas.
- Two discovery routes: LinkedIn profile → portfolio → project evidence; GitHub profile → pinned portfolio repository → project evidence. Plan to pin the portfolio and add its published address to LinkedIn after deployment.
- First build: project cards and professional links. Defer project filtering and animations until the core links work. Layout sketches: A: intro / Elsewhere + Tastee cards / experience / résumé; B: intro / biography / experience / Elsewhere + Tastee / résumé. Keep A for faster evidence discovery.

### Project stories and checks
- Elsewhere: individual classroom storefront, brand research, minimalist design and demo shopping interaction. Evidence: [Elsewhere project repository and code](https://github.com/am2290445/is117-brand-studio). Check: reader can identify the design decision and open its source.
- Tastee Cafe: group classroom concept with Mishal; in progress. Aryanna verified the official Dunkin and Gregorys pages and added dated findings in [merged PR #4](https://github.com/mishkhurshid/is117-group-business/pull/4); peer retry and mobile checks remain planned.
### Frameworks and React
| Tool | Benefit | Tradeoff |
|---|---|---|
| Next.js | React components and static export | Requires export configuration and repository base path |
| SvelteKit | Static adapter and reusable Svelte components | Additional syntax to learn |
Proposed choice: Next.js, to practice React and reuse project cards. Official [Next.js static export docs](https://nextjs.org/docs/app/guides/static-exports) confirm output: export generates an out directory; [SvelteKit docs](https://svelte.dev/docs/kit/adapter-static) confirm its static adapter. Publish static output to GitHub Pages and check asset paths and links. No backend or form library needed initially.
React example: a ProjectCard component can display Elsewhere or Tastee Cafe using different props. State could remember whether a visitor expanded project details; updating it changes the displayed content. Checked against [React state docs](https://react.dev/learn/state-a-components-memory). Student reports completing the documentary activity on November 30; the ProjectCard and expanded-details state example above is the proposed site application.

### Accessibility, privacy and measurement
- Keyboard: Tab/Shift+Tab through navigation and cards; visible focus, logical order, Enter opens links. Phone: 375px and actual phone if available; no horizontal scrolling, readable text, correct links. Check contrast and meaningful image alt text; use owned or licensed images and system fonts. If a link fails, offer a clearly labeled repository fallback.
- Data minimization: no contact form, accounts, analytics cookies or visitor data collection in first build. Use the owner-authorized redacted résumé; no phone, personal email, UCID, private career reflection or secrets. Inspect files and Git history before publishing. The career reflection stays in Canvas and is not included in this public plan.
- Measure task success: ask three consenting classmates to find Tastee Cafe contribution and open code within 60 seconds without help. Use phone stopwatch and anonymous tally; target 3/3, note obstacles and revise. No actual test claimed.
- SEO title: Aryanna Mason | Business and Information Systems Portfolio. Description: Explore my software projects, research and technical experience at NJIT. LinkedIn post draft: Explore my portfolio and the project decisions behind Elsewhere and Tastee Cafe. Preview: same title, description and an owner-created project screenshot; goal is to open project evidence.

Guide: https://keithwilliams.org/is117-demo-days/process/project-plan/

### November 30 owner confirmation
Owner approved the proposed design and reported completing the documentary activity. Owner supplied the latest résumé and authorized publication with personal contact details removed; [public résumé](RESUME.md). Owner reports sending the classmate review request. Actual classmate response and feedback-driven revision remain pending; issue #1 stays open.
