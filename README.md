<p align="center">
  <a href="https://achyutaarnabdey.vercel.app/"><img src="./assets/night-run.webp" width="100%" alt="Achyuta Arnab Dey (@ArnabSaga) — Full-stack engineer and game developer. Visit my portfolio."></a>
</p>

<p align="center">
  <a href="https://achyutaarnabdey.vercel.app/"><img src="./assets/portfolio.svg" width="138" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/achyuta1/"><img src="./assets/linkedin.svg" width="138" alt="LinkedIn"></a>
  <a href="https://drive.google.com/file/d/1DXPHzJPxcWU0pD_o8vN6IqQBXL-lVzt3/view?usp=sharing"><img src="./assets/resume.svg" width="138" alt="Résumé"></a>
  <a href="mailto:arnabdey15091@gmail.com"><img src="./assets/email.svg" width="138" alt="Email"></a>
</p>

I’m **Achyuta Arnab Dey**, a full-stack web developer from Khulna, Bangladesh. I build web apps for teams, from the forms people use every day to the APIs and databases behind them. I also make games. You can play Midnight Run below.

## Selected projects

<p align="center">
  <a href="https://github.com/ArnabSaga/Operix-Backend"><img src="./assets/operix.svg" width="32%" alt="Operix operations platform"></a>
  <a href="https://github.com/ArnabSaga/Genesis-A-Living-World"><img src="./assets/genesis.svg" width="32%" alt="Genesis-A-Living-World"></a>
  <a href="https://github.com/ArnabSaga/OpsCore-Backend"><img src="./assets/opscore.svg" width="32%" alt="OpsCore workspace platform"></a>
</p>

- **[Operix](https://github.com/ArnabSaga/Operix-Backend)** helps pharmaceutical teams assign and review work. [Live app](https://operix-frontend-iota.vercel.app/) · [Frontend](https://github.com/ArnabSaga/Operix-Frontend)
- **[Genesis-A-Living-World](https://github.com/ArnabSaga/Genesis-A-Living-World)** · [Ask me about Genesis](mailto:arnabdey15091@gmail.com?subject=Genesis%20-%20A%20Living%20World)
- **[OpsCore](https://github.com/ArnabSaga/OpsCore-Backend)** gives teams private workspaces for projects and tasks. [Live app](https://opscore-frontend.vercel.app/) · [Frontend](https://github.com/ArnabSaga/OpsCore-Frontend)

## My stack

<p>
  <img src="./assets/stack/frontend.svg" width="24%" alt="Frontend">
  <img src="./assets/stack/typescript.svg" width="10%" alt="TypeScript" title="TypeScript">
  <img src="./assets/stack/react.svg" width="10%" alt="React" title="React">
  <img src="./assets/stack/nextjs.svg" width="10%" alt="Next.js" title="Next.js">
  <img src="./assets/stack/tanstack-query.svg" width="10%" alt="TanStack Query" title="TanStack Query">
  <img src="./assets/stack/tailwind.svg" width="10%" alt="Tailwind CSS" title="Tailwind CSS">
  <img src="./assets/stack/gsap.svg" width="10%" alt="GSAP" title="GSAP"><br>
  <img src="./assets/stack/backend.svg" width="24%" alt="Backend">
  <img src="./assets/stack/nodejs.svg" width="10%" alt="Node.js" title="Node.js">
  <img src="./assets/stack/nestjs.svg" width="10%" alt="NestJS" title="NestJS">
  <img src="./assets/stack/express.svg" width="10%" alt="Express" title="Express">
  <img src="./assets/stack/go.svg" width="10%" alt="Go" title="Go">
  <img src="./assets/stack/rest.svg" width="10%" alt="REST" title="REST">
  <img src="./assets/stack/socketio.svg" width="10%" alt="Socket.IO" title="Socket.IO"><br>
  <img src="./assets/stack/data.svg" width="24%" alt="Data">
  <img src="./assets/stack/postgresql.svg" width="10%" alt="PostgreSQL" title="PostgreSQL">
  <img src="./assets/stack/prisma.svg" width="10%" alt="Prisma" title="Prisma">
  <img src="./assets/stack/mongodb.svg" width="10%" alt="MongoDB" title="MongoDB"><br>
  <img src="./assets/stack/delivery.svg" width="24%" alt="Delivery">
  <img src="./assets/stack/git.svg" width="10%" alt="Git" title="Git">
  <img src="./assets/stack/github-actions.svg" width="10%" alt="GitHub Actions" title="GitHub Actions">
  <img src="./assets/stack/docker.svg" width="10%" alt="Docker" title="Docker">
  <img src="./assets/stack/vercel.svg" width="10%" alt="Vercel" title="Vercel">
  <img src="./assets/stack/netlify.svg" width="10%" alt="Netlify" title="Netlify"><br>
  <img src="./assets/stack/game.svg" width="24%" alt="Game">
  <img src="./assets/stack/rust.svg" width="10%" alt="Rust" title="Rust">
  <img src="./assets/stack/cpp.svg" width="10%" alt="C++" title="C++">
</p>

## How I think about software

I start with a rule the system has to enforce. In **Operix**, reviewers can approve only the latest submission. That shapes how I design the React form, what the NestJS API checks, and which edge cases I test.

<p align="center">
  <img src="./assets/operix-review.svg" width="100%" alt="Operix approval flow. Save Review sends a POST request. The form shows Saving until the review is recorded and the task is complete.">
</p>

<p align="center">
  <a href="https://github.com/ArnabSaga/Operix-Frontend/blob/392d577ac82b8d0e8387f62f3b0f41eea90a3372/src/features/submissions/components/ReviewDialog/ReviewDialog.tsx#L31-L51">Form</a> →
  <a href="https://github.com/ArnabSaga/Operix-Frontend/blob/392d577ac82b8d0e8387f62f3b0f41eea90a3372/src/features/submissions/api/review.api.ts#L20-L25">Request</a> →
  <a href="https://github.com/ArnabSaga/Operix-Backend/blob/bd05ab7e67bc38dc1de7218138b5900dce2ebf72/src/modules/submission/review.service.ts#L136-L211">Transaction</a> →
  <a href="https://github.com/ArnabSaga/Operix-Frontend/blob/392d577ac82b8d0e8387f62f3b0f41eea90a3372/src/features/submissions/components/SubmissionDetails/SubmissionDetails.tsx#L149-L163">UI refresh</a>
</p>

<details>
<summary><strong>Operix</strong> · What if someone submits a new version before I click Save?</summary>

Suppose I open version 1 and a teammate submits version 2. The API checks the latest version in the same transaction that saves the review. If mine is outdated, it returns `409 Conflict` and leaves the task unchanged. The UI then refreshes the submission and task together.

[Version check][policy] · [Test for an outdated review][test]

</details>

<details>
<summary><strong>OpsCore</strong> · What happens when I switch workspaces?</summary>

I include the workspace ID in each project’s TanStack Query key. Switching workspaces selects a different cache entry. On the server, the Prisma query also checks the workspace ID when looking up the project.

[React hook][hook] · [Cache keys][keys] · [Server query][query]

</details>

<details>
<summary><strong>Portfolio</strong> · How does my résumé button follow the mouse?</summary>

On desktop, move your mouse over the résumé button in the navigation bar. I use GSAP’s `quickTo` to pull the button toward the pointer and reset it when you move away. The effect stays off for touch input and reduced motion.

[Try it on my portfolio](https://achyutaarnabdey.vercel.app/) · [Read the component][magnetic]

</details>

## How I use AI

**While coding**, I give agents the same context I’d give a teammate. My [Operix guide][agents] points to the requirements, explains who can approve a task, and lists the [tests and build checks][checks] to run.

**In Operix**, the [AI review assistant][ai-review] suggests questions and drafts feedback. The reviewer can edit or discard the draft before deciding. A [unit test][ai-test] checks that the assistant leaves task and review records untouched.

## Midnight Run · Harbor Circuit

**Can you beat the 60-second ghost?** Pick a boost strategy.

<p align="center">
  <img src="./assets/midnight-run.svg" width="100%" alt="Harbor Circuit, clockwise from the checkered line. S1 is the docks, S2 the hairpin, and S3 the harbor straight. The white ghost replays its lap at 5× speed.">
</p>

<details>
<summary><strong>Use full boost at the docks</strong></summary>

**60.30 s · Behind by 0.30 s.** You led early but ran short of boost on the final straight.

</details>

<details>
<summary><strong>Coast through the hairpin and sprint to the finish</strong></summary>

<img src="./assets/finish.svg" width="100%" alt="Stage clear!">

**59.90 s · You win by 0.10 s.** The engine cooled through the hairpin, leaving you a clean run down the straight.

</details>

<details>
<summary><strong>Spread the boost across all three sectors</strong></summary>

**60.40 s · Behind by 0.40 s.** The engine never had a chance to cool down.

</details>

[Browse my repositories](https://github.com/ArnabSaga?tab=repositories)

[policy]: https://github.com/ArnabSaga/Operix-Backend/blob/bd05ab7e67bc38dc1de7218138b5900dce2ebf72/src/modules/submission/submission-review.policy.ts#L150-L177
[test]: https://github.com/ArnabSaga/Operix-Backend/blob/bd05ab7e67bc38dc1de7218138b5900dce2ebf72/tests/unit/submission/review.service.spec.ts#L556-L577
[hook]: https://github.com/ArnabSaga/OpsCore-Frontend/blob/cf6592df7f100c7022f8c83f68063231c174f944/src/components/features/project/hooks/useProjectDetails.ts#L14-L32
[keys]: https://github.com/ArnabSaga/OpsCore-Frontend/blob/cf6592df7f100c7022f8c83f68063231c174f944/src/components/features/project/hooks/project.query-keys.ts#L10-L12
[query]: https://github.com/ArnabSaga/OpsCore-Backend/blob/4ba00d67f9c9a33eab016b6ef95a9da023701c5f/src/app/modules/project/project.service.ts#L307-L320
[magnetic]: https://github.com/ArnabSaga/Portfoilo/blob/3d8c814b761b6a281170f2464e743d1e377bd976/src/components/motion/Magnetic.tsx#L13-L62
[agents]: https://github.com/ArnabSaga/Operix-Backend/blob/bd05ab7e67bc38dc1de7218138b5900dce2ebf72/AGENTS.md
[checks]: https://github.com/ArnabSaga/Operix-Backend/blob/bd05ab7e67bc38dc1de7218138b5900dce2ebf72/AGENTS.md#L255-L269
[ai-review]: https://github.com/ArnabSaga/Operix-Frontend/blob/392d577ac82b8d0e8387f62f3b0f41eea90a3372/src/features/submissions/components/SubmissionAiReview/SubmissionAiReview.tsx#L19-L46
[ai-test]: https://github.com/ArnabSaga/Operix-Backend/blob/bd05ab7e67bc38dc1de7218138b5900dce2ebf72/tests/unit/submission/review.service.spec.ts#L254-L297


