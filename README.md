<p>
<picture>
  <source media="(max-width: 600px)" srcset="./assets/hero-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <img src="./assets/hero-light.svg" width="100%" alt="Álvaro Berodia. Backend developer. I built a gym app that fines me for skipping: a skipped workout in Zenith becomes an event in Aether and a fine in Flowt.">
</picture>
</p>

I work with **Symfony, API Platform and FastAPI** in Cantabria, Spain, and study Computer Engineering at UNED. After work I build the apps I want to use: one for my money, one for my training, and the backend that lets one charge the other.

**[Portfolio](https://aetherhub.es)** · [LinkedIn](https://www.linkedin.com/in/alvaro-berodia) · [aberodiag@gmail.com](mailto:aberodiag@gmail.com)

<br>

## Flowt

<p>
<a href="https://flowt.aetherhub.es/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/flowt-dark.webp">
    <img src="./assets/flowt-light.webp" width="100%" alt="Flowt on desktop and phone with sample data: balance, wallets and how a paycheck was split">
  </picture>
</a>
</p>

Your bank already emails you every time you pay. Flowt reads those emails, files each payment and tells you whether you'll make it to payday.

- IBANs, card numbers and ID numbers are redacted before an email reaches Gemini.
- When it isn't sure about an email, it asks you instead of guessing.

**[Try the demo, no account needed](https://flowt.aetherhub.es/)** (in Spanish: press *Explorar en modo demo*) · [Source code](https://github.com/Isalvan/flowt)

<sub>React · TypeScript · Python · Firebase · Gemini</sub>

<br>

## Aether

<p>
<picture>
  <source media="(max-width: 600px)" srcset="./assets/aether-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/aether-dark.svg">
  <img src="./assets/aether-light.svg" width="100%" alt="Aether's modules: Zenith, Automation and Flowt sit on a shared Platform module with accounts, events, notifications, realtime, audit log and MCP servers. Underneath, PostgreSQL, Redis and RabbitMQ.">
</picture>
</p>

The backend that replaces Firebase in both apps. It's a modular monolith: each app keeps its own module, and a skipped workout travels to the money side as an event.

- Every event is saved in the same database transaction as the change that caused it, so a fine can't get lost if RabbitMQ is down.
- More than 2,700 automated tests and static analysis run on every push to `main`. If they pass, it deploys to my VPS.

[Source code](https://github.com/Isalvan/aether-backend)

<sub>Laravel · PostgreSQL · Redis · RabbitMQ · Docker</sub>

<br>

## Zenith

<p>
<a href="https://zenith.aetherhub.es/?demo">
  <img src="./assets/zenith.webp" width="100%" alt="Zenith on desktop and phone with sample data: today's routine, this week's sessions, training volume and the achievements collection">
</a>
</p>

The workout tracker I use at the gym. It saves sessions with no signal and syncs them later without duplicates. If I miss a planned day, Aether finds out.

**[Try the demo, no account needed](https://zenith.aetherhub.es/?demo)** (in Spanish, with a sample account) · [Source code](https://github.com/Isalvan/zenith-fit)

<sub>React · TypeScript · Capacitor · MCP</sub>

<br>

## Jobify

<p>
<a href="https://github.com/Isalvan/jobify-devel">
  <img src="./assets/jobify.webp" width="100%" alt="Jobify's job search, with filters and sample job offers">
</a>
</p>

My final project for the Web Application Development degree: a job board with four roles (candidate, company, employee and admin), applications, notifications and chat. [Source code](https://github.com/Isalvan/jobify-devel)

<sub>Laravel · React · MySQL · Docker</sub>
