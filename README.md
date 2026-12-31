# 2027-Competition

Competition code for FRC Team 4619, the Hawkbots, for the 2027 season (BIOCORE).

## Status

There is no robot code here yet. The game and rules are revealed at Kickoff on January 9, 2027.

## What's different this year

The roboRIO is replaced by Systemcore, and WPILib has major breaking changes, so code from past seasons won't work as is. Before writing code, read:

- [New for 2027](https://docs.wpilib.org/en/latest/docs/yearly-overview/yearly-changelog.html)
- [roboRIO to Systemcore software transition](https://frcdocs.wpilib.org/en/stable/docs/yearly-overview/roborio-to-systemcore-software.html)

## Setup

1. Install the 2027 version of WPILib by following the [WPILib setup guide](https://docs.wpilib.org/en/latest/docs/zero-to-motion/wpilib-setup.html). This provides the WPILib VS Code tools.
2. To use Java 25 from the command line, install [mise](https://mise.jdx.dev/getting-started.html), then run this in the repo:

   ```sh
   mise trust
   mise install
   ```

   Check it with `mise exec -- java -version`, which should report version 25. If you've [activated mise](https://mise.jdx.dev/getting-started.html#activate-mise) in your shell, plain `java` works too.

## Related

- [2026 competition code](https://github.com/Hawkbots/2026-mk5n-Competition)
- [AGENTS.md](AGENTS.md): guidance for AI coding agents, including a summary of the 2027 changes. `CLAUDE.md` imports it, so make edits in `AGENTS.md`.
