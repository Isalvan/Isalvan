<p>
  <a href="https://aetherhub.es/">
    <picture>
      <source media="(max-width: 720px)" srcset="./assets/cantabria-mobile.svg">
      <img src="./assets/cantabria.svg" width="100%" alt="Álvaro Berodia · Backend developer in Cantabria, Spain · Visit my portfolio">
    </picture>
  </a>
</p>

I build APIs with **Symfony, API Platform and FastAPI** in Cantabria, Spain, and study Computer Engineering at **UNED**.

<p>
  <a href="https://aetherhub.es/"><img src="./assets/portfolio.svg" height="36" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/alvaro-berodia"><picture><source media="(max-width: 420px)" srcset="./assets/linkedin-icon.svg"><img src="./assets/linkedin.svg" height="36" alt="LinkedIn"></picture></a>
  <a href="mailto:aberodiag@gmail.com"><picture><source media="(max-width: 420px)" srcset="./assets/email-icon.svg"><img src="./assets/email.svg" height="36" alt="Email Álvaro at aberodiag@gmail.com"></picture></a>
</p>

## Aether · Shared backend

**I built a gym app that fines me for skipping workouts.** If I fall short of my weekly goal in Zenith, Aether calculates the penalty and Flowt moves that amount from my going-out budget to savings.

<p>
  <a href="https://aetherhub.es/#historia">
    <picture>
      <source media="(max-width: 720px)" srcset="./assets/workout-mobile.svg">
      <img src="./assets/workout.svg" width="100%" alt="Try the simulation. Zenith counts two of three workouts, Aether calculates a €5 penalty, and Flowt moves €5 from leisure to savings.">
    </picture>
  </a>
</p>

Aether is a modular monolith built with **Laravel**. I save each event in the same **PostgreSQL** transaction as the change that triggered it. If **RabbitMQ** goes down, the event stays in the outbox until the worker can deliver it.

GitHub Actions runs the tests and static analysis on every push to `main`. Once they pass, it deploys Aether to my VPS.

**[Simulate a week](https://aetherhub.es/#historia)** · [Code](https://github.com/Isalvan/aether-backend) · [Architecture](https://github.com/Isalvan/aether-backend/blob/main/PROJECT.md)

## Zenith & Flowt

Both demos are in Spanish and work without an account. In Flowt, choose *Explorar en modo demo*.

<p align="center">
  <a href="https://zenith.aetherhub.es/?demo"><picture><source media="(max-width: 600px)" srcset="./assets/zenith-mobile.jpg"><img src="./assets/zenith.webp" width="48%" alt="Try Zenith with sample data. See today’s workout and weekly progress."></picture></a>&nbsp;
  <a href="https://flowt.aetherhub.es/"><picture><source media="(max-width: 600px)" srcset="./assets/flowt-mobile.png"><source media="(prefers-color-scheme: dark)" srcset="./assets/flowt-dark.webp"><img src="./assets/flowt-light.webp" width="48%" alt="Open Flowt to explore a sample monthly budget and savings wallets."></picture></a>
</p>

### Zenith · Workout tracker

I plan my week and log workouts offline. Zenith keeps the same session ID across sync attempts, so retries don’t duplicate workouts.

**[Try Zenith](https://zenith.aetherhub.es/?demo)** · [Code](https://github.com/Isalvan/zenith-fit) · React · TypeScript

### Flowt · Personal finance

Flowt turns bank emails into transactions. It redacts IBANs, card numbers and ID numbers before Gemini reads the email and flags uncertain matches for review.

**[Try Flowt](https://flowt.aetherhub.es/)** · [Code](https://github.com/Isalvan/flowt) · TypeScript · Python

## Aether Radar · Price tracker

**It tells me when to buy something: when the price is good and I have the money.** Radar checks each product once a day, compares it with its own price history and reads my Flowt savings wallets.

<p>
  <a href="https://radar.aetherhub.es/">
    <picture>
      <source media="(max-width: 720px)" srcset="./assets/radar-mobile.webp">
      <img src="./assets/radar.webp" width="100%" alt="Try Aether Radar with sample data. Headphones are ready to buy at €279, and the products below are still waiting for a better price or more savings.">
    </picture>
  </a>
</p>

The API runs on **Symfony** and **API Platform**. Radar flags doubtful discounts by comparing the crossed-out price with the lowest one from the previous 30 days. If a shop's price isn't clear, it asks me instead of guessing.

**[Try Radar](https://radar.aetherhub.es/)** (in Spanish, choose *Probar la demo*) · [Code](https://github.com/Isalvan/aether-radar) · PHP · PostgreSQL · Svelte · TypeScript

## Aldea Aether · AI village

**Ten villagers trade, fight, fall in love and vote on their own laws.** A language model running on my PC decides what each one wants to do, based on their personality and memories.

<p>
  <a href="https://aldea.aetherhub.es/">
    <picture>
      <source media="(max-width: 720px)" srcset="./assets/aldea-mobile.webp">
      <img src="./assets/aldea.webp" width="100%" alt="Watch Aldea Aether live. A pixel-art village with its ten residents around the main square.">
    </picture>
  </a>
</p>

The model proposes and the **FastAPI** server decides: it checks every action before applying it. When the model slows down, the queue asks for fewer decisions. If my PC is off, the village pauses and picks up where it left off.

**[Watch live](https://aldea.aetherhub.es/)** · [Code](https://github.com/Isalvan/aldea-aether) · Python · WebSockets · SQLite · Ollama · React · Phaser

## Jobify · Job board

I built Jobify for my web development degree. Candidates can apply for jobs, chat with employers and track applications.

**[Code](https://github.com/Isalvan/jobify-devel)** · Laravel · React · MySQL · Docker

<details>
  <summary>Preview the job search</summary>
  <p><a href="https://github.com/Isalvan/jobify-devel"><img src="./assets/jobify.webp" width="100%" alt="Jobify search filters and sample job listings"></a></p>
</details>
