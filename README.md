# Skills

A collection of agent skills installable with [skills](https://github.com/vercel-labs/skills).

## Install

From your project, run:

```sh
npx skills add haggen/skills
```

Select the skill and agents you want to install. To install the example directly:

```sh
npx skills add haggen/skills --skill example-skill
```

## Add a skill

Copy `skills/example-skill` to `skills/<your-skill-name>`, then edit `SKILL.md`.
Update the `name` and `description` frontmatter and replace the example
instructions. Keep the name lowercase and hyphen-separated, matching the
directory name.
