# TRASH Skills

50 practical agent skills for game development, vertical video, design,
small-business marketing, coding, defensive security, writing, and 3D —
written as original playbooks by TRASHNEVERDIE COMPANY.

Each skill is a single `SKILL.md` file: YAML frontmatter (`name`,
`description`) plus a focused workflow an AI agent (or a human) can follow —
when to use it, step-by-step process, quality checks, and common pitfalls.

These skills are original remakes inspired by common workflows in each
domain. They are not copies of any other skill collection. Use them, fork
them, remix them — MIT licensed.

## Install

Copy the skill folders you want into your agent's skills directory, for
example:

```bash
# Muse / compatible agents
cp -r skills/roblox-luau-scripting ~/.claude/skills/

# Or install everything
cp -r skills/* ~/.claude/skills/
```

Adjust the destination to your agent's configured skills directory
(e.g. `~/.codex/skills/` for Codex, or your Gemini CLI skills folder).
Restart the agent or reload skills, then invoke a skill by name or let the
agent pick it up from its description.

## The 50 skills

### Roblox game development (14)

| Skill | What it does |
|---|---|
| [roblox-luau-scripting](skills/roblox-luau-scripting/SKILL.md) | Clean Luau for your own Studio games |
| [roblox-game-architecture](skills/roblox-game-architecture/SKILL.md) | Client/server structure, remotes, modules |
| [roblox-ui-design](skills/roblox-ui-design/SKILL.md) | HUD and menus that work on mobile and PC |
| [roblox-vfx](skills/roblox-vfx/SKILL.md) | Particles, beams, trails, impact effects |
| [roblox-map-building](skills/roblox-map-building/SKILL.md) | Level layout from blockout to detail |
| [roblox-animation](skills/roblox-animation/SKILL.md) | Character animation workflow |
| [roblox-3d-modeling](skills/roblox-3d-modeling/SKILL.md) | Modeling props with parts and meshes |
| [roblox-cutscene](skills/roblox-cutscene/SKILL.md) | In-game cinematic sequences |
| [roblox-liveops](skills/roblox-liveops/SKILL.md) | Events, updates, and retention for a live game |
| [roblox-game-ideas](skills/roblox-game-ideas/SKILL.md) | Finding and validating a game concept |
| [roblox-game-health](skills/roblox-game-health/SKILL.md) | Diagnosing retention and performance problems |
| [roblox-market-research](skills/roblox-market-research/SKILL.md) | Studying players and competitor games |
| [roblox-sound-design](skills/roblox-sound-design/SKILL.md) | SFX and music choices for your game |
| [roblox-texture-art](skills/roblox-texture-art/SKILL.md) | Textures and decals for builds |

### Vertical video production (10)

| Skill | What it does |
|---|---|
| [roblox-vertical-video](skills/roblox-vertical-video/SKILL.md) | Blocky game-style vertical shorts, code-rendered |
| [stickman-video](skills/stickman-video/SKILL.md) | Stickman cartoon shorts drawn with code |
| [motion-graphics-video](skills/motion-graphics-video/SKILL.md) | Motion-graphics explainers and promos |
| [storybook-video](skills/storybook-video/SKILL.md) | Flat 2D storybook animated shorts |
| [cartoon-story-short](skills/cartoon-story-short/SKILL.md) | Cartoon characters in a 3D world, story shorts |
| [kinetic-typography-promo](skills/kinetic-typography-promo/SKILL.md) | Text-driven promo and opener videos |
| [asmr-nature-video](skills/asmr-nature-video/SKILL.md) | Calm nature and ASMR shorts |
| [miniature-cooking-video](skills/miniature-cooking-video/SKILL.md) | Miniature cooking shorts |
| [tilt-shift-video](skills/tilt-shift-video/SKILL.md) | Tilt-shift miniature-effect videos |
| [color-pencil-video](skills/color-pencil-video/SKILL.md) | Colored-pencil-on-paper style animation |

### Design (7)

| Skill | What it does |
|---|---|
| [anti-slop-ui](skills/anti-slop-ui/SKILL.md) | Avoiding generic AI-looking UI |
| [anti-slop-copywriting](skills/anti-slop-copywriting/SKILL.md) | Avoiding generic AI-sounding copy |
| [mobile-layout-design](skills/mobile-layout-design/SKILL.md) | Mobile-first layouts that fit small screens |
| [design-critique-polish](skills/design-critique-polish/SKILL.md) | Critiquing and polishing existing design |
| [landing-page-design](skills/landing-page-design/SKILL.md) | Landing pages that convert |
| [logo-and-brand-design](skills/logo-and-brand-design/SKILL.md) | Simple logo and brand identity |
| [social-media-poster-design](skills/social-media-poster-design/SKILL.md) | Posters and flyers for social feeds |

### Small business & marketing (6)

| Skill | What it does |
|---|---|
| [social-media-promotion](skills/social-media-promotion/SKILL.md) | Honest promotion for a small local business |
| [ad-copywriting](skills/ad-copywriting/SKILL.md) | Short ad copy that sells without hype |
| [facebook-group-marketing](skills/facebook-group-marketing/SKILL.md) | Group promotion without getting banned |
| [whatsapp-business-replies](skills/whatsapp-business-replies/SKILL.md) | Reply templates and chat etiquette |
| [product-photo-polish](skills/product-photo-polish/SKILL.md) | Improving product photos for selling |
| [small-business-content-plan](skills/small-business-content-plan/SKILL.md) | A realistic weekly content plan |

### Coding & development (5)

| Skill | What it does |
|---|---|
| [web-app-building](skills/web-app-building/SKILL.md) | Building a small web app end to end |
| [api-integration](skills/api-integration/SKILL.md) | Integrating third-party APIs safely |
| [debugging-workflow](skills/debugging-workflow/SKILL.md) | Systematic debugging |
| [code-review](skills/code-review/SKILL.md) | Reviewing code changes well |
| [git-workflow](skills/git-workflow/SKILL.md) | Everyday git without disasters |

### Defensive security (4)

| Skill | What it does |
|---|---|
| [apk-security-analysis](skills/apk-security-analysis/SKILL.md) | Safety-checking an Android APK |
| [malware-analysis-basics](skills/malware-analysis-basics/SKILL.md) | Safely triaging a suspicious file |
| [code-security-audit](skills/code-security-audit/SKILL.md) | Auditing your own code for vulnerabilities |
| [account-security-hardening](skills/account-security-hardening/SKILL.md) | Securing your own accounts |

### Writing, 3D & AI (4)

| Skill | What it does |
|---|---|
| [indonesian-writing-editor](skills/indonesian-writing-editor/SKILL.md) | Editing Indonesian so it reads naturally |
| [blender-3d-modeling](skills/blender-3d-modeling/SKILL.md) | Modeling in Blender |
| [blender-rendering](skills/blender-rendering/SKILL.md) | Lighting and rendering, incl. headless |
| [prompt-engineering](skills/prompt-engineering/SKILL.md) | Writing effective prompts for AI tools |

## Notes

- Security skills are defensive only: protecting your own apps, files, and
  accounts.
- Roblox skills are for building your own games in Roblox Studio.
- Marketing skills assume honest promotion — no fake engagement, no spam.

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 TRASHNEVERDIE COMPANY.
