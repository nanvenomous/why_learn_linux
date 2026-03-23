---
marp: true
theme: default
paginate: true
style: |
  :root {
    --bg-soft: linear-gradient(145deg, #f7f5ef 0%, #edf3ea 45%, #e5efe8 100%);
    --bg-dark: radial-gradient(circle at top left, #17352f 0%, #0f241f 45%, #091311 100%);
    --bg-accent: linear-gradient(135deg, #f8efe1 0%, #f1d9b8 35%, #d8ead6 100%);
    --ink: #16231f;
    --muted: #46615b;
    --accent: #0b8a6d;
    --accent-deep: #075946;
    --card: rgba(255, 255, 255, 0.72);
  }

  section {
    font-family: Avenir Next, Avenir, Trebuchet MS, sans-serif;
    background: var(--bg-soft);
    color: var(--ink);
    padding: 56px 68px;
  }

  h1,
  h2,
  h3 {
    color: var(--ink);
    letter-spacing: -0.03em;
  }

  h1 {
    font-size: 2.2em;
    margin-bottom: 0.2em;
  }

  h2 {
    font-size: 1.65em;
    margin-bottom: 0.35em;
  }

  h3,
  p,
  li,
  blockquote {
    font-size: 0.92em;
  }

  strong {
    color: var(--accent-deep);
  }

  a {
    color: var(--accent-deep);
  }

  ul {
    margin-top: 0.5em;
  }

  li {
    margin: 0.28em 0;
  }

  blockquote {
    margin-top: 1.1em;
    padding: 0.8em 1em;
    border-left: 6px solid var(--accent);
    background: rgba(255, 255, 255, 0.52);
    border-radius: 14px;
  }

  code {
    background: rgba(10, 31, 26, 0.08);
    border-radius: 8px;
    padding: 0.1em 0.3em;
  }

  pre {
    border-radius: 18px;
    border: 1px solid rgba(255, 255, 255, 0.12);
    box-shadow: 0 18px 40px rgba(9, 19, 17, 0.16);
  }

  section.lead,
  section.dark,
  section.install {
    color: #eef7f4;
    background: var(--bg-dark);
  }

  section.lead h1,
  section.lead h2,
  section.lead h3,
  section.dark h1,
  section.dark h2,
  section.dark h3,
  section.install h1,
  section.install h2,
  section.install h3,
  section.lead strong,
  section.dark strong,
  section.install strong,
  section.lead a,
  section.dark a,
  section.install a {
    color: #eef7f4;
  }

  section.lead::before,
  section.dark::before,
  section.install::before {
    content: "";
    position: absolute;
    inset: 0;
    background:
      radial-gradient(circle at 12% 18%, rgba(51, 181, 138, 0.35) 0%, transparent 25%),
      radial-gradient(circle at 88% 82%, rgba(223, 178, 74, 0.2) 0%, transparent 22%);
    pointer-events: none;
  }

  section.accent {
    background: var(--bg-accent);
  }

  section.stats h2 {
    margin-bottom: 0.15em;
  }

  .eyebrow {
    display: inline-block;
    padding: 0.3em 0.7em;
    margin-bottom: 0.7em;
    border-radius: 999px;
    background: rgba(255, 255, 255, 0.12);
    border: 1px solid rgba(255, 255, 255, 0.18);
    font-size: 0.55em;
    font-weight: 700;
    letter-spacing: 0.1em;
    text-transform: uppercase;
  }

  .stat {
    display: inline-block;
    margin: 0.25em 0 0.55em;
    padding: 0.2em 0.45em;
    border-radius: 14px;
    background: rgba(11, 138, 109, 0.12);
    color: var(--accent-deep);
    font-size: 1.45em;
    font-weight: 800;
    letter-spacing: -0.04em;
  }

  section.dark .stat,
  section.install .stat {
    background: rgba(255, 255, 255, 0.12);
    color: #ffffff;
  }

  .grid-2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 22px;
    margin-top: 0.9em;
  }

  .card {
    padding: 0.95em 1em;
    border-radius: 18px;
    background: var(--card);
    box-shadow: 0 14px 32px rgba(20, 35, 31, 0.08);
  }

  section.dark .card,
  section.install .card {
    background: rgba(255, 255, 255, 0.08);
    box-shadow: none;
  }

  .mini {
    font-size: 0.72em;
    color: var(--muted);
  }

  section.dark .mini,
  section.install .mini {
    color: rgba(238, 247, 244, 0.76);
  }
---

<!-- _class: lead -->

# Why Learn Linux?

<div class="eyebrow">Computers • Internet • AI • Control</div>

### You've been using it your whole life.
### You just didn't know it.

---

<!-- _class: accent stats -->

## It's already everywhere

You think you've never used Linux. You have.

<div class="stat">From your phone to the ISS</div>

- Every **Android phone** runs Linux
- **YouTube, Instagram, X, Wikipedia** — Linux
- Every one of the world's **[top 500 supercomputers](https://www.top500.org/statistics/details/osfam/1/)** — Linux
- The **International Space Station** — Linux
- **Microsoft's own cloud** — [runs on Linux](https://azure.microsoft.com/en-us/overview/linux-on-azure)

> Windows is what you see at school.
> Linux is what runs the world.

---

<!-- _class: stats -->

## It's the language of the internet

<div class="stat">96.3%</div>

of the top one million web servers run Linux.

If you ever build something and put it online —
a game, an app, a portfolio, a side project —
it will almost certainly live on a Linux machine.

You might as well learn the environment now.

---

<!-- _class: accent -->

## You own your machine

On Windows and macOS, the company decides:
- When your computer updates
- What data gets sent back to them
- What software you're allowed to install

<div class="grid-2">
<div class="card">
<strong>School locker</strong><br />
<span class="mini">Useful, but controlled by someone else.</span>
</div>
<div class="card">
<strong>Your own room</strong><br />
<span class="mini">You decide what goes in, what changes, and who gets access.</span>
</div>
</div>

On Linux, [every line of the OS is readable](https://github.com/torvalds/linux). Nothing is hidden.

---

<!-- _class: stats -->

## Automation — your computer works for you

**Automation** = write instructions once, your computer does the task forever.

Imagine never having to manually:
- Back up your files
- Check a website for updates
- Organize your downloads folder

On Linux, automating tasks is built in from day one — not an add-on.

**The people who can automate the boring parts of their job
have more time for the interesting parts.**

---

<!-- _class: dark -->

## AI runs on Linux

Every serious AI tool is built on Linux. And AI is becoming something
you can control from the command line — not just a chat window.

[Ollama](https://ollama.com) — run a full AI model on your own laptop:
```bash
ollama run llama3
```

[Claude Code](https://claude.ai/code), [OpenAI Codex](https://github.com/openai/codex) — AI that reads your code,
writes code, and runs tests, all from the terminal.

**If you know Linux, you're already set up to use AI at its most powerful.**

---

<!-- _class: accent stats -->

## It's free — and saves you real money

<div class="stat">$0 setup • up to $200 saved</div>

- No Windows license fee
- No subscription
- A complete dev setup — editor, compiler, server, database — **costs $0**

Companies like **[Framework](https://frame.work/)** sell laptops without Windows pre-installed.
That's up to **$200 off** the price of a laptop — just for choosing Linux.

That old laptop collecting dust? It's a full dev machine.

---

<!-- _class: stats -->

## You'll actually understand your computer

Most people use computers every day and have no idea what's happening inside.

<div class="grid-2">
<div class="card">
<strong>Before</strong><br />
<span class="mini">Computers feel mysterious.</span>
</div>
<div class="card">
<strong>After Linux</strong><br />
<span class="mini">You can explain what the machine is doing and change it.</span>
</div>
</div>

After learning Linux, you'll understand:
- **Why your computer slows down** — and how to fix it
- **Why some apps need a password to install** — and why that's a good thing
- **Why old laptops feel sluggish on Windows** but fast on Linux
- **How websites actually reach your screen**

> The goal isn't just to learn Linux.
> It's to stop feeling like your computer is something that happens *to* you.

---

<!-- _class: install -->

## Let's install it.

Today we're doing a **minimal Arch Linux install** — live, from scratch.

You'll see:
- How an OS is actually built, one piece at a time
- That there's nothing magic about any of it
- What your computer looks like before anyone has made decisions for you

*Questions before we start?*
