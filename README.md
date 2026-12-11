```
╔═══════════════════════════════════════════════════════════════════╗
║  andresmoschini                                                   ║
║  Mar del Plata, Argentina - software, specs and plain text        ║
╚═══════════════════════════════════════════════════════════════════╝
┌────────────────────┐  ┌──────────────────┐  ┌─────────────────────┐
│ interests          │  │ projects & repos │  │ sharing & mentoring │
├────────────────────┤  ├──────────────────┤  ├─────────────────────┤
│ take systems apart │  │ monospace (Rust) │  │ pairing & reviews   │
│ plain text > blobs │  │ esp-poc (ESP32)  │  │ software quality    │
│ small batches      │  │ fim481 (course)  │  │ slides & diagrams   │
└────────────────────┘  └──────────────────┘  └─────────────────────┘
        └──────────── one safe change at a time ────────────┘
```

Hi, I'm Andrés Moschini. I've spent over 16 years building production web platforms: mostly C#/.NET on the backend and TypeScript/React on the frontend, usually with SQL Server underneath. The problem I keep coming back to is taking working monoliths that have grown painful to change and pulling them apart without stopping delivery. I did that on a large email-marketing platform and later inside an agribusiness ERP.

## Side projects

- [**monospace**](https://github.com/andresmoschini/monospace) - an ASCII/Unicode diagram editor for the terminal (interactive TUI plus a scriptable CLI), written in Rust. I wanted architecture diagrams I could keep next to the code: plain text that diffs cleanly in git, sits inside a Markdown fence and pastes into a pull request. Site: https://andresmoschini.github.io/monospace/
- [**esp-poc**](https://github.com/andresmoschini/esp-poc) - firmware tinkering in bare-metal Rust (`#![no_std]`) for ESP32-C3 and ESP32-C6. It joins Wi-Fi, asks the network what time it is, and prints one status line every 500 ms showing what failed when something breaks. It also runs an automated quality gate, which is overkill for a weekend project and mostly the point.

## How I work

- **Opportunistic refactoring over big rewrites.** I rarely bet on freezing features to rebuild a system from scratch. I'd rather carve out seams along the parts the business is already changing, so decoupling speeds delivery up instead of slowing it down.
- **Small batches, automated.** If a release takes a forty-step checklist and a Saturday afternoon, the problem is the architecture and tooling, not discipline. Small batches stay safe when tests, CI/CD and quality gates handle the repetitive checks so people can focus on judgment.
- **Continuous improvement.** I keep a short loop: measure, make one small change, measure again. Query plans, benchmarks and SLO dashboards show whether to keep the change, revert it, or try something else.
- **Culture ships too.** Fast pipelines only help if people feel safe raising a flag when something looks off. In practice, that means blameless postmortems and fixing the workflow instead of looking for someone to blame.
- **Diagrams and decisions in plain text.** If a diagram is locked inside an image file or a proprietary canvas, it stops being edited long before it stops being wrong. Specs, ADRs and ASCII sketches survive because git shows what changed.
- **Working with coding agents.** I use them every day to write code, add tests, and run checks. What I don't delegate is ownership: clear specs, reliable automated tests, and diffs small enough to review before merging.

## Teams and mentoring

Most of what I know came from working closely with good teams: pairing on messy problems, code reviews and informal mentoring. Explaining a trade-off to a teammate who asks why is still the fastest way to see if an idea actually holds up. I also help as a teaching assistant in a fifth-year software quality course, and some of my class notes and slides live in [**FIM481**](https://github.com/andresmoschini/fim481) (software quality, DevOps, Git, Python environments, TPS and SMED).

## Say hi

The easiest place to reach me is right here on GitHub: [andresmoschini](https://github.com/andresmoschini). Issues, questions and corrections on any of the repos are always welcome. You can also find me on [LinkedIn](https://www.linkedin.com/in/andrés-moschini-7ba12747/).
