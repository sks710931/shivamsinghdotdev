# Brutal Staff-Level Audit — shivamsingh.dev

**Site audited:** https://www.shivamsingh.dev/  
**Repository:** https://github.com/sks710931/shivamsinghdotdev  
**Audit date:** 28 December 2026  
**Bar applied:** Staff Software Engineer / Technical Lead, as judged by a Staff+ hiring manager and a senior product designer  
**Scope:** Live page copy, `/resume.pdf`, `/profile.pdf`, navigation and CTAs, terminal interaction, responsive CSS, metadata/SEO, accessibility signals in source, and the public repository that a hiring manager reaches from the footer.

> This is deliberately zero-sugarcoating. It is not a claim that the underlying engineering work is weak. It is a claim that the public evidence, as currently written and presented, does not prove Staff-level scope, impact, or judgement.

## Executive verdict

**Current Staff signal: 4/10. Senior-engineer signal: 6.5/10. Visual memorability: 7/10. Recruiter conversion: 4/10.**

The site says "Staff Software Engineer" loudly and then spends most of its length proving something smaller: a capable, hands-on senior full-stack engineer who has worked on interesting identity, licensing, SaaS, and AI systems. It almost never proves the things that separate Staff from Senior: measurable outcomes, organisational scope, decisions owned, trade-offs made, systems replaced, adoption, reliability, cost, latency, revenue/customer impact, team leverage, or technical strategy.

The terminal concept is memorable, but it is also the problem. It makes a 10-year platform engineer look like he is auditioning as a clever junior developer. "HELLO, WORLD", ASCII art, `ABOUT.EXE`, `HISTORY.LOG`, "SCROLL TO DECODE", fake session chrome, and a green-on-black hacker palette fight the credibility of the actual work: enterprise identity, hardware-backed device identity, licensing, and governed industrial AI. That work is serious. The packaging is not.

The most damaging issue is not visual. It is evidentiary. Across the hero, About, four expertise modules, six career entries, and four selected platforms, there is effectively **one quantified leadership fact** — "Leading 5 engineers" — and **zero quantified product, platform, reliability, adoption, performance, cost, or delivery outcomes**. A Staff hiring manager will not fill those blanks charitably. They will assume the impact was not measured, not owned, or not large enough to state.

There are also credibility leaks that should never survive on a Staff profile: mixed British/American spelling, inconsistent titles and dates between the site and PDFs, present-tense freelance work that ended in September 2025, a public CGPA of 7.7/10 after a decade of experience, legacy filler skills such as VB6 and Crystal Reports in the main stack, omitted awards, an Azure Fundamentals certification that appears only in one PDF, and contact details repeated in machine-readable metadata where scrapers can harvest them.

What does work, briefly, so it is not destroyed in the rewrite: the role and specialism are identifiable, the four Gleason platforms are the right centre of gravity, a resume PDF exists, the page has canonical/Open Graph/structured-data basics, focus-visible styling exists, and reduced-motion CSS exists. Keep those bones. Replace the proof, tone, and hierarchy.

### The 15-second recruiter test

In 15 seconds a recruiter learns: Shivam Singh, Staff Software Engineer, Bengaluru, .NET/React/Azure/security, identity/licensing/industrial SaaS, terminal gimmick. They do **not** learn: what changed because he was there, how large anything is, whether he is open to Staff/Lead roles, what kind of role he wants, whether remote means India-remote or global-remote, why he is Staff rather than Senior, or where LinkedIn is without scrolling to the footer. That is a failed first impression for conversion, even though the name and title are clear.

---

# Critical (Fix Immediately)

## C1. No measurable impact anywhere — the Staff case is unproven

- **Section / Location:** Entire site; especially About, Experience, and Selected Platforms.
- **Exact Issue:** Representative bullets are pure responsibility statements: "Architect and build secure, distributed enterprise applications…", "Drive system design across identity…", "Design scalable asynchronous architectures…", "Work across application and infrastructure boundaries to solve scalability, reliability and deployment challenges…", "Provide technical direction…", and "Explore and integrate AI-assisted engineering…". The four platform cards likewise describe architecture, not outcomes. Apart from "Leading 5 engineers", dates, and CGPA, there are no numbers.
- **Why It Hurts:** This is the single biggest Staff-level failure. Senior engineers describe responsibilities. Staff engineers prove scope and consequence. Without adoption, scale, reliability, performance, cost, delivery, or customer numbers, every claim reads inflated or unverifiable, and a hiring manager cannot defend the candidate to a panel.
- **Concrete Fix:** Add a verified outcome to every Gleason platform and at least the top three career bullets. Use this shape and fill only numbers that can be defended in interview: "Led [decision/system] adopted by [N products/teams/customers], replacing [N implementations] and reducing [integration time / incidents / licence-support tickets / deployment time] from [X] to [Y]." If exact customer numbers are confidential, use defensible ranges or internal scope: number of products integrated, services, engineers enabled, workflows automated, releases, environments, or percentage improvements. Delete any bullet that cannot be given an outcome or a decision.

## C2. Verify the public email address character-by-character before sending this site to anyone

- **Section / Location:** Contact panel, footer, `src/data/portfolio.ts`, JSON-LD in `src/seo.ts`, `public/llms.txt`, `/resume.pdf`, `/profile.pdf`.
- **Exact Issue:** Every public surface uses `singhshivam071093@gmail.com`. The name order in that address is reversed relative to the domain and display name, which makes it exactly the kind of address that can be silently wrong everywhere at once because it is centralised in one data file and copied into PDFs and metadata.
- **Why It Hurts:** If that inbox is not the one monitored daily, the site's primary conversion path is broken and every "LET'S TALK", "Start a conversation", copy-email, resume, and structured-data contact point fails. Even if it is correct, a recruiter may "correct" it when typing and email a different person.
- **Concrete Fix:** Send a test message from an unrelated account to the exact public address, reply from the inbox that receives it, and confirm that inbox is checked daily. If it is not the primary inbox, change it in `portfolio.ts`, regenerate both PDFs, update `llms.txt`, and re-check JSON-LD. Longer term, use a professional address on the owned domain, e.g. `hello@shivamsingh.dev` or `shivam@shivamsingh.dev`, forwarded to the monitored inbox. Do not publish a Gmail address containing a birth-date-like number as the permanent professional identity.

## C3. Staff title is asserted, then undermined by weak ownership language

- **Section / Location:** Hero, About, Selected Platforms.
- **Exact Issue:** "I help shape our industrial SaaS…", "I help bring KISSsoft's engineering calculations…", "I work closely with the Principal Architect…", "contributing to agent execution…", "My focus was making agent workflows manageable…", and "Explore and integrate AI-assisted engineering…".
- **Why It Hurts:** "Help", "contributing", "work closely", and "explore" are supporting-player verbs. Repeated across the page, they make the Staff promotion look like title inflation and invite the question: what did you personally own, decide, or get adopted?
- **Concrete Fix:** Rewrite with owned scope, without stealing credit: "I lead the shared identity and licensing platforms used by [products] and set the API and security patterns other teams integrate against." For GEMS AI: "I own the governed execution layer for GEMS AI — approval gates, audit, recovery, and service generation — in partnership with the Principal Architect." Every platform card must state: role, decision owned, who adopted it, and outcome.

## C4. Career narrative is inconsistent across site, resume PDF, and profile PDF

- **Section / Location:** Experience timeline vs `/resume.pdf` vs `/profile.pdf`.
- **Exact Issue:** Examples: site says "Staff Software Engineer" while the resume body says "Staff Engineer"; site says DealerSocket "Software Engineer" in "Bangalore" while PDFs say "Software Engineer I", "DealerSocket, a Solera Company", Bengaluru; site splits Allscripts into Intern (Oct 2016–Aug 2017) and Associate Software Engineer (Sep 2017–Nov 2019) while PDFs collapse it to Associate Software Engineer (Oct 2016–Nov 2019); About claims Scrum Master at DealerSocket but the timeline entry never mentions it; awards appear in PDFs but not on the site; Azure Fundamentals appears only in `/profile.pdf`; language proficiency appears only in `/profile.pdf`.
- **Why It Hurts:** Hiring managers cross-check LinkedIn, resume, and portfolio. Title/date/company mismatches look careless at best and embellished at worst. For an identity/security engineer, inconsistency in his own identity documents is a particularly bad look.
- **Concrete Fix:** Create one canonical fact table — legal company name, exact title, start/end month, location, promotion date — and generate site, resume, profile PDF, LinkedIn, and `llms.txt` from it. Decide whether the Allscripts intern period is separate or part of the Associate role and use that everywhere. Add Scrum Master and awards to the site or remove the About claim. Either show the certification everywhere with issuer/date or remove it everywhere.

## C5. Freelance Solidity entry is stale, present-tense, and strategically damaging

- **Section / Location:** Experience, "JULY 2020 — SEPTEMBER 2025 / Freelance Solidity Developer".
- **Exact Issue:** Bullets use present tense after the end date: "Develop and experiment with Solidity-based smart contracts…", "Work on contract logic…", "Explore practical use cases around decentralized applications and token-based systems." No client, product, contract, chain, user, revenue, or outcome is named. It overlaps the entire Gleason tenure.
- **Why It Hurts:** It raises three avoidable questions: Is he still moonlighting? Did this conflict with employer policy? Is "token-based systems" a serious engineering credential or crypto hobbyism? Five years of vague experimentation dilutes a Staff platform narrative.
- **Concrete Fix:** Either delete it from the main timeline and move one line to "Earlier / side work", or prove it: "Built [contract/product] for [client type] on [chain], handling [volume/users], with [audit/test outcome]; ended Sep 2025." Change all verbs to past tense. If it cannot be evidenced, cut it. A Staff identity/licensing profile does not need an unevidenced Web3 detour.

## C6. The terminal gimmick consumes the hero and lowers perceived seniority

- **Section / Location:** Hero right half; terminal title bar, ASCII art, captions.
- **Exact Issue:** "01 / INTERACTIVE CONSOLE", "● SESSION ACTIVE", "visitor@shivam — bash", "v1.0.0", ASCII "SHIVAM", "[ OK ] Portfolio initialized.", "[ OK ] Welcome, curious human.", "// NOT A MOCKUP. TYPE SOMETHING.", "↓ KEEP EXPLORING", and "SCROLL TO DECODE".
- **Why It Hurts:** Half the first viewport is spent proving the candidate can build a fake terminal — a common junior portfolio trope — instead of proving Staff impact. Executives and recruiters do not type commands to evaluate a Technical Lead. The copy also sounds pleased with itself, which reads junior.
- **Concrete Fix:** Demote the terminal below the fold or remove it. Replace the hero right side with proof: three outcome metrics, four platform names with scope, current role/team size, and LinkedIn/resume/contact actions. If the terminal stays as a personality footer, remove ASCII art, fake version/session chrome, and all pleading captions. Never make a hiring manager work to extract basic facts.

## C7. No clear hiring proposition: availability, target role, or remote scope

- **Section / Location:** Hero, About facts, Contact.
- **Exact Issue:** Location is "Bengaluru, India · Remote" and contact status is "STATUS::READY_TO_CONNECT". Nothing states target roles, whether he is open to work, notice period, relocation, time-zone overlap, or whether remote means India, APAC, or global.
- **Why It Hurts:** Recruiters filter on logistics before they admire architecture. Ambiguity creates friction and mis-targeted outreach, and "READY_TO_CONNECT" is meaningless status theatre.
- **Concrete Fix:** Add one plain line under the hero role, adjusted to the truth: "Open to Staff / Technical Lead roles in platform, identity, and industrial SaaS. Bengaluru-based; remote across India/APAC; [notice period / availability]." If not actively looking, say "Not actively looking; happy to talk about platform and identity architecture." Honesty converts better than fake availability.

## C8. Public phone, email, and birth-date-like identifier are overexposed

- **Section / Location:** Contact panel, terminal `contact` command, JSON-LD, both PDFs.
- **Exact Issue:** `TEL::+91 8840330669`, `MAILTO::singhshivam071093@gmail.com`, and structured data containing `"telephone": "+918840330669"` and the email. The email contains `071093`, which looks like a date of birth.
- **Why It Hurts:** This is a spam, SIM-targeting, social-engineering, and identity-correlation gift, published by someone positioning as an application-security specialist. It also locks a personal Gmail identity into search indexes and PDFs.
- **Concrete Fix:** Remove phone from the web page, terminal, JSON-LD, and `llms.txt`. Keep phone only in a resume sent to a named recruiter, if at all. Publish a domain email alias. Remove telephone from structured data. Treat contact minimisation as a security-design signal, not a missing feature.

## C9. Resume CTA does not behave like a download and gives no document context

- **Section / Location:** Hero "Download resume", footer "Resume", terminal `resume`.
- **Exact Issue:** The hero link opens `/resume.pdf` in a new tab (`target="_blank"`) with no `download` attribute, no file name, no date/version, and no indication of length. Footer label is just "Resume" with a right arrow.
- **Why It Hurts:** The label promises a download; the behaviour opens a tab. Recruiters working through candidates want a predictably named file they can save and forward. `resume.pdf` in a downloads folder is anonymous.
- **Concrete Fix:** Serve the file as `Shivam-Singh-Staff-Software-Engineer-Resume.pdf`, add a real download behaviour or relabel the button "View resume (PDF)", and show "PDF · 2 pages · Updated Dec 2026" beside it. Keep the canonical URL stable, but set a sensible download filename.

## C10. Mixed British and American spelling throughout

- **Section / Location:** About, Expertise, Experience, Selected Platforms, PDFs.
- **Exact Issue:** British forms include "modernising", "modernisation", "licences", and "licence lifecycle". American forms include "authorization", "containerized", "Analyzed", and the product-style "License Manager" / "cloud license manager". "Bengaluru" and "Bangalore" are also mixed.
- **Why It Hurts:** It signals copy assembled from multiple sources and never edited. For a Staff engineer expected to write design documents and executive updates, sloppy written English is a direct competence signal.
- **Concrete Fix:** Pick one locale. For an India-based engineer targeting global product companies, use American spelling consistently except in proper product names: modernizing, modernization, licenses, authorization, containerized, analyzed, Bengaluru. Run a spelling pass over site, PDFs, README, alt text, and metadata in the same change.


---

# High

## H1. Hero proves identity, not value

- **Section / Location:** Hero.
- **Exact Issue:** "HELLO, WORLD. I'M / SHIVAM SINGH. / STAFF SOFTWARE ENGINEER / I build the shared platforms behind industrial software — identity, licensing, and the browser products engineers use to design machines." Tags are "/.NET /REACT /AZURE /SECURITY". Location line adds "WORKING ACROSS THE STACK".
- **Why It Hurts:** Name and title are clear, but the value proposition is generic. "Shared platforms", "browser products", and "working across the stack" could describe hundreds of senior engineers. "Design machines" is also imprecise for gear/engineering calculation software and may undersell the domain.
- **Concrete Fix:** Replace with scope and consequence: "Staff Software Engineer leading identity, licensing, and browser-based engineering platforms at Gleason. I lead five engineers and own the shared services [N] products integrate against." Tags should be evidence, not decoration: ".NET · React · Azure · OpenIddict · TPM-backed identity". Delete "HELLO, WORLD" and "WORKING ACROSS THE STACK".

## H2. About section is a longer restatement, not a leadership narrative

- **Section / Location:** About, "Beyond the syntax."
- **Exact Issue:** Lead: "I work on the platforms that more than one product has to share." Body repeats hero, lists KISSsoft/GEMS AI, then DealerSocket/Allscripts history. Quote: "I focus on clear API boundaries, shared identity and licensing services, and software the team can maintain. I work through design trade-offs with engineers and stay involved when production issues need attention."
- **Why It Hurts:** There is no arc: no promotion story, no hardest decision, no failure/lesson, no technical strategy, no mentoring outcome, no cross-team influence. "Still hands-on" and "stay involved" sound defensive, as if pre-answering a fear that Staff means detached.
- **Concrete Fix:** Rewrite About in three moves: (1) current mandate and team scope; (2) one hard platform decision and its trade-off; (3) how he multiplies other engineers. Example opening: "I was promoted to Staff after taking ownership of the identity and licensing services multiple Gleason products depend on. My job is to make those shared boundaries boring: clear contracts, strong security defaults, and integration paths product teams can adopt without my team in the room."

## H3. Staff and Senior Gleason bullets are nearly interchangeable

- **Section / Location:** Experience, Gleason Staff (Apr 2026–Present) vs Senior (Aug 2021–Mar 2026).
- **Exact Issue:** Staff: "Architect and build secure, distributed enterprise applications…" Senior: "Designed and delivered enterprise applications…" Staff: "Provide technical direction through architecture reviews…" Senior: "Contributed to technical design, code reviews, troubleshooting…" Both list Service Bus, async workflows, APIs, auth, cloud/customer-hosted environments, and production troubleshooting.
- **Why It Hurts:** If the work did not visibly change at promotion, a panel will question whether Staff is a real level change or a retention title. The recent promotion date makes this scrutiny sharper.
- **Concrete Fix:** Make Senior bullets about systems delivered. Make Staff bullets about mandate: teams influenced, standards set, architecture decisions owned, engineers led/mentored, roadmap trade-offs, and outcomes across products. Add one explicit promotion line: "Promoted Apr 2026 to lead [scope] across [teams/products]."

## H4. Expertise section is a 42-item keyword dump

- **Section / Location:** Expertise, four modules.
- **Exact Issue:** Skills range from "OpenIddict", "WebAuthn / FIDO2", and "Microsoft.Extensions.AI" down to "HTML / CSS", "Code reviews", "Mentoring", "Agile delivery", "NuGet", "VB.NET / VB6", "ASP.NET Web Forms", and "Crystal Reports". Azure Service Bus, TPM, DPoP, and mTLS — central to the Staff story — are absent from the skill modules.
- **Why It Hurts:** Undifferentiated lists read as ATS stuffing. Junior/legacy filler dilutes the premium specialisms, and missing core Staff technologies show the taxonomy was not thought through.
- **Concrete Fix:** Cut to 16–20 current, defensible skills grouped by depth: "Lead with" (platform architecture, identity/security, .NET, React, Azure), "Use regularly", and "Earlier" for legacy. Move VB6/Web Forms/Crystal Reports to an "Earlier technologies" line in the resume only. Add Service Bus, TPM/hardware attestation, DPoP, and mTLS where they belong.

## H5. Selected Platforms cards have no role, scale, status, or outcome fields

- **Section / Location:** Selected Platforms, all four cards.
- **Exact Issue:** Cards give label, heading, one paragraph, and stack chips. Third card heading is the generic "Application security" while others are product names. Tenses drift: "I built…", "I'm also building…", "My focus was…". A note underneath says: "Architecture-level descriptions only. No private diagrams, metrics, or customer data."
- **Why It Hurts:** The disclaimer draws attention to the absence of proof and sounds like an excuse. Without status (shipped/in progress), adoption, or personal role, the cards are architecture summaries, not case studies.
- **Concrete Fix:** Give every card the same evidence structure: **Role**, **Problem**, **Decision**, **Outcome**, **Stack**, **Status**. Rename card 3 to the actual platform name used in the resume, e.g. "Enterprise Authentication and SSO Platform". Replace the disclaimer with nothing, or with "Customer and deployment details omitted; scope and outcomes available in conversation." Then actually provide scope and outcomes.

## H6. Header navigation hides the conversion actions

- **Section / Location:** Site header.
- **Exact Issue:** Desktop nav is lowercase "about / expertise / experience / work". There is no Contact, Resume, LinkedIn, or GitHub in the header. The only action is "LET'S TALK", which immediately opens a mail client. Header is `position: relative`, not sticky, so navigation disappears after the hero.
- **Why It Hurts:** A recruiter who decides mid-page to act must hunt. Mailto as the sole header CTA is high-friction and fails for users without a configured mail client. Lowercase nav also clashes with the all-caps shouting elsewhere.
- **Concrete Fix:** Make a slim sticky header with: About, Work, Experience, Resume (PDF), LinkedIn, Contact. Keep one primary CTA. Use sentence case. Ensure the sticky header does not cover anchored sections; `scroll-padding-top` must match its real height at every breakpoint.

## H7. Primary hero CTA sends recruiters away from proof

- **Section / Location:** Hero actions.
- **Exact Issue:** Primary button: "Explore my work" jumps to `#systems`, skipping About, Expertise, and Experience. Secondary: "Download resume". No LinkedIn or contact action in the hero.
- **Why It Hurts:** "Explore" is vague, and the destination cards are the least quantified part of the page. The two actions recruiters actually take — resume and LinkedIn/contact — are secondary or absent.
- **Concrete Fix:** Primary: "View resume". Secondary: "Selected work". Add quiet text links for LinkedIn and email under the buttons. Or, if the goal is conversation over applications, primary "Contact" and secondary "Resume (PDF)". Pick one conversion goal and design for it.

## H8. Typography is too small where it matters and too loud where it does not

- **Section / Location:** Global CSS; system strip, nav, tags, terminal, captions, footer, contact bottom bar.
- **Exact Issue:** Repeated 8px, 9px, 10px, and 11px monospace text: system strip 9px (8px mobile), hero tags 10px, hero location 9px, terminal captions 9px (8px mobile), terminal body 10px (9px mobile), footer links 10px, contact bottom 9px (8px mobile). Meanwhile the name is up to 132px and section headings up to 70px.
- **Why It Hurts:** The hierarchy is inverted: decoration is huge, information is tiny. Recruiters over 40, anyone on a laptop at arm's length, and mobile users will simply not read the small mono text. It also signals style over communication.
- **Concrete Fix:** Set a hard floor: body text 15–16px, secondary text minimum 12px, captions minimum 11px with strong contrast. Reserve monospace for code-like labels only. Reduce hero name size if needed to fund readable supporting text and proof metrics.

## H9. Low-contrast muted text fails or borders on failing WCAG AA

- **Section / Location:** Side index, system strip, terminal placeholder/footer, contact panel punctuation.
- **Exact Issue:** Measured from source colours: side index `#546559` on `#0b1110` ≈ **3.07:1** at 9px; system-strip muted `#65776d` on `#0b1110` ≈ **4.0:1** at 9px; terminal placeholder `#677b69` on `#0b1210` ≈ **4.16:1** at 10px; terminal footer `#6e8373` on `#16221b` ≈ **4.03:1** at 8px; contact "?" `#577858` on `#bcf3a4` ≈ **3.9:1**. Normal text needs 4.5:1.
- **Why It Hurts:** This is not just an accessibility checkbox. Low contrast plus tiny mono type is why the page feels like a mood board instead of a document. It also contradicts the "application security / quality" positioning if basic web standards are missed.
- **Concrete Fix:** Raise every text colour to at least 4.5:1 against its actual background, 7:1 for body copy where possible. Test green and amber themes separately. Do not use opacity or muted greens for information-bearing text.

## H10. Mobile hero buries proof under a desktop toy

- **Section / Location:** Hero at ≤980px and ≤680px.
- **Exact Issue:** Layout stacks copy then terminal. Terminal output remains 330–380px tall, ASCII art shrinks to as low as 5px, terminal text drops to 9px, and the input font is 9px. Header actions shrink to 34px targets; "LET'S TALK" drops to 9px.
- **Why It Hurts:** On a phone, the first screens are name, slogan, tags, buttons, then a large fake console. Experience and platform proof are far below. A 9px input also triggers iOS focus zoom behaviour and is miserable to type in. Tap targets under 44px are fiddly.
- **Concrete Fix:** On mobile, show name, role, one-line proof, resume/contact actions, and three metrics before any terminal. Hide ASCII art on small screens. Set input font-size to 16px. Make all interactive targets at least 44×44px. Consider removing the terminal from mobile entirely.

## H11. Terminal keyboard handling breaks normal navigation

- **Section / Location:** `src/components/Terminal.tsx`, input key handler.
- **Exact Issue:** Tab is intercepted for autocomplete when a match exists, Ctrl+L clears output, and the input removes its focus outline (`.terminal__input:focus-visible { outline: none; }`). Output is an `aria-live="polite"` log that can dump the entire career history or skills list at a screen-reader user.
- **Why It Hurts:** Hijacking Tab is a serious keyboard-accessibility failure. A security/quality engineer shipping a focus trap in his own portfolio is an own goal. Huge live-region dumps are unusable.
- **Concrete Fix:** Never intercept Tab. Offer autocomplete suggestions as buttons or with a non-Tab key and visible hint. Restore a clear focus ring. Cap live announcements to a short summary ("Experience shown below") and move long output into the page sections instead of the log.

## H12. Fake affordances: arrows and cards that do not go anywhere

- **Section / Location:** Selected Platforms cards; Experience company lines.
- **Exact Issue:** Every system card has an `ArrowUpRight` icon in the top corner but the card is not a link. Company lines render "Gleason Corporation ↗ Bengaluru", "DealerSocket ↗ Bangalore", and "Allscripts ↗ Bengaluru" as plain text, implying an external link that does not exist.
- **Why It Hurts:** Users click dead UI, feel tricked, and trust drops. Designers notice this instantly; hiring managers feel it as friction.
- **Concrete Fix:** Either make cards link to a real case-study section/anchor and company names link to official company pages, or remove the arrows. Location should be plain text with a map-pin or separator, not an external-link glyph.

## H13. Awards and differentiators are omitted; weak signals are promoted

- **Section / Location:** Site vs PDFs; Education section.
- **Exact Issue:** Site omits DealerSocket Star of the Month awards, Allscripts Spot/CLEAR awards and Innovation Champions Club, Scrum Master role in the timeline, and any certification. It prominently shows "2012 — 2016 · CGPA 7.7/10" and "English · Hindi" as a full section.
- **Why It Hurts:** After nearly a decade, CGPA is a junior signal and 7.7/10 is not a strength to advertise. Languages without proficiency are filler. Meanwhile real third-party recognition that could differentiate him is hidden in PDFs.
- **Concrete Fix:** Remove CGPA. Keep degree, university, years only. Add a compact "Recognition" line with awards and years. State language proficiency only if relevant to target roles. If Azure Fundamentals is the only certification, either omit it at Staff level or replace it with a role-relevant advanced credential; a foundational badge undersells him.

## H14. Public repository undermines the professional story

- **Section / Location:** Footer GitHub link → `sks710931/shivamsinghdotdev` README and repo metadata.
- **Exact Issue:** Repo has no description and its homepage points to `https://shivamsinghdotdev.vercel.app`, not the canonical domain. README exposes internal process: "supplied `Profile (1).pdf` LinkedIn export", "earlier supplied resume", "follow-up context", and "Vercel project … in `cryptobabys-projects`". Package has no test, lint, or CI scripts.
- **Why It Hurts:** A Staff hiring manager who clicks GitHub sees process notes, a crypto-flavoured team name, stale homepage metadata, and no quality gates. It reinforces the Solidity distraction and suggests the portfolio was assembled rather than engineered.
- **Concrete Fix:** Set repo description and homepage to the canonical site. Rewrite README as a professional project readme: purpose, stack, local run, accessibility/performance notes, licence. Remove source-document and deployment-account details. Add typecheck/lint/test scripts and CI, or make the repo private if it is not meant as evidence.


## H15. GitHub profile bio contradicts the entire site

- **Section / Location:** Footer GitHub link → github.com/sks710931.
- **Exact Issue:** GitHub bio reads "Ethereum Developer | Building dApps & Smart Contracts | Solidity • Web3 • React", while the site positions him as "STAFF SOFTWARE ENGINEER" building identity, licensing, and industrial SaaS.
- **Why It Hurts:** This is the first external proof a hiring manager checks, and it tells a different career story. Combined with the vague Solidity timeline entry, it makes the Staff platform narrative look like a recent rebrand rather than a decade-long specialism.
- **Concrete Fix:** Change GitHub bio to match the canonical positioning: "Staff Software Engineer · Platform, identity & licensing · .NET / React / Azure". Pin repositories that evidence platform engineering, or pin none. Archive or de-emphasise stale Web3 repos if they no longer represent the target role.

## H16. Experience section is the densest wall on the page

- **Section / Location:** Experience timeline.
- **Exact Issue:** Six entries, 29 bullets, plus tag chips for recent roles and none for Allscripts. Gleason entries carry 6–7 long bullets each. The sticky left rail ("Built over time." / "// SCROLL THROUGH THE LOGS ↓") leaves most of the left half empty while the right column scrolls. Intern bullets get similar visual weight to Staff bullets.
- **Why It Hurts:** Recruiters scan; they do not read 29 responsibility bullets. Equal weight for intern and Staff work flattens the seniority story, and the empty rail wastes half the viewport.
- **Concrete Fix:** Collapse pre-2019 roles to one or two lines each. Cap each Gleason role at four outcome bullets. Move tag chips into a single "stack" line or delete them where Expertise already covers it. Use the left rail for a compact career summary: years, employers, promotion, team size.

---

# Medium

## M1. Cliché and junior-sounding section titles

- **Section / Location:** Section headings throughout.
- **Exact Issue:** "Beyond the syntax.", "What I bring to the table.", "Built over time.", "What I've worked on.", "Have a complex problem to solve?", "HELLO, WORLD. I'M", "Welcome, curious human."
- **Why It Hurts:** These are portfolio-template phrases. They consume the largest type on the page while saying nothing a Staff panel can evaluate. "What I bring to the table" in particular is interview cliché.
- **Concrete Fix:** Use descriptive headings that carry information: "Platform leadership at Gleason", "Identity, licensing, and industrial SaaS", "Career", "Selected platforms", "Contact". Personality belongs in one line, not every heading.

## M2. Defensive and AI-flavoured filler phrases

- **Section / Location:** About, footer, mobile hint, contact, systems note.
- **Exact Issue:** "I'm still hands-on…", "Designed & built by Shivam Singh. / No unnecessary complexity.", "BUILT, NOT GENERATED BY A SHELL" (rendered but `display: none` at every breakpoint in current CSS — dead markup), "Always interested in thoughtful conversations…", "Architecture-level descriptions only. No private diagrams, metrics, or customer data."
- **Why It Hurts:** Each line protests too much. "No unnecessary complexity" on a site with a fake terminal, two colour themes, ASCII art, and 42 skills is self-refuting. Denying AI generation invites the suspicion it denies.
- **Concrete Fix:** Delete all five. Replace with evidence or nothing. Remove the dead `.mobile-bottom-hint` element and CSS.

## M3. Buzzword density without definitions or evidence

- **Section / Location:** Staff bullets, GEMS AI card, expertise descriptions.
- **Exact Issue:** "secure, distributed enterprise applications", "scalable asynchronous architectures", "stateful processing workflows", "long-running sessions and callbacks", "deterministic validation and sound engineering practices", "governed AI", "agent workflows manageable", "turning service definitions into deployable code".
- **Why It Hurts:** A Staff panel will probe every one of these phrases. If the site cannot say what was governed, what failed, what recovered, or what "deterministic validation" rejected, the language reads as generated padding.
- **Concrete Fix:** For each buzzword, add the concrete mechanism and result or delete it. Example: "Agent runs pause for human approval before write actions; every step is audit-logged and resumable after worker failure, cutting manual recovery from [X] to [Y]."

## M4. Grammar, punctuation, and naming inconsistencies

- **Section / Location:** Throughout copy and data.
- **Exact Issue:** Oxford comma appears in About ("identity, licensing, and governed AI") but not in timeline bullets ("identity, authentication, authorization and application security"). "Full Stack Developer" vs "full-stack"; "sign-on" vs "sign-in" vs "SSO" used interchangeably; "proof-of-concepts" should be "proofs of concept"; undefined "POCs"; "harness" for the TPM identity work is vague; name alternates between "Shivam Singh" and "Shivam Kumar Singh" without explanation; LinkedIn handle `sks71093` vs GitHub `sks710931` looks like a typo even if both are correct.
- **Why It Hurts:** Individually small, collectively they signal unedited copy. At Staff level, written precision is part of the job sample.
- **Concrete Fix:** Adopt a style sheet: one name form, one spelling locale, Oxford comma everywhere, defined acronyms on first use, "proofs of concept", and a precise noun for the TPM work ("installation identity service"). If handles cannot be aligned, ensure both profiles cross-link so the difference looks intentional.

## M5. Dates create avoidable questions

- **Section / Location:** Experience timeline.
- **Exact Issue:** DealerSocket ends August 2021 and Gleason starts August 2021; freelance Solidity overlaps Gleason for four years; "nearly ten years" / "nearly 10 years" is now stale for an October 2016 start viewed in late December 2026 (over ten years including internship, about nine years post-internship — the basis is never stated); Staff role began April 2026, so most Staff bullets describe a mandate held for months, in present tense, without shipped outcomes.
- **Why It Hurts:** Panels do date arithmetic. Overlaps and stale tenure claims invite credibility questions that distract from the work.
- **Concrete Fix:** State tenure precisely and consistently: "10 years in software engineering since 2016" or "9+ years post-internship". Clarify the August 2021 transition if needed. For the Staff role, separate "mandate" from "shipped since promotion" and date the shipped items.

## M6. Section numbering is duplicated and confusing

- **Section / Location:** Hero, About, Expertise, Experience, Systems, Education, Contact, side index.
- **Exact Issue:** Hero terminal is "01 / INTERACTIVE CONSOLE" and About is also "01". About rail says "ABOUT.EXE", Experience rail "HISTORY.LOG", side index says "SYS.ARCHITECTURE 01—06", navigation numbers run 00–05, Education/Languages is unnumbered between 04 and 05, and contact is "05 / CONTACT".
- **Why It Hurts:** Numbering that does not number anything reliably is decoration pretending to be information architecture. It makes the page feel generated from a template.
- **Concrete Fix:** Either number sections once, in order, everywhere, or remove numbers. Education should be part of About or a compact footer block, not an unnumbered interruption before Contact.

## M7. Visual system is coherent but dated and one-note

- **Section / Location:** Global design.
- **Exact Issue:** Near-black background, lime-green accent, Space Mono labels, grid overlay, radial glow, blinking cursor, terminal window with traffic-light dots, and an amber alternate theme toggled by sun/moon icons that do not mean light/dark. Theme choice is not persisted and ignores `prefers-color-scheme`; there is no light mode.
- **Why It Hurts:** Green-on-black terminal is a well-worn developer-portfolio cliché. It photographs well and ages badly. Sun/moon semantics for a green/amber swap confuse users. A dark-only site also fails users who need light mode for readability.
- **Concrete Fix:** Keep a restrained dark identity if desired, but add a real light theme, persist preference, respect system preference, and label the toggle accurately. Reduce mono to labels, remove grid/glow/cursor decoration, and let typography and proof carry the design.

## M8. Card layouts waste space and misalign content

- **Section / Location:** Expertise grid, Selected Platforms grid, Education/Languages, Contact panel, core-stack strip.
- **Exact Issue:** Expertise cards use fixed minimum heights; shorter modules leave dead space at the bottom while longer ones fill. System-card stack chips are not consistently bottom-aligned and the identity card wraps to more rows. Education heading is long while Languages is sparse. Contact panel's right half is largely empty. "CORE STACK" strip ends around mid-width, leaving the right half unfinished. Hero leaves a large empty band before About.
- **Why It Hurts:** Uneven whitespace reads as unfinished layout, not intentional minimalism. A senior product designer reviewing this candidate's product judgement will notice.
- **Concrete Fix:** Align card footers, equalise content length by editing copy rather than stretching boxes, balance Education/Languages into one compact row, fill or narrow the contact panel, make the stack strip full-width or remove it, and tighten hero bottom spacing.

## M9. Anchor navigation lands badly and breaks browser expectations

- **Section / Location:** Header/nav/footer anchor behaviour in `src/App.tsx`.
- **Exact Issue:** Clicks call `preventDefault()`, smooth-scroll, and `pushState` the hash, but there is no `popstate` handler, focus is not moved to the target section, and landing position leaves the heading about one-third down the viewport with the previous section still visible. Explicit `behavior: "smooth"` also overrides reduced-motion preference in JS.
- **Why It Hurts:** Back button, keyboard focus, screen-reader position, and reduced-motion settings all behave worse than native anchors. For a quality-focused engineer, reinventing anchor behaviour badly is a tell.
- **Concrete Fix:** Use native anchors with CSS `scroll-margin-top`, or implement the full pattern: focus management, `popstate`, reduced-motion check, and correct offset. Test keyboard-only navigation end to end.

## M10. Contact section asks for conversation without giving a reason or route

- **Section / Location:** Contact panel.
- **Exact Issue:** "Have a complex problem to solve?" / "Always interested in thoughtful conversations around architecture, distributed systems, security, and applied AI." Actions are mailto and copy-email. No LinkedIn action, no role types, no response expectation, no location/time-zone restatement.
- **Why It Hurts:** Generic openness attracts generic outreach. Recruiters with a specific Staff role cannot tell if he wants it. Mailto-only contact excludes users who prefer LinkedIn.
- **Concrete Fix:** State desired conversations precisely: "Staff / Technical Lead roles in platform, identity, and industrial SaaS; architecture advisory; speaking." Add LinkedIn as a first-class action. Keep copy-email, and add an `aria-live` confirmation for "Copied!".

## M11. SEO and metadata are present but sloppy in details

- **Section / Location:** `src/app/layout.tsx`, `src/seo.ts`, `src/app/sitemap.ts`, `public/llms.txt`, social images.
- **Exact Issue:** Open Graph image is 1734×907 (not the standard 1200×630) and about 1.3 MB; a second square OG image may be picked unpredictably by scrapers; portrait/story images add megabytes of unused assets. Sitemap sets `lastModified` to `new Date()` on every request, claiming the page and resume changed today, every day. `robots.txt` disallows `/fonts/`. No Twitter creator handle. Manifest icon is SVG only. JSON-LD publishes phone/email. Page title/description are competent but generic.
- **Why It Hurts:** Oversized social images slow unfurls; a lying sitemap trains crawlers to ignore freshness signals; structured-data contact exposure is a privacy own goal. Details like these separate polished from assembled.
- **Concrete Fix:** Ship one 1200×630 OG image under ~300 KB, remove unused social variants from the repo or document their use, set sitemap `lastModified` from real content dates, allow font crawling or remove the rule, add PNG/Apple touch icons, and strip phone/email from JSON-LD.

## M12. Performance and engineering signals in source are mixed

- **Section / Location:** `src/app/page.tsx`, `src/App.tsx`, `package.json`, fonts.
- **Exact Issue:** The whole page is a client component (`"use client"` in `App.tsx`) and the home page forces per-request rendering with `await connection()`, so a largely static portfolio pays dynamic-rendering and hydration costs. Three font families are self-hosted and preloaded, including two Space Mono weights. No analytics or conversion measurement is present. No tests, lint, or CI scripts exist.
- **Why It Hurts:** A Staff engineer should be able to explain why a static profile needs dynamic rendering and full hydration. Without measurement, he cannot know whether recruiters click resume, LinkedIn, or nothing.
- **Concrete Fix:** Render statically, hydrate only interactive islands (terminal, theme, mobile menu), subset/preload only critical fonts, and add privacy-respecting analytics for resume/LinkedIn/contact clicks. Add lint, typecheck, accessibility checks, and CI to the repo.

## M13. Accessibility gaps beyond contrast

- **Section / Location:** Header, terminal, contact, footer, global CSS.
- **Exact Issue:** Skip link targets `#home` (the main element) without moving focus; mobile menu button label is always "Toggle menu" with no state in the label and no Escape-to-close; theme button has no `aria-pressed`; external links open new tabs without warning; "MAILTO::" / "TEL::" / "STATUS::" labels are poor screen-reader text; active nav and current-role states rely heavily on colour; copy-email success is visual only; terminal shortcut chips and footer links are small targets.
- **Why It Hurts:** Individually minor, together they show accessibility was styled rather than tested. Enterprise customers and public-sector-adjacent employers notice.
- **Concrete Fix:** Move focus on skip/anchor navigation, label menu open/close state, add `aria-pressed` to theme toggle, warn on new-tab links or stop opening new tabs, use plain link text ("Email", "Phone"), add non-colour current indicators, announce copy success, and enlarge targets to 44px.

## M14. No human proof: photo, testimonials, writing, or talks

- **Section / Location:** Entire site.
- **Exact Issue:** There is no photograph, no recommendation/testimonial, no article, talk, open-source contribution, or design document sample. Social preview images exist, but the page itself is text, cards, and a terminal.
- **Why It Hurts:** Staff hiring is trust hiring. Anonymous terminal aesthetics plus unverified claims ask the reader to trust without evidence. One credible quote from a manager/architect or one substantive technical write-up would do more than the terminal.
- **Concrete Fix:** Add a professional photo in About, one or two short attributed recommendations (with permission), and links to writing/talks/open-source work if they exist. If none exist, write one deep post on TPM-backed installation identity or licence-state design and link it from the relevant card.

---

# Low / Nitpicks

## L1. Incomplete coordinates and location theatre

- **Section / Location:** System strip.
- **Exact Issue:** "BLR, IN / 12.9716° N" gives latitude without longitude. "TERMINAL PORTFOLIO / ONLINE" and side index "SYS.ARCHITECTURE 01—06" add no information.
- **Why It Hurts:** Half a coordinate is a precision costume. It signals decoration copied without checking.
- **Concrete Fix:** Delete the strip and side index, or replace with useful facts: role, location, availability. If coordinates stay, give both and explain why.

## L2. Slash-prefixed tags and labels

- **Section / Location:** Hero tags, header nav, section rails.
- **Exact Issue:** "/.NET /REACT /AZURE /SECURITY", nav items rendered with a leading "/", "ABOUT.EXE", "HISTORY.LOG", "$ cat education.txt", "$ cat languages.txt".
- **Why It Hurts:** File-system cosplay. It makes ordinary information harder to parse and dates the design.
- **Concrete Fix:** Plain labels: ".NET · React · Azure · Security", "About", "Experience", "Education", "Languages".

## L3. Terminal details that do not survive scrutiny

- **Section / Location:** Terminal component.
- **Exact Issue:** Fake `v1.0.0`, traffic-light dots that do nothing, visible scrollbar before overflow, `sudo` easter egg ("Access denied. Least privilege is a feature, not a bug.") not listed in help, no "did you mean" for invalid commands, help output pushes ASCII banner out of view, error red breaks palette, `ls` returns section names with trailing slashes that are not commands.
- **Why It Hurts:** Each detail invites interaction and then disappoints. Easter eggs are junior-portfolio currency.
- **Concrete Fix:** If the terminal remains, make every visible control work, add command suggestions, keep help compact, and remove fake chrome. Otherwise delete the terminal.

## L4. Punctuation and typographic tics

- **Section / Location:** Headings and labels.
- **Exact Issue:** Almost every heading ends with an accent-coloured full stop: "SHIVAM SINGH.", "Beyond the syntax.", "What I bring to the table.", "Built over time." Contact heading uses a muted "?" that fails contrast. Ellipsis in "type a command..." uses three dots.
- **Why It Hurts:** A repeated tic becomes a template fingerprint. It also makes headings read as slogans rather than labels.
- **Concrete Fix:** Remove decorative full stops from headings. Use a proper ellipsis character where needed. Fix contact punctuation contrast.

## L5. Footer is overloaded and slightly broken in structure

- **Section / Location:** Footer.
- **Exact Issue:** Footer repeats all nav items plus GitHub, LinkedIn, Email, Resume, and "BACK TO TOP ↑". Brand mark `>_` is absolutely positioned with a negative translate, requiring compensating padding on mobile. Copyright year appears in hero bottom rule and again in footer.
- **Why It Hurts:** Duplicated navigation and fragile positioning suggest layout patching. Two copyright lines on one page is careless.
- **Concrete Fix:** Footer should contain identity, LinkedIn, GitHub, email, resume, and one copyright line. Remove duplicated section nav and the absolute-positioned mark.

## L6. Resume PDF is three pages and dense

- **Section / Location:** `/resume.pdf`.
- **Exact Issue:** The linked resume opens as a 3-page PDF with a long summary, nine core competencies, detailed Gleason subsections, and a dense skills block. Title inside alternates "Staff Software Engineer" and "Staff Engineer".
- **Why It Hurts:** For most Staff applications, two tight pages beat three dense ones. Recruiters skim page one; if outcomes are not there, length hurts.
- **Concrete Fix:** Produce a 2-page outcome-led resume: summary with scope, Gleason achievements with numbers, earlier roles compressed, skills pruned. Keep a longer CV only if a specific application asks for it.

## L7. `llms.txt` and structured data repeat the weakest facts

- **Section / Location:** `public/llms.txt`, JSON-LD.
- **Exact Issue:** Both repeat email, employer, and generic specialisms. `llms.txt` adds no outcomes, availability, or canonical role statement beyond the meta description.
- **Why It Hurts:** Machine-readable surfaces now shape AI-generated candidate summaries. Feeding them generic copy produces generic summaries.
- **Concrete Fix:** Rewrite both from the canonical fact table: exact title, scope, platforms, outcomes, location/remote scope, LinkedIn/GitHub, resume URL. Remove phone.

## L8. 404 page is competent but disconnected

- **Section / Location:** `src/app/not-found.tsx`.
- **Exact Issue:** "404 / NOT_FOUND / This page is not on the portfolio." Link goes to the absolute home URL. No resume/contact recovery links, no header/footer.
- **Why It Hurts:** Minor, but a dead end is a dead end. Recruiters following an old link should land on recovery actions.
- **Concrete Fix:** Add Home, Resume, LinkedIn, and Contact links in the same visual system. Use a relative home link.

---

# Top 5 Highest-Impact Fixes (Ranked by ROI)

## 1. Add verified outcomes to every Gleason platform and top bullet

- **Why first:** This converts the site from Senior responsibilities to Staff evidence. Nothing else matters if this stays missing.
- **Done when:** Each platform card states role, adoption/scope, decision, and measurable result; hero or About carries three headline metrics; every number can be defended in interview.

## 2. Verify and professionalise contact identity

- **Why second:** A wrong or unmonitored inbox silently kills conversion; public phone/Gmail exposure is a security-brand contradiction.
- **Done when:** Test email round-trips through the public address, a domain alias is published, phone is removed from web/JSON-LD/terminal, and PDFs match.

## 3. Rebuild the hero around proof, demote or delete the terminal

- **Why third:** First-viewport seniority perception drives whether the rest is read. The terminal currently spends that budget on a gimmick.
- **Done when:** Name, Staff role, mandate, team scope, three metrics, resume/LinkedIn/contact actions are visible without typing, scrolling, or decoding anything — on desktop and mobile.

## 4. Create one canonical fact table and regenerate every surface

- **Why fourth:** Title/date/company/spelling inconsistencies across site, PDFs, LinkedIn, GitHub, README, and metadata are credibility leaks that compound.
- **Done when:** Site, resume, profile PDF, LinkedIn, GitHub bio, repo metadata, and `llms.txt` agree on title, dates, company names, location spelling, tenure, awards, and certification.

## 5. Fix readability and conversion mechanics

- **Why fifth:** Tiny low-contrast mono text, non-sticky nav, mailto-only header CTA, fake card arrows, and Tab-hijacking terminal actively repel the readers the site exists for.
- **Done when:** Text meets size/contrast floors, sticky header carries Resume/LinkedIn/Contact, cards either link or lose arrows, keyboard navigation is native and tested, and mobile shows proof before decoration.

---

# Appendix A — Suggested Hero Rewrite (fill verified numbers only)

> **Shivam Singh**  
> **Staff Software Engineer — Platform, Identity & Licensing**  
> I lead five engineers at Gleason building the shared identity, licensing, and browser-based engineering platforms other products integrate against.  
> [N products integrated] · [N engineers/teams enabled] · [measurable reliability, adoption, or delivery outcome]  
> Bengaluru, India · Remote across [scope] · Open to [role types]  
> [View resume (PDF)] [Selected work] [LinkedIn] [Email]

Delete: "HELLO, WORLD", ASCII terminal from the hero, slash tags, coordinates, "WORKING ACROSS THE STACK", "SCROLL TO DECODE".

# Appendix B — Bullet Rewrite Template

Weak current pattern:

> "Drive system design across identity, authentication, authorization and application security, including OAuth 2.0/OIDC, OpenIddict and hardware-backed device identity using TPM."

Staff pattern:

> "Own Gleason's shared identity platform (OpenIddict, OIDC/PKCE, WebAuthn/passkeys) adopted by [N] products, replacing [N] product-specific logins. Designed TPM-backed installation identity with EK CA validation, DPoP, and mTLS to bind tokens to non-exportable device keys; [status/outcome: shipped to X, reduced Y, passed Z review]."

Apply the same transformation to licensing, KISSsoft SaaS, GEMS AI, Service Bus workflows, and CI/CD. If a bracket cannot be filled truthfully, narrow the claim until it can.

# Appendix C — Pre-Send Checklist

- [ ] Public email tested end-to-end from an external account
- [ ] Phone removed from web page, terminal, JSON-LD, and `llms.txt`
- [ ] Hero states mandate, team scope, availability, and remote scope in plain English
- [ ] Three verified outcome metrics visible in first viewport
- [ ] Every platform card has role, decision, adoption, outcome, status
- [ ] Staff vs Senior bullets visibly differ in scope
- [ ] Solidity entry evidenced and past-tense, or removed
- [ ] One spelling locale; Bengaluru everywhere; Oxford commas consistent
- [ ] Titles/dates/companies identical across site, PDFs, LinkedIn, GitHub
- [ ] GitHub bio and pinned repos match Staff positioning
- [ ] CGPA removed; awards added; certification decision made consistently
- [ ] Resume is 2 pages, outcome-led, sensibly named, truly downloadable
- [ ] Header sticky with Resume, LinkedIn, Contact
- [ ] No fake arrows; every card/control does what it implies
- [ ] Body text ≥15px, secondary ≥12px, contrast ≥4.5:1 in both themes
- [ ] Keyboard-only pass: Tab order, focus visible, no Tab hijack, Escape closes menu
- [ ] Mobile pass on a real device: proof before terminal, 44px targets, 16px input
- [ ] Sitemap dates truthful; OG image 1200×630 and lightweight
- [ ] Repo description/homepage/README professional; CI checks pass

*End of audit.*
