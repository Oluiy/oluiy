## Hi, I'm Iyanuoluwa 👋

I'm a backend engineer in Lagos, Nigeria 🇳🇬 (UTC+1). I write mostly C# and Python, some TypeScript, and I'm learning Rust and Golang. Open to remote roles.

Every project below started in one of three ways: I was curious how something worked, something annoyed me enough to fix it, or I caught myself doing the same monkey job again and decided a tool should do it instead.

### 🚀 Here's What I've built

#### 🧭 [Idari](https://github.com/Oluiy/Idari) · Rust · *newest, just published*

[![npm](https://img.shields.io/npm/v/idari.svg?label=npm)](https://www.npmjs.com/package/idari)
[![Downloads](https://img.shields.io/npm/dt/idari.svg)](https://www.npmjs.com/package/idari)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/License-MIT%20OR%20Apache--2.0-yellow.svg)](https://github.com/Oluiy/Idari)

**An AI agent just changed dozens of files. Idari tells you what it actually did.**

Not a line diff but a structural one: what moved, which signatures changed and which callers you now need to check. It also catches work the agent left half-done. `git diff` hands you a thousand lines; I wanted to know what actually changed. No AI, no network, no telemetry. *Idari* is Yoruba for "to guide".

#### 🛡️ [FitGuard](https://github.com/Oluiy/ai-cost-guard) · Go

[![npm](https://img.shields.io/npm/v/fitguard.svg?label=npm)](https://www.npmjs.com/package/fitguard)
[![Downloads](https://img.shields.io/npm/dt/fitguard.svg)](https://www.npmjs.com/package/fitguard)
[![License: Apache](https://img.shields.io/badge/License-Apache-yellow.svg)](https://github.com/Oluiy/ai-cost-guard/blob/main/LICENSE)

**Stops runaway LLM bills before they happen.**

A self-hostable, OpenAI-compatible AI gateway: point your app at it by changing one `baseURL`, and it stops requests once the budget runs out. LLM bills climb quickly when nobody is watching, so I wanted a hard limit that can't be crossed. The hard part: when 20 requests arrive at once, checking the budget after each one finishes is already too late. So FitGuard sets aside the worst-case cost of every request before sending it, and returns whatever wasn't used. [Docs](https://ai-cost-guard-ruddy.vercel.app/)

#### 🏗️ [BuildQuickPkg](https://github.com/Oluiy/build-quick-aspnet) · C#/.NET

[![NuGet](https://img.shields.io/nuget/v/BuildQuickPkg.svg)](https://www.nuget.org/packages/BuildQuickPkg)
[![Downloads](https://img.shields.io/nuget/dt/BuildQuickPkg.svg)](https://www.nuget.org/packages/BuildQuickPkg)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/Oluiy/build-quick-aspnet/blob/main/LICENSE)

**`dotnet new class` gives your file the wrong namespace. This doesn't.**

A .NET CLI tool that adds correctly-namespaced C# files to any project, and scaffolds a full Clean Architecture solution when you're starting from scratch. I built it after fixing the same namespaces and setting up the same project structure by hand one time too many. [Docs](https://oluiy.github.io/build-quick-aspnet/)

#### 🧩 [agbar](https://github.com/Oluiy/agbar) · TypeScript

[![npm](https://img.shields.io/npm/v/@oluiy/agbar.svg?label=npm)](https://www.npmjs.com/package/@oluiy/agbar)
[![Downloads](https://img.shields.io/npm/dt/@oluiy/agbar.svg)](https://www.npmjs.com/package/@oluiy/agbar)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/Oluiy/agbar/blob/main/LICENSE)
[![XERJ Corpus Hub contributor](https://hub.xerj.org/contributors/Oluiy/badge.svg)](https://hub.xerj.org/contributors/Oluiy)

**Could you defend this code in a review? Find out in one command, and learn why.**

`agbar check` grades a backend repo for the problems that break in production (leaked secrets, missing timeouts, N+1 queries, no rate limiting) and links every finding to a short lesson. It runs entirely on your machine.

---

### 🧑🏾‍💻 What I work with

- **Languages:** C#, Python, TypeScript, SQL · *learning:* Rust, Golang
- **Backend & data:** ASP.NET Core, Node.js (NestJS, Express), FastAPI · PostgreSQL, MySQL, MongoDB, Redis · EF Core, Prisma
- **Cloud & DevOps:** Docker, Azure, DigitalOcean, AWS, GitHub Actions
- **Frontend:** React, Tailwind CSS

---

### 🎓 Education

**B.Sc. Computer Science**, Covenant University, Ota, Nigeria · *2023 – 2027*

Certificates: Docker Foundations · Ubuntu Linux · Prompt Engineering for LLMs (OBTranslate)

---

### ✍️ I write too

I write about what I learn while building these.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-israel--akinboyewa-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/israel-akinboyewa)
[![Substack](https://img.shields.io/badge/Substack-iyanuoluwaubuntu-FF6719?logo=substack&logoColor=white)](https://substack.com/@iyanuoluwaubuntu)
[![Medium](https://img.shields.io/badge/Medium-akinboyewaiyanuoluwa15-000000?logo=medium&logoColor=white)](https://medium.com/@akinboyewaiyanuoluwa15)

---

### 📫 Say hi

[![Email](https://img.shields.io/badge/Email-akinboyewaiyanuoluwa15@gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:akinboyewaiyanuoluwa15@gmail.com)

---

[![GitHub Streak](https://streak-stats.demolab.com?user=Oluiy&theme=transparent)](https://git.io/streak-stats)

![Oluiy's Stats](https://github-readme-stats.vercel.app/api?username=Oluiy&theme=vue-dark&show_icons=true&hide_border=true)

![Oluiy's Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Oluiy&theme=vue-dark&show_icons=true&hide_border=true&layout=compact)
