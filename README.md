<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/hero-mobile.svg">
    <img src="assets/hero.svg" width="824" alt="Obafemi (King) Ajayi. Browser extensions and game systems, built to survive the unhappy path. Computer Science, University of Victoria. Open to internships.">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/Oba-Femi?tab=repositories"><img src="assets/link-repos.svg" width="148" alt="Repositories"></a>
  <a href="https://www.linkedin.com/in/obafemi-a-4a0025362/"><img src="assets/link-linkedin.svg" width="148" alt="LinkedIn"></a>
  <a href="mailto:obafemi@uvic.ca"><img src="assets/link-email.svg" width="148" alt="Email"></a>
  <!-- When the portfolio is live, add a link-portfolio.svg button here. -->
</p>

<h2><img src="assets/icon-about.svg" width="22" height="22" alt=""> About me</h2>

I'm Obafemi, but most people call me **King**. I study Computer Science at the University of Victoria, graduating in 2028.

I like building things that people leave switched on: an ad blocker about ten testers rely on every day, and game systems for a six-person Roblox studio. I start from what can go wrong. What happens when the download is corrupt, the network drops halfway, or the input is empty?

I'm also a Code Sensei at Code Ninjas, where I've taught programming to more than 100 students. Explaining code to a ten-year-old is the best test of whether you understand it.

<h2><img src="assets/icon-projects.svg" width="22" height="22" alt=""> Featured projects</h2>

<p align="center">
  <a href="https://github.com/Oba-Femi/anti-venom"><picture><source media="(max-width: 600px)" srcset="assets/card-anti-venom-mobile.svg"><img src="assets/card-anti-venom.svg" width="824" alt="Anti-Venom: a privacy-first ad and tracker blocker for Chrome, in daily use. A build-time compiler packs 105k+ filters into about 13k rules. 64 unit tests, about 100 browser checks. View repository."></picture></a>
  <a href="https://www.roblox.com/games/126297213678324/Eat-The-Food-Mountain"><img src="assets/card-food-mountain.svg" width="408" alt="Eat the Food Mountain: a co-op Roblox game from TRV Studios, released November 2026. I built the gym, the shop and the reward wheel in Luau. Play on Roblox."></a>
  <picture><img src="assets/card-produck-tivity.svg" width="408" alt="Produck-tivity: a productivity Chrome extension with a pixel duck, at v0.1 pre-release. TypeScript, Preact, Vite, Vitest. The repository opens at release."></picture>
</p>

<details>
<summary><b>Inside Anti-Venom:</b> fitting 105k filters under a hard quota</summary>
<br>

- **The quota problem.** Chrome's Manifest V3 limits how many blocking rules an extension can have. The compiler merges hostname filters that differ only by domain, which turns 105k+ filters into about 13k rules.
- **Updates that fail safely.** Each downloaded list is checked for size, rule count and captive-portal HTML, then installed in one atomic call. If anything fails, the working rules stay in place.
- **One engine, two runtimes.** The same TypeScript filter engine runs in Node at build time and in the service worker at runtime, so a bundled list and a downloaded one behave the same.
- **Not breaking the web.** End-to-end checks in a real browser confirm that sign-in, payment and CAPTCHA providers still load.
- **How it was built.** The idea and design decisions are mine, and I built it in close collaboration with AI coding assistants. I reviewed the generated code and verify it with the test suites.

[Architecture](https://github.com/Oba-Femi/anti-venom#architecture) · [Testing](https://github.com/Oba-Femi/anti-venom#testing) · [Known limitations](https://github.com/Oba-Femi/anti-venom#known-limitations-manifest-v3-and-design-choices)

</details>

<details>
<summary><b>Inside Produck-tivity:</b> least privilege, designed on paper first</summary>
<br>

- **Access one site at a time.** Host permission is requested only when you add a site, and content scripts are registered dynamically, so nothing runs on sites you haven't allowed.
- **Written before it was coded.** Analysis, requirements, architecture and UI documents came before the first milestone.
- **Where it stands.** Every planned feature is built, with 224 unit tests passing. It still needs a full pass in real Chrome, including automatic Picture-in-Picture, before release.

</details>

<h2><img src="assets/icon-stack.svg" width="22" height="22" alt=""> Tech stack</h2>

<p align="center">
  <picture><img src="assets/stack-build.svg" width="408" alt="Build with: TypeScript, JavaScript, Luau, HTML, CSS"></picture>
  <picture><img src="assets/stack-study.svg" width="408" alt="Study and practise: Python, Java, C from UVic coursework, and C++ from LeetCode"></picture>
  <picture><img src="assets/stack-web.svg" width="408" alt="Web platform: Chrome extensions, Node.js, esbuild, Vite, Vitest"></picture>
  <picture><img src="assets/stack-tools.svg" width="408" alt="Workbench: VS Code, Git, GitHub, Roblox Studio"></picture>
</p>

<h2><img src="assets/icon-exploring.svg" width="22" height="22" alt=""> Currently exploring</h2>

- **Defensive security:** threat-intelligence blocklists, fingerprinting defence and browser permission models, all of which started with Anti-Venom.
- **Deeper Python:** concurrency with `asyncio`, testing with `pytest`, and backend design.
- **Homelabbing:** an old PC has just become my first server.

<h2><img src="assets/icon-contact.svg" width="22" height="22" alt=""> Contact</h2>

I'm looking for software and security internships, in Victoria or remote within Canada. Email [xxx](ajayiobafemi19@gmail.com) or message me on [LinkedIn](https://www.linkedin.com/in/obafemi-a-4a0025362/). Happy to talk about Manifest V3 rule limits, Roblox game systems, or teaching kids to code.
Check out my website [here](https://obafemi-porfolio.vercel.app/).
