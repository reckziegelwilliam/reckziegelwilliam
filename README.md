# Hi, I'm Liam Reckziegel

I'm a product engineer in Los Angeles. I came to software through copywriting. At [Charter Space](https://www.liamrex.io/work/charter-space), I built software for spacecraft planning and risk analysis. At [TOUT](https://www.liamrex.io/work/tout-technologies), I rebuilt a React Native app that crashed during everyday use.

I built [ArtistOS](https://www.liamrex.io/work/artistos) for working artists. I also make games and maps. Can you tell which route across the Sierra Nevada crests first just by listening?

[Portfolio](https://www.liamrex.io/) · [All products and projects](https://www.liamrex.io/lab) · [Discuss a role](https://www.liamrex.io/contact?type=hire) · [Hire me for a project](https://www.liamrex.io/contact?type=studio)

[Charter Space](#charter-space) · [Open source](#open-source) · [Engineering and studio](#engineering-work) · [Climate and community](#climate-and-community) · [Products](#products) · [Games and sketches](#games-and-sketches) · [Writing](#writing)

<a href="https://www.liamrex.io/challenges/hear-the-mountain"><img src="https://www.liamrex.io/challenges/hear-the-mountain.webp" width="49%" alt="Hear the Mountain. Two elevation profiles cross a blue relief map of the Sierra Nevada." /></a> <a href="https://www.liamrex.io/challenges/beneath-our-feet"><img src="https://www.liamrex.io/challenges/beneath-our-feet.webp" width="49%" alt="Beneath Our Feet. Gold flecks mark reported treasure finds across England, Wales and Northern Ireland." /></a>

[Hear the Mountain](https://www.liamrex.io/challenges/hear-the-mountain) turns elevation into pitch. You can also trace each line or use the text view. In [Beneath Our Feet](https://www.liamrex.io/challenges/beneath-our-feet), dig through 25 years of treasure reports and turn a coin over in 3D. A whole hoard can count as one find. [Download the source](https://www.liamrex.io/challenges/beneath-our-feet-source.zip).

## Charter Space

Senior Software Engineer · January to October 2026

I built a spacecraft health scoring system. I wrote the calculations and designed a view that let reviewers trace a score back to the engineering data that drove it.

- **Spacecraft risk** · I used historical spacecraft records to develop risk estimates for fault tree analysis. I interviewed people who would use the results and turned their questions into requirements for comparing spacecraft with similar designs.
- **Engineering planning** · I connected spacecraft systems to requirements, tasks and the tests engineers used to verify them. I built planning views in Next.js and integrated Jira so teams could follow that work across tools.
- **Data migration** · I migrated planning data in PostgreSQL while teams kept working. I checked the results against the original records before switching over.
- **Quality engineering** · I led development of a shared QA platform across repositories. We grouped recurring test failures so engineers could spot regressions and colleagues outside engineering could follow the same bugs in plain language.

[Charter Space case study](https://www.liamrex.io/work/charter-space) · [What spacecraft telemetry can teach backend teams](https://www.liamrex.io/blog/spacecraft-telemetry-observability)

## Open source

### Changes that landed upstream

A private chat worked once, then threw a permission error when you reopened it. In **[Supabase JS #1908](https://github.com/supabase/supabase-js/pull/1908)**, I fixed the Realtime client so it kept the app's custom JWT when the channel rejoined. The regression test checks the token on the second join. [How I traced it](https://www.liamrex.io/blog/supabase-realtime-token-preservation-fix) · [Released in 2.87.1](https://github.com/supabase/supabase-js/releases/tag/v2.87.1)

I added `openfeature manifest delete <flag-name>` to the Go CLI in **[OpenFeature CLI #191](https://github.com/open-feature/cli/pull/191)**. One of the [tests](https://github.com/open-feature/cli/blob/v0.3.14/internal/cmd/manifest_delete_test.go) checks that a failed delete leaves the manifest unchanged. A maintainer incorporated my patch in [#206](https://github.com/open-feature/cli/pull/206), which shipped in [v0.3.14](https://github.com/open-feature/cli/releases/tag/v0.3.14).

In **[React Starter Kit #2140](https://github.com/kriasoft/react-starter-kit/pull/2140)**, I changed what happens when you visit `/`. The edge router uses a cookie hint to choose between the public site and the app. The app checks the session before opening the dashboard. An expired session takes you to sign-in.

### Work in my public forks

- [Sure](https://github.com/reckziegelwilliam/sure/tree/teller-provider-integration) · I built a Teller integration for this Rails personal finance app. I wired the account picker into the existing sync process, imported transactions and balances, and wrote tests for the importer and account unlinking. [Review my 29 commits](https://github.com/reckziegelwilliam/sure/compare/5accbf24b79b265af3e217022fae2d541765814c...028a535df63d8b2297aef2515572dc2a95253423).
- [ECC](https://github.com/reckziegelwilliam/ECC/commit/88da8bdacc024afe103d1435f1687e6ccb83aca5) · I connected prompt templates, tool calls and model selection to the Python `generate` path. I wrote tests for how different providers receive tools and what happens when a model can't accept images.

### Proposals and community work

For React Native Node-API, I proposed [how to package a runnable Expo example](https://github.com/callstackincubator/react-native-node-api/issues/156#issuecomment-3593981713) and [what the prebuilt module guide should tell addon authors](https://github.com/callstackincubator/react-native-node-api/issues/221#issuecomment-3593917228). Both are design discussions. My [First Contributions pull request](https://github.com/firstcontributions/first-contributions/pull/108090) added my name to the contributor list.

### Tools I built

In my **[agent-ready shadcn starter](https://github.com/reckziegelwilliam/agent-ready-shadcn-starter)**, I called `toast()` but forgot to mount the component that displays it. When a save failed, the task disappeared without a word. I wrote a Playwright test that forces a failed request and checks what the person at the keyboard sees. The task list is one of six Next.js examples for reviewing AI-generated UI.

[Watch the failed save](https://www.liamrex.io/blog/testing-failed-saves-in-react) · [Get the test](https://www.liamrex.io/blog/failed-save/failed-save.spec.ts) · [Compare the fixes](https://agent-ready-shadcn-starter.vercel.app/compare)

**[QueueKit](https://github.com/reckziegelwilliam/queuekit)** is a Go job queue with PostgreSQL and Redis backends. To see what happens when a handler fails, run the [worker tests](https://github.com/reckziegelwilliam/queuekit/blob/main/internal/worker/worker_test.go) from the repository root with Go 1.24 or newer. They run without a database.

```sh
go test ./internal/worker -v
```

**[Togglekit](https://github.com/reckziegelwilliam/togglekit)** is an early feature flag toolkit. Run [the TypeScript example](https://github.com/reckziegelwilliam/togglekit#run-the-evaluator) with the same flag on two plans. The free account gets `false` by default. The pro account gets `true` and the evaluator tells you which rule matched.

## Engineering work

### [TOUT Technologies](https://www.liamrex.io/work/tout-technologies)

**Founding Full-Stack Engineer** · April to October 2025

When I joined TOUT, moving between screens could crash the app. I rebuilt navigation and shared state in React Native, fixed memory leaks and reorganized the Django services on AWS. Ten people joined a stable alpha within three months.

I built an invitation manager for the founders and used Twilio to check that someone could receive a code on their phone. I also designed a separate AI-assisted identity check, including its privacy requirements. I wired app events into notifications and analytics and added Sentry, Grafana and Prometheus so we could investigate a tester’s report.

[Tracing a crash](https://www.liamrex.io/blog/rebuilding-failing-react-native-app) · [Invitations and phone codes](https://www.liamrex.io/blog/invite-only-onboarding-otp) · [Django services](https://www.liamrex.io/work/tout-technologies#django-services)

### [HELPAR](https://www.liamrex.io/work/helpar)

**Head of Engineering** · June to October 2024

What happens after someone taps an NFC tag on a product? I built the services that connected the tap to a brand’s customer experience and reporting dashboard. Lambda, DynamoDB and S3 served multiple brands while keeping their records separate. I also designed a way to choose which content to show next based on customer activity.

I worked with leadership on priorities and led five engineers through the move from Create React App to Next.js and Turborepo. We shared components, authentication and typed APIs across apps. My project records show a 60% drop in deployment time.

[Follow a tap](https://www.liamrex.io/blog/building-multi-tenant-nfc-platform) · [Shared packages](https://www.liamrex.io/blog/turbo-monorepo-architecture) · [Architecture and decisions](https://www.liamrex.io/work/helpar#evidence-title)

### [Have You Met](https://www.liamrex.io/work/have-you-met)

**Founding Full-Stack Engineer** · August 2023 to February 2024

We called the profile browser the rolodex. I built its dual-scroll interface in React Native and Expo. Behind it, I modeled connections between people in MongoDB and built the APIs that suggested introductions and supported matching.

I led the frontend, mentored one engineer on Redux and Reanimated, and integrated Twilio notifications. We prepared iOS and Android builds for live user testing and investor demos.

[The social graph](https://www.liamrex.io/work/have-you-met#social-graph) · [Getting a mobile MVP ready for testing](https://www.liamrex.io/blog/building-react-native-mvp-six-months)

### [Lumenaut Studio](https://www.liamrex.io/work/lumenaut)

**Studio Owner & Lead Engineer** · 2018 to present

Sometimes a team asks for a new website when what they need is a way to publish a product page without calling an engineer. I scope that work with the people who’ll run the site. I build storefronts, mobile apps and custom integrations for publishing, commerce and customer records.

I also built a conversational website builder in Next.js and TypeScript. I queued generation jobs, limited requests and set timeouts for model calls. I built a PostgreSQL event pipeline and dashboards so I could see where a build stalled, which tools people used and how leads scored.

[How I scope client work](https://www.liamrex.io/blog/running-contract-engineering-studio) · [Site builder example](https://www.liamrex.io/blog/building-ai-website-builder-openai) · [Product analytics](https://www.liamrex.io/work/lumenaut#product-analytics)

## Climate and community

<a href="https://www.liamrex.io/challenges#field-of-light"><img src="https://www.liamrex.io/challenges/field-of-light.webp" width="49%" alt="Field of Light. Points of amber light outline a California mountainside." /></a> <a href="https://www.liamrex.io/challenges#slice-a-mountain"><img src="https://www.liamrex.io/challenges/slice-a-mountain.webp" width="49%" alt="Slice a Mountain. A movable cross section cuts through a ridge near Greenville." /></a>

I'm building [TerraTrace](https://www.liamrex.io/work/terratrace) in Python, MapLibre and Three.js to explore what changed after the Dixie Fire. Drape a new aerial photo over an old lidar survey and the trees can look greener even though you haven't measured their height again. That's why I show the date of each layer in the 3D viewer.

Paint a ridgeline in [Field of Light](https://www.liamrex.io/challenges#field-of-light) or cut a cross section through one in [Slice a Mountain](https://www.liamrex.io/challenges#slice-a-mountain). I also made [30 maps of the Dixie Fire](https://www.liamrex.io/challenges/30daymapchallenge). You can [draw the contours by hand](https://www.liamrex.io/challenges/dixie-in-lines.pdf) or change these four maps yourself.

- [Room for water](https://www.liamrex.io/challenges/30daymapchallenge/room-for-water) · Widen a strip along each creek from 50 to 200 metres and watch separate valleys join up.
- [Where the grid ends](https://www.liamrex.io/challenges/30daymapchallenge/where-the-grid-ends) · Follow the streets of Westwood into the tracks beyond town.
- [Cut from contours](https://www.liamrex.io/challenges/30daymapchallenge/cut-from-contours) · Change the height of the layers in an AI-generated paper relief.
- [Hear the ridge](https://www.liamrex.io/challenges/30daymapchallenge/hear-the-ridge) · Play a line across the Sierra.

### Environmental sensors

[OESIS](https://github.com/lumenaut-llc/oesis-program-specs) is an open environmental sensing project I'm developing through Lumenaut. The [sample packet](https://github.com/lumenaut-llc/oesis-contracts/blob/main/v0.1/examples/node-observation.example.json) has two temperature readings, 23.4 and 24.1 °C. Look under `derived` and you'll see that the primary reading is 23.4 °C, the value from the SHT45.

Start with the [bench sensor](https://github.com/lumenaut-llc/oesis-hardware), check the [schemas and examples](https://github.com/lumenaut-llc/oesis-contracts), then run `make oesis-demo` in the [Python runtime](https://github.com/lumenaut-llc/oesis_runtime). The demo uses sample data and works without hardware.

For [OESIS Garden](https://www.liamrex.io/lab#oesis-garden), I worked on a pilot design that pairs a sensor in an exposed bed with one in a sheltered bed. I wrote checks for the incoming readings and a weekly report a gardener could read.

### Community projects

- [Wefrigerator](https://wefrigerator.com/) lets neighbors check a community fridge before making the trip, post a photo or request supplies. Here's the [map and volunteer routing code](https://github.com/reckziegelwilliam/wefrigerator). I also wrote [fridge sensor firmware](https://github.com/reckziegelwilliam/community-fridge-temp-door-sensor-firmware) in C for a Raspberry Pi Pico. The probe reads a temperature sensor and a door switch.
- [Farm-Fi](https://www.liamrex.io/lab#farm-fi) matches a farm profile to funding programs and helps organize application material. I tackled a related question in [SeedMoney](https://www.liamrex.io/lab#seedmoney). Once someone finds a grant, how do they keep track of everything it asks for?
- [Community Climate Results](https://www.liamrex.io/work/liam-log#climate-evidence) grew from [liam.log](https://www.liamrex.io/work/liam-log), my graph of notes and sources. I adapted it to trace a reported outcome back to a local climate project and see which other studies support the finding.

### Before and after a wildfire

**[WildReady](https://www.liamrex.io/work/wildready)** starts with the property. I built a way to keep the photo and receipt for each preparation task with the work itself. [Anticipate](https://www.liamrex.io/lab#anticipate) is a separate prototype that uses sample conditions to explain what changed around a home.

**[Recovery Navigator](https://recovery-navigator-brown.vercel.app/)** is a prototype for finding the next official contact after a California fire. I’m building [ResponseDesk](https://www.liamrex.io/lab#responsedesk) for the moment a letter arrives from FEMA or an insurer. It breaks down the request and helps the recipient assemble a response they can send themselves. Earlier work included [FireReady LA](https://www.liamrex.io/lab#fireready) for local resources and [Emberline](https://www.liamrex.io/lab#emberline) for household plans and checklists.

## Products

**[ArtistOS](https://www.liamrex.io/work/artistos)** · An artist gets a message saying a client sent payment. Should the invoice disappear from the overdue list? I kept reported, partial and confirmed payments separate. The Today view links each follow-up to the job, the invoice and the person who booked it. I built the web and desktop apps with Next.js, PostgreSQL and Tauri. [Visit ArtistOS](https://getartistos.com/) · [Desktop installers](https://github.com/reckziegelwilliam/artistos-releases)

**[Longsignal](https://www.liamrex.io/work/longsignal)** · I’m building a way for independent founders to revisit a decision with the evidence they had at the time. A pricing page only tells you what’s there now. I keep dated captures so a founder can check both sides of a change. [Early access](https://longsignal.app/waitlist)

**[Dead vs. Alive Internet](https://dead-vs-alive.reckziegel-william.workers.dev/)** · Watch Wikipedia edits and a sample of GitHub activity arrive. I built the live view with Astro, Svelte and Cloudflare Workers. When a feed goes quiet, so does the animation. [How I distinguish people, bots and coding agents](https://dead-vs-alive.reckziegel-william.workers.dev/method)

**[eOR](https://www.liamrex.io/lab#project-pulse)** · When I pick up a project after a few weeks, I want to see where I stopped. I built a SwiftUI app for my Mac that puts the next task, my notes and the follow-up date in one Today view. I used to call it Project Pulse.

### Tools for artists and creators

- [Signalboard](https://www.liamrex.io/lab#signalboard) is a playlist outreach prototype. Tie a pitch to a release and see which curators already received it.
- In [Ghostcrew](https://www.liamrex.io/lab#ghostcrew), I’ve worked on publishing calendars, media kits and portfolio sites. An earlier prototype, [Dash](https://www.liamrex.io/lab#dash), paired a creator feed with uploads and newsletters.
- I built [dripE](https://drip-e.com/) to publish books a chapter at a time. Development is paused and you can still read the archive.

### More code to explore

- [Buzzy](https://github.com/reckziegelwilliam/buzzy) · A React Native app for posting a pickup game, finding it on the neighborhood map and seeing when it ends.
- [Ad Mirror](https://github.com/reckziegelwilliam/ad-mirror) · A paused browser extension for keeping a local gallery of ads. You can inspect a sample without installing it.
- [CrossCourt](https://github.com/reckziegelwilliam/crosscourtapp) · A tournament management prototype. Follow one event through the Prisma schema and into the Next.js editor.
- [Poit](https://github.com/reckziegelwilliam/poit) · I can publish a poem from Notes by sending a screenshot to the gallery with an iPhone Shortcut.
- [Leslie's Gallery](https://github.com/reckziegelwilliam/3D_gallery) · I made a Three.js exhibition as a gift. [Walk through it](https://leslies-gallery.vercel.app/gallery) or [browse the paintings](https://leslies-gallery.vercel.app/fallback).
- [Liam Rex in 3D](https://liamrex.world/) · Pick a star in my project constellation to open a project or use the same links in a plain HTML list. [Graph and rendering code](https://github.com/reckziegelwilliam/lili-in-bio)

<details>
<summary>Earlier projects, prototypes and paused work</summary>

- [whym](https://www.liamrex.io/lab#whym) turned a prompt into a journal entry. [BuildLab](https://www.liamrex.io/lab#buildlab) connected 3D instructions to a reusable parts inventory. Both are paused.
- [SlackTrack](https://www.liamrex.io/lab#slacktrack) paired employee check-ins with a manager’s review queue. [Collabsoft Harmony](https://www.liamrex.io/lab#collabsoft) gave clients and organizations different views of the same tools.
- I built dashboards for [social activity in SocialPulse](https://www.liamrex.io/lab#socialpulse), [cinema listings in Theater Data Harmonizer](https://www.liamrex.io/lab#theater-data) and [pilot flight history](https://www.liamrex.io/lab#flight-dashboard).
- In [Text to Voxel Forge](https://www.liamrex.io/lab#voxel-forge), I turned a written description into a 3D object. I also experimented with [animating a guitar model](https://www.liamrex.io/lab#guitar) in the browser.
- My coursework included [browser games](https://www.liamrex.io/lab#early-games) like Boggle and Connect Four, and [web apps](https://www.liamrex.io/lab#early-web-apps) like Database DJ, Warbler and Jobly.

</details>

## Games and sketches

<a href="https://reckziegelwilliam.github.io/when-earth-was-a-person/"><img src="https://www.liamrex.io/challenges/when-earth-was-a-person.webp" width="48%" alt="When Earth Was a Person. A blue globe and a red orbit mark 1988." /></a> <a href="https://wreckziegel.itch.io/the-closed-eye"><img src="https://www.liamrex.io/challenges/the-closed-eye.webp" width="49%" alt="The Closed Eye. A neighbor reaches out through a shuttered window." /></a>

In [When Earth Was a Person](https://reckziegelwilliam.github.io/when-earth-was-a-person/), start in 1988 and step one year in either direction. TIME picked Gorbachev in 1987 and 1989. In between, it named Earth Planet of the Year. [Python and Canvas source](https://github.com/reckziegelwilliam/when-earth-was-a-person)

[The Closed Eye](https://wreckziegel.itch.io/the-closed-eye) is a short horror game where you open the shutters one at a time to figure out what your neighbor is trying to tell you. It grew out of [Ashwake](https://www.liamrex.io/work/ashwake). In the [Godot game](https://www.liamrex.io/work/ashwake#godot), keeping a creature in view makes you easier to find. In the [Unreal village](https://www.liamrex.io/work/ashwake#walkable-routes), I tested routes on foot and caught a path that went straight through a stone platform.

[This Might Be Fun](https://www.thismightbefun.com/) has three daily word games. Connect clues in [Allways](https://www.thismightbefun.com/allways), find one word that fits four sentences in [Blankly](https://www.thismightbefun.com/blankly) or work out the hidden spelling rule in [Rule](https://www.thismightbefun.com/rule). [How I designed the puzzles](https://www.liamrex.io/work/this-might-be-fun)

An earlier game, [Memeology](https://www.liamrex.io/lab#memeology), was my Flask capstone. You had to recognize a meme from a tiny crop. Every wrong guess showed you more of the picture.

<a href="https://www.liamrex.io/challenges#against-the-current"><img src="https://www.liamrex.io/challenges/against-the-current.webp" width="49%" alt="Against the Current. Red sockeye swim upstream through floating leaves." /></a> <a href="https://www.liamrex.io/challenges#a-river-finds-a-way"><img src="https://www.liamrex.io/challenges/a-river-finds-a-way.webp" width="47%" alt="A River Finds a Way. Rain flows through an island maze toward the sea." /></a>

Draw cool water for the salmon in [Against the Current](https://www.liamrex.io/challenges#against-the-current), paint rain over an island in [A River Finds a Way](https://www.liamrex.io/challenges#a-river-finds-a-way) or carve a riverbed in CSS in [Pebble Garden](https://www.liamrex.io/challenges#pebble-garden).

[All interactive challenges](https://www.liamrex.io/challenges) · [Code and live demos](https://www.liamrex.io/github)

## Writing

- [Designing for failures you can't patch](https://www.liamrex.io/blog/designing-for-failures-you-cant-patch)
- [Building an invite-only signup with one-time codes](https://www.liamrex.io/blog/invite-only-onboarding-otp)
- [How I scope a software project at Lumenaut Studio](https://www.liamrex.io/blog/running-contract-engineering-studio)

[More writing](https://www.liamrex.io/writing) · [Engineering playbooks](https://www.liamrex.io/playbooks) · [Tools I use](https://www.liamrex.io/uses)

## Work with me

[Hiring for a full-time role?](https://www.liamrex.io/contact?type=hire) Tell me what you'd like me to own. For a [paid project or review](https://www.liamrex.io/contact?type=studio), send me the steps that get a customer stuck and what you expected to happen.

---

For reuse, see each project's terms, from the [starter's MIT license](https://github.com/reckziegelwilliam/agent-ready-shadcn-starter/blob/main/LICENSE) to the [OESIS license guide](https://github.com/lumenaut-llc/oesis-program-specs/blob/main/LICENSES.md). This page grants no extra rights to the artwork, writing or linked projects.
