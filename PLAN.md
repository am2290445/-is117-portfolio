# IS117 Review 2 — Portfolio Plan
**Owner:** Aryanna Mason (@am2290445)  
**Plan date:** November 13, 2026; revised November 30, 2026  
**Status:** Planning document; site, review and usability checks not claimed complete  
**Career research source:** [AI Career Research](https://github.com/am2290445/career-portfolio) ([site link listed in its README](https://am2290445.github.io/career-portfolio/); deployment should be checked before citing it as live).

## Purpose, reader and evidence
**Primary reader:** Recruiter or internship hiring manager evaluating an early-career candidate for enterprise data, software and related roles roles.  
**Reader goal:** Within a short visit, identify relevant skills, and find ways to learn more about Aryanna Mason
**Owner's goal:** To allow people to understand the basis of who Aryanna Mason is. 

**Career research used:** My career research focuses on opportunities in the technology field, particularly Data Engineering, Software Engineering, and Information Systems. I am interested in how data, programming, and emerging technologies can be used to solve problems and improve business operations. My academic background includes an Associate degree in Business Administration, and I am currently pursuing a degree in Business and Information Systems at NJIT. Through my coursework and projects, I have developed skills in Python programming, database management, web development, research, and problem-solving. My long-term goal is to continue my education by pursuing a Master's degree in Information Systems while gaining the technical knowledge and practical experience needed to build a career in data engineering, software development, or related technology fields.

## Compare two short approaches
| Approach | Main structure | Benefits | Tradeoff |
|---|---|---|---|
| A. Project-first (selected) | Brief introduction → featured projects → skills/experience → résumé/contact | Evidence is easy for employers to inspect; concise presentation | Professional story needs a clear short introduction |
| B. Story-first | Long about-me narrative → experience → projects → contact | More personal context | Recruiters may need to scroll before finding project links |

**Decision:** Choose **A, project-first**, because evidence, clear links and readability are the visitor's priority. This is a planned design decision, not a tested user preference.

## Four user stories and observable acceptance checks

1. **As a recruiter**, I want to quickly understand Aryanna's background and career interests so I can decide whether to explore her projects and skills. **Check:** On the homepage, a reviewer can identify her field of study, career goals, and at least one featured project without having to read through long paragraphs.
2. **As a hiring manager**, I want to access Aryanna's projects so I can see her technical skills and experience. **Check:** The Elsewhere Brand Studio, Tastee Cafe group project, and AI Career Portfolio each have clearly labeled GitHub links that lead to the correct repositories.
3. **As a potential employer**, I want to access Aryanna's professional profiles and résumé so I can learn more about her education, skills, and qualifications. **Check:** GitHub and LinkedIn links lead to her actual profiles, and her résumé is accessible and readable on both desktop and mobile devices.
4. **As a visitor using my phone**, I want the portfolio to be easy to navigate so I can find information without constantly zooming in or scrolling through difficult layouts. **Check:** At approximately 375px screen width, the navigation, project sections, text, and links remain readable and usable. Keyboard navigation and visible focus should also work correctly.


## Essential pages / features and destinations
| Page or component | Must provide | Destination / current status |
|---|---|---|
| Home / About | 1–2 sentence introduction; Business and Information student at NJIT; concise purpose | Planned |
| Projects | 2–4 cards with role, outcome and links; honest descriptions | Planned |
| GitHub profile | Link to own profile | https://github.com/am2290445 |
| LinkedIn profile | Link to own profile, no guessed URL | www.linkedin.com/in/aryanna-mason/ (user-provided; link functionality not independently checked) |
| Résumé | Downloadable/readable PDF or accessible page, no invented credentials | [Public résumé](RESUME.md) — readable Markdown version, personal phone and email removed |
| Project repository 1 — Elsewhere (T-shirt) | Repository and, when working, site | https://github.com/mishkhurshid/is-117-brand-studio / https://mishkhurshid.github.io/is-117-brand-studio/ |
| Project repository 2 — Tastee Cafe (group business) | Repository and research documentation site | [https://github.com/am2290445/is117-brand-studio] / https://github.com/am2290445/is117-brand-studio |
| Project repository 3 — Portfolio (this project) | Own GitHub repository and future deployed site | https://github.com/am2290445/is117-portfolio(https://github.com/am2290445/-is117-portfolio) (created; live site not yet deployed) |
| Optional featured project — AI Career Research | Existing career research repository | https://github.com/mishkhurshid/ai-career-research |
| Contact | Approved professional contact method, no invented address | Pending choice |

**Record location:** This plan now lives in the individual portfolio repository. Earlier initial drafting was recorded in AI Career Research; see its commit history.

## Brand, visual style and honest persuasion

## Brand, Visual Style and Professional Identity

- **Tone:** Keep the writing professional, friendly, and confident. Make the content easy to understand while showing my interests, skills, and career goals.
- **Visuals:** Use a simple and modern design with neutral colors, clean fonts, and an organized layout. The website should reflect my interest in both business and technology without looking too crowded.
- **Navigation:** Home, About Me, Projects, Technical Skills, Education, Professional Experience, and Contact.
- **Professional Identity:** Present my background as a Business and Information Systems student with career interests in Data Engineering, Software Engineering, and technology.
- **Portfolio Content:** Include my academic projects, technical skills, education, and experience. Provide links to my GitHub projects so visitors can see the work I have completed.
- **Honest Presentation:** Make sure all information accurately represents my background and abilities. Only include skills and experience I have actually gained through coursework, projects, or professional opportunities.

## Verification plan (not yet performed)
| Planned check | Pass condition | Evidence location |
|---|---|---|
| Link audit | GitHub, LinkedIn, all 3 course project repositories and résumé open correct destinations | Record observed links, date, results in GitHub issue |
| Content truth check | Every claimed experience/award/outcome is supported by résumé, repository or original evidence | Review issue and source link |
| Mobile + keyboard | 375 px width readable, keyboard navigable, focus visible | Reviewer observations/screenshot after building |
| Story acceptance | Reviewer can identify field and locate 3 project repo links within a short visit | Actual reviewer comment with outcome |

## Feedback → decision → revision → verification
**Reviewer request:** Evaluate whether a recruiter can quickly identify the student's focus and reach all required professional destinations; identify missing or confusing links. Use a GitHub issue.  
**Current state:** Review requested/planned; no real external reviewer comments or retests claimed yet.  
For each incoming issue: record **implement / investigate / defer / decline** with reason → reference issue number in documentation/code commit → link change → record actual check → ask reviewer to retry → only close if resolved.

## Immediate open work
- Publish a documentation or portfolio website when ready and record its actual deployed URL.
- Verify LinkedIn link and test the published redacted résumé on mobile.
- Request actual peer feedback and document decision, linked revision, verification and reviewer retry.
- Build/deploy the portfolio in a later milestone, not required for Plan.
- Verify AI-assisted text and project claims against originals.

**AI disclosure:** AI helped organize and draft this plan. Owner must validate accuracy, decisions, links and any claimed check before submission.

## December 1 checkpoint — proposed decisions for owner review
- Target role: AI/data application developer intern; related longer-term direction: Forward Deployed Engineer. Main task: inspect a project contribution and open its repository quickly.
- Two discovery routes: LinkedIn profile → portfolio → project evidence; GitHub profile → pinned portfolio repository → project evidence. Plan to pin the portfolio and add its published address to LinkedIn after deployment.
- First build: project cards and professional links. Defer project filtering and animations until the core links work. Layout sketches: A: intro / Elsewhere + Tastee cards / experience / résumé; B: intro / biography / experience / Elsewhere + Tastee / résumé. Keep A for faster evidence discovery.

### Project stories and checks
- Elsewhere: individual classroom storefront, brand research, minimalist design and demo shopping interaction. Evidence: [SPEC and code](https://github.com/am2290445/-is117-portfolio). Check: reader can identify the design decision and open its source.
- Tastee Cafe: group classroom concept with Mishal; research, positioning and documentation.
- 
### Frameworks and React
| Tool | Benefit | Tradeoff |
|---|---|---|
| Next.js | React components and static export | Requires export configuration and repository base path |
| SvelteKit | Static adapter and reusable Svelte components | Additional syntax to learn |
Proposed choice: Next.js, to practice React and reuse project cards. Official [Next.js static export docs](https://nextjs.org/docs/app/guides/static-exports) confirm output: export generates an out directory; [SvelteKit docs](https://svelte.dev/docs/kit/adapter-static) confirm its static adapter. Publish static output to GitHub Pages and check asset paths and links. No backend or form library needed initially.
React example: a ProjectCard component can display Elsewhere or Tastee Cafe using different props. State could remember whether a visitor expanded project details; updating it changes the displayed content. Checked against [React state docs](https://react.dev/learn/state-a-components-memory). Student reports completing the documentary activity on November 30; the ProjectCard and expanded-details state example above is the proposed site application.

### Accessibility, privacy and measurement
- Keyboard: Tab/Shift+Tab through navigation and cards; visible focus, logical order, Enter opens links. Phone: 375px and actual phone if available; no horizontal scrolling, readable text, correct links. Check contrast and meaningful image alt text; use owned or licensed images and system fonts. If a link fails, offer a clearly labeled repository fallback.
- Data minimization: no contact form, accounts, analytics cookies or visitor data collection in first build. Use the owner-authorized redacted résumé; no phone, personal email, UCID, private career reflection or secrets. Inspect files and Git history before publishing; reflection stays in Canvas.
- Measure task success: ask three consenting classmates to find Tastee Cafe contribution and open code within 60 seconds without help. Use phone stopwatch and anonymous tally; target 3/3, note obstacles and revise. No actual test claimed.
- SEO title: Aryanna Mason | Business and Information Systems Portfolio. Description: Explore my software projects, research and technical experience at NJIT. LinkedIn post draft: Explore my portfolio and the project decisions behind Elsewhere and Tastee Cafe. Preview: same title, description and an owner-created project screenshot; goal is to open project evidence.

Guide: https://keithwilliams.org/is117-demo-days/process/project-plan/

### November 30 owner confirmation
Owner approved the proposed design and reported completing the documentary activity. Owner supplied the latest résumé and authorized publication with personal contact details removed; [public résumé](RESUME.md). Owner reports sending the classmate review request. Actual classmate response and feedback-driven revision remain pending; issue #1 stays open.
