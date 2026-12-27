## How many tasks should I get from these two messages?

> `9:00 am`  DBMS quiz on 21/12  
> `1:00 pm`  DBMS quiz on 21/12 cancelled

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./zero-dark.svg">
  <img src="./zero-light.svg" width="66" height="47" alt="Zero.">
</picture>

My app used to give me the same answer if the second message said the quiz **hasn’t been cancelled**.

I’m Sanghpal. I study AI & Data Science at JNEC in Chhatrapati Sambhajinagar. I built [Clarity Desk](https://claritydesk.web.app) because I got tired of scrolling through our class WhatsApp group to figure out what was due.

The quiz is a real [test case](https://github.com/SanghpalBhakte/Clarity-Desk/blob/main/tests/paste-circular.spec.ts). I went back to the cancellation logic, [fixed the bug and added four checks](https://github.com/SanghpalBhakte/Clarity-Desk/commit/805c1622dd46de0c9c75844835ada91692cb410b). One of them catches “won’t be cancelled” too.

I started out making graphics for streamers. These days I decide what goes into Clarity Desk and [Sweep](https://github.com/SanghpalBhakte/Sweep), design the screens and test both apps. Claude Code writes most of the code.

[Clarity Desk source](https://github.com/SanghpalBhakte/Clarity-Desk) · [Our hackathon project](https://github.com/SanghpalBhakte/SIH-AI-Scheme-Matcher-v2) · [Design portfolio](https://sanghpal-portfolio.vercel.app)
