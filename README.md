# Skills

![Skills banner with a poodle on a green postage stamp](assets/banner.webp)

Reusable agent skills for designing and reviewing software.

The install commands let you choose your agent or agents when prompted. If your agent supports the Agent Skills format and requires manual installation, copy the entire folder for the skill you want into the skills directory documented by your agent.

## Design Feature Prototypes

[Design Feature Prototypes](skills/design-feature-prototypes/SKILL.md) builds interactive feature prototypes for review and implementation handoff. It combines a working prototype, a catalogue of screens and flows, design rationale, and implementation notes. It defaults to a portable HTML file with fictional data and simulated operations.

### Install

```sh
npx skills add tapiwax/skills --skill design-feature-prototypes
```

### Example prompt

> Use $design-feature-prototypes to build an interactive prototype for scheduling a workspace backup. Show first-time setup, a successful run, and how an administrator recovers when the destination becomes unavailable.

## Write Feature Design Brief

[Write Feature Design Brief](skills/write-feature-design-brief/SKILL.md) helps teams brief an exploratory redesign of a software feature. It grounds the brief in the product's real workflows and important states while giving designers room to propose the experience.

### Install

```sh
npx skills add tapiwax/skills --skill write-feature-design-brief
```

### Example prompt

> Use $write-feature-design-brief to brief the UX team on the feature described in the attached materials. Explain what users need to do, which product behaviours the design must support, and what the team can explore.

## License

[MIT](LICENSE)
