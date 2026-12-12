# Skills

Reusable agent skills for designing and reviewing software.

## Design Feature Prototypes

[Design Feature Prototypes](skills/design-feature-prototypes/SKILL.md) builds interactive feature prototypes for review and implementation handoff. It combines a working prototype, a catalogue of screens and flows, design rationale, and implementation notes. It defaults to a portable HTML file with fictional data and simulated operations.

### Install

```sh
npx skills add tapiwax/skills --skill design-feature-prototypes
```

Choose your agent or agents when prompted. If your agent supports the Agent Skills format but is outside the installer's supported list, copy the entire `skills/design-feature-prototypes` folder into the skills directory documented by your agent.

### Example prompt

> Use $design-feature-prototypes to build an interactive prototype for scheduling a workspace backup. Show first-time setup, a successful run, and how an administrator recovers when the destination becomes unavailable.

## License

[MIT](LICENSE)
