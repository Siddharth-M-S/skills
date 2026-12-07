# Skills

A collection of reusable agent skills. Each skill lives in its own folder and includes a `SKILL.md` entry point with instructions for the agent.

## Available skills

| Skill | Description | Files |
| --- | --- | --- |
| [Purchase Interview](purchase-interview/README.md) | Helps choose the right product and compare exact listings, sellers, prices, warranties, and return terms before a purchase. | [SKILL.md](purchase-interview/SKILL.md) · [Buyer stress test](purchase-interview/buyer-stress-test.md) |

## Using a skill

1. Open the skill folder and read its `SKILL.md` file.
2. Load `SKILL.md` into your agent or tell the agent to use the skill from this repository checkout.
3. Follow the usage examples in that skill's README for a ready-to-use prompt.

## Repository structure

```text
skills/
├── README.md
└── purchase-interview/
    ├── README.md
    ├── SKILL.md
    └── buyer-stress-test.md
```

## Adding a new skill

Create a folder for the skill and include:

- `SKILL.md` — the primary instructions for the agent.
- `README.md` — an overview, usage examples, and what the skill provides.
- Any supporting files, such as tests or reference material.

Then add the skill to the **Available skills** table above.
