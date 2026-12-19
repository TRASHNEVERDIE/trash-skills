# TRASH Skills

3,500 practical agent skills for game development and Roblox, vertical
video, photo and audio, design, Indonesian UMKM and small-business
marketing, coding, data and AI, education and languages, career, money,
health and wellness, home and travel, creator and community work, music,
writing and crafts, tech support, defensive security, and everyday life —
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

## The 3,500 skills

### Roblox game development (34)

| Skill | What it does |
|---|---|
| [roblox-luau-scripting](skills/roblox-luau-scripting/SKILL.md) | Write clean, typed, maintainable Luau for your own Roblox Studio games. |
| [roblox-game-architecture](skills/roblox-game-architecture/SKILL.md) | Design client/server structure, remotes, and modules for a Roblox game. |
| [roblox-ui-design](skills/roblox-ui-design/SKILL.md) | Design Roblox HUDs and menus that work well on mobile, PC, and console. |
| [roblox-vfx](skills/roblox-vfx/SKILL.md) | Create readable, performant particles, beams, trails, and impact effects. |
| [roblox-map-building](skills/roblox-map-building/SKILL.md) | Plan and build Roblox maps from blockout layout to polished detail. |
| [roblox-animation](skills/roblox-animation/SKILL.md) | Plan, create, and integrate character animations for Roblox games. |
| [roblox-3d-modeling](skills/roblox-3d-modeling/SKILL.md) | Model props, structures, and assets for Roblox with parts and meshes. |
| [roblox-cutscene](skills/roblox-cutscene/SKILL.md) | Build skippable in-game cinematic sequences with cameras and dialogue. |
| [roblox-liveops](skills/roblox-liveops/SKILL.md) | Plan events, updates, and retention systems for a live Roblox game. |
| [roblox-game-ideas](skills/roblox-game-ideas/SKILL.md) | Find, evaluate, and validate a Roblox game concept before building it. |
| [roblox-game-health](skills/roblox-game-health/SKILL.md) | Diagnose retention, session, and performance problems in a live Roblox game using analytics and structured ... |
| [roblox-market-research](skills/roblox-market-research/SKILL.md) | Study what Roblox players want and how competitor games succeed before building or updating your own game. |
| [roblox-sound-design](skills/roblox-sound-design/SKILL.md) | Choose, layer, and mix SFX and music for your own Roblox game so feedback feels satisfying without becoming... |
| [roblox-texture-art](skills/roblox-texture-art/SKILL.md) | Create and apply textures and decals for Roblox builds that read clearly, tile cleanly, and stay performant. |
| [roblox-monetization](skills/roblox-monetization/SKILL.md) | Design ethical gamepasses, developer products, and pricing for your own Roblox game without pay-to-win traps. |
| [roblox-analytics](skills/roblox-analytics/SKILL.md) | Read Roblox Creator Dashboard stats, funnels, and retention to decide what to fix in your own game next. |
| [roblox-npc-ai](skills/roblox-npc-ai/SKILL.md) | Build believable NPC behavior, pathfinding, and dialogue for characters in your own Roblox game. |
| [roblox-physics](skills/roblox-physics/SKILL.md) | Tune constraints, vehicles, and physics objects in your own Roblox game so movement feels stable and fun. |
| [roblox-networking](skills/roblox-networking/SKILL.md) | Use RemoteEvents and replication correctly in your own Roblox game to cut lag and prevent client abuse. |
| [roblox-data-stores](skills/roblox-data-stores/SKILL.md) | Save player progress safely with Roblox DataStores, including backups, retries, and session locking basics. |
| [roblox-anti-exploit-defense](skills/roblox-anti-exploit-defense/SKILL.md) | Defend your own Roblox game with server validation and sanity checks instead of trusting the client. |
| [roblox-publishing](skills/roblox-publishing/SKILL.md) | Prepare, test, publish, and update your own Roblox game with a calm release checklist. |
| [roblox-avatar-items](skills/roblox-avatar-items/SKILL.md) | Create classic t-shirts, shirt and pants templates, and understand UGC basics for your own Roblox creations. |
| [roblox-community-management](skills/roblox-community-management/SKILL.md) | Run your own Roblox group or community with clear roles, shouts, events, and fair moderation. |
| [roblox-thumbnails-icons](skills/roblox-thumbnails-icons/SKILL.md) | Design honest Roblox game icons and thumbnails that earn clicks by showing real gameplay clearly. |
| [roblox-quest-system](skills/roblox-quest-system/SKILL.md) | Design quests, missions, and reward loops that guide players through your own Roblox game. |
| [roblox-inventory-system](skills/roblox-inventory-system/SKILL.md) | Design inventory, hotbar, and item data for your own Roblox game with server-side ownership. |
| [roblox-combat-system](skills/roblox-combat-system/SKILL.md) | Build fair combat with hitboxes, cooldowns, and server validation in your own Roblox game. |
| [roblox-tycoon-design](skills/roblox-tycoon-design/SKILL.md) | Design a tycoon loop with droppers, upgrades, and rebirth balance for your own Roblox game. |
| [roblox-obby-design](skills/roblox-obby-design/SKILL.md) | Design obstacle course stages, checkpoints, and a fair difficulty curve for your own Roblox obby. |
| [roblox-simulator-design](skills/roblox-simulator-design/SKILL.md) | Design a simulator loop with pets, eggs, and progression balance for your own Roblox game. |
| [roblox-roleplay-design](skills/roblox-roleplay-design/SKILL.md) | Design a roleplay town with jobs, economy, housing, and community rules for your own Roblox game. |
| [roblox-performance-optimization](skills/roblox-performance-optimization/SKILL.md) | Improve FPS in your own Roblox game by managing part counts, streaming, and mobile performance. |
| [roblox-playtesting](skills/roblox-playtesting/SKILL.md) | Run useful playtests with friends, collect bug reports, and iterate on your own Roblox game. |

### Video & content creation (30)

| Skill | What it does |
|---|---|
| [roblox-vertical-video](skills/roblox-vertical-video/SKILL.md) | Render vertical short videos in a blocky game style entirely with code, at 1080x1920 for short-form platforms. |
| [stickman-video](skills/stickman-video/SKILL.md) | Draw and animate stickman cartoon shorts with code, using simple lines, strong poses, and comic timing. |
| [motion-graphics-video](skills/motion-graphics-video/SKILL.md) | Build motion graphics explainers and promos rendered with code, using shapes, icons, charts, and timed text. |
| [storybook-video](skills/storybook-video/SKILL.md) | Create flat 2D storybook-style animated shorts with layered paper-cut scenes, gentle motion, and narration. |
| [cartoon-story-short](skills/cartoon-story-short/SKILL.md) | Produce short vertical cartoon story videos with expressive characters moving through a simple 3D world, re... |
| [kinetic-typography-promo](skills/kinetic-typography-promo/SKILL.md) | Make text-driven promo and opener videos where animated words, rhythm, and sound carry the message. |
| [asmr-nature-video](skills/asmr-nature-video/SKILL.md) | Plan and produce calm nature ASMR short videos built around real environmental sound and slow, restful visu... |
| [miniature-cooking-video](skills/miniature-cooking-video/SKILL.md) | Produce miniature cooking shorts with tiny real food, oversized props for scale, and satisfying close-up pr... |
| [tilt-shift-video](skills/tilt-shift-video/SKILL.md) | Create tilt-shift miniature-effect videos that make real scenes look like tiny models through selective blu... |
| [color-pencil-video](skills/color-pencil-video/SKILL.md) | Make animated videos in a colored-pencil-on-paper style, with visible paper grain, waxy strokes, and hand-d... |
| [tiktok-content-strategy](skills/tiktok-content-strategy/SKILL.md) | Plan a sustainable TikTok content system around one clear niche, repeatable formats, and an honest posting ... |
| [youtube-shorts-strategy](skills/youtube-shorts-strategy/SKILL.md) | Create YouTube Shorts with strong hooks, tight retention, and series ideas that turn casual viewers into su... |
| [instagram-reels-strategy](skills/instagram-reels-strategy/SKILL.md) | Plan Instagram Reels with clear formats, readable covers, and captions that support saves, shares, and prof... |
| [video-hook-writing](skills/video-hook-writing/SKILL.md) | Write first-three-seconds hooks that promise a clear payoff and stop the scroll without misleading viewers. |
| [video-thumbnail-design](skills/video-thumbnail-design/SKILL.md) | Design honest thumbnails and covers with one clear subject, big readable text, and strong contrast that ear... |
| [video-captions-subtitles](skills/video-captions-subtitles/SKILL.md) | Create readable burned-in captions with good timing, contrast, and line breaks for viewers watching without... |
| [video-editing-workflow](skills/video-editing-workflow/SKILL.md) | Edit short videos with a repeatable workflow for cutting, pacing, b-roll, sound, and clean export settings. |
| [capcut-editing](skills/capcut-editing/SKILL.md) | Edit polished short videos on a phone using a CapCut-style workflow of trimming, captions, overlays, and te... |
| [livestream-setup](skills/livestream-setup/SKILL.md) | Set up a stable phone livestream with good light, clear audio, a tidy background, and basic chat moderation. |
| [livestream-engagement](skills/livestream-engagement/SKILL.md) | Run a friendly, well-paced livestream that welcomes viewers, sparks real chat, and builds a returning commu... |
| [gaming-content-creation](skills/gaming-content-creation/SKILL.md) | Turn gameplay into watchable clips and tutorials with clear commentary, honest skill framing, and tight hig... |
| [voiceover-recording](skills/voiceover-recording/SKILL.md) | Record clean, natural voiceover on a phone with good placement, a quiet room, and simple cleanup. |
| [video-script-writing](skills/video-script-writing/SKILL.md) | Write short video scripts with a hook, clear beats, and a satisfying payoff that fits natural speaking time. |
| [content-repurposing](skills/content-repurposing/SKILL.md) | Repurpose one core video into platform-native versions for TikTok, Shorts, Reels, and posts without lazy re... |
| [creator-analytics](skills/creator-analytics/SKILL.md) | Read views, retention, click-through, and follower data to decide your next video with evidence instead of ... |
| [viral-trend-adaptation](skills/viral-trend-adaptation/SKILL.md) | Adapt trending sounds and formats to your own niche with original twists instead of copying other creators. |
| [faceless-video-channel](skills/faceless-video-channel/SKILL.md) | Build a faceless video channel with strong narration, clear visuals, and repeatable formats that do not nee... |
| [video-sound-design](skills/video-sound-design/SKILL.md) | Choose music and sound effects, balance loudness, and use copyright-safe audio so videos feel polished and ... |
| [green-screen-video](skills/green-screen-video/SKILL.md) | Film clean green-screen video on a phone with even lighting, proper distance, and backgrounds that match yo... |
| [video-quality-check](skills/video-quality-check/SKILL.md) | Run a fast pre-upload quality check on hook, captions, audio, visuals, and metadata so avoidable mistakes n... |

### Design & visual (27)

| Skill | What it does |
|---|---|
| [anti-slop-ui](skills/anti-slop-ui/SKILL.md) | Design interfaces that avoid generic AI-generated aesthetics by grounding choices in the product, content, ... |
| [anti-slop-copywriting](skills/anti-slop-copywriting/SKILL.md) | Write marketing copy that sounds human and specific by cutting generic AI phrasing, empty superlatives, and... |
| [mobile-layout-design](skills/mobile-layout-design/SKILL.md) | Design mobile-first layouts that fit small screens comfortably, with thumb-friendly targets, readable type,... |
| [design-critique-polish](skills/design-critique-polish/SKILL.md) | Critique an existing design against its goals and polish it through prioritized, concrete fixes rather than... |
| [landing-page-design](skills/landing-page-design/SKILL.md) | Design landing pages that convert by matching one audience, one offer, and one clear action with credible p... |
| [logo-and-brand-design](skills/logo-and-brand-design/SKILL.md) | Design simple, durable logos and basic brand identity systems that work at small sizes, in one color, and a... |
| [social-media-poster-design](skills/social-media-poster-design/SKILL.md) | Design clear, readable posters and flyers for social media feeds that communicate one offer in a few seconds. |
| [ui-design-fundamentals](skills/ui-design-fundamentals/SKILL.md) | Design clear app and web interfaces with strong hierarchy, spacing, and reusable components. |
| [ux-design-basics](skills/ux-design-basics/SKILL.md) | Map user flows, remove friction, and test usability cheaply before building. |
| [typography-basics](skills/typography-basics/SKILL.md) | Pair fonts, set readable sizes, and build a type scale for posters, apps, and social media. |
| [color-theory-design](skills/color-theory-design/SKILL.md) | Build palettes with harmony, contrast, and dark-theme variants that stay readable. |
| [brand-identity-kit](skills/brand-identity-kit/SKILL.md) | Create a simple brand kit with logo, colors, fonts, and voice that keeps every design consistent. |
| [poster-flyer-design](skills/poster-flyer-design/SKILL.md) | Design posters and flyers with instant hierarchy and correct print specifications. |
| [presentation-design](skills/presentation-design/SKILL.md) | Make slides that are readable, visual, and persuasive for pitches, school, and business. |
| [icon-design](skills/icon-design/SKILL.md) | Draw simple, consistent icons that stay clear from favicon to poster size. |
| [banner-design](skills/banner-design/SKILL.md) | Design YouTube, Twitch, and Discord banners with safe areas that survive every device crop. |
| [merchandise-design](skills/merchandise-design/SKILL.md) | Prepare t-shirt, hoodie, and sticker artwork that prints cleanly and sells. |
| [packaging-design-basics](skills/packaging-design-basics/SKILL.md) | Design labels and simple packaging for small food and product businesses. |
| [photo-editing-basics](skills/photo-editing-basics/SKILL.md) | Fix exposure, color, crop, and cleanup on a phone for products and social media. |
| [photo-composition](skills/photo-composition/SKILL.md) | Frame product and life photos with light, background, and angle choices that look intentional. |
| [illustration-style-guide](skills/illustration-style-guide/SKILL.md) | Define and keep a consistent drawing style across stickers, comics, and brand art. |
| [design-system-basics](skills/design-system-basics/SKILL.md) | Build tokens and components so every screen of a product stays consistent as it grows. |
| [accessibility-design](skills/accessibility-design/SKILL.md) | Design for contrast, tap targets, and readable text so everyone can use your product. |
| [canva-design-workflow](skills/canva-design-workflow/SKILL.md) | Use templates fast without looking generic by applying your brand kit and smart edits. |
| [image-generation-prompting](skills/image-generation-prompting/SKILL.md) | Prompt AI image tools with structure and iterate toward usable, on-brand results. |
| [mockup-presentation](skills/mockup-presentation/SKILL.md) | Show designs in realistic context with mockups that help clients and buyers say yes. |
| [print-design-specs](skills/print-design-specs/SKILL.md) | Prepare files with correct DPI, CMYK, bleed, and formats so print shops produce clean results. |

### Small business & marketing (26)

| Skill | What it does |
|---|---|
| [social-media-promotion](skills/social-media-promotion/SKILL.md) | Promote a small local business on social media honestly, with useful content and no fake engagement or spam. |
| [ad-copywriting](skills/ad-copywriting/SKILL.md) | Write short, honest ad copy that explains a real offer clearly and prompts action without hype or exaggerat... |
| [facebook-group-marketing](skills/facebook-group-marketing/SKILL.md) | Promote a local business in Facebook groups respectfully by following group rules, contributing value, and ... |
| [whatsapp-business-replies](skills/whatsapp-business-replies/SKILL.md) | Create reply templates and chat etiquette for a small business on WhatsApp that are fast, polite, and clear. |
| [product-photo-polish](skills/product-photo-polish/SKILL.md) | Improve product photos for selling with better light, composition, and honest editing that keeps colors true. |
| [small-business-content-plan](skills/small-business-content-plan/SKILL.md) | Build a realistic weekly content plan for a tiny business that fits limited time, budget, and staff. |
| [seo-basics](skills/seo-basics/SKILL.md) | Apply basic search engine optimization so a small website or listing can be found for honest, relevant sear... |
| [local-seo-google-maps](skills/local-seo-google-maps/SKILL.md) | Set up and maintain a Google Business Profile so nearby customers can find accurate hours, location, and co... |
| [marketplace-selling](skills/marketplace-selling/SKILL.md) | Create honest, complete marketplace listings with clear photos and titles that help buyers decide without s... |
| [product-listing-copy](skills/product-listing-copy/SKILL.md) | Write product titles and descriptions that answer real buyer questions clearly and honestly. |
| [pricing-strategy](skills/pricing-strategy/SKILL.md) | Set prices from real costs and market checks so promotions attract buyers without quietly losing money. |
| [customer-service-chat](skills/customer-service-chat/SKILL.md) | Handle customer chats, complaints, and refunds calmly with clear facts and fair, consistent solutions. |
| [whatsapp-catalog-selling](skills/whatsapp-catalog-selling/SKILL.md) | Sell through a WhatsApp catalog with clear product entries, helpful quick replies, and respectful messaging... |
| [instagram-shop-promotion](skills/instagram-shop-promotion/SKILL.md) | Promote products on Instagram organically with useful content, clear captions, and honest engagement. |
| [tiktok-shop-basics](skills/tiktok-shop-basics/SKILL.md) | Sell on TikTok Shop through honest product videos and live sessions that demonstrate real use and limits. |
| [facebook-page-management](skills/facebook-page-management/SKILL.md) | Run a Facebook business Page with complete info, steady helpful posts, and prompt inbox and comment care. |
| [email-marketing-basics](skills/email-marketing-basics/SKILL.md) | Send useful email to a small consented list with clear subject lines and easy unsubscribe handling. |
| [referral-program-design](skills/referral-program-design/SKILL.md) | Design a simple referral reward that happy customers understand and the business can afford to honor. |
| [customer-reviews](skills/customer-reviews/SKILL.md) | Ask for and respond to customer reviews honestly so future buyers get a fair picture. |
| [small-business-bookkeeping](skills/small-business-bookkeeping/SKILL.md) | Record income and expenses simply and consistently so a small business knows its real profit and cash posit... |
| [inventory-management-basics](skills/inventory-management-basics/SKILL.md) | Track stock counts and reorder points so popular items stay available without tying up cash in slow stock. |
| [supplier-negotiation](skills/supplier-negotiation/SKILL.md) | Compare suppliers and negotiate price, quality, and delivery terms fairly without damaging long-term supply. |
| [delivery-logistics-basics](skills/delivery-logistics-basics/SKILL.md) | Pack, ship, and track orders reliably, including clear COD and delivery update practices. |
| [business-idea-validation](skills/business-idea-validation/SKILL.md) | Test a business idea cheaply with real customer behavior before spending heavily on stock, rent, or branding. |
| [competitor-analysis](skills/competitor-analysis/SKILL.md) | Study competitors ethically from public information to improve your own offer, pricing, and service. |
| [sales-funnel-basics](skills/sales-funnel-basics/SKILL.md) | Map the path from first awareness to repeat purchase and fix the weakest step for a small seller. |

### Coding & development (25)

| Skill | What it does |
|---|---|
| [web-app-building](skills/web-app-building/SKILL.md) | Build a small web app end to end, from scope and data model through implementation, testing, and deployment. |
| [api-integration](skills/api-integration/SKILL.md) | Integrate a third-party API safely with server-side keys, careful error handling, and respect for rate limits. |
| [debugging-workflow](skills/debugging-workflow/SKILL.md) | Debug software systematically by reproducing the problem, isolating causes, and verifying fixes instead of ... |
| [code-review](skills/code-review/SKILL.md) | Review code changes for correctness, clarity, and risk without nitpicking style. |
| [git-workflow](skills/git-workflow/SKILL.md) | Use Git day to day with small commits, safe branches, and calm recovery from mistakes. |
| [python-scripting](skills/python-scripting/SKILL.md) | Write small, reliable Python scripts for files, data, and everyday automation. |
| [javascript-basics](skills/javascript-basics/SKILL.md) | Write clear JavaScript for web pages and Node, covering DOM, events, and async code. |
| [html-css-building](skills/html-css-building/SKILL.md) | Build semantic, responsive web pages with modern CSS layout and accessible styling. |
| [android-app-basics](skills/android-app-basics/SKILL.md) | Build, sign, and test a simple Android app and produce a release-ready APK or AAB. |
| [termux-phone-coding](skills/termux-phone-coding/SKILL.md) | Code and run automation on Android with Termux, safely and within battery limits. |
| [api-design-basics](skills/api-design-basics/SKILL.md) | Design clean REST APIs with sensible resources, status codes, and versioning. |
| [database-basics](skills/database-basics/SKILL.md) | Design tables and write safe SQL queries with backups and sensible indexes. |
| [sqlite-apps](skills/sqlite-apps/SKILL.md) | Build local-first apps with SQLite for fast, offline, single-file storage. |
| [web-scraping-public-data](skills/web-scraping-public-data/SKILL.md) | Collect public web data politely, respecting robots.txt, terms, and rate limits. |
| [automation-scripts](skills/automation-scripts/SKILL.md) | Automate repetitive tasks with scheduled scripts, file handling, and simple reports. |
| [telegram-bot-building](skills/telegram-bot-building/SKILL.md) | Build your own Telegram bot with BotFather, commands, and safe token handling. |
| [discord-bot-building](skills/discord-bot-building/SKILL.md) | Build your own Discord bot with slash commands and helpful moderation tools. |
| [whatsapp-bot-basics](skills/whatsapp-bot-basics/SKILL.md) | Set up official WhatsApp Business API auto-replies within Meta's rules. |
| [regex-writing](skills/regex-writing/SKILL.md) | Write readable regular expressions for search, replace, and validation tasks. |
| [json-data-handling](skills/json-data-handling/SKILL.md) | Parse, transform, and validate JSON data safely in scripts and apps. |
| [cli-tool-building](skills/cli-tool-building/SKILL.md) | Build small command-line tools with clear arguments, help text, and exit codes. |
| [testing-basics](skills/testing-basics/SKILL.md) | Write unit tests and regression checks that catch bugs before users do. |
| [deployment-basics](skills/deployment-basics/SKILL.md) | Host a small app with environment variables, HTTPS, and a rollback plan. |
| [performance-profiling](skills/performance-profiling/SKILL.md) | Measure first, then optimise the real bottleneck in code, queries, or pages. |
| [open-source-contributing](skills/open-source-contributing/SKILL.md) | Contribute to open source with good issues, forks, pull requests, and etiquette. |

### AI, security & privacy (25)

| Skill | What it does |
|---|---|
| [prompt-engineering](skills/prompt-engineering/SKILL.md) | Write clear, effective prompts for AI tools that produce usable results on the first tries. |
| [apk-security-analysis](skills/apk-security-analysis/SKILL.md) | Inspect an Android APK you own or received for safety signals before installing it. |
| [malware-analysis-basics](skills/malware-analysis-basics/SKILL.md) | Triage a suspicious file safely and defensively without running it on a real system. |
| [code-security-audit](skills/code-security-audit/SKILL.md) | Audit your own code for common vulnerabilities and fix them before release. |
| [account-security-hardening](skills/account-security-hardening/SKILL.md) | Secure your own accounts with strong passwords, two-factor authentication, and session hygiene. |
| [ai-chatbot-building](skills/ai-chatbot-building/SKILL.md) | Build a helpful, safe chatbot on an LLM API with clear scope, guardrails, and testing before launch. |
| [ai-image-workflow](skills/ai-image-workflow/SKILL.md) | Generate and edit images with AI while keeping style consistent and respecting rights and disclosure. |
| [ai-video-workflow](skills/ai-video-workflow/SKILL.md) | Plan AI-assisted video, choose generated clips or code-rendered animation, and run quality control before p... |
| [ai-voice-workflow](skills/ai-voice-workflow/SKILL.md) | Produce text-to-speech and voice notes responsibly, with consent, clear disclosure, and clean audio. |
| [prompt-debugging](skills/prompt-debugging/SKILL.md) | Diagnose why a prompt gives bad output and fix it systematically with examples, constraints, and small tests. |
| [ai-for-small-business](skills/ai-for-small-business/SKILL.md) | Use AI for everyday small-business tasks like replies, captions, and summaries while keeping facts and tone... |
| [ai-study-tutor](skills/ai-study-tutor/SKILL.md) | Learn with AI as a tutor that explains, quizzes, and gives feedback without doing graded work or exams for ... |
| [password-manager-setup](skills/password-manager-setup/SKILL.md) | Choose and set up a password manager with a strong master passphrase, unique passwords, and passkeys where ... |
| [two-factor-auth-setup](skills/two-factor-auth-setup/SKILL.md) | Enable two-factor authentication on important accounts and store backup codes so you never lock yourself out. |
| [phishing-spotting](skills/phishing-spotting/SKILL.md) | Recognise phishing messages, fake login pages, and OTP traps before entering credentials or sending money. |
| [privacy-settings-audit](skills/privacy-settings-audit/SKILL.md) | Review social media and app privacy settings so you share only what you intend, with the audience you intend. |
| [phone-security-basics](skills/phone-security-basics/SKILL.md) | Secure a phone with a strong lock, updates, sensible app permissions, and a plan for loss or theft. |
| [wifi-network-security](skills/wifi-network-security/SKILL.md) | Configure a home or small-shop router with strong passwords, updates, and a separate guest network. |
| [backup-strategy](skills/backup-strategy/SKILL.md) | Protect phone, PC, and business files with a simple 3-2-1 backup routine and tested restores. |
| [scam-avoidance-earning](skills/scam-avoidance-earning/SKILL.md) | Spot fake earning apps and deposit traps, and evaluate online income offers before spending time or money. |
| [safe-online-shopping](skills/safe-online-shopping/SKILL.md) | Check sellers, pay safely, and handle disputes when shopping on marketplaces and social media. |
| [digital-footprint-cleanup](skills/digital-footprint-cleanup/SKILL.md) | Find old accounts and overshared information, then delete, lock down, or update them in priority order. |
| [parental-controls-setup](skills/parental-controls-setup/SKILL.md) | Set up family safety controls on phones, tablets, and game platforms with age-appropriate limits and conver... |
| [secure-file-sharing](skills/secure-file-sharing/SKILL.md) | Share files and folders with the right people, expiring links, and permissions that do not leak private data. |
| [incident-response-personal](skills/incident-response-personal/SKILL.md) | Respond step by step when an account is hacked or a device is lost, containing damage and recovering access. |

### Writing & career (21)

| Skill | What it does |
|---|---|
| [indonesian-writing-editor](skills/indonesian-writing-editor/SKILL.md) | Edit Indonesian text so it reads natural, clear, and human for its intended audience. |
| [english-writing-basics](skills/english-writing-basics/SKILL.md) | Write clear, simple English for posts, messages, and product descriptions without sounding stiff or transla... |
| [caption-writing](skills/caption-writing/SKILL.md) | Write social media captions with a strong hook, clear value, and one call to action that fits the platform. |
| [storytelling-basics](skills/storytelling-basics/SKILL.md) | Shape a simple story with a hook, conflict, and payoff for short videos, posts, and presentations. |
| [blog-writing](skills/blog-writing/SKILL.md) | Write blog articles with a clear structure that readers finish, share, and find through search. |
| [product-review-writing](skills/product-review-writing/SKILL.md) | Write honest product reviews with real testing, balanced pros and cons, and clear sponsorship disclosure. |
| [script-dialogue-writing](skills/script-dialogue-writing/SKILL.md) | Write natural, speakable dialogue for cartoons, skits, and short videos that reveals character and moves th... |
| [resume-cv-writing](skills/resume-cv-writing/SKILL.md) | Build an honest, tidy one-page CV for entry-level jobs that highlights real skills and experience. |
| [cover-letter-writing](skills/cover-letter-writing/SKILL.md) | Write a surat lamaran that matches your CV, addresses the employer properly, and explains your fit in half ... |
| [job-interview-prep](skills/job-interview-prep/SKILL.md) | Prepare for job interviews by practicing common questions, preparing honest examples, and handling etiquett... |
| [job-search-strategy](skills/job-search-strategy/SKILL.md) | Find legitimate job openings, apply systematically, and avoid recruitment scams that ask for fees or docume... |
| [freelance-gig-basics](skills/freelance-gig-basics/SKILL.md) | Offer freelance services with clear packages, fair pricing, agreed deadlines, and bounded revisions. |
| [portfolio-building](skills/portfolio-building/SKILL.md) | Build a portfolio of work samples that prove your skill to employers and clients, even with little formal e... |
| [negotiation-communication](skills/negotiation-communication/SKILL.md) | Negotiate price, deadlines, and terms politely but firmly in chat or calls without damaging the relationship. |
| [public-speaking-basics](skills/public-speaking-basics/SKILL.md) | Present in front of people with a clear structure, steady pacing, and practical ways to manage nerves. |
| [meeting-notes](skills/meeting-notes/SKILL.md) | Capture meeting decisions, owners, and deadlines in notes that people actually use afterwards. |
| [email-writing-professional](skills/email-writing-professional/SKILL.md) | Write clear, polite professional emails with a useful subject line, one main request, and a proper closing. |
| [translation-id-en](skills/translation-id-en/SKILL.md) | Translate between Indonesian and English while keeping meaning, tone, and cultural context intact. |
| [proofreading-checklist](skills/proofreading-checklist/SKILL.md) | Run a final proofreading pass that catches typos, wrong names, broken numbers, and formatting errors before... |
| [content-calendar-writing](skills/content-calendar-writing/SKILL.md) | Plan a month of content topics in advance with pillars, formats, and hooks so posting stays consistent. |
| [personal-branding](skills/personal-branding/SKILL.md) | Build a consistent, honest personal identity across platforms so people remember what you do and trust you. |

### 3D, art, music & game craft (22)

| Skill | What it does |
|---|---|
| [blender-3d-modeling](skills/blender-3d-modeling/SKILL.md) | Model clean, usable 3D objects in Blender with a beginner-to-intermediate workflow. |
| [blender-rendering](skills/blender-rendering/SKILL.md) | Light and render Blender scenes well, including practical headless rendering tips. |
| [blender-animation](skills/blender-animation/SKILL.md) | Animate objects and simple characters in Blender with keyframes, basic rigs, and clean exports. |
| [blender-materials-textures](skills/blender-materials-textures/SKILL.md) | Give Blender models believable surfaces with principled materials, clean UVs, and simple texture painting. |
| [blender-lowpoly-style](skills/blender-lowpoly-style/SKILL.md) | Model charming low-poly scenes in Blender with flat shading, limited palettes, and readable silhouettes. |
| [threejs-3d-scenes](skills/threejs-3d-scenes/SKILL.md) | Build interactive 3D scenes in the browser with Three.js, loading models, lights, and simple controls. |
| [game-asset-pipeline](skills/game-asset-pipeline/SKILL.md) | Move models from creation tools into a game engine with correct scale, pivots, naming, and export formats. |
| [pixel-art-basics](skills/pixel-art-basics/SKILL.md) | Draw readable pixel-art sprites with limited palettes, clean clusters, and simple animation frames. |
| [voxel-art-basics](skills/voxel-art-basics/SKILL.md) | Build chunky voxel models for games and art with clean forms, smart palettes, and tidy exports. |
| [music-production-basics](skills/music-production-basics/SKILL.md) | Produce simple, finished tracks in a DAW by arranging loops, chords, and melodies with a clear structure. |
| [beat-making](skills/beat-making/SKILL.md) | Make punchy short beats with drum patterns, bass lines, and melodies that loop cleanly for songs and videos. |
| [audio-mixing-basics](skills/audio-mixing-basics/SKILL.md) | Mix songs and videos with simple levels, panning, EQ, and compression so every part is clear. |
| [sound-effect-recording](skills/sound-effect-recording/SKILL.md) | Record clean foley and sound effects with a phone for games, videos, and animations. |
| [podcast-production](skills/podcast-production/SKILL.md) | Plan, record, edit, and publish a simple podcast with clear audio and a repeatable workflow. |
| [photo-retouching](skills/photo-retouching/SKILL.md) | Retouch portraits and product photos cleanly, removing distractions while keeping a natural, honest look. |
| [video-color-grading](skills/video-color-grading/SKILL.md) | Correct and grade video color with scopes, balanced exposure, and careful LUT use for a consistent look. |
| [motion-design-basics](skills/motion-design-basics/SKILL.md) | Animate graphics with easing, timing, and anticipation so UI, logos, and titles feel alive and clear. |
| [2d-animation-basics](skills/2d-animation-basics/SKILL.md) | Animate frame-by-frame 2D characters with squash and stretch, timing charts, and simple walk cycles. |
| [character-design](skills/character-design/SKILL.md) | Design memorable characters with strong silhouettes, shape language, and a consistent cast style. |
| [world-building](skills/world-building/SKILL.md) | Build believable fictional worlds with clear rules, places, factions, and conflicts for stories and games. |
| [level-design-basics](skills/level-design-basics/SKILL.md) | Design game levels with pacing, landmarks, and teaching through play instead of text tutorials. |
| [game-balancing](skills/game-balancing/SKILL.md) | Tune game numbers, difficulty, and economies with spreadsheets, clear targets, and honest playtests. |

### Money, productivity & everyday tech (20)

| Skill | What it does |
|---|---|
| [personal-budgeting](skills/personal-budgeting/SKILL.md) | Track income and expenses and build a simple monthly budget that fits irregular creator or small-business i... |
| [saving-goals](skills/saving-goals/SKILL.md) | Build an emergency fund and save for specific goals with small automatic habits. |
| [ewallet-banking-basics](skills/ewallet-banking-basics/SKILL.md) | Use e-wallets and bank accounts safely, understand transfer fees, and avoid common account scams. |
| [debt-avoidance](skills/debt-avoidance/SKILL.md) | Understand paylater and loan risks and build a basic plan to avoid or reduce debt. |
| [online-earning-legit](skills/online-earning-legit/SKILL.md) | Explore legitimate ways to earn online with realistic expectations and scam checks. |
| [survey-microtask-guide](skills/survey-microtask-guide/SKILL.md) | Evaluate surveys and microtasks by time value, payout route, and account safety. |
| [crypto-basics-safety](skills/crypto-basics-safety/SKILL.md) | Learn crypto wallet, network, volatility, and scam basics for education only, not investment advice. |
| [time-management](skills/time-management/SKILL.md) | Plan a realistic day, set priorities, and reduce phone distractions. |
| [habit-building](skills/habit-building/SKILL.md) | Build small sustainable habits using cues, environment design, and streak tracking. |
| [study-techniques](skills/study-techniques/SKILL.md) | Study with active recall, spaced repetition, and notes that improve retention. |
| [english-learning-plan](skills/english-learning-plan/SKILL.md) | Follow a daily English practice plan designed for Indonesian learners. |
| [typing-speed](skills/typing-speed/SKILL.md) | Improve touch typing speed and accuracy with ergonomic practice routines. |
| [note-taking-system](skills/note-taking-system/SKILL.md) | Capture and organize notes so they are easy to find and actually used. |
| [goal-setting](skills/goal-setting/SKILL.md) | Set SMART goals and review progress weekly to turn intentions into action. |
| [phone-troubleshooting](skills/phone-troubleshooting/SKILL.md) | Fix common phone lag, storage, battery, and overheating problems safely. |
| [pc-troubleshooting](skills/pc-troubleshooting/SKILL.md) | Diagnose PC boot, driver, performance, and upgrade issues step by step. |
| [home-wifi-setup](skills/home-wifi-setup/SKILL.md) | Set up home Wi-Fi with good router placement, channels, coverage, and security. |
| [file-organization](skills/file-organization/SKILL.md) | Organize files with clear folders, naming, and cloud or local backup choices. |
| [spreadsheet-basics](skills/spreadsheet-basics/SKILL.md) | Build clean spreadsheet tables, formulas, and simple dashboards for personal or business tracking. |
| [document-making](skills/document-making/SKILL.md) | Create neat letters, invoices, receipts, and PDFs for personal and small-business use. |

### Community, gaming & creator business (20)

| Skill | What it does |
|---|---|
| [discord-community-management](skills/discord-community-management/SKILL.md) | Set up and moderate a welcoming Discord server with clear channels, roles, and fair rules. |
| [telegram-channel-growth](skills/telegram-channel-growth/SKILL.md) | Grow a Telegram channel honestly with useful posts, a steady rhythm, and respectful promotion. |
| [youtube-channel-setup](skills/youtube-channel-setup/SKILL.md) | Set up a YouTube channel with clear branding, playlists, and upload defaults that save time. |
| [twitch-streaming-basics](skills/twitch-streaming-basics/SKILL.md) | Start streaming on Twitch with clean scenes, readable overlays, alerts, and a realistic schedule. |
| [game-modding-own-games](skills/game-modding-own-games/SKILL.md) | Mod games you own or play offline safely with backups, load order, and reversible changes. |
| [minecraft-server-basics](skills/minecraft-server-basics/SKILL.md) | Run a small Minecraft server for friends with sensible settings, plugins, and regular backups. |
| [game-screenshot-art](skills/game-screenshot-art/SKILL.md) | Compose striking in-game screenshots using photo mode, lighting, and simple editing. |
| [esports-team-basics](skills/esports-team-basics/SKILL.md) | Build a small esports team with clear roles, practice plans, comms, and match review habits. |
| [speedrun-basics](skills/speedrun-basics/SKILL.md) | Learn speedrunning with category choice, route notes, practice splits, and clear recording proof. |
| [retro-gaming-setup](skills/retro-gaming-setup/SKILL.md) | Set up legal retro gaming with your own games, comfortable controllers, and clean display options. |
| [board-game-design](skills/board-game-design/SKILL.md) | Design a paper board game prototype with clear rules, components, and structured playtesting. |
| [card-game-design](skills/card-game-design/SKILL.md) | Design a balanced card game with clear rarity, deck building, and repeatable playtest loops. |
| [interactive-story-writing](skills/interactive-story-writing/SKILL.md) | Write interactive stories with meaningful choices, manageable branches, and satisfying endings. |
| [fan-community-events](skills/fan-community-events/SKILL.md) | Run fan community contests and giveaways fairly within platform rules and clear judging criteria. |
| [merch-store-basics](skills/merch-store-basics/SKILL.md) | Sell merch with print-on-demand by testing samples, pricing honestly, and handling shipping clearly. |
| [affiliate-marketing-honest](skills/affiliate-marketing-honest/SKILL.md) | Recommend products with affiliate links transparently and only when you genuinely trust them. |
| [sponsorship-pitch](skills/sponsorship-pitch/SKILL.md) | Pitch small brands with a simple media kit, clear deliverables, and professional follow-up. |
| [analytics-dashboard](skills/analytics-dashboard/SKILL.md) | Build a simple analytics dashboard sheet to track content and business metrics without overwhelm. |
| [automation-no-code](skills/automation-no-code/SKILL.md) | Automate forms, sheets, and notifications with no-code tools while keeping data safe. |
| [customer-feedback-surveys](skills/customer-feedback-surveys/SKILL.md) | Create short customer surveys that people actually finish and that lead to useful changes. |

### Roblox systems & genres (25)

| Skill | What it does |
|---|---|
| [roblox-tower-defense-design](skills/roblox-tower-defense-design/SKILL.md) | Design a balanced tower defense game for your own Roblox Studio experience with paths, waves, towers, and economy. |
| [roblox-horror-game-design](skills/roblox-horror-game-design/SKILL.md) | Design a tense, fair horror experience in your own Roblox Studio game using lighting, sound, pacing, and monster AI. |
| [roblox-racing-game-design](skills/roblox-racing-game-design/SKILL.md) | Design arcade racing for your own Roblox Studio game with tracks, checkpoints, laps, and fair vehicle handling. |
| [roblox-fighting-game-design](skills/roblox-fighting-game-design/SKILL.md) | Design fair, readable fighting combat for your own Roblox Studio game with combos, blocking, and server validation. |
| [roblox-pet-system](skills/roblox-pet-system/SKILL.md) | Build a pet system for your own Roblox Studio game with hatching, equipping, following, and stat bonuses. |
| [roblox-trading-system-design](skills/roblox-trading-system-design/SKILL.md) | Design a safe player-to-player trading system for your own Roblox Studio game with confirmation and anti-scam flow. |
| [roblox-daily-rewards](skills/roblox-daily-rewards/SKILL.md) | Implement daily login rewards for your own Roblox Studio game with streaks, server time, and safe claiming. |
| [roblox-leaderboards](skills/roblox-leaderboards/SKILL.md) | Build in-game and global leaderboards for your own Roblox Studio game using OrderedDataStores safely. |
| [roblox-matchmaking](skills/roblox-matchmaking/SKILL.md) | Design matchmaking and lobby flow for your own Roblox Studio game, including parties and skill ranges. |
| [roblox-procedural-generation](skills/roblox-procedural-generation/SKILL.md) | Generate levels, maps, or loot procedurally in your own Roblox Studio game with seeds and validation. |
| [roblox-weather-system](skills/roblox-weather-system/SKILL.md) | Build a weather system for your own Roblox Studio game with rain, fog, storms, and gameplay effects. |
| [roblox-day-night-cycle](skills/roblox-day-night-cycle/SKILL.md) | Implement a day-night cycle for your own Roblox Studio game with sun, moon, lighting, and time-based events. |
| [roblox-vehicle-system](skills/roblox-vehicle-system/SKILL.md) | Build drivable vehicles for your own Roblox Studio game with seats, physics, spawning, and ownership checks. |
| [roblox-building-system](skills/roblox-building-system/SKILL.md) | Build a player building system for your own Roblox Studio game with placement, snapping, and save/load. |
| [roblox-crafting-system](skills/roblox-crafting-system/SKILL.md) | Design a crafting system for your own Roblox Studio game with recipes, stations, and inventory validation. |
| [roblox-farming-system](skills/roblox-farming-system/SKILL.md) | Build a farming system for your own Roblox Studio game with plots, growth stages, watering, and harvesting. |
| [roblox-fishing-system](skills/roblox-fishing-system/SKILL.md) | Build a fishing system for your own Roblox Studio game with casting, timing minigame, and loot tables. |
| [roblox-dialogue-system](skills/roblox-dialogue-system/SKILL.md) | Build an NPC dialogue system for your own Roblox Studio game with branching choices, quests, and localization hooks. |
| [roblox-cutscene-camera](skills/roblox-cutscene-camera/SKILL.md) | Create cutscene camera sequences for your own Roblox Studio game with tweens, skipping, and player control handoff. |
| [roblox-mobile-controls](skills/roblox-mobile-controls/SKILL.md) | Design mobile controls and UI for your own Roblox Studio game that work on small touchscreens. |
| [roblox-controller-support](skills/roblox-controller-support/SKILL.md) | Add gamepad/controller support to your own Roblox Studio game with focus navigation and sensible bindings. |
| [roblox-localization](skills/roblox-localization/SKILL.md) | Localize your own Roblox Studio game with translation tables, locale-aware UI, and testing. |
| [roblox-accessibility-settings](skills/roblox-accessibility-settings/SKILL.md) | Add accessibility settings to your own Roblox Studio game for vision, motion, audio, and input needs. |
| [roblox-group-management](skills/roblox-group-management/SKILL.md) | Manage a Roblox group/community for your own game with roles, permissions, and safe moderation practices. |
| [roblox-creator-store-assets](skills/roblox-creator-store-assets/SKILL.md) | Create, publish, and use Creator Store assets for your own Roblox Studio game safely and legally. |

### Game development beyond Roblox (25)

| Skill | What it does |
|---|---|
| [unity-game-basics](skills/unity-game-basics/SKILL.md) | Build a small, playable Unity game with clean scenes, prefabs, input, and a working build. |
| [unity-2d-platformer](skills/unity-2d-platformer/SKILL.md) | Create a responsive Unity 2D platformer with tight movement, tilemaps, enemies, and checkpoints. |
| [unity-ui-basics](skills/unity-ui-basics/SKILL.md) | Build readable, scalable Unity UI with Canvas, anchors, prefabs, and accessible controls. |
| [godot-game-basics](skills/godot-game-basics/SKILL.md) | Build a complete small game in Godot with scenes, nodes, signals, and exported builds. |
| [godot-2d-game](skills/godot-2d-game/SKILL.md) | Make a polished Godot 2D game with TileMapLayer levels, sprites, physics, and camera work. |
| [unreal-blueprint-basics](skills/unreal-blueprint-basics/SKILL.md) | Prototype Unreal Engine gameplay with Blueprints, components, events, and clean graph organisation. |
| [minecraft-mod-basics](skills/minecraft-mod-basics/SKILL.md) | Create a Minecraft mod for your own game or server with items, blocks, and recipes using a mod loader. |
| [minecraft-datapack-basics](skills/minecraft-datapack-basics/SKILL.md) | Build a Minecraft data pack with recipes, loot tables, advancements, and functions using JSON and commands. |
| [minecraft-world-building](skills/minecraft-world-building/SKILL.md) | Design and build Minecraft worlds, bases, and adventure maps with planning, palettes, and playtesting. |
| [game-design-document](skills/game-design-document/SKILL.md) | Write a concise game design document that a small team can actually build from. |
| [game-prototyping](skills/game-prototyping/SKILL.md) | Prototype game ideas fast to test fun before investing in art, content, or full systems. |
| [game-juice-polish](skills/game-juice-polish/SKILL.md) | Add game feel and polish through feedback, timing, particles, sound, and screen effects without hurting clarity. |
| [enemy-ai-design](skills/enemy-ai-design/SKILL.md) | Design readable, fair enemy AI with states, perception, and behaviours that create interesting decisions. |
| [boss-fight-design](skills/boss-fight-design/SKILL.md) | Design memorable boss fights with phases, telegraphs, arenas, and fair difficulty curves. |
| [puzzle-game-design](skills/puzzle-game-design/SKILL.md) | Design puzzle games with clear rules, escalating insight, and levels that teach through play. |
| [roguelike-design](skills/roguelike-design/SKILL.md) | Design roguelike and roguelite runs with procedural variety, meaningful choices, and meta-progression. |
| [idle-game-design](skills/idle-game-design/SKILL.md) | Design idle and incremental games with satisfying growth curves, prestige loops, and honest monetisation. |
| [multiplayer-game-design](skills/multiplayer-game-design/SKILL.md) | Design multiplayer games with clear roles, fair matchmaking, anti-griefing, and network-aware mechanics. |
| [game-economy-design](skills/game-economy-design/SKILL.md) | Design balanced game economies with sources, sinks, currencies, and progression pacing. |
| [game-tutorial-design](skills/game-tutorial-design/SKILL.md) | Design tutorials that teach through play with pacing, practice spaces, and minimal text. |
| [game-save-system](skills/game-save-system/SKILL.md) | Implement reliable game saves with versioning, corruption protection, and cloud-ready design. |
| [procedural-level-design](skills/procedural-level-design/SKILL.md) | Generate procedural levels that are always solvable, varied, and tuned with constraints and validation. |
| [shader-basics](skills/shader-basics/SKILL.md) | Write beginner shaders for colour, lighting, and effects in Unity, Godot, or GLSL with performance in mind. |
| [sprite-animation](skills/sprite-animation/SKILL.md) | Create expressive 2D sprite animation with timing, keyframes, and clean sprite sheet workflows. |
| [game-audio-implementation](skills/game-audio-implementation/SKILL.md) | Implement game audio with buses, spatialisation, adaptive music, and performance-safe playback. |

### Web, mobile, data & AI development (25)

| Skill | What it does |
|---|---|
| [react-basics](skills/react-basics/SKILL.md) | Build maintainable React interfaces with components, props, state, effects, and forms. |
| [nextjs-basics](skills/nextjs-basics/SKILL.md) | Build full-stack Next.js apps with the App Router, server components, data fetching, and route handlers. |
| [vue-basics](skills/vue-basics/SKILL.md) | Build Vue 3 applications with the Composition API, reactivity, components, and routing. |
| [tailwind-css-workflow](skills/tailwind-css-workflow/SKILL.md) | Style interfaces consistently with Tailwind utilities, design tokens, and responsive patterns. |
| [typescript-basics](skills/typescript-basics/SKILL.md) | Add practical TypeScript types to JavaScript projects without over-engineering the type system. |
| [nodejs-api-building](skills/nodejs-api-building/SKILL.md) | Design and build reliable Node.js HTTP APIs with validation, auth, logging, and tests. |
| [express-api-basics](skills/express-api-basics/SKILL.md) | Build Express APIs with routing, middleware, validation, and centralised error handling. |
| [postgresql-basics](skills/postgresql-basics/SKILL.md) | Model data and write safe, indexed queries in PostgreSQL with migrations and transactions. |
| [mongodb-basics](skills/mongodb-basics/SKILL.md) | Model documents, query, index, and aggregate data in MongoDB without common schema traps. |
| [firebase-basics](skills/firebase-basics/SKILL.md) | Build apps with Firebase Auth, Firestore, Storage, and security rules that protect user data. |
| [supabase-basics](skills/supabase-basics/SKILL.md) | Build apps on Supabase with Postgres, Auth, Row Level Security, Storage, and realtime. |
| [docker-basics](skills/docker-basics/SKILL.md) | Containerise applications with small, secure Dockerfiles and Docker Compose for local development. |
| [linux-server-basics](skills/linux-server-basics/SKILL.md) | Set up and operate a Linux server safely with users, SSH, firewall, services, and updates. |
| [rest-api-testing](skills/rest-api-testing/SKILL.md) | Test REST APIs systematically for status codes, schemas, auth, and edge cases. |
| [graphql-basics](skills/graphql-basics/SKILL.md) | Design GraphQL schemas, resolvers, and clients while avoiding N+1 queries and auth leaks. |
| [websocket-apps](skills/websocket-apps/SKILL.md) | Build realtime features with WebSockets covering auth, rooms, reconnection, and scaling. |
| [pwa-building](skills/pwa-building/SKILL.md) | Turn a web app into an installable, offline-capable Progressive Web App. |
| [flutter-app-basics](skills/flutter-app-basics/SKILL.md) | Build Flutter apps with widgets, state management, navigation, and API integration. |
| [react-native-basics](skills/react-native-basics/SKILL.md) | Build React Native apps with navigation, native components, and API data handling. |
| [kotlin-android-basics](skills/kotlin-android-basics/SKILL.md) | Build native Android apps in Kotlin with Jetpack Compose, ViewModels, and coroutines. |
| [data-analysis-python](skills/data-analysis-python/SKILL.md) | Analyse tabular data in Python with pandas, from cleaning and exploration to reproducible reports. |
| [data-visualization](skills/data-visualization/SKILL.md) | Choose and build clear, honest charts that answer a specific question for a specific audience. |
| [machine-learning-basics](skills/machine-learning-basics/SKILL.md) | Build and evaluate a first machine learning model with clean data splits and honest metrics. |
| [llm-app-building](skills/llm-app-building/SKILL.md) | Build reliable LLM-powered features with structured outputs, guardrails, and evaluation. |
| [rag-chatbot-basics](skills/rag-chatbot-basics/SKILL.md) | Build a retrieval-augmented chatbot that answers from your documents with citations. |

### Video, photo & audio production (25)

| Skill | What it does |
|---|---|
| [youtube-longform-strategy](skills/youtube-longform-strategy/SKILL.md) | Plan long-form YouTube videos around a clear promise, structured chapters, and honest packaging that earns sustained watch time. |
| [youtube-retention-editing](skills/youtube-retention-editing/SKILL.md) | Edit YouTube videos to hold attention with tight pacing, open loops, and visual variety while keeping the content honest and clear. |
| [tiktok-live-selling](skills/tiktok-live-selling/SKILL.md) | Run honest TikTok Shop livestreams that demonstrate products clearly, answer questions, and convert viewers without misleading claims or fake urgency. |
| [instagram-story-strategy](skills/instagram-story-strategy/SKILL.md) | Plan Instagram Stories that build daily trust and conversation with polls, behind-the-scenes moments, and honest calls to action. |
| [shorts-series-planning](skills/shorts-series-planning/SKILL.md) | Plan a repeatable short-form video series with a clear format, episode hooks, and a sustainable production batch workflow. |
| [video-b-roll-planning](skills/video-b-roll-planning/SKILL.md) | Plan and shoot B-roll that covers edits, proves claims, and makes videos feel complete instead of like a single talking shot. |
| [drone-video-basics](skills/drone-video-basics/SKILL.md) | Shoot safe, legal, and cinematic beginner drone video by checking local regulations, planning shots, and flying conservatively. |
| [product-video-demo](skills/product-video-demo/SKILL.md) | Create product demo videos that show real use, honest strengths and limits, and clear buying information. |
| [unboxing-video](skills/unboxing-video/SKILL.md) | Film unboxing videos that document packaging, contents, first impressions, and honest setup without hype or hidden sponsorship. |
| [tutorial-video-making](skills/tutorial-video-making/SKILL.md) | Make clear tutorial videos with a defined outcome, visible steps, common mistakes, and a recap viewers can follow along with. |
| [documentary-short-making](skills/documentary-short-making/SKILL.md) | Make a short documentary with a focused subject, ethical interviewing, verifiable facts, and a clear narrative arc in under 20 minutes. |
| [music-video-editing](skills/music-video-editing/SKILL.md) | Edit music videos that cut on the beat, match performance energy, and use only music and footage you have rights to publish. |
| [lyric-video-making](skills/lyric-video-making/SKILL.md) | Create lyric videos with accurate, readable, well-timed text and licensed music, styled to match the song without distracting from it. |
| [anime-edit-style](skills/anime-edit-style/SKILL.md) | Create anime-style edits using your own or licensed artwork and footage, with beat-synced cuts, effects, and respect for copyright. |
| [photo-product-styling](skills/photo-product-styling/SKILL.md) | Style product photos with clean backgrounds, honest colour, props that add context, and consistent sets for shops and social media. |
| [portrait-photography-basics](skills/portrait-photography-basics/SKILL.md) | Take flattering, natural portraits by managing light, background, posing direction, and consent, with simple gear. |
| [street-photography-basics](skills/street-photography-basics/SKILL.md) | Practise street photography ethically and legally, capturing candid public life with composition, timing, and respect for subjects. |
| [food-photography-basics](skills/food-photography-basics/SKILL.md) | Photograph food appetisingly and honestly with natural light, thoughtful styling, and angles that match the dish. |
| [photo-backup-workflow](skills/photo-backup-workflow/SKILL.md) | Back up photos with a simple 3-2-1 workflow, consistent naming, and verified restores so a lost device never means lost memories. |
| [lightroom-editing-basics](skills/lightroom-editing-basics/SKILL.md) | Edit photos in Lightroom with a repeatable workflow: cull, correct exposure and colour, local adjustments, and honest export settings. |
| [audiobook-recording](skills/audiobook-recording/SKILL.md) | Record clear, consistent audiobook narration with a treated space, steady performance, and chapter files that meet platform specs. |
| [podcast-interviewing](skills/podcast-interviewing/SKILL.md) | Prepare and conduct podcast interviews that draw out specific stories, respect guests, and produce clean, editable audio. |
| [music-mixing-vocals](skills/music-mixing-vocals/SKILL.md) | Mix vocals to sit clearly in a track with gain staging, EQ, compression, de-essing, and space effects that serve the song. |
| [sound-design-game](skills/sound-design-game/SKILL.md) | Design game sound effects and ambiences that give clear feedback, fit the art style, and are made from owned or licensed sources. |
| [voice-acting-basics](skills/voice-acting-basics/SKILL.md) | Build voice acting fundamentals: breath, articulation, character choices, home recording, and honest audition practice. |

### Design specialties (25)

| Skill | What it does |
|---|---|
| [figma-workflow](skills/figma-workflow/SKILL.md) | Organize Figma files, components, variables, and handoff so a team can find, reuse, and ship designs without chaos. |
| [figma-prototyping](skills/figma-prototyping/SKILL.md) | Build clickable Figma prototypes with clear flows, transitions, overlays, and testable interactions. |
| [wireframing-basics](skills/wireframing-basics/SKILL.md) | Create low-fidelity wireframes that settle layout, hierarchy, and content priority before visual design begins. |
| [user-research-basics](skills/user-research-basics/SKILL.md) | Plan lightweight user research with interviews, surveys, and synthesis that produces decisions instead of opinions. |
| [usability-testing](skills/usability-testing/SKILL.md) | Run moderated and unmoderated usability tests that reveal where real users succeed, hesitate, or fail. |
| [design-portfolio](skills/design-portfolio/SKILL.md) | Build a design portfolio with focused case studies that show process, decisions, and measurable outcomes. |
| [brand-guidelines-writing](skills/brand-guidelines-writing/SKILL.md) | Write practical brand guidelines covering logo, color, type, voice, and usage rules people will actually follow. |
| [mascot-design](skills/mascot-design/SKILL.md) | Design an original mascot character with a clear silhouette, expression set, and usable brand poses. |
| [sticker-design](skills/sticker-design/SKILL.md) | Design print-ready and chat-ready stickers with bold shapes, safe margins, and correct cut lines. |
| [tshirt-design](skills/tshirt-design/SKILL.md) | Create original T-shirt graphics sized, colored, and exported correctly for screen print, DTG, or vinyl. |
| [book-cover-design](skills/book-cover-design/SKILL.md) | Design a book cover that sells the genre at thumbnail size and prints correctly with spine and back cover. |
| [album-cover-design](skills/album-cover-design/SKILL.md) | Design square album artwork that reads at streaming thumbnail size and holds up in print. |
| [infographic-design](skills/infographic-design/SKILL.md) | Turn data into a clear infographic with honest charts, strong hierarchy, and readable labels. |
| [presentation-slide-design](skills/presentation-slide-design/SKILL.md) | Design presentation slides with one message per slide, readable type, and visuals that support the speaker. |
| [social-media-template-kit](skills/social-media-template-kit/SKILL.md) | Build a reusable social media template kit with consistent layouts for posts, stories, and covers. |
| [email-template-design](skills/email-template-design/SKILL.md) | Design responsive email templates that render across clients, load fast, and drive one clear action. |
| [app-icon-design](skills/app-icon-design/SKILL.md) | Design an app icon that is recognizable at tiny sizes and distinct in crowded home screens and stores. |
| [web-banner-ads-design](skills/web-banner-ads-design/SKILL.md) | Design web banner ads in standard sizes with a clear offer, readable type, and fast-loading files. |
| [menu-design-restaurant](skills/menu-design-restaurant/SKILL.md) | Design a restaurant menu that is easy to scan, guides profitable choices, and prints cleanly. |
| [signage-design](skills/signage-design/SKILL.md) | Design signs that people can read at distance, in motion, and in real lighting conditions. |
| [packaging-label-design](skills/packaging-label-design/SKILL.md) | Design product packaging and labels that stand out on shelf and meet print and legal requirements. |
| [illustration-character-sheet](skills/illustration-character-sheet/SKILL.md) | Create a character sheet with turnarounds, expressions, and notes that keep a character consistent. |
| [comic-panel-layout](skills/comic-panel-layout/SKILL.md) | Lay out comic pages with panel flow, pacing, and lettering space that guide the reader smoothly. |
| [manga-page-basics](skills/manga-page-basics/SKILL.md) | Create manga pages with right-to-left flow, screentones, inking, and print-ready page setup. |
| [color-palette-building](skills/color-palette-building/SKILL.md) | Build accessible, harmonious color palettes with defined roles for brand, web, print, and illustration. |

### Indonesian UMKM & local business (25)

| Skill | What it does |
|---|---|
| [warung-management-basics](skills/warung-management-basics/SKILL.md) | Run a small Indonesian warung or kiosk with simple stock, cash, pricing, and daily routines that keep margins visible. |
| [umkm-digital-marketing](skills/umkm-digital-marketing/SKILL.md) | Market an Indonesian UMKM honestly with WhatsApp, Google Maps, and social media content that converts local customers. |
| [umkm-pricing-costing](skills/umkm-pricing-costing/SKILL.md) | Calculate true cost (HPP), margin, and selling price for UMKM products so every sale actually makes money. |
| [food-stall-menu-pricing](skills/food-stall-menu-pricing/SKILL.md) | Price a warung makan or food stall menu by portion costing, food-cost percentage, and smart menu structure. |
| [coffee-shop-basics](skills/coffee-shop-basics/SKILL.md) | Start and run a small Indonesian coffee shop or kedai kopi with drink costing, bean sourcing, and repeat customers. |
| [laundry-business-basics](skills/laundry-business-basics/SKILL.md) | Run a kiloan or satuan laundry with per-kilo costing, clear service tiers, and systems that prevent lost clothes. |
| [barbershop-business-basics](skills/barbershop-business-basics/SKILL.md) | Run a barbershop or pangkas rambut with fair barber pay, hygiene standards, booking flow, and loyal regulars. |
| [phone-repair-shop-basics](skills/phone-repair-shop-basics/SKILL.md) | Run a phone repair counter with honest diagnosis, sparepart tiers, warranty terms, and customer data safety. |
| [wifi-reseller-business](skills/wifi-reseller-business/SKILL.md) | Build a neighbourhood WiFi reseller or RT/RW-net style service with honest packages, coverage planning, and support. |
| [ice-business-basics](skills/ice-business-basics/SKILL.md) | Run a crystal ice cube or es balok business with production costing, cold-chain discipline, and reseller pricing. |
| [frozen-food-selling](skills/frozen-food-selling/SKILL.md) | Sell frozen food from home or a small shop with freezer management, expiry control, and honest reseller pricing. |
| [reseller-dropship-honest](skills/reseller-dropship-honest/SKILL.md) | Sell as a reseller or dropshipper honestly with real product knowledge, clear margins, and no fake claims. |
| [shopee-selling-basics](skills/shopee-selling-basics/SKILL.md) | Sell on Shopee Indonesia with honest listings, fee-aware pricing, fast shipping, and healthy shop metrics. |
| [tokopedia-selling-basics](skills/tokopedia-selling-basics/SKILL.md) | Sell on Tokopedia with trustworthy listings, Power Merchant readiness, and pricing that survives fees and promos. |
| [tiktok-affiliate-honest](skills/tiktok-affiliate-honest/SKILL.md) | Earn TikTok affiliate commissions honestly by reviewing products you tested, disclosing links, and avoiding fake claims. |
| [whatsapp-broadcast-ethical](skills/whatsapp-broadcast-ethical/SKILL.md) | Send WhatsApp broadcasts that customers welcome, using opt-in lists, useful content, and respect for opt-outs. |
| [google-business-profile](skills/google-business-profile/SKILL.md) | Set up and maintain a Google Business Profile so local customers find your shop on Maps and Search with accurate info. |
| [customer-loyalty-program](skills/customer-loyalty-program/SKILL.md) | Design a simple loyalty program for UMKM - stamp cards, member prices, or points - that rewards repeat buyers profitably. |
| [stock-opname-basics](skills/stock-opname-basics/SKILL.md) | Count and reconcile physical stock against records to find shrinkage, expiry, and recording errors in a small business. |
| [cashier-pos-basics](skills/cashier-pos-basics/SKILL.md) | Set up cashier and POS routines for UMKM covering payments, shift closing, discounts, and loss prevention. |
| [invoice-receipt-making](skills/invoice-receipt-making/SKILL.md) | Create clear invoices, receipts, and quotations for UMKM that get paid faster and prevent payment disputes. |
| [business-license-indonesia-basics](skills/business-license-indonesia-basics/SKILL.md) | Understand Indonesian small-business licensing basics like NIB and OSS, with steps to verify current official requirements. |
| [halal-certification-basics](skills/halal-certification-basics/SKILL.md) | Understand halal certification in Indonesia through BPJPH and self-declare routes, with steps to verify official requirements. |
| [franchise-evaluation](skills/franchise-evaluation/SKILL.md) | Evaluate a franchise or kemitraan offer with unit economics, contract checks, and red flags before paying any fee. |
| [cooperative-business-basics](skills/cooperative-business-basics/SKILL.md) | Understand koperasi basics in Indonesia - member ownership, savings and loans, SHU, and governance - before joining or forming one. |

### Writing, languages, learning & career (25)

| Skill | What it does |
|---|---|
| [copywriting-headlines](skills/copywriting-headlines/SKILL.md) | Write clear, honest headlines and subheadlines for pages, ads, emails, and products that earn attention without clickbait. |
| [story-outline-writing](skills/story-outline-writing/SKILL.md) | Outline a story with a clear premise, character arcs, and scene-by-scene beats before drafting prose. |
| [novel-writing-basics](skills/novel-writing-basics/SKILL.md) | Plan and draft a novel sustainably with premise, structure, scene craft, and a realistic writing routine. |
| [poetry-writing-basics](skills/poetry-writing-basics/SKILL.md) | Write poems with concrete imagery, deliberate line breaks, sound, and revision toward compression and surprise. |
| [song-lyrics-writing](skills/song-lyrics-writing/SKILL.md) | Write singable lyrics with a strong hook, verse-chorus structure, concrete imagery, and rhythm matched to melody. |
| [comic-script-writing](skills/comic-script-writing/SKILL.md) | Write comic scripts with clear panel descriptions, economical dialogue, and page turns that pull readers forward. |
| [youtube-script-hooks](skills/youtube-script-hooks/SKILL.md) | Script YouTube videos with a strong opening hook, retention-aware structure, and a satisfying payoff. |
| [blog-seo-writing](skills/blog-seo-writing/SKILL.md) | Write blog posts that satisfy search intent, rank honestly, and genuinely help readers with clear structure. |
| [newsletter-writing](skills/newsletter-writing/SKILL.md) | Write newsletters readers open and finish, with a clear promise, scannable structure, and a consistent voice. |
| [academic-writing-basics](skills/academic-writing-basics/SKILL.md) | Write honest academic work with clear argument, proper citation, and structure that respects evidence and sources. |
| [essay-writing](skills/essay-writing/SKILL.md) | Write clear essays with a strong thesis, structured paragraphs, and a conclusion that earns its ending. |
| [speech-writing](skills/speech-writing/SKILL.md) | Write speeches that sound natural aloud, with a memorable opening, clear structure, and a closing call to action. |
| [japanese-learning-plan](skills/japanese-learning-plan/SKILL.md) | Build a practical Japanese study plan covering kana, kanji, grammar, listening, and speaking in balanced weekly routines. |
| [korean-learning-plan](skills/korean-learning-plan/SKILL.md) | Build a practical Korean study plan covering Hangul, grammar patterns, vocabulary, listening, and speaking practice. |
| [arabic-learning-plan](skills/arabic-learning-plan/SKILL.md) | Build a practical Arabic study plan covering the script, Modern Standard Arabic, dialect choices, and daily practice. |
| [mandarin-learning-plan](skills/mandarin-learning-plan/SKILL.md) | Build a practical Mandarin study plan covering pinyin, tones, characters, vocabulary, and conversation practice. |
| [math-study-plan](skills/math-study-plan/SKILL.md) | Build a math study plan based on diagnosing gaps, deliberate problem practice, and spaced review of weak topics. |
| [science-study-plan](skills/science-study-plan/SKILL.md) | Build a science study plan using concept maps, active recall, worked problems, and lab-style reasoning across subjects. |
| [exam-preparation](skills/exam-preparation/SKILL.md) | Prepare for exams with a realistic timetable, active recall, past papers, and calm routines for the final week. |
| [memory-techniques](skills/memory-techniques/SKILL.md) | Use proven memory techniques — spaced repetition, retrieval practice, mnemonics, and memory palaces — to remember more. |
| [speed-reading](skills/speed-reading/SKILL.md) | Read faster with better comprehension using purpose-setting, reduced subvocalisation, and structured previewing. |
| [public-speaking-practice](skills/public-speaking-practice/SKILL.md) | Practise public speaking with structured rehearsal, recording feedback, and techniques for nerves and delivery. |
| [freelance-proposal-writing](skills/freelance-proposal-writing/SKILL.md) | Write freelance proposals that show understanding of the client's problem, a clear plan, and credible proof. |
| [linkedin-profile-basics](skills/linkedin-profile-basics/SKILL.md) | Build a credible LinkedIn profile with a clear headline, evidence-based summary, and experience written for readers. |
| [remote-work-basics](skills/remote-work-basics/SKILL.md) | Set up effective remote work with clear communication habits, a functional workspace, and boundaries that protect focus. |

### Money, health, home & travel (25)

| Skill | What it does |
|---|---|
| [emergency-fund-planning](skills/emergency-fund-planning/SKILL.md) | Plan and build an emergency fund sized to essential monthly expenses, with a safe place to keep it and clear rules for using it. |
| [investing-basics-education](skills/investing-basics-education/SKILL.md) | Explain investing fundamentals, risk, diversification, and scam red flags in plain language without recommending specific products. |
| [stock-market-basics-education](skills/stock-market-basics-education/SKILL.md) | Teach how stock markets, shares, brokers, and orders work, and how to read basic company information without giving stock tips. |
| [mutual-fund-basics-indonesia](skills/mutual-fund-basics-indonesia/SKILL.md) | Explain Indonesian mutual funds (reksa dana), their types, risks, fees, and how to read a fund fact sheet before investing. |
| [gold-saving-basics](skills/gold-saving-basics/SKILL.md) | Explain physical and digital gold saving, buy-sell spreads, purity, storage, and safety checks for beginners in Indonesia. |
| [insurance-basics-education](skills/insurance-basics-education/SKILL.md) | Explain how insurance works, common policy types, key terms, and how to evaluate coverage and exclusions before buying. |
| [tax-basics-indonesia](skills/tax-basics-indonesia/SKILL.md) | Introduce Indonesian personal tax concepts, NPWP/NIK, annual SPT filing, and where to verify current rules with official DJP sources. |
| [bpjs-basics-guide](skills/bpjs-basics-guide/SKILL.md) | Explain BPJS Kesehatan and BPJS Ketenagakerjaan membership, classes, contributions, and referral flow using official sources. |
| [healthy-eating-basics](skills/healthy-eating-basics/SKILL.md) | Build balanced everyday meals with affordable Indonesian ingredients, portion guidance, and label-reading skills. |
| [home-workout-basics](skills/home-workout-basics/SKILL.md) | Design a safe beginner bodyweight workout routine at home with progression, form cues, and recovery guidance. |
| [running-training-basics](skills/running-training-basics/SKILL.md) | Build a beginner running plan with walk-run intervals, gradual mileage, footwear, and injury-prevention habits. |
| [sleep-hygiene-basics](skills/sleep-hygiene-basics/SKILL.md) | Improve sleep quality with consistent schedules, light, caffeine, screen, and bedroom-environment habits. |
| [stress-management-basics](skills/stress-management-basics/SKILL.md) | Practical everyday stress skills including breathing, workload triage, movement, sleep, and knowing when to seek support. |
| [first-aid-basics](skills/first-aid-basics/SKILL.md) | Safety-first first aid for bleeding, burns, choking, fainting, and sprains, with clear emergency escalation steps. |
| [home-cleaning-system](skills/home-cleaning-system/SKILL.md) | Build a realistic daily, weekly, and monthly home cleaning routine with supplies, zones, and decluttering steps. |
| [home-repair-basics](skills/home-repair-basics/SKILL.md) | Handle small home repairs safely, from leaks and hinges to wall patching, and know when to call a professional. |
| [gardening-basics](skills/gardening-basics/SKILL.md) | Start a productive home garden with site selection, soil preparation, watering, and simple pest management. |
| [hydroponics-basics](skills/hydroponics-basics/SKILL.md) | Set up a small hydroponic system for leafy greens with nutrient, pH, light, and hygiene fundamentals. |
| [pet-care-basics](skills/pet-care-basics/SKILL.md) | Cover everyday feeding, housing, exercise, grooming, vaccination, and vet-visit basics for common household pets. |
| [travel-planning-indonesia](skills/travel-planning-indonesia/SKILL.md) | Plan trips within Indonesia covering transport, islands, seasons, documents, budgets, and local etiquette. |
| [budget-travel-tips](skills/budget-travel-tips/SKILL.md) | Cut travel costs through timing, transport, lodging, food, and activity choices without sacrificing safety. |
| [motorcycle-maintenance-basics](skills/motorcycle-maintenance-basics/SKILL.md) | Maintain a motorcycle with routine oil, chain, tire, brake, and battery checks plus a service schedule. |
| [car-maintenance-basics](skills/car-maintenance-basics/SKILL.md) | Keep a car reliable with scheduled fluids, tires, brakes, battery, and inspection routines based on the owner's manual. |
| [home-electricity-safety](skills/home-electricity-safety/SKILL.md) | Prevent electrical hazards at home with load awareness, safe cords and outlets, breaker basics, and when to call an electrician. |
| [water-pump-troubleshooting](skills/water-pump-troubleshooting/SKILL.md) | Diagnose common household water-pump problems safely, from no water and low pressure to cycling and leaks. |

### Creator economy, community & productivity (25)

| Skill | What it does |
|---|---|
| [content-idea-system](skills/content-idea-system/SKILL.md) | Build a repeatable pipeline that captures, scores, and schedules content ideas so you never start from a blank page. |
| [creator-media-kit](skills/creator-media-kit/SKILL.md) | Create an honest one-page media kit that shows brands your audience, results, and rates without inflated numbers. |
| [brand-deal-negotiation](skills/brand-deal-negotiation/SKILL.md) | Negotiate sponsorship deals on scope, usage rights, exclusivity, and payment terms instead of arguing only about price. |
| [fan-art-community](skills/fan-art-community/SKILL.md) | Run a fan-art community that encourages original work, credits artists, and handles contests and reposts fairly. |
| [moderation-guidelines](skills/moderation-guidelines/SKILL.md) | Write moderation guidelines with clear rules, an escalation ladder, and an appeals path that moderators can apply consistently. |
| [community-event-planning](skills/community-event-planning/SKILL.md) | Plan community events (online or in person) with a clear goal, run-of-show, roles, and a follow-up that keeps momentum. |
| [discord-server-setup](skills/discord-server-setup/SKILL.md) | Set up a Discord server with a clear channel structure, roles, permissions, and onboarding that new members understand in minutes. |
| [telegram-group-management](skills/telegram-group-management/SKILL.md) | Manage a Telegram group with clear rules, anti-spam settings, pinned resources, and admin routines that keep discussion useful. |
| [facebook-group-moderation](skills/facebook-group-moderation/SKILL.md) | Moderate a Facebook group with membership questions, post approval settings, and admin routines that cut spam without killing discussion. |
| [online-course-creation](skills/online-course-creation/SKILL.md) | Design and launch an online course with a defined outcome, a tight curriculum, and lessons students actually finish. |
| [ebook-making](skills/ebook-making/SKILL.md) | Write, format, and publish an ebook with a clear promise, clean structure, and files that render well on every reader. |
| [digital-product-selling](skills/digital-product-selling/SKILL.md) | Sell a digital product with a clear offer, honest sales page, reliable delivery, and support that prevents refunds. |
| [notion-workspace-setup](skills/notion-workspace-setup/SKILL.md) | Set up a Notion workspace with a small set of databases, dashboards, and templates that stay fast and findable. |
| [obsidian-note-system](skills/obsidian-note-system/SKILL.md) | Build an Obsidian vault with simple folders, links, and daily notes that make ideas easy to capture and rediscover. |
| [task-management-system](skills/task-management-system/SKILL.md) | Run a task system with capture, prioritisation, and weekly review so commitments stop living in your head. |
| [calendar-planning](skills/calendar-planning/SKILL.md) | Plan your calendar with time blocking, buffers, and a weekly layout that protects priorities and energy. |
| [focus-deep-work](skills/focus-deep-work/SKILL.md) | Build deep-work sessions with environment design, single-tasking rules, and shutdown rituals that produce focused output. |
| [digital-minimalism](skills/digital-minimalism/SKILL.md) | Reduce digital clutter and compulsive use with an audit, intentional defaults, and replacement habits that stick. |
| [second-brain-system](skills/second-brain-system/SKILL.md) | Build a second brain that captures, organises, distils, and expresses ideas using a simple PARA-style structure. |
| [meeting-facilitation](skills/meeting-facilitation/SKILL.md) | Facilitate meetings with a clear purpose, agenda, time discipline, and decisions recorded with owners and dates. |
| [team-communication](skills/team-communication/SKILL.md) | Set team communication norms for channels, response times, updates, and escalation so information flows without constant pings. |
| [project-management-basics](skills/project-management-basics/SKILL.md) | Manage a project with a defined scope, milestones, owners, risks, and status rhythm from kickoff to closeout. |
| [kanban-workflow](skills/kanban-workflow/SKILL.md) | Run a Kanban board with WIP limits, clear column policies, and flow metrics that expose bottlenecks. |
| [personal-knowledge-management](skills/personal-knowledge-management/SKILL.md) | Practise personal knowledge management by capturing selectively, organising for retrieval, and turning notes into output. |
| [journaling-system](skills/journaling-system/SKILL.md) | Keep a journaling practice with daily prompts, weekly reviews, and privacy rules that make reflection sustainable. |

### Defensive security, privacy & tech support (25)

| Skill | What it does |
|---|---|
| [vpn-basics-guide](skills/vpn-basics-guide/SKILL.md) | Explain and set up a VPN for privacy on untrusted networks without overstating what it protects. |
| [antivirus-malware-cleanup](skills/antivirus-malware-cleanup/SKILL.md) | Safely remove suspected malware from a personal device and verify the system is clean afterwards. |
| [browser-security-settings](skills/browser-security-settings/SKILL.md) | Harden browser privacy and security settings while keeping everyday browsing usable. |
| [email-security-basics](skills/email-security-basics/SKILL.md) | Secure an email account and teach safer handling of attachments, links, and recovery options. |
| [social-account-recovery](skills/social-account-recovery/SKILL.md) | Recover access to your own social account through official channels only, then lock it down. |
| [identity-theft-prevention](skills/identity-theft-prevention/SKILL.md) | Reduce the risk of identity theft and respond quickly if personal data is exposed. |
| [child-online-safety](skills/child-online-safety/SKILL.md) | Set up age-appropriate device, app, and conversation habits that keep children safer online. |
| [smart-home-basics](skills/smart-home-basics/SKILL.md) | Plan and secure a small smart-home setup so convenience does not create new risks. |
| [cctv-home-setup](skills/cctv-home-setup/SKILL.md) | Plan, install, and secure a home camera system with sensible placement and privacy. |
| [router-configuration-basics](skills/router-configuration-basics/SKILL.md) | Configure a home router for strong Wi-Fi security, coverage, and easy maintenance. |
| [network-troubleshooting](skills/network-troubleshooting/SKILL.md) | Diagnose home or small-office network problems methodically from the wall socket outward. |
| [printer-troubleshooting](skills/printer-troubleshooting/SKILL.md) | Fix common home and office printer problems: offline errors, jams, streaks, and driver issues. |
| [windows-troubleshooting](skills/windows-troubleshooting/SKILL.md) | Diagnose and fix common Windows problems safely, with backups before risky changes. |
| [android-troubleshooting](skills/android-troubleshooting/SKILL.md) | Fix common Android problems: battery drain, storage, app crashes, and connectivity. |
| [iphone-basics-guide](skills/iphone-basics-guide/SKILL.md) | Set up and teach essential iPhone features, privacy settings, and account security. |
| [data-recovery-basics](skills/data-recovery-basics/SKILL.md) | Recover deleted or inaccessible files safely and know when to stop and seek professional help. |
| [cloud-storage-organization](skills/cloud-storage-organization/SKILL.md) | Organize cloud files with a simple folder system, sharing rules, and backup awareness. |
| [password-hygiene-audit](skills/password-hygiene-audit/SKILL.md) | Audit passwords across accounts and migrate to a password manager with two-factor authentication. |
| [scam-message-spotting](skills/scam-message-spotting/SKILL.md) | Recognize and respond to scam texts, emails, and social messages without engaging the sender. |
| [online-privacy-for-creators](skills/online-privacy-for-creators/SKILL.md) | Protect a creator's identity, location, and accounts while staying publicly visible. |
| [ai-safety-basics](skills/ai-safety-basics/SKILL.md) | Use AI chatbots and generators safely: protect private data, verify outputs, and respect others. |
| [deepfake-spotting](skills/deepfake-spotting/SKILL.md) | Spot likely AI-generated or manipulated media and verify before sharing or acting. |
| [copyright-basics-creators](skills/copyright-basics-creators/SKILL.md) | Understand copyright fundamentals for publishing music, video, images, and writing online. |
| [creative-commons-guide](skills/creative-commons-guide/SKILL.md) | Choose and correctly use Creative Commons licenses for sharing and reusing creative work. |
| [open-source-licensing-basics](skills/open-source-licensing-basics/SKILL.md) | Understand common open-source licenses and comply when using or releasing code. |

### Game development specialties (50)

| Skill | What it does |
|---|---|
| [autobattler-unit-synergies](skills/autobattler-unit-synergies/SKILL.md) | Design auto-battler units, traits, tiers, and shop odds that create draft tension. |
| [battle-pass-progression-design](skills/battle-pass-progression-design/SKILL.md) | Design a battle pass with fair pacing, free track value, and no pay-to-win pressure. |
| [bullet-hell-pattern-design](skills/bullet-hell-pattern-design/SKILL.md) | Design readable bullet patterns, hitboxes, and difficulty for bullet hell shooters. |
| [city-builder-zoning-simulation](skills/city-builder-zoning-simulation/SKILL.md) | Design zoning, services, traffic, and budgets for a city-building simulation. |
| [combat-impact-feedback](skills/combat-impact-feedback/SKILL.md) | Design hitstop, screenshake, knockback, and sound so combat impacts feel powerful and readable. |
| [deckbuilder-card-synergy](skills/deckbuilder-card-synergy/SKILL.md) | Design card pools, archetypes, and draft choices for a roguelike deckbuilder. |
| [dialogue-choice-consequence-tracking](skills/dialogue-choice-consequence-tracking/SKILL.md) | Track dialogue choices and world flags so conversations remember what the player did. |
| [enemy-behavior-state-machines](skills/enemy-behavior-state-machines/SKILL.md) | Implement enemy AI as clear state machines: patrol, alert, chase, attack, flee, and recover. |
| [farming-sim-season-systems](skills/farming-sim-season-systems/SKILL.md) | Design crops, seasons, animals, and festivals for a cozy farming simulation. |
| [fighting-game-frame-data](skills/fighting-game-frame-data/SKILL.md) | Use startup, active, recovery, and advantage frames to design and balance fighting game moves. |
| [fps-weapon-feel-tuning](skills/fps-weapon-feel-tuning/SKILL.md) | Tune FPS weapon handling: recoil, spread, ADS, time-to-kill, and feedback. |
| [gacha-pity-system-ethics](skills/gacha-pity-system-ethics/SKILL.md) | Design gacha rates, pity, and banners transparently and ethically. |
| [game-3d-lod-optimization](skills/game-3d-lod-optimization/SKILL.md) | Optimize 3D game scenes with LODs, instancing, occlusion, and texture budgets. |
| [game-accessibility-remapping](skills/game-accessibility-remapping/SKILL.md) | Implement full control remapping, difficulty assists, and accessibility options in games. |
| [game-audio-adaptive-music](skills/game-audio-adaptive-music/SKILL.md) | Compose and implement adaptive music that reacts to gameplay intensity and state. |
| [game-jam-48h-workflow](skills/game-jam-48h-workflow/SKILL.md) | Plan and ship a game jam entry in 48 hours: scope, roles, and submission discipline. |
| [game-localization-pipeline](skills/game-localization-pipeline/SKILL.md) | Prepare a game for localization: string extraction, context, fonts, and QA in each language. |
| [godot-signals-architecture](skills/godot-signals-architecture/SKILL.md) | Architect Godot games with signals, groups, and autoloads without spaghetti dependencies. |
| [godot-tilemap-autotiling](skills/godot-tilemap-autotiling/SKILL.md) | Build Godot TileMap/TileMapLayer levels with terrain autotiling, collision, and navigation. |
| [horror-game-tension-pacing](skills/horror-game-tension-pacing/SKILL.md) | Pace scares, safety, resources, and enemy encounters in a horror game. |
| [idle-incremental-prestige-math](skills/idle-incremental-prestige-math/SKILL.md) | Balance idle game production, costs, and prestige resets with sound exponential math. |
| [liveops-event-calendar-design](skills/liveops-event-calendar-design/SKILL.md) | Plan live events, seasons, and content cadence that retain players without burnout. |
| [loot-table-rarity-design](skills/loot-table-rarity-design/SKILL.md) | Design loot tables, rarity tiers, and drop rates that make rewards exciting and fair. |
| [match-three-board-systems](skills/match-three-board-systems/SKILL.md) | Design match-3 boards, cascades, special tiles, and level goals. |
| [metroidvania-ability-gating](skills/metroidvania-ability-gating/SKILL.md) | Structure exploration around ability unlocks that open new routes in a connected world. |
| [npc-schedule-simulation](skills/npc-schedule-simulation/SKILL.md) | Give NPCs daily schedules, needs, and reactions so towns feel alive. |
| [physics-puzzle-mechanics](skills/physics-puzzle-mechanics/SKILL.md) | Build physics puzzles around stacking, momentum, fluids, or destruction that solve reliably. |
| [pixel-art-tileset-workflow](skills/pixel-art-tileset-workflow/SKILL.md) | Create pixel art tilesets with autotile variants, palettes, and clean in-game readability. |
| [platformer-movement-tuning](skills/platformer-movement-tuning/SKILL.md) | Tune run, jump, fall, and landing so a 2D or 3D platformer character feels responsive and precise. |
| [playtest-telemetry-analysis](skills/playtest-telemetry-analysis/SKILL.md) | Instrument playtests with telemetry and turn player behavior into design decisions. |
| [procedural-dungeon-room-graphs](skills/procedural-dungeon-room-graphs/SKILL.md) | Generate dungeons from room graphs with locks, loops, and guaranteed solvability. |
| [procedural-quest-generation](skills/procedural-quest-generation/SKILL.md) | Generate quests from templates, world state, and NPC needs without repetitive fetch filler. |
| [racing-game-handling-model](skills/racing-game-handling-model/SKILL.md) | Design arcade and simcade car handling: grip, drift, braking, and assists. |
| [rhythm-game-chart-design](skills/rhythm-game-chart-design/SKILL.md) | Chart notes to music with difficulty curves, patterns, and readability for rhythm games. |
| [roblox-profile-service-data](skills/roblox-profile-service-data/SKILL.md) | Use session-locked profile data patterns on Roblox to prevent duplication and data loss. |
| [roblox-remote-event-validation](skills/roblox-remote-event-validation/SKILL.md) | Validate Roblox RemoteEvent and RemoteFunction calls on the server against abuse. |
| [roguelite-meta-progression](skills/roguelite-meta-progression/SKILL.md) | Design between-run unlocks for roguelites that reward failure without trivializing early runs. |
| [rpg-stat-growth-curves](skills/rpg-stat-growth-curves/SKILL.md) | Design level, stat, and experience curves that keep RPG progression satisfying from level 1 to cap. |
| [rpg-status-effects-design](skills/rpg-status-effects-design/SKILL.md) | Design poison, stun, buff, and debuff systems with clear rules for stacking, duration, and cleansing. |
| [rts-unit-command-ai](skills/rts-unit-command-ai/SKILL.md) | Design RTS unit selection, formations, pathfinding, and attack-move behavior. |
| [skill-tree-build-diversity](skills/skill-tree-build-diversity/SKILL.md) | Design skill trees where multiple builds are viable and choices are hard to undo lightly. |
| [stealth-detection-systems](skills/stealth-detection-systems/SKILL.md) | Design vision cones, hearing, suspicion meters, and alert states for stealth gameplay. |
| [survival-crafting-loops](skills/survival-crafting-loops/SKILL.md) | Design gather, craft, build, and survive loops where every resource has a purpose. |
| [tower-defense-pathing-systems](skills/tower-defense-pathing-systems/SKILL.md) | Design fixed, branching, and player-built enemy paths for tower defense games. |
| [unity-addressables-asset-loading](skills/unity-addressables-asset-loading/SKILL.md) | Use Unity Addressables for downloadable content, memory control, and build size management. |
| [unity-animation-state-machines](skills/unity-animation-state-machines/SKILL.md) | Build Unity Animator state machines, blend trees, and layers that stay manageable. |
| [unity-dots-ecs-architecture](skills/unity-dots-ecs-architecture/SKILL.md) | Apply Unity DOTS/ECS where entity counts demand it: jobs, Burst, and data-oriented design. |
| [unreal-gas-ability-system](skills/unreal-gas-ability-system/SKILL.md) | Implement Unreal Gameplay Ability System: abilities, effects, attributes, and tags. |
| [unreal-niagara-vfx-systems](skills/unreal-niagara-vfx-systems/SKILL.md) | Create Unreal Niagara particle systems with emitters, modules, and performance budgets. |
| [visual-novel-branching-structure](skills/visual-novel-branching-structure/SKILL.md) | Structure visual novel routes, flags, and endings so choices matter without explosion of content. |

### Video & content specialties (50)

| Skill | What it does |
|---|---|
| [asmr-whisper-audio-safety](skills/asmr-whisper-audio-safety/SKILL.md) | Record ASMR whisper and trigger audio at safe, comfortable levels without harsh peaks. |
| [challenge-video-safety-design](skills/challenge-video-safety-design/SKILL.md) | Design challenge videos with risk assessment, consent, and stop rules before filming. |
| [claymation-short-production](skills/claymation-short-production/SKILL.md) | Produce a short claymation with armatures, replacement parts, and shot discipline. |
| [cold-open-first-ten-seconds](skills/cold-open-first-ten-seconds/SKILL.md) | Script a cold open that establishes stakes, subject, and payoff in the first ten seconds. |
| [collab-video-split-roles](skills/collab-video-split-roles/SKILL.md) | Plan collaboration videos with clear role split, ownership, and promotion responsibilities. |
| [cooking-video-overhead-rig](skills/cooking-video-overhead-rig/SKILL.md) | Set up overhead cooking shots safely with clear hands, ingredients, and steam management. |
| [creator-audio-room-treatment](skills/creator-audio-room-treatment/SKILL.md) | Reduce echo in a creator recording room with placement and soft materials before buying expensive gear. |
| [creator-duo-series-planning](skills/creator-duo-series-planning/SKILL.md) | Plan a recurring creator duo series with repeatable format and sustainable production roles. |
| [daily-vlog-privacy-boundaries](skills/daily-vlog-privacy-boundaries/SKILL.md) | Set privacy boundaries for daily vlogging family, home, routines, and location safety. |
| [documentary-interview-questions](skills/documentary-interview-questions/SKILL.md) | Write documentary interview questions that elicit specific stories rather than yes/no answers. |
| [drawing-process-timelapse](skills/drawing-process-timelapse/SKILL.md) | Capture drawing timelapses with stable framing, consistent light, and satisfying reveal. |
| [end-screen-card-strategy](skills/end-screen-card-strategy/SKILL.md) | Choose YouTube end screens and cards that match viewer intent at that moment in video. |
| [explainer-whiteboard-animation](skills/explainer-whiteboard-animation/SKILL.md) | Create whiteboard explainer animation where drawing reveals match narration beats. |
| [faceless-history-narration](skills/faceless-history-narration/SKILL.md) | Write faceless history narration videos with sourced facts, maps, and archival visuals used lawfully. |
| [faceless-quiz-video-format](skills/faceless-quiz-video-format/SKILL.md) | Design faceless quiz videos with readable questions, fair timers, and satisfying answer reveals. |
| [insert-shot-coverage](skills/insert-shot-coverage/SKILL.md) | Plan insert shots and cutaways that cover edits and clarify process details. |
| [jump-cut-pacing-rhythm](skills/jump-cut-pacing-rhythm/SKILL.md) | Edit jump cuts for pace and clarity while preserving natural speech rhythm and continuity. |
| [lavalier-mic-placement](skills/lavalier-mic-placement/SKILL.md) | Place and hide lavalier microphones to avoid clothing rustle, muffling, and cable noise. |
| [listicle-video-structure](skills/listicle-video-structure/SKILL.md) | Structure list videos so ranking logic, pacing, and payoff build toward the final item. |
| [live-qa-moderation-flow](skills/live-qa-moderation-flow/SKILL.md) | Run live Q&A streams with question intake, moderation, and pacing that protects host and audience. |
| [machinima-game-filmmaking](skills/machinima-game-filmmaking/SKILL.md) | Make machinima films inside games using camera tools, staging, and respect for game rules and rights. |
| [multicam-podcast-editing](skills/multicam-podcast-editing/SKILL.md) | Edit multi-camera podcast video with clean speaker switching, reaction shots, and synced audio. |
| [oral-history-video-archive](skills/oral-history-video-archive/SKILL.md) | Record and archive oral-history videos with consent, metadata, and preservation copies. |
| [pattern-interrupt-editing](skills/pattern-interrupt-editing/SKILL.md) | Use pattern interrupts — visual, audio, or structural changes — to renew attention without chaotic editing. |
| [phone-vlogging-stabilization](skills/phone-vlogging-stabilization/SKILL.md) | Shoot steadier phone vlogs using grip, movement, and settings before relying on post stabilisation. |
| [pinned-comment-strategy](skills/pinned-comment-strategy/SKILL.md) | Write pinned comments that add resources, corrections, discussion prompts, or next steps. |
| [podcast-clips-selection](skills/podcast-clips-selection/SKILL.md) | Select podcast clips that stand alone, represent episode fairly, and invite full listening. |
| [premiere-live-chat-hosting](skills/premiere-live-chat-hosting/SKILL.md) | Host a YouTube Premiere with live chat presence, countdown, and post-premiere follow-up. |
| [product-review-comparison-format](skills/product-review-comparison-format/SKILL.md) | Structure product comparison reviews with fair criteria, identical tests, and clear winner by use case. |
| [reaction-video-commentary-rights](skills/reaction-video-commentary-rights/SKILL.md) | Make reaction videos centred on transformative commentary while respecting copyright and platform policy. |
| [reels-cover-grid-design](skills/reels-cover-grid-design/SKILL.md) | Design Instagram Reels covers that read individually and form a coherent profile grid. |
| [retention-graph-diagnosis](skills/retention-graph-diagnosis/SKILL.md) | Interpret audience retention graphs to locate confusing, slow, or misleading sections in a video. |
| [screen-recording-tutorial-cleanup](skills/screen-recording-tutorial-cleanup/SKILL.md) | Clean screen recordings into readable tutorials with zoom, cursor emphasis, and removed waiting time. |
| [shorts-to-longform-funnel](skills/shorts-to-longform-funnel/SKILL.md) | Design Shorts that honestly lead interested viewers to a related long-form video. |
| [speedpaint-video-editing](skills/speedpaint-video-editing/SKILL.md) | Edit speedpaint videos that show process decisions, not just accelerated strokes. |
| [stop-motion-paper-cutout](skills/stop-motion-paper-cutout/SKILL.md) | Produce paper cutout stop-motion with registration, lighting consistency, and manageable frame rate. |
| [stream-highlights-editing](skills/stream-highlights-editing/SKILL.md) | Edit stream highlights into a coherent video rather than random loud moments. |
| [tech-review-benchmark-video](skills/tech-review-benchmark-video/SKILL.md) | Present tech benchmarks in video with reproducible method, context, and readable charts. |
| [three-point-lighting-small-room](skills/three-point-lighting-small-room/SKILL.md) | Set up key, fill, and background lighting in a small creator room on a modest budget. |
| [thumbnail-ab-test-reading](skills/thumbnail-ab-test-reading/SKILL.md) | Run and interpret thumbnail A/B tests without overreacting to small samples or confounded changes. |
| [tiktok-duet-stitch-format](skills/tiktok-duet-stitch-format/SKILL.md) | Design TikTok duets and stitches that add original commentary, demonstration, or correction instead of merely reposting another clip. |
| [title-packaging-workshop](skills/title-packaging-workshop/SKILL.md) | Workshop video titles paired with thumbnails so together they promise one clear, honest payoff. |
| [travel-vlog-day-structure](skills/travel-vlog-day-structure/SKILL.md) | Structure a travel vlog day with goal, movement, discovery, setback, and reflective close. |
| [twitch-channel-points-rewards](skills/twitch-channel-points-rewards/SKILL.md) | Design Twitch Channel Points rewards that are fun, affordable, and safe to fulfil live. |
| [twitch-raid-hosting-etiquette](skills/twitch-raid-hosting-etiquette/SKILL.md) | Plan Twitch raids and hosting handoffs that genuinely support the receiving streamer and community. |
| [vertical-safe-framing](skills/vertical-safe-framing/SKILL.md) | Frame vertical video so subjects, text, and action survive platform UI overlays on TikTok, Reels, and Shorts. |
| [video-chapter-timestamps](skills/video-chapter-timestamps/SKILL.md) | Create accurate YouTube chapters and timestamps that help viewers navigate long videos. |
| [video-seo-description-writing](skills/video-seo-description-writing/SKILL.md) | Write video descriptions that help search, viewers, and accessibility without keyword stuffing. |
| [youtube-community-post-polls](skills/youtube-community-post-polls/SKILL.md) | Write YouTube Community tab polls and posts that gather useful audience input and support upcoming videos. |
| [youtube-shorts-loop-design](skills/youtube-shorts-loop-design/SKILL.md) | Design YouTube Shorts whose ending connects cleanly to the opening for satisfying replays without deceptive looping. |

### Design specialties II (50)

| Skill | What it does |
|---|---|
| [3d-product-visualization](skills/3d-product-visualization/SKILL.md) | Model, light, and render products for marketing before physical samples exist, with believable materials. |
| [annual-report-visual-design](skills/annual-report-visual-design/SKILL.md) | Turn financial and impact data into a credible, readable annual report for stakeholders. |
| [architectural-photography-workflow](skills/architectural-photography-workflow/SKILL.md) | Photograph buildings and interiors with corrected verticals, balanced light, and honest spatial storytelling. |
| [book-interior-typesetting](skills/book-interior-typesetting/SKILL.md) | Typeset book interiors with readable type, chapter systems, and print-ready page architecture. |
| [chart-selection-data-viz](skills/chart-selection-data-viz/SKILL.md) | Choose the right chart type for comparison, trend, distribution, and part-to-whole questions. |
| [checkout-flow-ux-design](skills/checkout-flow-ux-design/SKILL.md) | Reduce checkout abandonment with transparent costs, guest options, and forgiving payment steps. |
| [color-vision-safe-palettes](skills/color-vision-safe-palettes/SKILL.md) | Choose palettes that stay distinguishable for color-blind users in charts, maps, and status systems. |
| [dark-mode-color-systems](skills/dark-mode-color-systems/SKILL.md) | Build dark themes with elevation, contrast, and image treatment instead of simply inverting colors. |
| [design-handoff-to-developers](skills/design-handoff-to-developers/SKILL.md) | Package designs for engineering with specs, states, assets, and edge cases that prevent guesswork. |
| [design-token-architecture](skills/design-token-architecture/SKILL.md) | Structure color, spacing, and type tokens in primitive, semantic, and component layers for multi-theme products. |
| [diagram-explainer-design](skills/diagram-explainer-design/SKILL.md) | Turn processes and systems into clear diagrams with flow, grouping, and annotation that teach quickly. |
| [editorial-grid-systems](skills/editorial-grid-systems/SKILL.md) | Design column grids, baselines, and image ratios for magazines, reports, and long-form web articles. |
| [editorial-illustration-briefing](skills/editorial-illustration-briefing/SKILL.md) | Brief illustrators for articles and covers with concept, constraints, and review stages that prevent rework. |
| [embroidery-design-prep](skills/embroidery-design-prep/SKILL.md) | Prepare artwork for embroidery digitizing with stitch-friendly shapes, thread colors, and size limits. |
| [enamel-pin-design](skills/enamel-pin-design/SKILL.md) | Design manufacturable enamel pins with metal lines, color limits, and backing-card presentation. |
| [environmental-wayfinding-design](skills/environmental-wayfinding-design/SKILL.md) | Plan signs, maps, and spatial cues so people navigate a building or campus without asking for help. |
| [exhibition-booth-design](skills/exhibition-booth-design/SKILL.md) | Design trade-show booths with sight lines, demo flow, and graphics readable across a hall. |
| [figma-variables-theming](skills/figma-variables-theming/SKILL.md) | Use Figma variables and modes to theme components across brands, modes, and breakpoints. |
| [focus-state-accessibility-design](skills/focus-state-accessibility-design/SKILL.md) | Design visible, consistent keyboard focus indicators for every interactive element in a product. |
| [form-ux-design](skills/form-ux-design/SKILL.md) | Design forms people finish: field order, labels, errors, and recovery that respect effort and privacy. |
| [hand-lettering-design](skills/hand-lettering-design/SKILL.md) | Draw custom lettering for logos, posters, and merchandise with structure, rhythm, and clean vector finish. |
| [isometric-illustration-design](skills/isometric-illustration-design/SKILL.md) | Build isometric scenes with consistent angles, grids, and lighting for tech, maps, and explainers. |
| [large-format-print-preflight](skills/large-format-print-preflight/SKILL.md) | Prepare banners, billboards, and exhibition graphics at correct scale, resolution, and viewing distance. |
| [logo-construction-grids](skills/logo-construction-grids/SKILL.md) | Refine a logo mark with geometric construction, optical corrections, and clear-space rules. |
| [lottie-animation-workflow](skills/lottie-animation-workflow/SKILL.md) | Create lightweight vector animations for apps and web with performance budgets and fallbacks. |
| [macro-photography-workflow](skills/macro-photography-workflow/SKILL.md) | Capture small subjects with focus stacking, controlled light, and stability for product or nature detail. |
| [magazine-layout-production](skills/magazine-layout-production/SKILL.md) | Produce magazine issues with templates, flatplans, and ad-editorial separation that meet print deadlines. |
| [map-cartography-design](skills/map-cartography-design/SKILL.md) | Design readable maps with hierarchy, symbols, and labels for print, web, and wayfinding use. |
| [microinteraction-design](skills/microinteraction-design/SKILL.md) | Design small feedback animations for taps, toggles, and confirmations that clarify cause and effect. |
| [onboarding-ux-patterns](skills/onboarding-ux-patterns/SKILL.md) | Design first-run experiences that get users to first value fast, with skippable, resumable guidance. |
| [packaging-dieline-engineering](skills/packaging-dieline-engineering/SKILL.md) | Turn a box or pouch concept into a correct dieline with folds, glue areas, bleed, and safe zones. |
| [photo-restoration-workflow](skills/photo-restoration-workflow/SKILL.md) | Restore damaged family or archival photos with scanning, repair, and honest before-after documentation. |
| [pictogram-system-design](skills/pictogram-system-design/SKILL.md) | Create a coherent pictogram set for facilities, transport, or instructions that reads across languages. |
| [pitch-deck-visual-storytelling](skills/pitch-deck-visual-storytelling/SKILL.md) | Design investor or sales decks where each slide makes one claim supported by one visual proof. |
| [print-finishing-foil-emboss](skills/print-finishing-foil-emboss/SKILL.md) | Specify foil stamping, embossing, and spot UV so premium print effects land exactly where intended. |
| [procreate-brush-customization](skills/procreate-brush-customization/SKILL.md) | Build custom Procreate brushes for inking, texture, and painting that match a personal illustration style. |
| [rebrand-transition-planning](skills/rebrand-transition-planning/SKILL.md) | Roll out a new identity across assets, signage, and templates without chaos or wasted stock. |
| [reduced-motion-design](skills/reduced-motion-design/SKILL.md) | Adapt animation for users who prefer reduced motion while keeping orientation and meaning intact. |
| [repeat-pattern-design](skills/repeat-pattern-design/SKILL.md) | Create seamless repeat patterns for fabric, wallpaper, and packaging with balanced motifs and colorways. |
| [responsive-image-art-direction](skills/responsive-image-art-direction/SKILL.md) | Crop and serve images per breakpoint so subjects stay framed and pages stay fast on every screen. |
| [risograph-print-design](skills/risograph-print-design/SKILL.md) | Prepare artwork for risograph printing with spot inks, overprint blends, and intentional misregistration. |
| [screen-printing-artwork-prep](skills/screen-printing-artwork-prep/SKILL.md) | Separate artwork into spot-color screens with halftones, trapping, and underbase for apparel printing. |
| [shelf-impact-packaging-tests](skills/shelf-impact-packaging-tests/SKILL.md) | Test whether a pack gets noticed, understood, and chosen among real competitors on a shelf. |
| [social-carousel-design](skills/social-carousel-design/SKILL.md) | Design swipeable carousel posts with a hook cover, one idea per slide, and a closing call to action. |
| [svg-optimization-workflow](skills/svg-optimization-workflow/SKILL.md) | Clean, compress, and systematize SVG icons and illustrations for crisp, fast web delivery. |
| [title-sequence-design](skills/title-sequence-design/SKILL.md) | Design opening titles for film, series, or video channels that set tone and credit people legibly. |
| [typography-pairing-systems](skills/typography-pairing-systems/SKILL.md) | Build a display, text, and UI type pairing with scales, weights, and usage rules that survive real content. |
| [variable-font-workflow](skills/variable-font-workflow/SKILL.md) | Use variable font axes for responsive type, animation, and performance without shipping a dozen static files. |
| [vehicle-wrap-design](skills/vehicle-wrap-design/SKILL.md) | Design wraps and livery that read at speed, respect body panels, and install without distortion. |
| [visual-identity-audit](skills/visual-identity-audit/SKILL.md) | Audit every touchpoint of a brand to find inconsistency, drift, and the assets worth keeping. |

### UMKM & business specialties (50)

| Skill | What it does |
|---|---|
| [ac-service-technician-business](skills/ac-service-technician-business/SKILL.md) | Build an AC service business with diagnostics, transparent pricing, safety, and maintenance contracts. |
| [b2b-sales-umkm](skills/b2b-sales-umkm/SKILL.md) | Sell products/services to offices, cafes, schools, and resellers with proposals, samples, and payment terms. |
| [baby-kids-products-shop](skills/baby-kids-products-shop/SKILL.md) | Run a baby/kids shop with size-age guidance, safety checks, expiry control, and parent-friendly service. |
| [bakery-home-business](skills/bakery-home-business/SKILL.md) | Plan a home bakery menu, production schedule, costing, preorders, and safe delivery. |
| [bakso-mie-stall-operations](skills/bakso-mie-stall-operations/SKILL.md) | Operate a bakso/mie stall with broth consistency, noodle timing, topping stock, and peak service flow. |
| [bengkel-motor-service-operations](skills/bengkel-motor-service-operations/SKILL.md) | Run a bengkel motor with job cards, transparent parts pricing, mechanic workflow, and service reminders. |
| [boarding-house-kos-management](skills/boarding-house-kos-management/SKILL.md) | Manage kos rooms with tenant screening, rent records, maintenance, rules, and fair deposits. |
| [break-even-analysis-umkm](skills/break-even-analysis-umkm/SKILL.md) | Calculate break-even sales for a small business and test price, rent, and volume scenarios. |
| [bundling-cross-sell-strategy](skills/bundling-cross-sell-strategy/SKILL.md) | Design bundles and add-ons that raise basket value honestly without forcing unwanted items. |
| [cashflow-umkm-forecasting](skills/cashflow-umkm-forecasting/SKILL.md) | Forecast small-business cashflow weekly with receivables, payables, seasonality, and reserve rules. |
| [catering-rumahan-operations](skills/catering-rumahan-operations/SKILL.md) | Run home catering and nasi box orders with portion math, production timing, packing, and delivery control. |
| [cleaning-service-home-business](skills/cleaning-service-home-business/SKILL.md) | Run a home/office cleaning service with checklists, chemical safety, team scheduling, and quality inspection. |
| [clothing-retail-store-operations](skills/clothing-retail-store-operations/SKILL.md) | Run a small clothing store with size curves, fitting-room flow, markdown rules, and stock counts. |
| [cloud-kitchen-basics](skills/cloud-kitchen-basics/SKILL.md) | Set up a delivery-only kitchen with menu engineering, platform operations, and packaging that travels well. |
| [cold-chain-frozen-logistics](skills/cold-chain-frozen-logistics/SKILL.md) | Handle frozen goods storage and delivery with temperature discipline, packaging, and thaw prevention. |
| [cosmetics-skincare-shop-honest](skills/cosmetics-skincare-shop-honest/SKILL.md) | Sell beauty products with expiry control, shade guidance, patch-test advice, and no medical claims. |
| [customer-experience-journey-umkm](skills/customer-experience-journey-umkm/SKILL.md) | Map and improve the customer journey from discovery to repeat purchase for a small local business. |
| [daycare-penitipan-anak-basics](skills/daycare-penitipan-anak-basics/SKILL.md) | Plan a small daycare with safety, ratios, routines, parent communication, and licensing awareness. |
| [event-decoration-service](skills/event-decoration-service/SKILL.md) | Provide party/event decoration with theme packages, rental inventory, setup timing, and damage deposits. |
| [flash-sale-promo-planning](skills/flash-sale-promo-planning/SKILL.md) | Plan flash sales and payday promos with stock, margin guardrails, and honest discount communication. |
| [google-ads-local-business](skills/google-ads-local-business/SKILL.md) | Use Google Search and Maps ads for local services with keywords, call tracking, and landing page basics. |
| [gorengan-snack-stall](skills/gorengan-snack-stall/SKILL.md) | Run a fried-snack stall with batter consistency, oil management, freshness rotation, and honest pricing. |
| [hiring-first-employee-umkm](skills/hiring-first-employee-umkm/SKILL.md) | Hire a first employee with role clarity, fair pay, trial period, training, and simple written agreement. |
| [hpp-food-cost-control](skills/hpp-food-cost-control/SKILL.md) | Control food HPP with yield tests, waste logs, portion standards, and supplier price tracking. |
| [juice-drink-stall-operations](skills/juice-drink-stall-operations/SKILL.md) | Operate a juice, es teh, and coffee stall with recipe ratios, ice control, cup costing, and speed. |
| [lazada-selling-basics](skills/lazada-selling-basics/SKILL.md) | Sell on Lazada with store setup, listing quality, campaign participation, and fulfilment discipline. |
| [local-partnership-marketing](skills/local-partnership-marketing/SKILL.md) | Grow through partnerships with nearby businesses, communities, schools, and offices on fair win-win terms. |
| [marketplace-ads-optimization](skills/marketplace-ads-optimization/SKILL.md) | Optimise Shopee/Tokopedia-style marketplace ads with keyword bids, ROAS targets, and listing fixes first. |
| [meta-ads-umkm-basics](skills/meta-ads-umkm-basics/SKILL.md) | Run Facebook/Instagram ads for small businesses with objective choice, creative testing, and WhatsApp leads. |
| [minimarket-shelf-planogram](skills/minimarket-shelf-planogram/SKILL.md) | Arrange small retail shelves by category, eye level, and margin so customers find items and stock rotates. |
| [pet-shop-operations](skills/pet-shop-operations/SKILL.md) | Operate a pet shop with feed rotation, animal welfare, grooming bookings, and responsible advice. |
| [photocopy-print-shop-operations](skills/photocopy-print-shop-operations/SKILL.md) | Run a print/photocopy shop with job tickets, file handling, pricing by spec, and machine maintenance. |
| [pirt-food-permit-guide](skills/pirt-food-permit-guide/SKILL.md) | Understand PIRT home-food licensing steps, label requirements, and hygiene basics for packaged food UMKM. |
| [piutang-credit-sales-management](skills/piutang-credit-sales-management/SKILL.md) | Manage customer credit (bon/piutang) with limits, terms, reminders, and collection that preserves relationships. |
| [plant-nursery-selling](skills/plant-nursery-selling/SKILL.md) | Sell plants with care cards, acclimatisation, packaging for shipping, and honest size/condition photos. |
| [plumbing-handyman-service-business](skills/plumbing-handyman-service-business/SKILL.md) | Run a handyman/plumbing service with call-out fees, estimates, parts sourcing, and workmanship warranty. |
| [product-launch-umkm](skills/product-launch-umkm/SKILL.md) | Launch a new product with teaser, tester feedback, launch stock, and post-launch review for small brands. |
| [rental-equipment-business](skills/rental-equipment-business/SKILL.md) | Rent tents, chairs, sound, and party equipment with booking deposits, delivery logistics, and maintenance. |
| [reseller-agent-network](skills/reseller-agent-network/SKILL.md) | Build a reseller/agent network with pricing tiers, training, stock rules, and honest income expectations. |
| [salon-kecantikan-operations](skills/salon-kecantikan-operations/SKILL.md) | Operate a salon with appointment flow, hygiene, service menus, product use, and stylist commission fairness. |
| [sembako-grocery-store-operations](skills/sembako-grocery-store-operations/SKILL.md) | Run a neighbourhood sembako shop with staple stock, price updates, credit records, and supplier rhythm. |
| [shopee-live-selling](skills/shopee-live-selling/SKILL.md) | Host Shopee Live sessions with product sequencing, vouchers, stock control, and honest demonstrations. |
| [sop-umkm-operations](skills/sop-umkm-operations/SKILL.md) | Write simple standard operating procedures for opening, serving, closing, and handling complaints in small businesses. |
| [supplier-sourcing-indonesia](skills/supplier-sourcing-indonesia/SKILL.md) | Find and evaluate Indonesian suppliers/distributors with samples, MOQ, terms, and backup options. |
| [tailor-sewing-service-business](skills/tailor-sewing-service-business/SKILL.md) | Run a tailor service with measurements, fitting schedule, fabric handling, pricing, and deadline control. |
| [thrift-clothing-selling-honest](skills/thrift-clothing-selling-honest/SKILL.md) | Sell preloved clothing with grading, cleaning, defect disclosure, measurements, and fair pricing. |
| [tiktok-ads-umkm-basics](skills/tiktok-ads-umkm-basics/SKILL.md) | Run TikTok ads and Spark Ads with native creative, product links, and measured testing for small sellers. |
| [tutoring-bimbel-business](skills/tutoring-bimbel-business/SKILL.md) | Run a tutoring centre with placement, curriculum plans, parent reports, and tutor quality control. |
| [warteg-operations-advanced](skills/warteg-operations-advanced/SKILL.md) | Improve a warteg with display rotation, portion consistency, peak-hour flow, and daily cash control. |
| [wedding-organizer-small](skills/wedding-organizer-small/SKILL.md) | Plan small weddings with vendor coordination, rundown, budget tracking, and calm day-of execution. |

### Coding & software specialties (50)

| Skill | What it does |
|---|---|
| [angular-enterprise-apps](skills/angular-enterprise-apps/SKILL.md) | Build maintainable Angular applications with standalone components, signals, and lazy-loaded features. |
| [apache-spark-data-processing](skills/apache-spark-data-processing/SKILL.md) | Process big data with Spark: partitioning, shuffles, joins, and memory tuning. |
| [ci-cd-pipeline-design](skills/ci-cd-pipeline-design/SKILL.md) | Design CI/CD pipelines with fast feedback, caching, quality gates, and safe promotion. |
| [csharp-aspnet-core-apis](skills/csharp-aspnet-core-apis/SKILL.md) | Build ASP.NET Core APIs with minimal APIs or controllers, DI, validation, and OpenAPI. |
| [database-migrations-safely](skills/database-migrations-safely/SKILL.md) | Run database migrations safely with expand-contract, backfills, and rollback planning. |
| [dotnet-entity-framework-core](skills/dotnet-entity-framework-core/SKILL.md) | Use EF Core efficiently: query shaping, tracking control, migrations, and concurrency handling. |
| [electron-desktop-apps](skills/electron-desktop-apps/SKILL.md) | Build secure Electron desktop apps with context isolation, IPC design, and auto-updates. |
| [end-to-end-testing-playwright](skills/end-to-end-testing-playwright/SKILL.md) | Build reliable Playwright end-to-end tests with locators, fixtures, and trace debugging. |
| [etl-pipeline-data-engineering](skills/etl-pipeline-data-engineering/SKILL.md) | Build ETL pipelines with idempotent loads, data quality checks, and lineage. |
| [event-driven-architecture](skills/event-driven-architecture/SKILL.md) | Design event-driven systems with clear event contracts, outbox pattern, and eventual consistency. |
| [flutter-state-riverpod](skills/flutter-state-riverpod/SKILL.md) | Structure Flutter apps with Riverpod providers, code generation, and clean async state. |
| [go-concurrency-patterns](skills/go-concurrency-patterns/SKILL.md) | Write safe Go concurrency with goroutines, channels, context cancellation, and race detection. |
| [go-microservices-grpc](skills/go-microservices-grpc/SKILL.md) | Build Go gRPC services with protobuf contracts, deadlines, interceptors, and graceful shutdown. |
| [graphql-schema-federation](skills/graphql-schema-federation/SKILL.md) | Federate GraphQL schemas across services with entities, keys, and composition checks. |
| [grpc-service-design](skills/grpc-service-design/SKILL.md) | Design gRPC services with clean protobuf APIs, streaming choices, and error semantics. |
| [java-jvm-performance-tuning](skills/java-jvm-performance-tuning/SKILL.md) | Diagnose JVM performance with GC logs, heap dumps, thread dumps, and profiling before tuning flags. |
| [java-spring-boot-apis](skills/java-spring-boot-apis/SKILL.md) | Build Spring Boot REST APIs with layered design, validation, security, and test slices. |
| [kubernetes-deployment-patterns](skills/kubernetes-deployment-patterns/SKILL.md) | Deploy to Kubernetes with resource limits, probes, rollouts, and safe configuration management. |
| [llm-rag-evaluation](skills/llm-rag-evaluation/SKILL.md) | Evaluate retrieval-augmented generation with golden datasets, retrieval metrics, and answer grading. |
| [load-testing-k6](skills/load-testing-k6/SKILL.md) | Load test with k6: realistic scenarios, thresholds, and bottleneck analysis. |
| [message-queues-rabbitmq-kafka](skills/message-queues-rabbitmq-kafka/SKILL.md) | Choose and operate RabbitMQ or Kafka with delivery semantics, retries, and dead-letter handling. |
| [microservices-observability](skills/microservices-observability/SKILL.md) | Add observability to microservices: structured logs, metrics, traces, and useful alerts. |
| [ml-model-deployment-serving](skills/ml-model-deployment-serving/SKILL.md) | Deploy ML models with versioned artifacts, shadow testing, monitoring, and rollback. |
| [mysql-schema-and-indexing](skills/mysql-schema-and-indexing/SKILL.md) | Design MySQL schemas and indexes for InnoDB, covering keys, and safe online changes. |
| [nginx-reverse-proxy-tuning](skills/nginx-reverse-proxy-tuning/SKILL.md) | Configure Nginx as a reverse proxy with TLS, caching, rate limiting, and upstream health. |
| [open-source-maintainer-workflow](skills/open-source-maintainer-workflow/SKILL.md) | Maintain an open-source project: triage, releases, contributor experience, and sustainable pace. |
| [php-laravel-production](skills/php-laravel-production/SKILL.md) | Ship Laravel applications with clean architecture, queues, caching, and safe deployments. |
| [php-wordpress-plugin-development](skills/php-wordpress-plugin-development/SKILL.md) | Develop WordPress plugins with hooks, settings APIs, nonces, and clean uninstall behavior. |
| [postgresql-query-optimization](skills/postgresql-query-optimization/SKILL.md) | Optimize PostgreSQL queries with EXPLAIN ANALYZE, indexes, and statistics awareness. |
| [python-asyncio-concurrency](skills/python-asyncio-concurrency/SKILL.md) | Design and debug Python asyncio programs with tasks, queues, timeouts, and structured cancellation. |
| [python-fastapi-production-apis](skills/python-fastapi-production-apis/SKILL.md) | Build production FastAPI services with typed schemas, dependency injection, auth boundaries, and observability. |
| [python-packaging-and-publishing](skills/python-packaging-and-publishing/SKILL.md) | Package a Python library with pyproject.toml, versioning, wheels, and a safe PyPI release process. |
| [python-static-typing-mypy](skills/python-static-typing-mypy/SKILL.md) | Add strict, useful type hints to a Python codebase and enforce them with mypy in CI. |
| [react-server-components-patterns](skills/react-server-components-patterns/SKILL.md) | Use React Server Components well: data fetching on the server, small client islands, and streaming. |
| [react-state-management-architecture](skills/react-state-management-architecture/SKILL.md) | Decide where React state belongs: local, URL, server cache, or global store, and keep it normalized. |
| [redis-caching-patterns](skills/redis-caching-patterns/SKILL.md) | Apply Redis caching patterns: cache-aside, TTL strategy, stampede protection, and eviction policy. |
| [rest-api-versioning-strategy](skills/rest-api-versioning-strategy/SKILL.md) | Version REST APIs with backward-compatible changes, deprecation policy, and contract tests. |
| [rust-axum-web-services](skills/rust-axum-web-services/SKILL.md) | Build Rust web services with Axum, Tokio, typed extractors, and structured error handling. |
| [rust-ownership-borrowing](skills/rust-ownership-borrowing/SKILL.md) | Master Rust ownership, borrowing, lifetimes, and smart pointers to write safe, fast code. |
| [sql-window-functions-analytics](skills/sql-window-functions-analytics/SKILL.md) | Use SQL window functions for rankings, running totals, and cohort analysis without self-joins. |
| [sveltekit-fullstack-apps](skills/sveltekit-fullstack-apps/SKILL.md) | Build full-stack SvelteKit apps with load functions, form actions, and progressive enhancement. |
| [swift-swiftui-ios-apps](skills/swift-swiftui-ios-apps/SKILL.md) | Build iOS apps with SwiftUI, structured concurrency, and a testable architecture. |
| [tauri-desktop-apps](skills/tauri-desktop-apps/SKILL.md) | Build lightweight Tauri desktop apps with a Rust backend, secure commands, and small bundles. |
| [terraform-infrastructure-as-code](skills/terraform-infrastructure-as-code/SKILL.md) | Manage infrastructure with Terraform modules, remote state, and reviewed plans. |
| [typescript-generics-advanced](skills/typescript-generics-advanced/SKILL.md) | Write expressive TypeScript generics, conditional types, and mapped types without over-engineering. |
| [typescript-monorepo-setup](skills/typescript-monorepo-setup/SKILL.md) | Set up a TypeScript monorepo with workspaces, shared config, and fast incremental builds. |
| [unit-testing-mocking-strategies](skills/unit-testing-mocking-strategies/SKILL.md) | Write unit tests with fakes, mocks, and seams that verify behavior without brittle coupling. |
| [vue-composition-api-patterns](skills/vue-composition-api-patterns/SKILL.md) | Structure Vue 3 apps with the Composition API, composables, and typed props and emits. |
| [web-performance-core-vitals](skills/web-performance-core-vitals/SKILL.md) | Improve Core Web Vitals: LCP, CLS, and INP through asset, rendering, and interaction work. |
| [websocket-scaling-realtime](skills/websocket-scaling-realtime/SKILL.md) | Scale WebSocket systems with pub/sub fan-out, heartbeats, and backpressure handling. |

### AI use-cases & prompting (50)

| Skill | What it does |
|---|---|
| [ai-accessibility-assistive-workflows](skills/ai-accessibility-assistive-workflows/SKILL.md) | Use AI to make content and work more accessible: captions, alt text, summaries, and reading support. |
| [ai-agent-task-delegation](skills/ai-agent-task-delegation/SKILL.md) | Delegate tasks to AI agents with briefs, boundaries, and verification like a careful manager. |
| [ai-agent-workflow-design](skills/ai-agent-workflow-design/SKILL.md) | Design AI agent workflows with clear steps, tools, checkpoints, and stop conditions. |
| [ai-bias-checking-output](skills/ai-bias-checking-output/SKILL.md) | Detect and reduce biased, stereotyped, or exclusionary content in AI output. |
| [ai-ethics-disclosure-creators](skills/ai-ethics-disclosure-creators/SKILL.md) | Disclose AI involvement honestly to audiences, clients, and platforms as rules require. |
| [ai-fact-checking-workflow](skills/ai-fact-checking-workflow/SKILL.md) | Verify AI claims systematically with primary sources before publishing or acting on them. |
| [ai-for-accountants-bookkeeping-help](skills/ai-for-accountants-bookkeeping-help/SKILL.md) | Use AI to categorise, summarise, and draft explanations while numbers come from source records. |
| [ai-for-creators-ideation](skills/ai-for-creators-ideation/SKILL.md) | Use AI to generate and filter content ideas against your niche, audience, and production capacity. |
| [ai-for-customer-service-replies](skills/ai-for-customer-service-replies/SKILL.md) | Use AI to draft consistent, empathetic customer replies that a human reviews before sending. |
| [ai-for-designers-moodboards](skills/ai-for-designers-moodboards/SKILL.md) | Use AI image and text tools to explore visual directions before committing to final design work. |
| [ai-for-electricians-job-planning](skills/ai-for-electricians-job-planning/SKILL.md) | Use AI to plan materials, checklists, and documentation for electrical jobs within code and licensing rules. |
| [ai-for-event-organizers](skills/ai-for-event-organizers/SKILL.md) | Use AI to plan run sheets, vendor briefs, and attendee communications for events. |
| [ai-for-farmers-crop-planning](skills/ai-for-farmers-crop-planning/SKILL.md) | Use AI to organise planting calendars, input lists, and records, checked against local agricultural advice. |
| [ai-for-health-workers-education](skills/ai-for-health-workers-education/SKILL.md) | Use AI only for health education materials and study, never as a substitute for clinical judgement. |
| [ai-for-hr-recruiters-screening](skills/ai-for-hr-recruiters-screening/SKILL.md) | Use AI to structure job descriptions and screening fairly, with humans making hiring decisions. |
| [ai-for-journalists-verification](skills/ai-for-journalists-verification/SKILL.md) | Use AI to assist verification, transcription, and background research while protecting sources. |
| [ai-for-legal-admin-education](skills/ai-for-legal-admin-education/SKILL.md) | Use AI to understand legal documents and prepare questions, not as a substitute for a lawyer. |
| [ai-for-mechanics-diagnosis-notes](skills/ai-for-mechanics-diagnosis-notes/SKILL.md) | Use AI to organise symptoms, test results, and job notes while diagnosis stays with the mechanic. |
| [ai-for-office-admin](skills/ai-for-office-admin/SKILL.md) | Use AI to draft letters, summarise documents, and organise routine office administration safely. |
| [ai-for-online-sellers-listings](skills/ai-for-online-sellers-listings/SKILL.md) | Use AI to write honest product listings, variants, and FAQ answers that match the real product. |
| [ai-for-programmers-documentation](skills/ai-for-programmers-documentation/SKILL.md) | Use AI to draft READMEs, docstrings, and changelogs grounded in the actual codebase. |
| [ai-for-programmers-pairing](skills/ai-for-programmers-pairing/SKILL.md) | Use AI as a pair programmer for planning, scaffolding, and explaining code you still own. |
| [ai-for-real-estate-agents](skills/ai-for-real-estate-agents/SKILL.md) | Use AI to draft listings and follow-ups that describe properties accurately and fairly. |
| [ai-for-researchers-literature](skills/ai-for-researchers-literature/SKILL.md) | Use AI to map a literature field and organise reading, with strict citation verification. |
| [ai-for-restaurant-owners](skills/ai-for-restaurant-owners/SKILL.md) | Use AI for menus, promotions, and staff materials grounded in your real costs and recipes. |
| [ai-for-students-research](skills/ai-for-students-research/SKILL.md) | Use AI to plan research, compare sources, and build understanding without fabricating citations. |
| [ai-for-teachers-assessment](skills/ai-for-teachers-assessment/SKILL.md) | Use AI to draft quizzes, rubrics, and feedback comments while keeping grading fair and verifiable. |
| [ai-for-teachers-lesson-plans](skills/ai-for-teachers-lesson-plans/SKILL.md) | Use AI to draft differentiated lesson plans aligned to curriculum goals, timing, and classroom constraints. |
| [ai-for-translators-workflow](skills/ai-for-translators-workflow/SKILL.md) | Use AI drafts inside a professional translation workflow with terminology control and revision. |
| [ai-for-writers-outlining](skills/ai-for-writers-outlining/SKILL.md) | Use AI as an outlining partner for stories and nonfiction without surrendering voice or structure. |
| [ai-for-writers-revision](skills/ai-for-writers-revision/SKILL.md) | Use AI for targeted revision passes: clarity, pacing, dialogue, and consistency checks. |
| [ai-meeting-summarization-workflow](skills/ai-meeting-summarization-workflow/SKILL.md) | Turn meeting recordings and notes into accurate summaries, decisions, and action items. |
| [ai-music-generation-workflow](skills/ai-music-generation-workflow/SKILL.md) | Create AI-assisted music with clear rights, editing, and disclosure for your projects. |
| [ai-output-evaluation-rubric](skills/ai-output-evaluation-rubric/SKILL.md) | Score AI output against a rubric for accuracy, relevance, tone, and completeness before use. |
| [ai-photo-restoration-ethics](skills/ai-photo-restoration-ethics/SKILL.md) | Restore and enhance your own or family photos with AI while preserving historical truth. |
| [ai-podcast-production-assist](skills/ai-podcast-production-assist/SKILL.md) | Use AI to assist podcast planning, cleanup, show notes, and clips while keeping the human voice central. |
| [ai-presentation-drafting-workflow](skills/ai-presentation-drafting-workflow/SKILL.md) | Draft presentations with AI for structure and speaker notes, then design and verify yourself. |
| [ai-privacy-data-handling](skills/ai-privacy-data-handling/SKILL.md) | Decide what data may enter AI tools and protect personal, client, and business information. |
| [ai-spreadsheet-formula-help](skills/ai-spreadsheet-formula-help/SKILL.md) | Use AI to write, explain, and debug spreadsheet formulas safely on copies of your data. |
| [ai-translation-localization-checks](skills/ai-translation-localization-checks/SKILL.md) | Check AI translations for cultural fit, units, dates, and tone before publishing locally. |
| [ai-video-script-to-storyboard](skills/ai-video-script-to-storyboard/SKILL.md) | Turn a script into a storyboard and shot list with AI assistance before filming or animating. |
| [ai-voice-cloning-consent-ethics](skills/ai-voice-cloning-consent-ethics/SKILL.md) | Understand consent, disclosure, and safe uses before any voice cloning or synthetic speech. |
| [local-ai-model-selection](skills/local-ai-model-selection/SKILL.md) | Choose local AI models by task, language, size, and licence instead of hype. |
| [local-offline-ai-setup](skills/local-offline-ai-setup/SKILL.md) | Run AI models locally for privacy, offline access, and predictable costs. |
| [prompt-library-management](skills/prompt-library-management/SKILL.md) | Build and maintain a personal or team prompt library that stays useful and safe. |
| [prompt-pattern-constraints-checklists](skills/prompt-pattern-constraints-checklists/SKILL.md) | Use explicit constraints and checklists in prompts to prevent common AI failure modes. |
| [prompt-pattern-few-shot-examples](skills/prompt-pattern-few-shot-examples/SKILL.md) | Teach AI your exact style or classification scheme with a few well-chosen examples. |
| [prompt-pattern-iterative-refinement](skills/prompt-pattern-iterative-refinement/SKILL.md) | Improve AI output through directed rounds of feedback instead of one giant prompt. |
| [prompt-pattern-reasoning-scaffolds](skills/prompt-pattern-reasoning-scaffolds/SKILL.md) | Prompt AI to plan, compare options, and check itself before answering complex questions. |
| [prompt-pattern-role-task-format](skills/prompt-pattern-role-task-format/SKILL.md) | Structure prompts with role, task, context, constraints, and output format for reliable results. |

### Education, languages & career specialties (50)

| Skill | What it does |
|---|---|
| [accounting-school-study](skills/accounting-school-study/SKILL.md) | Study school accounting: journals, ledgers, and financial statements. |
| [algebra-word-problems](skills/algebra-word-problems/SKILL.md) | Turn word problems into equations and interpret solutions in context. |
| [anbk-literacy-numeracy-prep](skills/anbk-literacy-numeracy-prep/SKILL.md) | Prepare for ANBK literacy, numeracy, and survey components through reading and reasoning. |
| [biology-cell-diagram-study](skills/biology-cell-diagram-study/SKILL.md) | Learn cell structures and functions through labelled diagrams and active recall. |
| [bisindo-sign-language-basics](skills/bisindo-sign-language-basics/SKILL.md) | Learn BISINDO basics respectfully with Deaf-community-aware practice. |
| [career-change-planning](skills/career-change-planning/SKILL.md) | Plan a career change with skills audit, experiments, and financial runway. |
| [chemistry-equation-balancing](skills/chemistry-equation-balancing/SKILL.md) | Balance chemical equations and connect coefficients to mole ratios confidently. |
| [citation-apa-style](skills/citation-apa-style/SKILL.md) | Cite sources in APA style: in-text citations and reference lists. |
| [civics-ppkn-study](skills/civics-ppkn-study/SKILL.md) | Study Indonesian civics (PPKn) concepts, institutions, and constitutional values. |
| [classroom-management-basics](skills/classroom-management-basics/SKILL.md) | Manage a classroom with routines, relationships, and calm corrections. |
| [conflict-resolution-workplace](skills/conflict-resolution-workplace/SKILL.md) | Resolve workplace disagreements with listening, interests, and agreements. |
| [cpns-skd-study-plan](skills/cpns-skd-study-plan/SKILL.md) | Prepare ethically for CPNS SKD: TWK, TIU, and TKP sections. |
| [data-entry-accuracy-skills](skills/data-entry-accuracy-skills/SKILL.md) | Build fast, accurate data entry skills for admin and operations roles. |
| [debate-argumentation](skills/debate-argumentation/SKILL.md) | Build debate cases with claims, evidence, rebuttal, and clear structure. |
| [delegation-skills-workplace](skills/delegation-skills-workplace/SKILL.md) | Delegate tasks with clear outcomes, authority, and follow-up. |
| [economics-graph-study](skills/economics-graph-study/SKILL.md) | Interpret and draw economics graphs such as supply, demand, and elasticity. |
| [english-pronunciation-practice](skills/english-pronunciation-practice/SKILL.md) | Improve English pronunciation: sounds, stress, rhythm, and intonation. |
| [feedback-giving-workplace](skills/feedback-giving-workplace/SKILL.md) | Give constructive feedback that is specific, timely, and actionable. |
| [first-time-manager-leadership](skills/first-time-manager-leadership/SKILL.md) | Lead a team for the first time: priorities, one-on-ones, and trust. |
| [freelance-translator-career](skills/freelance-translator-career/SKILL.md) | Start freelance translation with language pairs, specialisation, and quality checks. |
| [freelance-video-editor-niche](skills/freelance-video-editor-niche/SKILL.md) | Build a freelance video editing niche with packages and client workflow. |
| [french-learning-plan](skills/french-learning-plan/SKILL.md) | Learn French pronunciation, grammar, and conversation in a structured plan. |
| [geography-map-reading](skills/geography-map-reading/SKILL.md) | Read maps using scale, grid references, contours, and symbols accurately. |
| [geometry-proof-practice](skills/geometry-proof-practice/SKILL.md) | Write clear geometry proofs using theorems, diagrams, and logical steps. |
| [german-learning-plan](skills/german-learning-plan/SKILL.md) | Learn German cases, word order, and everyday communication step by step. |
| [history-source-analysis](skills/history-source-analysis/SKILL.md) | Analyse historical sources for origin, purpose, bias, and corroboration. |
| [ielts-speaking-practice](skills/ielts-speaking-practice/SKILL.md) | Practise IELTS speaking parts 1-3 with fluency, range, and recorded feedback. |
| [impromptu-speaking-drills](skills/impromptu-speaking-drills/SKILL.md) | Speak confidently without preparation using structure drills and timed practice. |
| [informatics-computational-thinking](skills/informatics-computational-thinking/SKILL.md) | Build school informatics skills: decomposition, patterns, abstraction, and algorithms. |
| [lesson-plan-design](skills/lesson-plan-design/SKILL.md) | Design lesson plans with objectives, activities, and assessment aligned. |
| [literature-review-basics](skills/literature-review-basics/SKILL.md) | Write a literature review that synthesises studies instead of listing them. |
| [mentoring-junior-colleagues](skills/mentoring-junior-colleagues/SKILL.md) | Mentor juniors with goals, questions, and gradual independence. |
| [news-writing-journalism-basics](skills/news-writing-journalism-basics/SKILL.md) | Write news with the inverted pyramid, verification, and neutral language. |
| [online-tutoring-setup](skills/online-tutoring-setup/SKILL.md) | Set up online tutoring: tools, pricing, scheduling, and session quality. |
| [physics-problem-solving](skills/physics-problem-solving/SKILL.md) | Solve school physics problems systematically with diagrams, units, and sanity checks. |
| [pppk-teacher-exam-prep](skills/pppk-teacher-exam-prep/SKILL.md) | Prepare for PPPK teacher selection: pedagogy, subject mastery, and professionalism. |
| [qualitative-interview-research](skills/qualitative-interview-research/SKILL.md) | Conduct qualitative interviews with guides, ethics, and thematic analysis. |
| [research-question-design](skills/research-question-design/SKILL.md) | Formulate focused, answerable research questions for school or university work. |
| [school-report-writing](skills/school-report-writing/SKILL.md) | Write clear school reports (laporan) with structure, data, and conclusions. |
| [short-story-writing-workshop](skills/short-story-writing-workshop/SKILL.md) | Craft short stories with a focused arc, scenes, and revision passes. |
| [snbt-utbk-prep](skills/snbt-utbk-prep/SKILL.md) | Prepare legitimately for Indonesia's SNBT-UTBK with diagnostics and timed practice. |
| [social-media-manager-career](skills/social-media-manager-career/SKILL.md) | Build a social media manager career: strategy, content, and reporting. |
| [sociology-study-basics](skills/sociology-study-basics/SKILL.md) | Study sociology concepts: norms, institutions, stratification, and research. |
| [spanish-learning-plan](skills/spanish-learning-plan/SKILL.md) | Learn Spanish with core grammar, listening, and speaking from week one. |
| [statistics-school-study](skills/statistics-school-study/SKILL.md) | Study mean, median, mode, spread, and charts for school statistics. |
| [technical-writing-basics](skills/technical-writing-basics/SKILL.md) | Write manuals, guides, and documentation users can actually follow. |
| [toefl-listening-study](skills/toefl-listening-study/SKILL.md) | Improve TOEFL listening with note-taking, prediction, and transcript review. |
| [trigonometry-study-drills](skills/trigonometry-study-drills/SKILL.md) | Master sine, cosine, tangent, identities, and triangle problems through drills. |
| [tutoring-children-math](skills/tutoring-children-math/SKILL.md) | Tutor children in maths with concrete examples, patience, and confidence. |
| [virtual-assistant-career](skills/virtual-assistant-career/SKILL.md) | Work as a virtual assistant: services, tools, communication, and clients. |

### Home, life, health & travel specialties (50)

| Skill | What it does |
|---|---|
| [active-listening-relationships](skills/active-listening-relationships/SKILL.md) | Practice active listening to strengthen partner, family, and friendship communication. |
| [air-travel-preparation](skills/air-travel-preparation/SKILL.md) | Prepare for flights smoothly: documents, baggage rules, airport timing, and comfort. |
| [aquarium-keeping-basics](skills/aquarium-keeping-basics/SKILL.md) | Set up and maintain a healthy freshwater aquarium with stable water and stocking. |
| [backyard-chicken-raising](skills/backyard-chicken-raising/SKILL.md) | Raise backyard chickens for eggs with proper housing, feed, and hygiene. |
| [bathroom-mold-prevention](skills/bathroom-mold-prevention/SKILL.md) | Prevent and safely remove bathroom mold by controlling moisture and ventilation. |
| [bread-baking-basics](skills/bread-baking-basics/SKILL.md) | Bake simple yeast bread at home: dough handling, proofing, and judging doneness. |
| [cat-care-essentials](skills/cat-care-essentials/SKILL.md) | Care for a pet cat: feeding, litter, enrichment, grooming, and vet basics. |
| [cpr-awareness-education](skills/cpr-awareness-education/SKILL.md) | Understand CPR awareness and emergency response basics, and get certified training. |
| [cycling-for-fitness](skills/cycling-for-fitness/SKILL.md) | Use cycling for fitness safely: bike fit, road safety, and gradual training. |
| [deep-cleaning-schedule](skills/deep-cleaning-schedule/SKILL.md) | Plan periodic deep cleaning room by room without exhausting yourself in one day. |
| [dental-hygiene-education](skills/dental-hygiene-education/SKILL.md) | Maintain teeth and gums with daily habits and regular professional checkups. |
| [desk-posture-ergonomics](skills/desk-posture-ergonomics/SKILL.md) | Set up a desk and chair to reduce strain during long computer work. |
| [dog-training-essentials](skills/dog-training-essentials/SKILL.md) | Train a dog with positive reinforcement: basic cues, leash manners, and socialization. |
| [earthquake-preparedness-home](skills/earthquake-preparedness-home/SKILL.md) | Prepare home and family for earthquakes: securing furniture, drills, and supplies. |
| [elderly-family-care-support](skills/elderly-family-care-support/SKILL.md) | Support elderly family members with dignity: safety, routine, health visits, and connection. |
| [emergency-go-bag-preparation](skills/emergency-go-bag-preparation/SKILL.md) | Pack an emergency go-bag for disasters and sudden evacuation. |
| [family-conflict-resolution](skills/family-conflict-resolution/SKILL.md) | Resolve family disagreements constructively without damaging relationships. |
| [family-document-organization](skills/family-document-organization/SKILL.md) | Organize family documents: IDs, certificates, insurance, and property papers. |
| [flood-preparedness-home](skills/flood-preparedness-home/SKILL.md) | Prepare for floods: protecting belongings, documents, electricity, and evacuation. |
| [food-storage-safety](skills/food-storage-safety/SKILL.md) | Store food safely at home to prevent spoilage and foodborne illness. |
| [furniture-repair-basics](skills/furniture-repair-basics/SKILL.md) | Repair common furniture problems: wobbly legs, loose joints, scratches, and squeaks. |
| [general-skin-care-education](skills/general-skin-care-education/SKILL.md) | Care for skin generally: cleansing, moisturizing, and sun protection habits. |
| [grilling-and-barbecue](skills/grilling-and-barbecue/SKILL.md) | Grill meat, seafood, and vegetables safely with good marinades and heat control. |
| [heat-safety-education](skills/heat-safety-education/SKILL.md) | Prevent heat-related illness during hot weather, outdoor work, and exercise. |
| [home-composting](skills/home-composting/SKILL.md) | Turn kitchen and garden waste into compost for plants without bad smells. |
| [home-fire-safety-plan](skills/home-fire-safety-plan/SKILL.md) | Prevent home fires and plan escape: kitchen, electrical, and alarm basics. |
| [home-pest-prevention](skills/home-pest-prevention/SKILL.md) | Prevent ants, cockroaches, rats, and mosquitoes at home with sanitation and sealing. |
| [household-waste-reduction](skills/household-waste-reduction/SKILL.md) | Reduce household waste through sorting, reuse, and smarter buying. |
| [hydration-habits-education](skills/hydration-habits-education/SKILL.md) | Build healthy hydration habits and understand fluid needs in daily life and heat. |
| [kitchen-organization-system](skills/kitchen-organization-system/SKILL.md) | Organize a kitchen by cooking zones so daily cooking is faster and counters stay clear. |
| [knife-skills-cooking](skills/knife-skills-cooking/SKILL.md) | Use kitchen knives safely and efficiently: grip, sharpening, and basic cuts. |
| [laundry-care-guide](skills/laundry-care-guide/SKILL.md) | Wash, dry, and care for clothes correctly so they last longer and smell fresh. |
| [packing-light-for-travel](skills/packing-light-for-travel/SKILL.md) | Pack light for trips while covering weather, activities, and essentials. |
| [passport-and-visa-preparation](skills/passport-and-visa-preparation/SKILL.md) | Prepare passport and visa applications correctly and on time. |
| [plumbing-leak-fixing](skills/plumbing-leak-fixing/SKILL.md) | Find and fix common household plumbing leaks, and know when to call a plumber. |
| [rice-dish-cooking](skills/rice-dish-cooking/SKILL.md) | Cook rice and Indonesian rice dishes well: plain rice, nasi goreng, nasi kuning, and porridge. |
| [sambal-and-spice-paste](skills/sambal-and-spice-paste/SKILL.md) | Make sambal and bumbu spice pastes with balanced heat, salt, acid, and aroma. |
| [small-space-storage-ideas](skills/small-space-storage-ideas/SKILL.md) | Use vertical, hidden, and multi-purpose storage to make a small home feel larger. |
| [soup-and-stew-cooking](skills/soup-and-stew-cooking/SKILL.md) | Build flavorful soups and stews with layering, timing, and proper seasoning. |
| [strength-training-beginners](skills/strength-training-beginners/SKILL.md) | Start strength training safely with basic movements, progression, and recovery. |
| [swimming-technique-basics](skills/swimming-technique-basics/SKILL.md) | Learn efficient swimming technique and water safety for fitness. |
| [teen-communication-family](skills/teen-communication-family/SKILL.md) | Communicate with teenagers with listening, boundaries, and trust. |
| [toddler-routine-parenting](skills/toddler-routine-parenting/SKILL.md) | Create calm daily routines for toddlers: sleep, meals, play, and transitions. |
| [train-travel-indonesia-guide](skills/train-travel-indonesia-guide/SKILL.md) | Plan train travel in Indonesia: booking, classes, stations, and onboard tips. |
| [vegetable-garden-planning](skills/vegetable-garden-planning/SKILL.md) | Plan a productive home vegetable garden matched to space, sun, and season. |
| [wall-painting-home](skills/wall-painting-home/SKILL.md) | Paint interior walls neatly with good preparation, coverage, and cleanup. |
| [wardrobe-decluttering-system](skills/wardrobe-decluttering-system/SKILL.md) | Declutter and organize a wardrobe so choosing clothes is quick and nothing is forgotten. |
| [water-saving-home-habits](skills/water-saving-home-habits/SKILL.md) | Save water at home without reducing comfort: fixtures, habits, and leak checks. |
| [weekly-meal-prep](skills/weekly-meal-prep/SKILL.md) | Plan and prep a week of meals to save money, time, and food waste. |
| [yoga-and-mobility-routine](skills/yoga-and-mobility-routine/SKILL.md) | Build a gentle yoga and mobility routine for flexibility, balance, and calm. |

### Money, tech support & defensive security specialties (50)

| Skill | What it does |
|---|---|
| [app-crash-diagnosis-mobile](skills/app-crash-diagnosis-mobile/SKILL.md) | Diagnose mobile app crashes by version, storage, permissions, cache, and reproducible steps. |
| [bluetooth-pairing-troubleshooting](skills/bluetooth-pairing-troubleshooting/SKILL.md) | Fix Bluetooth pairing for earbuds, speakers, keyboards, and cars with reset, distance, and compatibility checks. |
| [child-gaming-safety-settings](skills/child-gaming-safety-settings/SKILL.md) | Set up child gaming safety: age ratings, chat and friend controls, spending limits, privacy, and reporting. |
| [credit-history-education](skills/credit-history-education/SKILL.md) | Teach how credit history, utilization, late payments, and inquiries generally affect borrowing, without promising score changes. |
| [crypto-investment-scam-spotting](skills/crypto-investment-scam-spotting/SKILL.md) | Spot crypto investment scams: guaranteed returns, fake dashboards, impersonated experts, and withdrawal fees. |
| [data-breach-response-personal](skills/data-breach-response-personal/SKILL.md) | Respond to a personal data breach notice: verify source, change passwords, watch accounts, and document steps. |
| [debt-payoff-methods-education](skills/debt-payoff-methods-education/SKILL.md) | Explain debt payoff methods such as avalanche and snowball, minimum payments, and interest cost, as education only. |
| [education-fund-planning](skills/education-fund-planning/SKILL.md) | Plan for school or course costs with timelines, fee inflation, and staged saving goals. |
| [elderly-relative-tech-safety](skills/elderly-relative-tech-safety/SKILL.md) | Help elderly relatives use phones safely with large text, scam rules, trusted contacts, backups, and patient setup. |
| [external-drive-health-checks](skills/external-drive-health-checks/SKILL.md) | Check external hard drive and SSD health, backup status, cable issues, and warning signs before failure. |
| [google-account-privacy-settings](skills/google-account-privacy-settings/SKILL.md) | Review Google Account privacy and security settings: activity controls, ad personalization, third-party access, and recovery. |
| [grocery-budget-optimization](skills/grocery-budget-optimization/SKILL.md) | Reduce grocery spending with meal planning, unit-price comparison, waste tracking, and a realistic household food budget. |
| [health-insurance-comparison-education](skills/health-insurance-comparison-education/SKILL.md) | Compare health insurance educationally by coverage limits, exclusions, networks, waiting periods, and total premium cost. |
| [home-router-security-hardening](skills/home-router-security-hardening/SKILL.md) | Harden a home router defensively: admin password, firmware, WPA3 or WPA2, guest network, and remote access. |
| [instagram-privacy-settings](skills/instagram-privacy-settings/SKILL.md) | Harden Instagram privacy: private account, story controls, tags, messages, login activity, and two-factor authentication. |
| [insurance-claim-documentation](skills/insurance-claim-documentation/SKILL.md) | Prepare insurance claim documentation: policy details, evidence, timelines, receipts, and follow-up records. |
| [irregular-income-budgeting](skills/irregular-income-budgeting/SKILL.md) | Budget on freelance, seasonal, or commission income using a floor income, buffer account, and priority tiers without personalized financial  |
| [job-offer-scam-spotting](skills/job-offer-scam-spotting/SKILL.md) | Spot fake job offers and recruitment scams involving upfront fees, fake interviews, and identity harvesting. |
| [laptop-overheating-troubleshooting](skills/laptop-overheating-troubleshooting/SKILL.md) | Diagnose laptop overheating safely: vents, dust, background load, thermal paste age, and when to seek repair. |
| [linux-desktop-troubleshooting](skills/linux-desktop-troubleshooting/SKILL.md) | Troubleshoot Linux desktop problems with logs, package history, display, audio, and network checks. |
| [loan-comparison-education](skills/loan-comparison-education/SKILL.md) | Compare loan offers educationally by APR or effective rate, fees, term, total repayment, and prepayment rules. |
| [macos-troubleshooting-basics](skills/macos-troubleshooting-basics/SKILL.md) | Troubleshoot common macOS issues: startup, storage, permissions, Time Machine, and app crashes. |
| [new-phone-migration-checklist](skills/new-phone-migration-checklist/SKILL.md) | Migrate to a new phone safely: backups, authenticator, banking, chats, photos, SIM, and old-device wiping. |
| [online-shopping-fraud-spotting](skills/online-shopping-fraud-spotting/SKILL.md) | Spot online shopping fraud: fake stores, too-good prices, payment pressure, and counterfeit or non-delivery risk. |
| [paylater-risk-education](skills/paylater-risk-education/SKILL.md) | Explain buy-now-pay-later and paylater costs, late fees, stacking risk, and safer checkout habits. |
| [phone-battery-health-troubleshooting](skills/phone-battery-health-troubleshooting/SKILL.md) | Troubleshoot fast phone battery drain using battery stats, signal, app behaviour, and battery health checks. |
| [phone-storage-cleanup-safely](skills/phone-storage-cleanup-safely/SKILL.md) | Free phone storage safely by finding large files, app caches, downloads, and duplicate media with backups. |
| [public-wifi-safety-habits](skills/public-wifi-safety-habits/SKILL.md) | Use public Wi-Fi safely with network verification, HTTPS, VPN considerations, and sensitive-task timing. |
| [qr-code-scam-spotting](skills/qr-code-scam-spotting/SKILL.md) | Spot QR code scams in payments, parking, menus, and messages by checking destination and amount before confirming. |
| [rent-vs-buy-education](skills/rent-vs-buy-education/SKILL.md) | Compare renting versus buying a home educationally, including total ownership costs, flexibility, and opportunity cost. |
| [retirement-planning-education](skills/retirement-planning-education/SKILL.md) | Teach retirement planning concepts: time horizon, inflation, contribution habits, diversification, and risk, with no personalized advice. |
| [romance-scam-spotting](skills/romance-scam-spotting/SKILL.md) | Recognize romance and friendship scams: fast intimacy, secrecy, emergencies, and investment or gift requests. |
| [safe-download-checklist](skills/safe-download-checklist/SKILL.md) | Download software safely by verifying publisher, official source, file type, signatures, and installer extras. |
| [scanner-troubleshooting](skills/scanner-troubleshooting/SKILL.md) | Fix scanner and multifunction printer scanning: drivers, network discovery, resolution, and file output. |
| [secure-password-reset-habits](skills/secure-password-reset-habits/SKILL.md) | Reset passwords safely after lockout or suspicion: official routes, session review, recovery details, and storage. |
| [sinking-funds-planner](skills/sinking-funds-planner/SKILL.md) | Plan sinking funds for predictable irregular expenses such as school fees, holidays, repairs, and annual renewals. |
| [smart-home-device-privacy](skills/smart-home-device-privacy/SKILL.md) | Review smart home device privacy: cameras, microphones, accounts, sharing, recordings, and firmware updates. |
| [smart-tv-setup-troubleshooting](skills/smart-tv-setup-troubleshooting/SKILL.md) | Set up and troubleshoot smart TVs: network, apps, HDMI, sound, updates, and account privacy. |
| [social-media-impersonation-response](skills/social-media-impersonation-response/SKILL.md) | Respond to social media impersonation of a person or business with evidence, reporting, and audience warning. |
| [subscription-audit-savings](skills/subscription-audit-savings/SKILL.md) | Audit recurring subscriptions, trials, app renewals, and memberships to cut waste while keeping valued services. |
| [tax-document-organization](skills/tax-document-organization/SKILL.md) | Organize tax documents, receipts, income records, and filing deadlines so annual tax admin is calm and auditable. |
| [tiktok-privacy-settings](skills/tiktok-privacy-settings/SKILL.md) | Configure TikTok privacy and safety: private account, comments, duets, downloads, location, and screen-time tools. |
| [umkm-cashflow-forecasting](skills/umkm-cashflow-forecasting/SKILL.md) | Forecast UMKM cash flow weekly using receivables, payables, stock purchases, and seasonal sales patterns. |
| [umkm-invoice-payment-terms](skills/umkm-invoice-payment-terms/SKILL.md) | Set UMKM invoice payment terms, deposits, late-payment follow-up, and credit limits for customers. |
| [umkm-separate-business-money](skills/umkm-separate-business-money/SKILL.md) | Separate UMKM business and personal money with accounts, owner salary, petty cash, and simple controls. |
| [usb-device-not-detected](skills/usb-device-not-detected/SKILL.md) | Troubleshoot USB drives, printers, and peripherals not detected, without risking data on storage devices. |
| [video-call-audio-video-fixes](skills/video-call-audio-video-fixes/SKILL.md) | Fix video call camera, microphone, echo, and lag in Zoom, Meet, Teams, or similar apps. |
| [whatsapp-privacy-settings](skills/whatsapp-privacy-settings/SKILL.md) | Configure WhatsApp privacy: profile photo, last seen, groups, calls, disappearing messages, and account protection. |
| [wifi-dead-zone-mapping](skills/wifi-dead-zone-mapping/SKILL.md) | Map home Wi-Fi dead zones, test signal room by room, and place router or access points for better coverage. |
| [windows-update-failure-help](skills/windows-update-failure-help/SKILL.md) | Resolve Windows update failures with storage checks, restart discipline, troubleshooter, and safe rollback awareness. |

### Music, writing & creative crafts specialties (50)

| Skill | What it does |
|---|---|
| [audio-drama-sound-storytelling](skills/audio-drama-sound-storytelling/SKILL.md) | Produce audio drama with scripted scenes, voice direction, Foley, and layered sound design. |
| [brush-calligraphy-lettering](skills/brush-calligraphy-lettering/SKILL.md) | Practice brush calligraphy and hand lettering with pressure control, strokes, and composition. |
| [childrens-picture-book-writing](skills/childrens-picture-book-writing/SKILL.md) | Write picture books with page-turn rhythm, read-aloud language, and illustration space. |
| [choir-harmony-arranging](skills/choir-harmony-arranging/SKILL.md) | Arrange vocal harmonies for choir or backing singers with singable ranges and balanced voicings. |
| [classical-counterpoint-writing](skills/classical-counterpoint-writing/SKILL.md) | Write two to four independent melodic voices following species counterpoint and voice-leading rules. |
| [crochet-pattern-writing](skills/crochet-pattern-writing/SKILL.md) | Write clear crochet patterns with gauge, stitch counts, abbreviations, and testing. |
| [dangdut-koplo-arranging](skills/dangdut-koplo-arranging/SKILL.md) | Arrange dangdut koplo tracks with kendang patterns, offbeat guitar, suling or synth leads, and dance breaks. |
| [developmental-editing-manuscript](skills/developmental-editing-manuscript/SKILL.md) | Give developmental edits on structure, character arcs, pacing, and theme before line editing. |
| [drum-groove-notation-practice](skills/drum-groove-notation-practice/SKILL.md) | Read and write drum grooves, fills, and sticking patterns in standard notation. |
| [edm-drop-arrangement](skills/edm-drop-arrangement/SKILL.md) | Arrange electronic dance tracks with builds, drops, energy curves, and DJ-friendly intros and outros. |
| [fantasy-magic-system-design](skills/fantasy-magic-system-design/SKILL.md) | Design fantasy magic systems with costs, limits, and cultural consequences. |
| [field-recording-soundscapes](skills/field-recording-soundscapes/SKILL.md) | Record environmental soundscapes with portable recorders, wind protection, and quiet technique. |
| [film-score-motif-writing](skills/film-score-motif-writing/SKILL.md) | Compose film score motifs and themes that track character, place, and emotion across scenes. |
| [gamelan-ensemble-practice](skills/gamelan-ensemble-practice/SKILL.md) | Learn gamelan ensemble roles, interlocking patterns, gong cycles, and listening discipline. |
| [guitar-fingerstyle-practice](skills/guitar-fingerstyle-practice/SKILL.md) | Build fingerstyle guitar technique: thumb independence, Travis picking, melody over bass, and arrangements. |
| [haiku-senryu-poetry-forms](skills/haiku-senryu-poetry-forms/SKILL.md) | Write haiku and senryu with seasonal reference, cutting words, and observational precision. |
| [handmade-bookbinding-journals](skills/handmade-bookbinding-journals/SKILL.md) | Bind handmade journals with signatures, sewing stations, covers, and durable spines. |
| [hard-science-fiction-rules](skills/hard-science-fiction-rules/SKILL.md) | Build hard science fiction with consistent physics, technology limits, and extrapolated consequences. |
| [horror-fiction-atmosphere](skills/horror-fiction-atmosphere/SKILL.md) | Write horror fiction through atmosphere, dread pacing, and restrained revelation. |
| [jazz-harmony-improvisation](skills/jazz-harmony-improvisation/SKILL.md) | Navigate ii-V-I progressions, chord extensions, and melodic improvisation over jazz standards. |
| [knitting-garment-construction](skills/knitting-garment-construction/SKILL.md) | Knit garments with gauge swatches, shaping math, seaming, and fit adjustments. |
| [linocut-printmaking-craft](skills/linocut-printmaking-craft/SKILL.md) | Carve and print linocut blocks with safe cutting, inking, and registration technique. |
| [literary-translation-voice](skills/literary-translation-voice/SKILL.md) | Translate literary texts preserving voice, rhythm, register, and cultural resonance. |
| [live-sound-pa-tuning](skills/live-sound-pa-tuning/SKILL.md) | Tune live PA systems: speaker placement, gain structure, EQ, and feedback control. |
| [lofi-hiphop-chord-loops](skills/lofi-hiphop-chord-loops/SKILL.md) | Create lo-fi hip hop loops with jazzy chords, swung drums, vinyl texture, and mellow melodies. |
| [manga-storyboarding-pacing](skills/manga-storyboarding-pacing/SKILL.md) | Storyboard manga chapters with page turns, panel rhythm, and reveal timing. |
| [mastering-loudness-streaming](skills/mastering-loudness-streaming/SKILL.md) | Master tracks for streaming loudness targets, true-peak ceilings, and translation across systems. |
| [memoir-writing-life-stories](skills/memoir-writing-life-stories/SKILL.md) | Write memoir from lived experience with scene craft, reflection, and honest structure. |
| [music-transcription-ear-training](skills/music-transcription-ear-training/SKILL.md) | Transcribe music by ear and train interval, chord, and rhythm recognition systematically. |
| [mystery-plot-clue-design](skills/mystery-plot-clue-design/SKILL.md) | Design mystery plots with fair clues, red herrings, and a satisfying reveal. |
| [origami-model-folding-design](skills/origami-model-folding-design/SKILL.md) | Fold and design origami models from diagrams, crease patterns, and base forms. |
| [piano-sight-reading-practice](skills/piano-sight-reading-practice/SKILL.md) | Improve piano sight-reading with interval reading, rhythmic chunking, and graded daily material. |
| [podcast-remote-recording-quality](skills/podcast-remote-recording-quality/SKILL.md) | Record remote podcast guests with local backups, level checks, and clean edit-ready audio. |
| [reverb-delay-space-design](skills/reverb-delay-space-design/SKILL.md) | Design reverb and delay spaces that place instruments front to back without washing the mix. |
| [rock-band-rehearsal-direction](skills/rock-band-rehearsal-direction/SKILL.md) | Run productive rock band rehearsals: setlists, arrangements, dynamics, and tight endings. |
| [romance-novel-beat-sheet](skills/romance-novel-beat-sheet/SKILL.md) | Structure romance novels with meet-cute, forced proximity, black moment, and earned happily-ever-after. |
| [sampling-creative-chopping](skills/sampling-creative-chopping/SKILL.md) | Chop and rearrange samples creatively with time-stretch, pitch, and clearance awareness. |
| [screenwriting-feature-structure](skills/screenwriting-feature-structure/SKILL.md) | Structure feature screenplays with act breaks, turning points, and visual storytelling. |
| [self-publishing-print-layout](skills/self-publishing-print-layout/SKILL.md) | Lay out print books for self-publishing: trim size, margins, typography, and print-ready files. |
| [singing-breath-support-training](skills/singing-breath-support-training/SKILL.md) | Build singing breath support, posture, resonance, and stamina without throat strain. |
| [sonnet-verse-craft](skills/sonnet-verse-craft/SKILL.md) | Write sonnets with volta, rhyme scheme, and iambic pentameter control. |
| [spoken-word-performance-poetry](skills/spoken-word-performance-poetry/SKILL.md) | Write and perform spoken word poetry with breath, rhythm, and stage presence. |
| [subtitle-translation-timing](skills/subtitle-translation-timing/SKILL.md) | Translate and time subtitles within reading-speed, line-length, and synchronization limits. |
| [synth-patch-sound-design](skills/synth-patch-sound-design/SKILL.md) | Design synthesizer patches from oscillators, filters, envelopes, and modulation routing. |
| [tv-pilot-episode-structure](skills/tv-pilot-episode-structure/SKILL.md) | Write TV pilot episodes that establish world, ensemble, and series engine in one episode. |
| [ukulele-strumming-patterns](skills/ukulele-strumming-patterns/SKILL.md) | Master ukulele strumming patterns, chunking, and rhythm for pop and folk songs. |
| [violin-intonation-practice](skills/violin-intonation-practice/SKILL.md) | Train violin intonation with drones, double stops, shifting drills, and resonant tone checks. |
| [vocal-tuning-natural-editing](skills/vocal-tuning-natural-editing/SKILL.md) | Edit and tune vocals naturally: comping, timing, pitch correction that preserves character. |
| [watercolor-painting-technique](skills/watercolor-painting-technique/SKILL.md) | Paint watercolors with washes, wet-on-wet control, value planning, and paper handling. |
| [webtoon-vertical-scrolling-craft](skills/webtoon-vertical-scrolling-craft/SKILL.md) | Create webtoon episodes designed for vertical scroll, phone reading, and cliffhanger hooks. |

## Notes

- Security skills are defensive only: protecting your own apps, files, and
  accounts.
- Roblox skills are for building your own games in Roblox Studio.
- Marketing skills assume honest promotion — no fake engagement, no spam.
- Finance skills are education and basics, not personal investment advice.

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 TRASHNEVERDIE COMPANY.

### Roblox advanced & game systems (50)

| Skill | What it does |
|---|---|
| [roblox-animation-priority-blending](skills/roblox-animation-priority-blending/SKILL.md) | Layer character animations with priorities, weights, and smooth fades. |
| [roblox-attributes-state-replication](skills/roblox-attributes-state-replication/SKILL.md) | Replicate small pieces of state with Instance attributes instead of extra RemoteEvents. |
| [roblox-battle-royale-zone](skills/roblox-battle-royale-zone/SKILL.md) | Implement a shrinking zone, loot scatter, and placement rewards for battle royale modes. |
| [roblox-camera-shake-fov](skills/roblox-camera-shake-fov/SKILL.md) | Add camera shake, FOV kicks, and landing dips that feel strong without making players sick. |
| [roblox-collectionservice-tag-systems](skills/roblox-collectionservice-tag-systems/SKILL.md) | Drive behaviors like hazards, checkpoints, and interactables with CollectionService tags. |
| [roblox-context-action-input](skills/roblox-context-action-input/SKILL.md) | Bind abilities across keyboard, gamepad, and touch with ContextActionService. |
| [roblox-crop-offline-growth](skills/roblox-crop-offline-growth/SKILL.md) | Grow crops over real time, including while players are offline. |
| [roblox-cross-server-messaging](skills/roblox-cross-server-messaging/SKILL.md) | Broadcast events between servers with MessagingService topics. |
| [roblox-damage-types-resistance](skills/roblox-damage-types-resistance/SKILL.md) | Model damage types, resistances, and vulnerabilities for readable combat depth. |
| [roblox-datastore-schema-migration](skills/roblox-datastore-schema-migration/SKILL.md) | Evolve saved player data safely with versioned schemas and stepwise migrations. |
| [roblox-datastore-session-locking](skills/roblox-datastore-session-locking/SKILL.md) | Prevent data loss and duplication with session locking around player profile DataStores. |
| [roblox-drawcall-part-budgeting](skills/roblox-drawcall-part-budgeting/SKILL.md) | Budget parts, unions, and draw calls so your game runs on low-end phones. |
| [roblox-fighting-combo-buffering](skills/roblox-fighting-combo-buffering/SKILL.md) | Make fighting-game combos feel responsive with input buffering and cancel windows. |
| [roblox-first-person-viewmodels](skills/roblox-first-person-viewmodels/SKILL.md) | Build first-person viewmodels with arms, weapons, sway, and bob that do not clip the world. |
| [roblox-future-lighting-atmosphere](skills/roblox-future-lighting-atmosphere/SKILL.md) | Light your game with Future technology, Atmosphere, and tuned exposure. |
| [roblox-gamepass-product-pricing](skills/roblox-gamepass-product-pricing/SKILL.md) | Price gamepasses and developer products against player value and session data. |
| [roblox-hitbox-spatial-queries](skills/roblox-hitbox-spatial-queries/SKILL.md) | Build melee and area hit detection with spatial queries instead of touched events. |
| [roblox-horror-chase-entity-ai](skills/roblox-horror-chase-entity-ai/SKILL.md) | Create a horror entity that stalks, chases, and loses players believably. |
| [roblox-ik-procedural-aiming](skills/roblox-ik-procedural-aiming/SKILL.md) | Use IKControl and procedural offsets so characters aim, look, and grip convincingly. |
| [roblox-luau-strict-typing](skills/roblox-luau-strict-typing/SKILL.md) | Use Luau strict mode and exported types to catch contract errors in your own Roblox game before runtime. |
| [roblox-memorystore-queue-design](skills/roblox-memorystore-queue-design/SKILL.md) | Coordinate work across servers with MemoryStore queues and sorted maps. |
| [roblox-microprofiler-profiling](skills/roblox-microprofiler-profiling/SKILL.md) | Find frame-time spikes with the MicroProfiler and targeted instrumentation. |
| [roblox-movement-ability-kit](skills/roblox-movement-ability-kit/SKILL.md) | Implement dash, double jump, wall-run, and slide as a coherent movement kit. |
| [roblox-obby-checkpoint-persistence](skills/roblox-obby-checkpoint-persistence/SKILL.md) | Save obby stage progress with checkpoints that survive rejoins and team play. |
| [roblox-ordered-datastore-ranking](skills/roblox-ordered-datastore-ranking/SKILL.md) | Build global leaderboards with OrderedDataStores and paginated reads. |
| [roblox-pathfinding-npc-navigation](skills/roblox-pathfinding-npc-navigation/SKILL.md) | Move NPCs through your world with PathfindingService, waypoints, and stuck recovery. |
| [roblox-pet-egg-hatch-odds](skills/roblox-pet-egg-hatch-odds/SKILL.md) | Design egg hatching with published odds, pity timers, and duplicate handling. |
| [roblox-premium-engagement-payouts](skills/roblox-premium-engagement-payouts/SKILL.md) | Design for Premium payouts by rewarding session length and return visits honestly. |
| [roblox-private-server-lobbies](skills/roblox-private-server-lobbies/SKILL.md) | Design private-server features that feel special without splitting your player base. |
| [roblox-projectile-pooling-ballistics](skills/roblox-projectile-pooling-ballistics/SKILL.md) | Fire fast projectiles with pooled parts, gravity drop, and server hit checks. |
| [roblox-racing-lap-timing](skills/roblox-racing-lap-timing/SKILL.md) | Implement race checkpoints, lap timing, and anti-shortcut validation. |
| [roblox-raycast-collision-groups](skills/roblox-raycast-collision-groups/SKILL.md) | Organize raycasts and physics with collision groups and RaycastParams filters. |
| [roblox-remote-rate-limit-budgeting](skills/roblox-remote-rate-limit-budgeting/SKILL.md) | Budget RemoteEvent traffic with per-player token buckets and payload discipline. |
| [roblox-retention-funnel-analysis](skills/roblox-retention-funnel-analysis/SKILL.md) | Find where new players drop off with funnel events from join to core loop. |
| [roblox-rojo-git-workflow](skills/roblox-rojo-git-workflow/SKILL.md) | Sync Roblox code with Git using Rojo for reviews, branches, and backups. |
| [roblox-roleplay-job-economy](skills/roblox-roleplay-job-economy/SKILL.md) | Design roleplay jobs, paychecks, and prices that keep a town economy circulating. |
| [roblox-service-singleton-pattern](skills/roblox-service-singleton-pattern/SKILL.md) | Structure server logic as lazily-initialized singleton services with explicit Init and Start phases. |
| [roblox-simulator-rebirth-math](skills/roblox-simulator-rebirth-math/SKILL.md) | Design rebirth loops with multiplier curves that keep simulators satisfying. |
| [roblox-stamina-sprint-system](skills/roblox-stamina-sprint-system/SKILL.md) | Balance sprinting, stamina drain, and recovery so movement choices matter. |
| [roblox-status-effect-stacking](skills/roblox-status-effect-stacking/SKILL.md) | Design buffs and debuffs with stacking rules, durations, and clean expiry. |
| [roblox-streaming-enabled-worlds](skills/roblox-streaming-enabled-worlds/SKILL.md) | Use StreamingEnabled for large maps without pop-in ruining gameplay. |
| [roblox-studio-team-collaboration](skills/roblox-studio-team-collaboration/SKILL.md) | Run a small team in Roblox Studio with roles, version history, and safe publishing. |
| [roblox-survival-needs-system](skills/roblox-survival-needs-system/SKILL.md) | Model hunger, thirst, temperature, and sleep as interacting survival needs. |
| [roblox-teleport-party-flow](skills/roblox-teleport-party-flow/SKILL.md) | Move parties of players between places together with TeleportService and reserved servers. |
| [roblox-terrain-sculpting-workflow](skills/roblox-terrain-sculpting-workflow/SKILL.md) | Sculpt playable terrain with materials, water, and performance in mind. |
| [roblox-tower-defense-wave-math](skills/roblox-tower-defense-wave-math/SKILL.md) | Balance tower defense waves with enemy budgets, scaling curves, and leak pressure. |
| [roblox-trade-window-safety](skills/roblox-trade-window-safety/SKILL.md) | Build a trade window that prevents scams with locks, confirmations, and atomic swaps. |
| [roblox-tycoon-conveyor-economy](skills/roblox-tycoon-conveyor-economy/SKILL.md) | Build tycoon droppers, conveyors, and upgraders with a tuned cash economy. |
| [roblox-ui-constraints-scaling](skills/roblox-ui-constraints-scaling/SKILL.md) | Build Roblox UI that scales across phone, tablet, PC, and console with constraints. |
| [roblox-weapon-attachment-system](skills/roblox-weapon-attachment-system/SKILL.md) | Let players customize weapons with attachments that change stats and appearance. |

### Game engines & game design (61)

| Skill | What it does |
|---|---|
| [ai-for-warehouse-inventory](skills/ai-for-warehouse-inventory/SKILL.md) | Use AI assistance for stock counts, slotting, and discrepancy hunting. |
| [asking-clarifying-questions](skills/asking-clarifying-questions/SKILL.md) | Ask clarifying questions that prevent misunderstandings and rework. |
| [autosave-checkpoint-placement](skills/autosave-checkpoint-placement/SKILL.md) | Place autosaves and checkpoints to respect player time, tension, and learning without save-scumming exploits. |
| [classroom-questioning-techniques](skills/classroom-questioning-techniques/SKILL.md) | Ask questions that distribute participation and deepen thinking. |
| [combo-meter-scoring-design](skills/combo-meter-scoring-design/SKILL.md) | Design combo meters, style ranks, and score systems that reward varied, aggressive play. |
| [construct-behaviors-families-design](skills/construct-behaviors-families-design/SKILL.md) | Use Construct behaviors and families to build reusable enemy, platform, and pickup logic with instance variables. |
| [construct-event-sheet-architecture](skills/construct-event-sheet-architecture/SKILL.md) | Organize Construct event sheets with includes, groups, functions, and naming so large projects stay maintainable. |
| [controller-haptics-rumble-design](skills/controller-haptics-rumble-design/SKILL.md) | Design controller vibration patterns for impacts, feedback, and accessibility in your own game. |
| [coop-drop-in-session-design](skills/coop-drop-in-session-design/SKILL.md) | Design drop-in/drop-out co-op for your own game: session flow, scaling, loot, and disconnect handling. |
| [cover-system-shooter-design](skills/cover-system-shooter-design/SKILL.md) | Design cover mechanics for shooters: snapping, leaning, vaulting, and enemy cover behavior. |
| [dynamic-difficulty-scaling-design](skills/dynamic-difficulty-scaling-design/SKILL.md) | Design adaptive difficulty that adjusts challenge based on player performance without feeling rigged. |
| [ecommerce-inventory-promotion-sync](skills/ecommerce-inventory-promotion-sync/SKILL.md) | Sync promotions with real inventory across channels to prevent overselling. |
| [environmental-storytelling-levels](skills/environmental-storytelling-levels/SKILL.md) | Tell story through level dressing, props, lighting, and spatial arrangement players discover by exploring. |
| [faction-reputation-system-design](skills/faction-reputation-system-design/SKILL.md) | Design faction reputation with ranks, rivalries, services, and consequences that shape player choices. |
| [fast-travel-network-design](skills/fast-travel-network-design/SKILL.md) | Design fast travel points, costs, and unlock rules that respect world scale and exploration. |
| [freelance-testimonial-requests](skills/freelance-testimonial-requests/SKILL.md) | Freelance Testimonial Requests — practical workflow for collecting praise clients actually send, with quality checks and common pitfalls. |
| [game-review-video-structure](skills/game-review-video-structure/SKILL.md) | Structure game reviews with captured evidence, spoiler boundaries, and a clear who-is-it-for verdict. |
| [gamelan-ensemble-arranging](skills/gamelan-ensemble-arranging/SKILL.md) | Arrange for gamelan-inspired ensembles with interlocking parts, colotomy, and respectful study. |
| [gamemaker-gml-state-patterns](skills/gamemaker-gml-state-patterns/SKILL.md) | Structure GameMaker GML with state machines, structs, methods, and script functions for clean gameplay code. |
| [gamemaker-room-object-organization](skills/gamemaker-room-object-organization/SKILL.md) | Organize GameMaker rooms, layers, objects, and asset folders for levels that scale beyond a prototype. |
| [gameplay-commentary-recording](skills/gameplay-commentary-recording/SKILL.md) | Record gameplay commentary that adds insight instead of narrating every obvious on-screen action. |
| [godot-animation-tree-blendspaces](skills/godot-animation-tree-blendspaces/SKILL.md) | Drive Godot character animation with AnimationTree state machines, blend spaces, and parameter control from code. |
| [godot-custom-resources-data](skills/godot-custom-resources-data/SKILL.md) | Model game data in Godot with custom Resource classes for items, enemies, dialogue, and tuning tables. |
| [godot-export-presets-platforms](skills/godot-export-presets-platforms/SKILL.md) | Configure Godot export presets for Windows, Linux, Android, and web with signing, icons, and feature tags. |
| [godot-gdscript-typed-patterns](skills/godot-gdscript-typed-patterns/SKILL.md) | Write maintainable typed GDScript in Godot with static types, enums, signals, and clear class structure. |
| [godot-navigation-agent-pathfinding](skills/godot-navigation-agent-pathfinding/SKILL.md) | Set up Godot NavigationServer, navigation meshes, and NavigationAgent avoidance for enemies and NPCs. |
| [godot-scene-composition-patterns](skills/godot-scene-composition-patterns/SKILL.md) | Compose Godot games from small reusable scenes with instancing, inherited scenes, and clean node responsibilities. |
| [hearing-safe-listening-levels](skills/hearing-safe-listening-levels/SKILL.md) | Set hearing-safe monitoring and listening levels for production, rehearsal, and events. |
| [heightmap-terrain-sculpting-workflow](skills/heightmap-terrain-sculpting-workflow/SKILL.md) | Sculpt game terrain from heightmaps with erosion, splat painting, and gameplay-driven shaping. |
| [hud-information-hierarchy-design](skills/hud-information-hierarchy-design/SKILL.md) | Design game HUDs with clear hierarchy: vital, contextual, and ambient information placed for glanceability. |
| [inventory-grid-item-design](skills/inventory-grid-item-design/SKILL.md) | Design grid and slot inventories with item shapes, stacking, sorting, and controller-friendly navigation. |
| [minimap-waypoint-navigation-ux](skills/minimap-waypoint-navigation-ux/SKILL.md) | Design minimaps, compasses, and waypoints that guide without replacing looking at the world. |
| [open-world-poi-density-planning](skills/open-world-poi-density-planning/SKILL.md) | Plan points of interest, traversal time, and discovery rewards across an open-world map. |
| [pantry-inventory-rotation](skills/pantry-inventory-rotation/SKILL.md) | Organize pantry staples with first-in-first-out rotation, expiry tracking, and a realistic shopping list. |
| [photo-mode-feature-design](skills/photo-mode-feature-design/SKILL.md) | Design an in-game photo mode with camera controls, filters, poses, and safe pause behavior. |
| [quest-branching-structure-design](skills/quest-branching-structure-design/SKILL.md) | Design quests with objectives, branching choices, fail states, and rewards that respect player agency. |
| [rental-ps-game-console](skills/rental-ps-game-console/SKILL.md) | Run a console rental or play-station room: unit maintenance, game libraries, hourly pricing, and house rules. |
| [rpg-maker-database-balancing](skills/rpg-maker-database-balancing/SKILL.md) | Balance RPG Maker database entries: actors, classes, skills, items, enemies, and troops with growth curves. |
| [rpg-maker-event-system-design](skills/rpg-maker-event-system-design/SKILL.md) | Design RPG Maker events with switches, variables, self-switches, and common events for quests and cutscenes. |
| [rpg-maker-plugin-compatibility](skills/rpg-maker-plugin-compatibility/SKILL.md) | Select, order, and test RPG Maker plugins to avoid conflicts, save corruption, and performance problems. |
| [skeletal-2d-rigging-workflow](skills/skeletal-2d-rigging-workflow/SKILL.md) | Rig 2D characters with bones, IK, and mesh deformation in tools like Spine, DragonBones, or Unity 2D Animation. |
| [split-screen-camera-layout-design](skills/split-screen-camera-layout-design/SKILL.md) | Design split-screen layouts, viewports, and HUD scaling for local multiplayer on one display. |
| [sprite-pivot-packing-pipeline](skills/sprite-pivot-packing-pipeline/SKILL.md) | Build a sprite pipeline with consistent pivots, trimming, atlas packing, and naming for 2D games. |
| [stamina-resource-management-design](skills/stamina-resource-management-design/SKILL.md) | Design stamina systems for sprinting, dodging, blocking, and attacks with fair recovery and build variety. |
| [turn-based-initiative-combat-design](skills/turn-based-initiative-combat-design/SKILL.md) | Design turn-based combat initiative, action economy, and turn order readability for RPGs and tactics games. |
| [twin-stick-controls-design](skills/twin-stick-controls-design/SKILL.md) | Tune twin-stick shooter controls: move/aim sticks, aim assist, deadzones, and fire feel. |
| [unity-cinemachine-camera-rigs](skills/unity-cinemachine-camera-rigs/SKILL.md) | Build Cinemachine virtual camera rigs in Unity for follow, aim, cutscene, and state-driven gameplay cameras. |
| [unity-input-system-action-maps](skills/unity-input-system-action-maps/SKILL.md) | Configure Unity's Input System with action maps, bindings, rebinding, and device switching for keyboard, gamepad, and touch. |
| [unity-physics-collision-matrix](skills/unity-physics-collision-matrix/SKILL.md) | Design Unity physics layers, collision matrix, triggers, and rigidbody settings for predictable gameplay interactions. |
| [unity-prefab-variant-workflow](skills/unity-prefab-variant-workflow/SKILL.md) | Build maintainable Unity prefab families with base prefabs, variants, and nested prefabs without override drift. |
| [unity-profiler-frame-debugging](skills/unity-profiler-frame-debugging/SKILL.md) | Find and fix Unity frame spikes with the Profiler, Frame Debugger, and memory tools using repeatable captures. |
| [unity-scriptableobject-data-design](skills/unity-scriptableobject-data-design/SKILL.md) | Use ScriptableObjects in Unity for shared game data, tuning tables, and event channels separate from scene objects. |
| [unity-shader-graph-materials](skills/unity-shader-graph-materials/SKILL.md) | Author URP materials in Unity Shader Graph for stylized surfaces, dissolves, outlines, and animated effects. |
| [unity-urp-lighting-baking](skills/unity-urp-lighting-baking/SKILL.md) | Plan Unity URP lighting with baked lightmaps, light probes, reflection probes, and realtime shadows within a frame budget. |
| [unreal-ai-perception-behavior-trees](skills/unreal-ai-perception-behavior-trees/SKILL.md) | Build Unreal enemy AI with AI Perception senses, behavior trees, blackboards, and EQS queries. |
| [unreal-character-movement-tuning](skills/unreal-character-movement-tuning/SKILL.md) | Tune Unreal CharacterMovementComponent for responsive walking, jumping, crouching, and slopes in your own game. |
| [unreal-cooking-packaging-builds](skills/unreal-cooking-packaging-builds/SKILL.md) | Cook and package Unreal projects for target platforms with build configurations, pak files, and patch planning. |
| [unreal-data-tables-curves](skills/unreal-data-tables-curves/SKILL.md) | Drive Unreal gameplay numbers with Data Tables, Curve Tables, and data assets that designers can tune safely. |
| [unreal-material-instances-parameters](skills/unreal-material-instances-parameters/SKILL.md) | Build Unreal master materials and material instances with scalar/vector/texture parameters for fast art iteration. |
| [unreal-sequencer-cinematics](skills/unreal-sequencer-cinematics/SKILL.md) | Direct Unreal Sequencer cutscenes with cameras, animation tracks, events, and gameplay handoff. |
| [unreal-world-partition-streaming](skills/unreal-world-partition-streaming/SKILL.md) | Use Unreal Engine World Partition, data layers, and HLOD to stream large open levels without hitches. |

### Video production specialties (51)

| Skill | What it does |
|---|---|
| [audio-description-video-accessibility](skills/audio-description-video-accessibility/SKILL.md) | Write and record audio description so blind viewers can follow visual action, jokes, and on-screen text. |
| [click-through-rate-diagnosis-video](skills/click-through-rate-diagnosis-video/SKILL.md) | Diagnose low click-through rate by separating thumbnail, title, and audience mismatch causes. |
| [comedy-sketch-video-timing](skills/comedy-sketch-video-timing/SKILL.md) | Edit comedy sketches for timing: setup clarity, reaction holds, and punchlines that land without over-explaining. |
| [copyright-claim-video-response](skills/copyright-claim-video-response/SKILL.md) | Respond to copyright claims on videos: verify, dispute fairly, or replace audio without panicking. |
| [deepfake-video-verification](skills/deepfake-video-verification/SKILL.md) | Assess suspicious videos of public figures or relatives before believing or sharing. |
| [diy-repair-video-safety-warnings](skills/diy-repair-video-safety-warnings/SKILL.md) | Film DIY repair videos with power-off steps, tool safety, and clear stop-and-call-a-pro boundaries. |
| [fitness-workout-video-form-cues](skills/fitness-workout-video-form-cues/SKILL.md) | Film workout videos with clear form cues, modifications, and safety warnings viewers can follow safely. |
| [foley-for-short-video](skills/foley-for-short-video/SKILL.md) | Create simple foley for short videos: footsteps, cloth, props, synced to picture without a studio. |
| [gaming-video-facecam-layout](skills/gaming-video-facecam-layout/SKILL.md) | Lay out facecam, gameplay, and alerts so none of them hide HUD elements or each other. |
| [gimbal-walking-shot-technique](skills/gimbal-walking-shot-technique/SKILL.md) | Use a gimbal for walking shots with natural movement, level horizons, and planned start and end frames. |
| [hdr-video-export-settings](skills/hdr-video-export-settings/SKILL.md) | Export HDR video correctly: color space tags, peak brightness, and an SDR fallback that still looks right. |
| [horizontal-to-vertical-reframe](skills/horizontal-to-vertical-reframe/SKILL.md) | Reframe 16:9 footage into 9:16 and 1:1 versions without losing the subject or on-screen text. |
| [horror-short-video-lighting-sound](skills/horror-short-video-lighting-sound/SKILL.md) | Build horror shorts with practical lighting, silence, and sound design instead of cheap jump-scare spam. |
| [interview-video-eyeline-lighting](skills/interview-video-eyeline-lighting/SKILL.md) | Set interview eyelines, lighting, and background so subjects look natural and trustworthy on camera. |
| [kafka-streams-processing](skills/kafka-streams-processing/SKILL.md) | Process event streams with Kafka Streams state stores, windowing, and exactly-once configuration. |
| [language-learning-video-format](skills/language-learning-video-format/SKILL.md) | Format language lessons on video: slow clear speech, bilingual captions, and repetition drills. |
| [live-stream-audio-setup](skills/live-stream-audio-setup/SKILL.md) | Set up clear live-stream audio with mic gain, monitoring, ducking, and backup recording. |
| [live-stream-moderation-team](skills/live-stream-moderation-team/SKILL.md) | Build a stream moderation team with roles, tools, and streamer backup. |
| [livestream-encoder-bitrate-tuning](skills/livestream-encoder-bitrate-tuning/SKILL.md) | Tune encoder bitrate, resolution, and keyframe settings to the actual upload speed and content type. |
| [makeup-tutorial-video-lighting](skills/makeup-tutorial-video-lighting/SKILL.md) | Light makeup tutorials so colors read true on camera and viewers can match shades at home. |
| [match-cut-transition-design](skills/match-cut-transition-design/SKILL.md) | Design match cuts on shape, movement, or sound that connect scenes with intent. |
| [multicam-color-matching](skills/multicam-color-matching/SKILL.md) | Match color across cameras so cuts between angles do not shift skin tones or white balance. |
| [music-performance-video-multicam](skills/music-performance-video-multicam/SKILL.md) | Film live music with multicam coverage, clean board audio, and cuts that follow the song structure. |
| [nature-wildlife-video-ethics](skills/nature-wildlife-video-ethics/SKILL.md) | Film wildlife without baiting, crowding, or revealing sensitive locations that endanger animals. |
| [obs-scene-collection-design](skills/obs-scene-collection-design/SKILL.md) | Design an OBS scene collection with clean switching, overlays, and backup scenes for live shows. |
| [online-class-video-structure](skills/online-class-video-structure/SKILL.md) | Structure an online lesson video so learners finish it: objective, demo, practice prompt, recap. |
| [playlist-architecture-video-channel](skills/playlist-architecture-video-channel/SKILL.md) | Organize playlists as viewer journeys: entry points, order, and titles that guide binge watching. |
| [proxy-editing-workflow-large-files](skills/proxy-editing-workflow-large-files/SKILL.md) | Use proxy media to edit large 4K or raw files smoothly, then relink to full quality for export. |
| [rack-focus-shot-design](skills/rack-focus-shot-design/SKILL.md) | Design rack focus shots that shift attention between subjects with clear storytelling intent. |
| [real-estate-listing-video](skills/real-estate-listing-video/SKILL.md) | Shoot property listing videos that show true size, light, and condition without misleading buyers. |
| [recipe-video-ingredient-prep-shots](skills/recipe-video-ingredient-prep-shots/SKILL.md) | Shoot recipe videos so ingredients, quantities, and prep order are unmistakable before cooking starts. |
| [science-experiment-video-safety](skills/science-experiment-video-safety/SKILL.md) | Film science experiments with visible safety steps, honest results, and no dangerous imitation bait. |
| [series-bible-video-channel](skills/series-bible-video-channel/SKILL.md) | Write a series bible for a video channel: format rules, recurring segments, and production checklist. |
| [sign-language-inset-video](skills/sign-language-inset-video/SKILL.md) | Add a sign language inset to videos with proper size, contrast, and interpreter framing. |
| [skin-tone-color-correction-video](skills/skin-tone-color-correction-video/SKILL.md) | Correct skin tones in video across lighting conditions and diverse subjects without plastic smoothing. |
| [slow-motion-video-frame-rates](skills/slow-motion-video-frame-rates/SKILL.md) | Choose frame rates and shutter speeds for slow motion that stays sharp and flicker-free. |
| [speed-ramp-editing-technique](skills/speed-ramp-editing-technique/SKILL.md) | Use speed ramps to emphasize action peaks while keeping motion smooth and audio intentional. |
| [sponsorship-integration-video-disclosure](skills/sponsorship-integration-video-disclosure/SKILL.md) | Integrate sponsorships into videos with clear disclosure, honest claims, and separation from editorial content. |
| [stop-motion-frame-capture-rig](skills/stop-motion-frame-capture-rig/SKILL.md) | Set up stop-motion capture with locked camera, consistent light, and onion-skin workflow. |
| [stream-delay-moderation-setup](skills/stream-delay-moderation-setup/SKILL.md) | Set broadcast delay, chat filters, and moderator roles so a small team can handle raids and spoilers. |
| [street-food-video-shooting](skills/street-food-video-shooting/SKILL.md) | Film street food stalls respectfully: permission, steam and sizzle close-ups, honest prices and queues. |
| [subscriber-conversion-video-analytics](skills/subscriber-conversion-video-analytics/SKILL.md) | Measure which videos convert viewers into subscribers and why, without begging or fake incentives. |
| [testimonial-video-consent-release](skills/testimonial-video-consent-release/SKILL.md) | Collect testimonial videos with informed consent, honest editing, and clear usage rights. |
| [timelapse-video-interval-planning](skills/timelapse-video-interval-planning/SKILL.md) | Plan timelapse intervals, exposure, and duration so hours of capture become seconds of smooth motion. |
| [traffic-source-analysis-video](skills/traffic-source-analysis-video/SKILL.md) | Read traffic source reports to decide whether to make more searchable, browsable, or shareable videos. |
| [travel-video-permit-consent](skills/travel-video-permit-consent/SKILL.md) | Plan travel filming around permits, site rules, and consent so footage is usable and respectful. |
| [travel-video-route-map-animation](skills/travel-video-route-map-animation/SKILL.md) | Animate travel routes on maps so viewers understand distance, order, and transport between stops. |
| [twitch-stream-overlay-design](skills/twitch-stream-overlay-design/SKILL.md) | Design stream overlays: scenes, alerts, webcam frame, and panels that stay readable live. |
| [watch-time-cohort-analysis-video](skills/watch-time-cohort-analysis-video/SKILL.md) | Analyze watch time by viewer cohort and traffic source to find what actually retains audiences. |
| [webinar-hosting-workflow](skills/webinar-hosting-workflow/SKILL.md) | Host webinars that start on time, teach clearly, and respect attendees' time. |
| [webinar-video-production](skills/webinar-video-production/SKILL.md) | Produce a webinar recording that stays watchable after the live event: slides, speaker, and chapters. |

### Photo, audio & music production (67)

| Skill | What it does |
|---|---|
| [ai-for-musicians-practice](skills/ai-for-musicians-practice/SKILL.md) | Plan practice and analyse recordings without replacing a teacher. |
| [airflow-dag-orchestration](skills/airflow-dag-orchestration/SKILL.md) | Orchestrate data pipelines with Airflow DAGs, idempotent tasks, sensors, and backfill discipline. |
| [album-sequencing-transitions](skills/album-sequencing-transitions/SKILL.md) | Sequence an album or EP with pacing, key and tempo flow, and intentional transitions. |
| [audio-ducking-voice-music](skills/audio-ducking-voice-music/SKILL.md) | Duck music under voice automatically so narration stays intelligible without pumping artifacts. |
| [audio-interface-home-setup](skills/audio-interface-home-setup/SKILL.md) | Set up a home audio interface with drivers, buffer sizes, gain, and direct monitoring. |
| [audio-restoration-noise-cleanup](skills/audio-restoration-noise-cleanup/SKILL.md) | Restore noisy recordings with de-click, de-hum, and noise reduction while preserving voice. |
| [bassline-writing-groove](skills/bassline-writing-groove/SKILL.md) | Write basslines that lock with kick drum, outline harmony, and leave vocal space. |
| [binaural-3d-audio-recording](skills/binaural-3d-audio-recording/SKILL.md) | Record binaural audio with dummy-head or ear microphones for immersive headphone listening. |
| [black-white-photography](skills/black-white-photography/SKILL.md) | Create intentional black-and-white photos using tonal contrast, texture, and monochrome editing. |
| [blues-guitar-solo-phrasing](skills/blues-guitar-solo-phrasing/SKILL.md) | Phrase blues guitar solos with call-and-response, bends, vibrato, and space. |
| [brass-section-arranging](skills/brass-section-arranging/SKILL.md) | Arrange brass section parts with voicings, articulations, and stamina-aware ranges. |
| [character-voice-consistency-bible](skills/character-voice-consistency-bible/SKILL.md) | Document character voices so dialogue stays distinct across chapters, collaborators, and time. |
| [conference-panel-audio-capture](skills/conference-panel-audio-capture/SKILL.md) | Capture conference panels and talks with redundant recorders and speaker mic discipline. |
| [copyright-music-licensing-creators](skills/copyright-music-licensing-creators/SKILL.md) | Use music in videos and streams legally through licences, libraries, and platform tools. |
| [country-song-arrangement](skills/country-song-arrangement/SKILL.md) | Arrange an original country song with storytelling verses, band dynamics, and vocal harmony. |
| [documentary-photo-essay](skills/documentary-photo-essay/SKILL.md) | Build a truthful documentary photo essay with access, sequencing, captions, and consent. |
| [drone-aerial-photography](skills/drone-aerial-photography/SKILL.md) | Plan legal, safe drone photography with airspace checks, composition, and battery discipline. |
| [drum-programming-humanize](skills/drum-programming-humanize/SKILL.md) | Program drums that feel human with velocity, swing, ghost notes, and sample layering. |
| [duotone-photo-treatment](skills/duotone-photo-treatment/SKILL.md) | Create duotone photo treatments for campaigns, covers, and social templates. |
| [event-concert-photography](skills/event-concert-photography/SKILL.md) | Photograph concerts and live events under changing light with access rules and fast culling. |
| [fashion-editorial-photography](skills/fashion-editorial-photography/SKILL.md) | Direct a fashion editorial shoot with moodboard, styling, poses, and a coherent visual story. |
| [film-analog-photography](skills/film-analog-photography/SKILL.md) | Shoot and process 35mm or medium-format film with exposure discipline and lab communication. |
| [foley-recording-home-studio](skills/foley-recording-home-studio/SKILL.md) | Record original Foley sounds at home with props, perspective, and sync technique. |
| [freelance-invoice-late-payment](skills/freelance-invoice-late-payment/SKILL.md) | Freelance Invoice Late Payment — practical workflow for getting paid without burning the client, with quality checks and common pitfalls. |
| [freelance-podcast-editor-service](skills/freelance-podcast-editor-service/SKILL.md) | Freelance Podcast Editor Service — practical workflow for weekly shows that need reliable turnaround, with quality checks and common pitfalls. |
| [freelance-voiceover-client-work](skills/freelance-voiceover-client-work/SKILL.md) | Freelance Voiceover Client Work — practical workflow for commercial reads recorded from a home setup, with quality checks and common pitfalls. |
| [headset-audio-echo-elimination](skills/headset-audio-echo-elimination/SKILL.md) | Eliminate echo and feedback in calls by fixing speaker bleed, gain and device selection. |
| [image-licensing-stock-photos](skills/image-licensing-stock-photos/SKILL.md) | Choose stock and free images with licences that match commercial, editorial, or print use. |
| [impersonation-voice-clone-defense](skills/impersonation-voice-clone-defense/SKILL.md) | Verify urgent voice messages from family that could be cloned or impersonated. |
| [keroncong-arranging-basics](skills/keroncong-arranging-basics/SKILL.md) | Arrange keroncong-style songs with ukulele, guitar, violin, and gentle vocal phrasing. |
| [long-exposure-photography](skills/long-exposure-photography/SKILL.md) | Make long-exposure photos of water, traffic, and clouds with ND filters and stability. |
| [marketplace-listing-photo-order](skills/marketplace-listing-photo-order/SKILL.md) | Order marketplace photos so buyers grasp product, scale, variants and flaws in seconds. |
| [metal-guitar-riff-writing](skills/metal-guitar-riff-writing/SKILL.md) | Write original metal riffs with rhythm, palm muting, tuning choices, and arrangement contrast. |
| [microphone-selection-guide](skills/microphone-selection-guide/SKILL.md) | Choose the right microphone type and polar pattern for voice, instruments, and rooms. |
| [music-sync-licensing-pitch](skills/music-sync-licensing-pitch/SKILL.md) | Prepare original music for sync licensing pitches with metadata, stems, and rights clarity. |
| [musical-theatre-lyric-writing](skills/musical-theatre-lyric-writing/SKILL.md) | Write songs that advance plot, reveal character, and land rhymes an audience catches first time. |
| [narration-pacing-direction](skills/narration-pacing-direction/SKILL.md) | Direct narration pacing, emphasis, and breath so long scripts stay clear and engaging. |
| [narrative-podcast-story-structure](skills/narrative-podcast-story-structure/SKILL.md) | Structure a narrative podcast episode with scenes, stakes, narration, and ethical fact checks. |
| [newborn-family-photo-session](skills/newborn-family-photo-session/SKILL.md) | Plan a safe, gentle newborn and family photo session with posing, light, and parent communication. |
| [night-astro-photography](skills/night-astro-photography/SKILL.md) | Plan and shoot night-sky and Milky Way photos with location, exposure, and foreground composition. |
| [nocode-invoice-reminders](skills/nocode-invoice-reminders/SKILL.md) | Automate polite payment reminders that preserve client relationships. |
| [orchestra-mockup-midi](skills/orchestra-mockup-midi/SKILL.md) | Create convincing orchestral mockups with MIDI expression, articulation, and hall balance. |
| [pet-photography-session](skills/pet-photography-session/SKILL.md) | Run a relaxed pet photo session with animal handling, eye-level angles, and owner involvement. |
| [phone-speaker-microphone-test](skills/phone-speaker-microphone-test/SKILL.md) | Isolate earpiece, loudspeaker and microphone faults with recordings and call tests. |
| [photo-metadata-privacy-cleanup](skills/photo-metadata-privacy-cleanup/SKILL.md) | Remove location and device metadata from photos before public sharing. |
| [photo-printing-color-management](skills/photo-printing-color-management/SKILL.md) | Prepare photos for accurate prints with monitor calibration, paper profiles, and proofing. |
| [podcast-cover-art-design](skills/podcast-cover-art-design/SKILL.md) | Design podcast cover art that reads at thumbnail size in podcast apps. |
| [podcast-intro-outro-sound-design](skills/podcast-intro-outro-sound-design/SKILL.md) | Design original podcast intros and outros with voice, music, and sonic branding. |
| [podcast-season-planning](skills/podcast-season-planning/SKILL.md) | Plan a podcast season with audience promise, episode arcs, production calendar, and repurposing. |
| [pop-song-structure-hooks](skills/pop-song-structure-hooks/SKILL.md) | Structure an original pop song with early hooks, pre-chorus lift, and memorable repetition. |
| [raw-photo-culling-workflow](skills/raw-photo-culling-workflow/SKILL.md) | Cull and organise large RAW shoots fast with ratings, backups, and a repeatable edit pipeline. |
| [real-estate-interior-photo](skills/real-estate-interior-photo/SKILL.md) | Photograph homes and rentals accurately with straight lines, balanced windows, and honest room scale. |
| [reggae-dub-production](skills/reggae-dub-production/SKILL.md) | Produce reggae and dub tracks with offbeat rhythm, bass weight, and echo-driven mixing. |
| [remote-interview-audio-rescue](skills/remote-interview-audio-rescue/SKILL.md) | Rescue remote interview audio with cleanup, level matching, and honest repair limits. |
| [rnb-vocal-production](skills/rnb-vocal-production/SKILL.md) | Produce R&B vocals with stacking, ad-libs, tuning restraint, and intimate effects. |
| [sampling-original-chops-ethics](skills/sampling-original-chops-ethics/SKILL.md) | Chop and flip only your own or licensed audio with clearance checks and creative transformation. |
| [smartphone-photography-mastery](skills/smartphone-photography-mastery/SKILL.md) | Get deliberate, high-quality photos from a phone using light, lens choice, and clean editing. |
| [spatial-audio-mix-checks](skills/spatial-audio-mix-checks/SKILL.md) | Check spatial and immersive mixes for translation across headphones, speakers, and fold-downs. |
| [sports-action-photography](skills/sports-action-photography/SKILL.md) | Capture sharp, story-driven sports action photos with anticipation, shutter control, and safe positioning. |
| [string-quartet-writing](skills/string-quartet-writing/SKILL.md) | Write for string quartet with voice leading, bowings, and balanced dialogue between parts. |
| [travel-photography-etiquette](skills/travel-photography-etiquette/SKILL.md) | Photograph travel respectfully: consent, sacred sites, drones, and sharing locations responsibly. |
| [underwater-photography-basics](skills/underwater-photography-basics/SKILL.md) | Start underwater photography safely with housing checks, buoyancy, and colour correction. |
| [voice-assistant-privacy-controls](skills/voice-assistant-privacy-controls/SKILL.md) | Manage smart speaker recordings, wake settings, and household access. |
| [voice-demo-reel-production](skills/voice-demo-reel-production/SKILL.md) | Produce a voice-acting demo reel with varied original scripts, clean recording, and tight pacing. |
| [voice-note-communication-clarity](skills/voice-note-communication-clarity/SKILL.md) | Send voice notes people actually listen to and understand. |
| [wildlife-bird-photography](skills/wildlife-bird-photography/SKILL.md) | Photograph birds and wildlife ethically with fieldcraft, long-lens technique, and habitat context. |
| [worship-service-audio-mixing](skills/worship-service-audio-mixing/SKILL.md) | Mix live worship or community-service audio for room clarity and a clean stream feed. |

### Design specialties (68)

| Skill | What it does |
|---|---|
| [acrylic-keychain-design](skills/acrylic-keychain-design/SKILL.md) | Design acrylic keychains with cut lines, hole placement, and double-sided artwork. |
| [agent-memory-design](skills/agent-memory-design/SKILL.md) | Give an agent useful memory without hoarding personal data. |
| [agent-tool-use-design](skills/agent-tool-use-design/SKILL.md) | Design tools an AI agent can call safely and predictably. |
| [animated-social-post-design](skills/animated-social-post-design/SKILL.md) | Design animated social posts and loops that communicate before the scroll passes. |
| [business-card-design-systems](skills/business-card-design-systems/SKILL.md) | Design business cards as a small system: front, back, variants, and print-ready files. |
| [certificate-award-design](skills/certificate-award-design/SKILL.md) | Design certificates and awards that look formal, print cleanly, and handle many names. |
| [chat-interface-ui-design](skills/chat-interface-ui-design/SKILL.md) | Design chat interfaces: message bubbles, composer, reactions, and conversation states. |
| [community-challenge-design](skills/community-challenge-design/SKILL.md) | Design community challenges that motivate participation without unhealthy pressure. |
| [creature-ecology-lore-design](skills/creature-ecology-lore-design/SKILL.md) | Design fictional creatures with diet, habitat, behavior, and cultural lore that fit their world. |
| [crm-pipeline-stage-design](skills/crm-pipeline-stage-design/SKILL.md) | Design sales pipeline stages with clear entry criteria and next actions. |
| [data-table-visual-design](skills/data-table-visual-design/SKILL.md) | Design data tables that stay readable: alignment, grouping, zebra rows, and number formatting. |
| [diy-zine-making-publishing](skills/diy-zine-making-publishing/SKILL.md) | Make and distribute DIY zines with folded formats, collage layout, and small-batch copying. |
| [dynamodb-single-table-design](skills/dynamodb-single-table-design/SKILL.md) | Design DynamoDB single-table schemas with access patterns, GSIs, and key overloading. |
| [dystopian-society-design](skills/dystopian-society-design/SKILL.md) | Build a dystopian society from one controlling idea, everyday rituals, and believable compliance. |
| [empty-state-design-system](skills/empty-state-design-system/SKILL.md) | Design empty states for first use, no results, and cleared content across a product. |
| [error-state-ux-design](skills/error-state-ux-design/SKILL.md) | Design error states that explain what happened, preserve work, and offer recovery. |
| [fashion-lookbook-layout](skills/fashion-lookbook-layout/SKILL.md) | Lay out fashion lookbooks that sequence outfits, credits, and ordering information. |
| [favicon-small-size-design](skills/favicon-small-size-design/SKILL.md) | Design favicons and small icons that read clearly at 16 pixels in browser tabs. |
| [fictional-religion-ritual-design](skills/fictional-religion-ritual-design/SKILL.md) | Design fictional faiths with rituals, calendars, schisms, and everyday practice that shape characters. |
| [figma-auto-layout-mastery](skills/figma-auto-layout-mastery/SKILL.md) | Master Figma auto layout for responsive components, spacing, and handoff-ready frames. |
| [font-licensing-audit](skills/font-licensing-audit/SKILL.md) | Audit font usage and licenses across print, web, apps, and merchandise. |
| [formative-assessment-design](skills/formative-assessment-design/SKILL.md) | Design low-stakes checks that reveal misconceptions in time to act. |
| [freelance-presentation-designer](skills/freelance-presentation-designer/SKILL.md) | Freelance Presentation Designer — practical workflow for decks that must persuade in a live room, with quality checks and common pitfalls. |
| [freelance-web-designer-client-process](skills/freelance-web-designer-client-process/SKILL.md) | Freelance Web Designer Client Process — practical workflow for small business websites that must generate enquiries, with quality checks and common pitfalls. |
| [greeting-card-line-design](skills/greeting-card-line-design/SKILL.md) | Design a small greeting card line with shared style across occasions and sentiments. |
| [hangtag-price-label-design](skills/hangtag-price-label-design/SKILL.md) | Design hangtags and price labels that survive retail handling and communicate fast. |
| [haskell-functional-design](skills/haskell-functional-design/SKILL.md) | Model domains in Haskell with algebraic data types, total functions, and effects at the edges. |
| [hoodie-back-print-design](skills/hoodie-back-print-design/SKILL.md) | Design hoodie back prints that account for the hood, seams, and garment movement. |
| [kerning-tracking-refinement](skills/kerning-tracking-refinement/SKILL.md) | Refine kerning, tracking, and letter spacing for logos, headlines, and body text. |
| [loyalty-program-design-honest](skills/loyalty-program-design-honest/SKILL.md) | Design loyalty rewards customers understand, with sustainable cost per point. |
| [modal-dialog-ux-patterns](skills/modal-dialog-ux-patterns/SKILL.md) | Design modal dialogs with clear purpose, focus handling, and safe dismissal. |
| [motion-logo-sting-design](skills/motion-logo-sting-design/SKILL.md) | Animate short logo stings for video intros, outros, and social clips. |
| [mug-sublimation-design](skills/mug-sublimation-design/SKILL.md) | Design mug wraps for sublimation with seam, handle gap, and heat-safe color in mind. |
| [multilingual-typesetting-design](skills/multilingual-typesetting-design/SKILL.md) | Typeset multilingual documents handling scripts, direction, and text expansion. |
| [notebook-cover-design](skills/notebook-cover-design/SKILL.md) | Design notebook covers with spine, back cover, and interior page considerations. |
| [one-pager-pitch-design](skills/one-pager-pitch-design/SKILL.md) | Design one-page pitch sheets that explain an offer, proof, and next step at a glance. |
| [online-course-outline-design](skills/online-course-outline-design/SKILL.md) | Structure a course around learner outcomes instead of dumping everything you know. |
| [openapi-contract-first-design](skills/openapi-contract-first-design/SKILL.md) | Design APIs contract-first with OpenAPI schemas, generated clients, mock servers, and breaking-change checks. |
| [paid-community-tier-design](skills/paid-community-tier-design/SKILL.md) | Design paid community tiers that deliver distinct value without exploiting FOMO. |
| [parallax-scroll-web-design](skills/parallax-scroll-web-design/SKILL.md) | Design parallax scrolling pages with depth layers that respect performance and motion settings. |
| [phone-case-print-design](skills/phone-case-print-design/SKILL.md) | Design phone case artwork around camera cutouts, edges, and model differences. |
| [point-of-purchase-display-design](skills/point-of-purchase-display-design/SKILL.md) | Design point-of-purchase displays: counter units, shelf talkers, and floor stands. |
| [pomodoro-focus-session-design](skills/pomodoro-focus-session-design/SKILL.md) | Design Pomodoro sessions with task sizing, break discipline and distraction capture. |
| [post-event-survey-design](skills/post-event-survey-design/SKILL.md) | Design post-event surveys that yield honest, usable feedback. |
| [press-kit-visual-design](skills/press-kit-visual-design/SKILL.md) | Design visual press kits: one-sheet, logo pack, photos, and fact boxes for media use. |
| [product-catalog-layout-design](skills/product-catalog-layout-design/SKILL.md) | Design product catalogs with consistent grids, SKUs, prices, and scannable categories. |
| [responsive-logo-variants](skills/responsive-logo-variants/SKILL.md) | Create responsive logo variants that stay recognizable from billboard to favicon size. |
| [responsive-type-scale-design](skills/responsive-type-scale-design/SKILL.md) | Design responsive type scales that keep hierarchy from phone to desktop. |
| [retail-window-display-design](skills/retail-window-display-design/SKILL.md) | Design retail window displays that stop foot traffic and communicate the offer fast. |
| [rubric-design-for-teachers](skills/rubric-design-for-teachers/SKILL.md) | Build clear rubrics that make expectations and grading consistent. |
| [search-filter-ux-design](skills/search-filter-ux-design/SKILL.md) | Design search and filter interfaces with facets, sorting, and clear result feedback. |
| [settings-page-ux-design](skills/settings-page-ux-design/SKILL.md) | Design settings pages grouped by user intent with safe defaults and clear consequences. |
| [sitemap-information-architecture](skills/sitemap-information-architecture/SKILL.md) | Plan sitemaps and information architecture so content is findable and scalable. |
| [skeleton-loading-screen-design](skills/skeleton-loading-screen-design/SKILL.md) | Design skeleton loading screens and progress feedback that reduce perceived waiting. |
| [step-and-repeat-backdrop-design](skills/step-and-repeat-backdrop-design/SKILL.md) | Design step-and-repeat backdrops for events, photos, and sponsor walls. |
| [testimonial-card-visual-design](skills/testimonial-card-visual-design/SKILL.md) | Design testimonial cards and quote layouts that look credible, not fabricated. |
| [textile-pattern-colorways](skills/textile-pattern-colorways/SKILL.md) | Develop textile pattern colorways: repeat structures, palette variants, and fabric proofs. |
| [tote-bag-print-design](skills/tote-bag-print-design/SKILL.md) | Design tote bag artwork sized and placed for screen print, DTG, or sublimation. |
| [tri-fold-brochure-design](skills/tri-fold-brochure-design/SKILL.md) | Plan and design tri-fold brochures with correct panel order, folds, and reading flow. |
| [user-flow-diagram-design](skills/user-flow-diagram-design/SKILL.md) | Draw user flow diagrams that show screens, decisions, and error paths clearly. |
| [ux-microcopy-writing](skills/ux-microcopy-writing/SKILL.md) | Write UX microcopy for buttons, labels, hints, and confirmations that prevents mistakes. |
| [vector-tracing-cleanup](skills/vector-tracing-cleanup/SKILL.md) | Trace raster artwork into clean vectors with smooth paths and editable shapes. |
| [villain-motivation-design](skills/villain-motivation-design/SKILL.md) | Design antagonists with coherent goals, sympathetic logic, and methods that reveal character. |
| [wall-calendar-production-design](skills/wall-calendar-production-design/SKILL.md) | Design wall calendars with readable date grids, holidays, and twelve months of imagery. |
| [webtoon-episode-hook-design](skills/webtoon-episode-hook-design/SKILL.md) | Design webtoon episodes with opening hooks, scroll rhythm, and endings that earn the next tap. |
| [wedding-invitation-suite-design](skills/wedding-invitation-suite-design/SKILL.md) | Design a cohesive wedding invitation suite: invite, details card, RSVP, and envelope pieces. |
| [woven-patch-label-design](skills/woven-patch-label-design/SKILL.md) | Design woven patches and clothing labels within thread, size, and stitch constraints. |
| [zine-layout-production](skills/zine-layout-production/SKILL.md) | Lay out and produce a zine: page order, imposition, photocopy-friendly design, and binding. |

### Indonesian UMKM & local business (51)

| Skill | What it does |
|---|---|
| [aluminium-kaca-partisi](skills/aluminium-kaca-partisi/SKILL.md) | Run an aluminium and glass workshop: measurement, tempered-glass advice, frames, installation, and safety. |
| [bengkel-mobil-umum](skills/bengkel-mobil-umum/SKILL.md) | Run a general car workshop: job cards, estimate approval, parts sourcing, road tests, and service reminders. |
| [bengkel-sepeda](skills/bengkel-sepeda/SKILL.md) | Operate a bicycle workshop: tune-ups, brake and gear setup, spare parts, and safety checks for school riders. |
| [cuci-mobil-motor-detailing](skills/cuci-mobil-motor-detailing/SKILL.md) | Run a vehicle wash and detailing business: wash packages, interior care, water use, queue times, and paint-safe technique. |
| [curtain-blind-installation-care](skills/curtain-blind-installation-care/SKILL.md) | Measure, mount, and maintain curtains and blinds for light control, privacy, and child safety. |
| [depot-air-minum-isi-ulang](skills/depot-air-minum-isi-ulang/SKILL.md) | Run a refill drinking-water depot: filtration maintenance, sanitation, gallon handling, delivery, and quality testing. |
| [dimsum-mentai-rumahan](skills/dimsum-mentai-rumahan/SKILL.md) | Run a home dimsum business: filling consistency, steaming, mentai torching safety, frozen packs, and pre-orders. |
| [florist-buket-bunga-segar](skills/florist-buket-bunga-segar/SKILL.md) | Run a fresh-flower florist: conditioning, bouquet recipes, event orders, same-day delivery, and waste reduction. |
| [fotokopi-atk-center](skills/fotokopi-atk-center/SKILL.md) | Operate a copy and stationery shop: machine upkeep, paper stock, document privacy, binding, and school-season planning. |
| [gerobak-martabak-manis-telor](skills/gerobak-martabak-manis-telor/SKILL.md) | Operate a martabak cart: batter resting, filling portions, pan temperature, egg-martabak hygiene, and evening peak flow. |
| [jasa-bor-sumur-air](skills/jasa-bor-sumur-air/SKILL.md) | Operate a water-well drilling service: site assessment, depth pricing, water-quality honesty, pump installation, and safety. |
| [jasa-cuci-sepatu-tas](skills/jasa-cuci-sepatu-tas/SKILL.md) | Run a shoe and bag cleaning service: material checks, stain expectations, drying, odour care, and pickup tracking. |
| [jasa-dekorasi-lamaran](skills/jasa-dekorasi-lamaran/SKILL.md) | Operate an engagement and wedding-decoration service: themes, venue checks, flower freshness, setup timing, and portfolio honesty. |
| [jasa-pindah-rumah-pickup](skills/jasa-pindah-rumah-pickup/SKILL.md) | Run a house-moving pickup service: volume estimation, packing help, loading safety, route pricing, and damage records. |
| [jasa-titip-belanja-pasar](skills/jasa-titip-belanja-pasar/SKILL.md) | Operate a market personal-shopping service: order lists, price transparency, freshness checks, delivery windows, and fees. |
| [kedai-ayam-geprek-sambal](skills/kedai-ayam-geprek-sambal/SKILL.md) | Operate a smashed fried-chicken stall: breading SOP, sambal levels, rice portions, oil management, and combo pricing. |
| [kedai-seafood-kaki-lima](skills/kedai-seafood-kaki-lima/SKILL.md) | Operate a street seafood eatery: sourcing, cold chain, sauce choices, portion by weight, and waste control. |
| [mie-ayam-pangsit-stall](skills/mie-ayam-pangsit-stall/SKILL.md) | Run a chicken-noodle stall: noodle texture, seasoned oil, chicken topping, broth, dumplings, and lunch-rush flow. |
| [percetakan-undangan-banner](skills/percetakan-undangan-banner/SKILL.md) | Run a print shop for invitations and banners: file checks, proofing, paper choices, finishing, and deadline management. |
| [rental-alat-kamera-lensa](skills/rental-alat-kamera-lensa/SKILL.md) | Operate a camera and lens rental: condition checks, deposits, sensor care, booking calendars, and late fees. |
| [rental-gaun-kebaya](skills/rental-gaun-kebaya/SKILL.md) | Run a gown and kebaya rental: fitting, cleaning, alteration limits, deposits, and event-date booking. |
| [rental-mobil-harian](skills/rental-mobil-harian/SKILL.md) | Run a daily car-rental business: vehicle checks, renter verification, deposits, insurance clarity, and handover records. |
| [rental-motor-harian](skills/rental-motor-harian/SKILL.md) | Operate a motorcycle-rental service: licence checks, helmets, maintenance, deposits, and return inspection. |
| [rumah-makan-nasi-padang](skills/rumah-makan-nasi-padang/SKILL.md) | Operate a small Padang-style eatery: rendang and side-dish batching, display hygiene, portion costing, and takeaway packs. |
| [sablon-kaos-custom](skills/sablon-kaos-custom/SKILL.md) | Operate a custom T-shirt printing business: artwork checks, size charts, ink or transfer method, sample approval, and bulk orders. |
| [servis-hp-ganti-layar](skills/servis-hp-ganti-layar/SKILL.md) | Run a phone-repair counter: intake checks, data-privacy consent, spare-part quality tiers, warranty terms, and pickup verification. |
| [servis-kulkas-mesin-cuci](skills/servis-kulkas-mesin-cuci/SKILL.md) | Run a home-appliance repair service: call-out triage, refrigerant safety, spare parts, home-visit conduct, and warranty. |
| [servis-laptop-komputer](skills/servis-laptop-komputer/SKILL.md) | Operate a laptop and PC repair service: diagnostics, backup warnings, upgrade advice, parts sourcing, and service reports. |
| [servis-sepeda-listrik](skills/servis-sepeda-listrik/SKILL.md) | Run an e-bike service point: battery safety, motor diagnostics, brake checks, and honest range advice. |
| [sewa-tenda-kursi-acara](skills/sewa-tenda-kursi-acara/SKILL.md) | Run an event-equipment rental: inventory counts, delivery scheduling, setup safety, cleaning, and damage deposits. |
| [stall-es-teh-jus-buah](skills/stall-es-teh-jus-buah/SKILL.md) | Run an iced-tea and fruit-juice stall: brewing, fruit ripeness, ice safety, sugar levels, and cup-size pricing. |
| [stall-seblak-camilan-pedas](skills/stall-seblak-camilan-pedas/SKILL.md) | Run a seblak snack stall: topping inventory, broth seasoning, spice levels, frozen-stock rotation, and hygienic serving. |
| [tambal-ban-vulkanisir](skills/tambal-ban-vulkanisir/SKILL.md) | Operate a tyre-repair stall: puncture assessment, safe repair limits, pressure checks, and roadside-service pricing. |
| [toko-alat-olahraga-lokal](skills/toko-alat-olahraga-lokal/SKILL.md) | Operate a local sports-goods shop: sizing help, racket stringing, team orders, and seasonal stock. |
| [toko-bangunan-material](skills/toko-bangunan-material/SKILL.md) | Operate a building-materials store: cement and steel storage, delivery scheduling, contractor accounts, and price updates. |
| [toko-buku-alat-tulis](skills/toko-buku-alat-tulis/SKILL.md) | Operate a book and stationery shop: school lists, exam-season stock, book condition, and reading corners. |
| [toko-mainananak-edukasi](skills/toko-mainananak-edukasi/SKILL.md) | Run an educational toy shop: age labelling, safety checks, battery policies, and gift wrapping. |
| [toko-oleh-oleh-daerah](skills/toko-oleh-oleh-daerah/SKILL.md) | Operate a regional souvenir food shop: shelf life, supplier consistency, gift packs, and tourist-season stock. |
| [toko-pakan-ternak-unggas](skills/toko-pakan-ternak-unggas/SKILL.md) | Run a livestock-feed store: feed freshness, species-specific advice limits, bulk storage, and farmer credit care. |
| [toko-parfum-refill](skills/toko-parfum-refill/SKILL.md) | Run a refill-perfume shop: scent libraries, bottle hygiene, concentration honesty, and skin-safety guidance. |
| [toko-sepatu-sandal-lokal](skills/toko-sepatu-sandal-lokal/SKILL.md) | Operate a local footwear shop: size runs, fit advice, repair referrals, and school-shoe seasons. |
| [toko-tanaman-hias-bibit](skills/toko-tanaman-hias-bibit/SKILL.md) | Operate an ornamental-plant and seedling shop: watering routines, pest checks, pot sizes, and care instructions. |
| [toko-tas-koper-travel](skills/toko-tas-koper-travel/SKILL.md) | Run a bag and luggage shop: zipper and wheel checks, cabin-size guidance, repair services, and travel seasons. |
| [tukang-jahit-permak](skills/tukang-jahit-permak/SKILL.md) | Run a tailor and alteration service: fitting notes, measurement records, fabric care, deadlines, and pricing by task. |
| [tukang-kayu-mebel-custom](skills/tukang-kayu-mebel-custom/SKILL.md) | Operate a custom wood-furniture workshop: design sketches, timber choices, deposits, finishing, and delivery. |
| [tukang-las-pagar-kanopi](skills/tukang-las-pagar-kanopi/SKILL.md) | Operate a welding workshop for gates and canopies: site measurement, material grades, deposits, fabrication, and installation safety. |
| [vehicle-rental-inspection](skills/vehicle-rental-inspection/SKILL.md) | Rent vehicles without disputes by inspecting, photographing, and clarifying insurance and fuel terms. |
| [warkop-roti-bakar-indomie](skills/warkop-roti-bakar-indomie/SKILL.md) | Operate a coffee stall with toast and instant noodles: drink consistency, snack portions, seating turnover, and late-night rules. |
| [warung-bubur-ayam-sarapan](skills/warung-bubur-ayam-sarapan/SKILL.md) | Operate a breakfast chicken-porridge stall: early prep, topping portions, takeaway packaging, and fast morning service. |
| [warung-pecel-lele-lamongan](skills/warung-pecel-lele-lamongan/SKILL.md) | Run a Lamongan-style fried catfish stall: fish freshness, sambal, lalapan washing, frying order, and night operations. |
| [warung-sate-ayam-kambing](skills/warung-sate-ayam-kambing/SKILL.md) | Run a satay stall: meat preparation, skewer portioning, charcoal grilling, peanut-sauce batching, and peak-hour queue flow. |

### Marketing, sales & e-commerce (56)

| Skill | What it does |
|---|---|
| [ai-for-sales-reps-prep](skills/ai-for-sales-reps-prep/SKILL.md) | Prepare for sales calls with research summaries and honest talk tracks. |
| [cohort-retention-analysis](skills/cohort-retention-analysis/SKILL.md) | Measure how groups of users or customers return over time, by signup period. |
| [content-lead-magnet-planning](skills/content-lead-magnet-planning/SKILL.md) | Plan a useful lead magnet that earns emails without bait-and-switch. |
| [creator-pricing-honest](skills/creator-pricing-honest/SKILL.md) | Price creator work from costs, time, and value without deceptive anchoring. |
| [crm-follow-up-cadence](skills/crm-follow-up-cadence/SKILL.md) | Build a respectful follow-up cadence across email, call and message with a clear stop. |
| [crm-lead-qualification-score](skills/crm-lead-qualification-score/SKILL.md) | Score leads on fit and intent so follow-up goes to real opportunities first. |
| [crm-win-loss-review](skills/crm-win-loss-review/SKILL.md) | Review won and lost deals to fix pricing, product and sales process gaps. |
| [customer-retention-cohort](skills/customer-retention-cohort/SKILL.md) | Measure retention by signup cohort to see if customers actually come back. |
| [ecommerce-checkout-friction-audit](skills/ecommerce-checkout-friction-audit/SKILL.md) | Audit checkout steps, fields and payment options that lose ready buyers. |
| [ecommerce-product-page-trust-signals](skills/ecommerce-product-page-trust-signals/SKILL.md) | Add genuine trust signals: real reviews, policies, contact and proof of fulfilment. |
| [ecommerce-product-page-ui](skills/ecommerce-product-page-ui/SKILL.md) | Design e-commerce product pages that answer price, variants, delivery, and trust questions. |
| [ecommerce-upsell-post-purchase](skills/ecommerce-upsell-post-purchase/SKILL.md) | Offer relevant post-purchase add-ons without blocking order confirmation. |
| [email-abandoned-cart-honest](skills/email-abandoned-cart-honest/SKILL.md) | Recover abandoned carts with helpful reminders, not fake scarcity or dark patterns. |
| [email-account-takeover-recovery](skills/email-account-takeover-recovery/SKILL.md) | Recover a compromised email account and stop it being used to reset everything else. |
| [email-inbox-zero-triage-system](skills/email-inbox-zero-triage-system/SKILL.md) | Process email to zero with decide-once rules, templates and scheduled processing blocks. |
| [email-segmentation-basics](skills/email-segmentation-basics/SKILL.md) | Segment email lists by behaviour and interest so messages stay relevant. |
| [email-welcome-sequence](skills/email-welcome-sequence/SKILL.md) | Write a welcome email sequence that orients, helps and sells softly. |
| [freelance-seo-audit-service](skills/freelance-seo-audit-service/SKILL.md) | Freelance SEO Audit Service — practical workflow for practical search fixes for local and niche sites, with quality checks and common pitfalls. |
| [google-search-ads-keyword-intent](skills/google-search-ads-keyword-intent/SKILL.md) | Group search keywords by buying intent and match ad copy to the query. |
| [google-shopping-feed-quality](skills/google-shopping-feed-quality/SKILL.md) | Clean a product feed so Shopping listings show correct price, stock and images. |
| [influencer-outreach-brief-honest](skills/influencer-outreach-brief-honest/SKILL.md) | Outreach to creators with clear pay, deliverables, disclosure and usage rights. |
| [instagram-reels-product-hook](skills/instagram-reels-product-hook/SKILL.md) | Hook Reels viewers with a real product moment, then deliver proof and details. |
| [marketplace-flash-sale-planning](skills/marketplace-flash-sale-planning/SKILL.md) | Plan a flash sale with real stock, margin floor and fulfilment capacity. |
| [marketplace-return-rate-reduction](skills/marketplace-return-rate-reduction/SKILL.md) | Diagnose and reduce returns from sizing, damage, description and expectation gaps. |
| [marketplace-review-reply-system](skills/marketplace-review-reply-system/SKILL.md) | Reply to marketplace reviews helpfully, fix issues and learn from patterns. |
| [marketplace-search-keyword-mapping](skills/marketplace-search-keyword-mapping/SKILL.md) | Map buyer search phrases to titles and attributes without keyword stuffing. |
| [marketplace-seller-scam-defense](skills/marketplace-seller-scam-defense/SKILL.md) | Sell on marketplaces without falling for fake payment, courier, or overpayment tricks. |
| [marketplace-shipping-cost-clarity](skills/marketplace-shipping-cost-clarity/SKILL.md) | Set weight, dimensions and shipping options so buyers see true delivery cost. |
| [marketplace-shop-decoration-trust](skills/marketplace-shop-decoration-trust/SKILL.md) | Design a marketplace shop front that signals legitimacy and helps navigation. |
| [marketplace-variation-structure](skills/marketplace-variation-structure/SKILL.md) | Structure size, colour and bundle variations so stock and price stay clear. |
| [meta-ads-audience-exclusion](skills/meta-ads-audience-exclusion/SKILL.md) | Exclude existing buyers and irrelevant audiences to stop wasted Meta ad spend. |
| [meta-ads-creative-testing](skills/meta-ads-creative-testing/SKILL.md) | Test Meta ad creatives one variable at a time with a set budget and decision rule. |
| [nocode-crm-automation](skills/nocode-crm-automation/SKILL.md) | Automate CRM follow-ups without spamming or losing the human touch. |
| [pricing-anchor-honest](skills/pricing-anchor-honest/SKILL.md) | Use price anchoring with real comparison options, never invented was-prices. |
| [pricing-bundle-margin-check](skills/pricing-bundle-margin-check/SKILL.md) | Check bundle pricing covers product, packing, fees and delivery subsidy. |
| [pricing-discount-calendar](skills/pricing-discount-calendar/SKILL.md) | Plan discounts across the year so promos stay profitable and believable. |
| [pricing-price-increase-communication](skills/pricing-price-increase-communication/SKILL.md) | Communicate a price rise early, clearly and with grandfathering where fair. |
| [referral-program-economics](skills/referral-program-economics/SKILL.md) | Design a referral offer both sides value, with fraud checks and clear terms. |
| [retail-sales-associate-skills](skills/retail-sales-associate-skills/SKILL.md) | Retail Sales Associate Skills — practical workflow for helpful floor selling without pressure, with quality checks and common pitfalls. |
| [sales-demo-story-flow](skills/sales-demo-story-flow/SKILL.md) | Demo a product as a story of the buyer workflow, not a feature tour. |
| [sales-discovery-call-structure](skills/sales-discovery-call-structure/SKILL.md) | Run a discovery call that uncovers need, budget, timeline and decision process. |
| [sales-objection-handling-honest](skills/sales-objection-handling-honest/SKILL.md) | Handle price, timing and trust objections with evidence, not pressure. |
| [sales-proposal-structure](skills/sales-proposal-structure/SKILL.md) | Write proposals that restate the problem, scope, price and terms without ambiguity. |
| [seo-internal-linking-audit](skills/seo-internal-linking-audit/SKILL.md) | Audit internal links so important pages get context, clicks and crawl paths. |
| [seo-local-landing-page](skills/seo-local-landing-page/SKILL.md) | Create a genuine local landing page for a service area you actually serve. |
| [seo-product-page-copy](skills/seo-product-page-copy/SKILL.md) | Write product pages that answer buyer questions and rank for specific searches. |
| [seo-topic-cluster-planning](skills/seo-topic-cluster-planning/SKILL.md) | Plan pillar and cluster articles around real customer questions, not keyword volume alone. |
| [social-commerce-comment-to-order](skills/social-commerce-comment-to-order/SKILL.md) | Turn social comments into orders with clear pinned info and respectful follow-up. |
| [social-commerce-live-host-script](skills/social-commerce-live-host-script/SKILL.md) | Script a live selling session with demos, honest stock calls and clear ordering steps. |
| [social-commerce-product-demo-short](skills/social-commerce-product-demo-short/SKILL.md) | Make a short product demo video that shows use, limits and result without exaggeration. |
| [subscription-retention-save-flow](skills/subscription-retention-save-flow/SKILL.md) | Build a cancellation save flow that helps without trapping subscribers. |
| [tiktok-affiliate-creator-brief](skills/tiktok-affiliate-creator-brief/SKILL.md) | Brief affiliate creators with product facts, commission terms and disclosure rules. |
| [ugc-content-permission-workflow](skills/ugc-content-permission-workflow/SKILL.md) | Collect customer photos and reviews with permission, credit and honest selection. |
| [whatsapp-broadcast-consent](skills/whatsapp-broadcast-consent/SKILL.md) | Send WhatsApp broadcasts only to opted-in customers with easy opt-out. |
| [whatsapp-catalog-merchandising](skills/whatsapp-catalog-merchandising/SKILL.md) | Build a WhatsApp Business catalog with clear items, prices and ordering flow. |
| [youtube-ads-skippable-creative](skills/youtube-ads-skippable-creative/SKILL.md) | Make skippable YouTube ads that earn attention in five seconds honestly. |

### Coding, frameworks & tools (49)

| Skill | What it does |
|---|---|
| [ansible-configuration-management](skills/ansible-configuration-management/SKILL.md) | Configure servers idempotently with Ansible roles, handlers, vault, and check-mode discipline. |
| [argocd-gitops-delivery](skills/argocd-gitops-delivery/SKILL.md) | Deliver Kubernetes apps with Argo CD, app-of-apps structure, sync waves, and drift detection. |
| [astro-content-sites](skills/astro-content-sites/SKILL.md) | Build fast Astro content sites with islands, content collections, and zero-JS by default. |
| [astronomy-solar-system-study](skills/astronomy-solar-system-study/SKILL.md) | Compare planets, orbits, and seasons using scale models and observational reasoning. |
| [audience-trust-repair](skills/audience-trust-repair/SKILL.md) | Repair trust after a creator mistake with accountability instead of spin. |
| [bios-uefi-boot-order-repair](skills/bios-uefi-boot-order-repair/SKILL.md) | Restore correct boot order and UEFI settings when a PC boots to the wrong drive or setup screen. |
| [c-embedded-systems-programming](skills/c-embedded-systems-programming/SKILL.md) | Write embedded C with fixed buffers, interrupt discipline, and hardware abstraction layers. |
| [capacitor-hybrid-mobile](skills/capacitor-hybrid-mobile/SKILL.md) | Wrap web apps for iOS and Android with Capacitor plugins, native bridges, and store-ready builds. |
| [cassandra-wide-column-modeling](skills/cassandra-wide-column-modeling/SKILL.md) | Model Cassandra tables query-first with partition keys, clustering order, and compaction awareness. |
| [clickhouse-analytics-queries](skills/clickhouse-analytics-queries/SKILL.md) | Run fast ClickHouse analytics with MergeTree design, materialized views, and columnar query habits. |
| [cpp-modern-memory-safety](skills/cpp-modern-memory-safety/SKILL.md) | Write modern C++ with RAII, smart pointers, spans, and sanitizers to prevent memory bugs. |
| [cypress-e2e-testing](skills/cypress-e2e-testing/SKILL.md) | Write reliable Cypress suites with network stubbing, custom commands, and flake discipline. |
| [dbt-analytics-engineering](skills/dbt-analytics-engineering/SKILL.md) | Build dbt projects with layered models, tests, documentation, and slim CI for warehouse transforms. |
| [deno-runtime-services](skills/deno-runtime-services/SKILL.md) | Build Deno services with explicit permissions, web-standard APIs, and TypeScript without a build step. |
| [dotnet-maui-cross-platform](skills/dotnet-maui-cross-platform/SKILL.md) | Build .NET MAUI apps sharing C# and XAML across Android, iOS, Windows, and macOS with platform handlers. |
| [drizzle-orm-typescript](skills/drizzle-orm-typescript/SKILL.md) | Use Drizzle for SQL-close TypeScript queries, schema-as-code, and lightweight migrations. |
| [elasticsearch-search-tuning](skills/elasticsearch-search-tuning/SKILL.md) | Tune Elasticsearch mappings, analyzers, relevance scoring, and shard sizing for real search quality. |
| [elixir-phoenix-realtime](skills/elixir-phoenix-realtime/SKILL.md) | Build fault-tolerant Phoenix apps with LiveView, channels, presence, and OTP supervision. |
| [fastify-node-apis](skills/fastify-node-apis/SKILL.md) | Build fast Fastify APIs with schema validation, plugins, and encapsulated route contexts. |
| [feature-flags-experimentation](skills/feature-flags-experimentation/SKILL.md) | Release safely with feature flags, gradual rollouts, kill switches, and experiment hygiene. |
| [github-actions-workflows](skills/github-actions-workflows/SKILL.md) | Build GitHub Actions pipelines with caching, matrix builds, OIDC deploys, and least-privilege tokens. |
| [gitlab-ci-pipelines](skills/gitlab-ci-pipelines/SKILL.md) | Design GitLab CI pipelines with stages, rules, artifacts, and protected environments. |
| [hibernate-jpa-patterns](skills/hibernate-jpa-patterns/SKILL.md) | Use Hibernate/JPA with fetch plans, batching, and transaction boundaries that survive production load. |
| [hono-edge-apis](skills/hono-edge-apis/SKILL.md) | Build portable Hono APIs that run on edge runtimes, workers, and Node from one codebase. |
| [ios-storage-system-data-reduction](skills/ios-storage-system-data-reduction/SKILL.md) | Shrink bloated iOS System Data safely without erasing the phone. |
| [ios-uikit-legacy-apps](skills/ios-uikit-legacy-apps/SKILL.md) | Maintain UIKit apps with view-controller discipline, Auto Layout, and gradual SwiftUI adoption. |
| [jest-testing-react-apps](skills/jest-testing-react-apps/SKILL.md) | Test React apps with Jest and Testing Library by querying what users see and do. |
| [jetpack-compose-android-ui](skills/jetpack-compose-android-ui/SKILL.md) | Build Android UIs with Jetpack Compose state hoisting, navigation, and recomposition discipline. |
| [kotlin-multiplatform-shared-code](skills/kotlin-multiplatform-shared-code/SKILL.md) | Share business logic across Android and iOS with Kotlin Multiplatform expect/actual and clean module boundaries. |
| [nats-messaging-systems](skills/nats-messaging-systems/SKILL.md) | Build lightweight messaging with NATS core, JetStream persistence, and request-reply patterns. |
| [nestjs-modular-apis](skills/nestjs-modular-apis/SKILL.md) | Build NestJS APIs with modules, dependency injection, guards, pipes, and tested providers. |
| [nuxt-vue-fullstack](skills/nuxt-vue-fullstack/SKILL.md) | Build Nuxt apps with file routing, server routes, SSR data fetching, and modules. |
| [oauth2-oidc-integration](skills/oauth2-oidc-integration/SKILL.md) | Integrate OAuth 2.0 and OpenID Connect with authorization code flow, PKCE, and token validation discipline. |
| [pact-contract-testing](skills/pact-contract-testing/SKILL.md) | Prevent integration breakage with consumer-driven Pact contracts verified in provider CI. |
| [prisma-orm-data-modeling](skills/prisma-orm-data-modeling/SKILL.md) | Model data with Prisma schema, relations, migrations, and query patterns that avoid N+1 traps. |
| [prometheus-grafana-observability](skills/prometheus-grafana-observability/SKILL.md) | Instrument services with Prometheus metrics, alert rules, and Grafana dashboards tied to SLOs. |
| [property-based-testing-hypothesis](skills/property-based-testing-hypothesis/SKILL.md) | Find edge cases automatically with Hypothesis strategies, shrinking, and invariant properties. |
| [pulumi-infrastructure-code](skills/pulumi-infrastructure-code/SKILL.md) | Define cloud infrastructure in real languages with Pulumi stacks, components, and policy checks. |
| [python-django-rest-apis](skills/python-django-rest-apis/SKILL.md) | Build maintainable Django REST Framework APIs with serializers, permissions, pagination, and query discipline. |
| [python-flask-microservices](skills/python-flask-microservices/SKILL.md) | Structure small Flask services with app factories, blueprints, config from environment, and health checks. |
| [qt-desktop-applications](skills/qt-desktop-applications/SKILL.md) | Build cross-platform Qt desktop apps with signals and slots, models, and installer packaging. |
| [react-native-expo-workflow](skills/react-native-expo-workflow/SKILL.md) | Ship React Native apps with Expo, EAS builds, OTA updates, and native module discipline. |
| [remix-fullstack-web](skills/remix-fullstack-web/SKILL.md) | Build Remix apps with loaders, actions, nested routes, and progressive enhancement. |
| [ruby-on-rails-apps](skills/ruby-on-rails-apps/SKILL.md) | Build Rails apps with convention-driven models, background jobs, and safe migrations. |
| [rust-async-tokio-services](skills/rust-async-tokio-services/SKILL.md) | Build cancellable, backpressure-aware async Rust services with Tokio tasks, channels, and timeouts. |
| [sqlalchemy-orm-patterns](skills/sqlalchemy-orm-patterns/SKILL.md) | Use SQLAlchemy 2.0 style with sessions, eager loading, and unit-of-work discipline. |
| [storybook-component-workshops](skills/storybook-component-workshops/SKILL.md) | Develop UI components in Storybook with stories as documentation, interaction tests, and visual checks. |
| [vitest-unit-testing](skills/vitest-unit-testing/SKILL.md) | Write fast Vitest suites with mocking, fake timers, coverage gates, and watch-mode discipline. |
| [wpf-windows-desktop-apps](skills/wpf-windows-desktop-apps/SKILL.md) | Build WPF apps with MVVM, data binding, commands, and responsive async UI patterns. |

### Data, AI & automation (44)

| Skill | What it does |
|---|---|
| [ab-test-readout](skills/ab-test-readout/SKILL.md) | Read an experiment result honestly, including uncertainty and guardrails. |
| [agent-human-in-loop](skills/agent-human-in-loop/SKILL.md) | Place human checkpoints where agent mistakes would be costly. |
| [ai-chatbot-privacy-habits](skills/ai-chatbot-privacy-habits/SKILL.md) | Use AI chatbots helpfully without leaking passwords, IDs, or other people private data. |
| [ai-for-architects-briefs](skills/ai-for-architects-briefs/SKILL.md) | Use AI to explore briefs and massing options before design development. |
| [ai-for-chefs-menu-costing](skills/ai-for-chefs-menu-costing/SKILL.md) | Cost recipes and plan menus with real prices and allergen care. |
| [ai-for-civil-engineers-reports](skills/ai-for-civil-engineers-reports/SKILL.md) | Draft inspection and progress reports faster without faking observations. |
| [ai-for-librarians-cataloging](skills/ai-for-librarians-cataloging/SKILL.md) | Speed cataloging and reader advisory while keeping records accurate. |
| [ai-for-logistics-dispatchers](skills/ai-for-logistics-dispatchers/SKILL.md) | Support dispatch decisions with summaries and exception alerts. |
| [ai-for-marketing-analysts](skills/ai-for-marketing-analysts/SKILL.md) | Speed up campaign analysis while keeping attribution honest. |
| [ai-for-nurses-shift-notes](skills/ai-for-nurses-shift-notes/SKILL.md) | Use AI to tidy handover notes while keeping clinical judgement human. |
| [ai-for-pharmacists-education](skills/ai-for-pharmacists-education/SKILL.md) | Draft clear medicine education materials that a pharmacist verifies. |
| [ai-for-product-managers](skills/ai-for-product-managers/SKILL.md) | Use AI for synthesis and drafting while keeping product judgement yours. |
| [ai-for-social-workers-admin](skills/ai-for-social-workers-admin/SKILL.md) | Reduce paperwork burden while protecting client confidentiality. |
| [ai-for-ux-researchers](skills/ai-for-ux-researchers/SKILL.md) | Assist transcription and synthesis without replacing participant voices. |
| [ai-for-veterinarians-admin](skills/ai-for-veterinarians-admin/SKILL.md) | Draft discharge instructions and reminders verified by the clinical team. |
| [anomaly-detection-operations](skills/anomaly-detection-operations/SKILL.md) | Spot unusual operational signals while keeping alert fatigue under control. |
| [churn-prediction-workflow](skills/churn-prediction-workflow/SKILL.md) | Predict which customers may leave, then act helpfully rather than punitively. |
| [customer-segmentation-clustering](skills/customer-segmentation-clustering/SKILL.md) | Group customers by behaviour into segments a team can actually act on. |
| [data-breach-response-checklist](skills/data-breach-response-checklist/SKILL.md) | Respond when a service announces a breach involving your email or password. |
| [data-cleaning-audit](skills/data-cleaning-audit/SKILL.md) | Audit a messy dataset before analysis, documenting every fix so results stay reproducible. |
| [data-storytelling-presentation](skills/data-storytelling-presentation/SKILL.md) | Present analysis as a clear story with evidence, not a chart dump. |
| [dataset-labeling-quality](skills/dataset-labeling-quality/SKILL.md) | Run a labeling effort whose labels you can defend. |
| [demand-forecasting-retail](skills/demand-forecasting-retail/SKILL.md) | Forecast product demand by store or channel, including promos and stock-outs. |
| [fraud-detection-signals](skills/fraud-detection-signals/SKILL.md) | Combine signals to flag likely fraud while protecting honest customers. |
| [funnel-conversion-analysis](skills/funnel-conversion-analysis/SKILL.md) | Find where people drop out of a multi-step process and size each leak. |
| [geospatial-data-mapping](skills/geospatial-data-mapping/SKILL.md) | Map locations responsibly, from coverage areas to delivery density. |
| [llm-evaluation-harness](skills/llm-evaluation-harness/SKILL.md) | Evaluate language-model outputs with repeatable tests instead of spot checks. |
| [ml-experiment-tracking](skills/ml-experiment-tracking/SKILL.md) | Record experiments so results are comparable and reproducible. |
| [ml-feature-engineering](skills/ml-feature-engineering/SKILL.md) | Turn raw data into model features that are available at prediction time. |
| [ml-model-monitoring-drift](skills/ml-model-monitoring-drift/SKILL.md) | Watch a deployed model for data drift, decay, and silent failure. |
| [multi-agent-handoff](skills/multi-agent-handoff/SKILL.md) | Coordinate specialised agents with clear contracts and handoffs. |
| [nocode-lead-routing](skills/nocode-lead-routing/SKILL.md) | Route new leads to the right person fast, fairly, and measurably. |
| [nocode-report-automation](skills/nocode-report-automation/SKILL.md) | Automate recurring reports so humans spend time interpreting, not copying. |
| [price-elasticity-analysis](skills/price-elasticity-analysis/SKILL.md) | Estimate how demand responds to price changes without fooling yourself. |
| [prompt-pattern-decomposition](skills/prompt-pattern-decomposition/SKILL.md) | Break a large task into checked sub-steps an AI or agent can do reliably. |
| [prompt-pattern-self-critique](skills/prompt-pattern-self-critique/SKILL.md) | Use a critique-and-revise loop to catch errors before delivery. |
| [prompt-pattern-structured-output](skills/prompt-pattern-structured-output/SKILL.md) | Get machine-readable output from a model reliably, with validation. |
| [rag-document-chunking](skills/rag-document-chunking/SKILL.md) | Split documents for retrieval so answers cite the right passage. |
| [recommender-system-basics](skills/recommender-system-basics/SKILL.md) | Build a first recommender that is useful, explainable, and not manipulative. |
| [sentiment-analysis-brand](skills/sentiment-analysis-brand/SKILL.md) | Track how people talk about a brand, with sarcasm and language caveats. |
| [spreadsheet-data-validation](skills/spreadsheet-data-validation/SKILL.md) | Build spreadsheets that resist bad input and explain themselves. |
| [survey-data-analysis](skills/survey-data-analysis/SKILL.md) | Analyse questionnaire responses without overstating what a biased sample can say. |
| [text-classification-workflow](skills/text-classification-workflow/SKILL.md) | Classify messages, tickets, or reviews into categories with measured accuracy. |
| [time-series-forecasting](skills/time-series-forecasting/SKILL.md) | Forecast a metric over time with backtests and honest uncertainty bands. |

### Education, subjects & exams (52)

| Skill | What it does |
|---|---|
| [academic-presentation-skills](skills/academic-presentation-skills/SKILL.md) | Present research or class projects clearly with slides that support, not replace, speech. |
| [active-recall-practice-system](skills/active-recall-practice-system/SKILL.md) | Replace rereading with self-testing: blank-page recall, questions, and teach-back. |
| [biology-ecosystems-food-webs](skills/biology-ecosystems-food-webs/SKILL.md) | Trace energy flow, trophic levels, and disturbance effects in food webs. |
| [biology-genetics-punnett-study](skills/biology-genetics-punnett-study/SKILL.md) | Predict offspring genotypes and phenotypes for monohybrid and dihybrid crosses. |
| [bookmark-library-curation](skills/bookmark-library-curation/SKILL.md) | Curate bookmarks into a searchable library instead of an ever-growing dump folder. |
| [calculus-limits-intuition](skills/calculus-limits-intuition/SKILL.md) | Understand limits graphically, numerically, and algebraically before derivative rules. |
| [chemistry-periodic-table-study](skills/chemistry-periodic-table-study/SKILL.md) | Read groups, periods, and trends to predict element behaviour instead of memorising blindly. |
| [chemistry-stoichiometry-practice](skills/chemistry-stoichiometry-practice/SKILL.md) | Convert between mass, moles, and particles using balanced equations and molar mass. |
| [citation-integrity-paraphrasing](skills/citation-integrity-paraphrasing/SKILL.md) | Paraphrase, quote, and cite sources honestly in school and university work. |
| [critical-thinking-fallacies-study](skills/critical-thinking-fallacies-study/SKILL.md) | Spot logical fallacies and evaluate arguments in media and school texts. |
| [debate-preparation-school](skills/debate-preparation-school/SKILL.md) | Build cases, evidence, and rebuttals for school debate formats ethically. |
| [differentiated-instruction-planning](skills/differentiated-instruction-planning/SKILL.md) | Adapt content, process, and product for varied readiness without lowering goals. |
| [earth-science-plate-tectonics](skills/earth-science-plate-tectonics/SKILL.md) | Link plate boundaries to earthquakes, volcanoes, and landforms with map evidence. |
| [english-grammar-tenses-drills](skills/english-grammar-tenses-drills/SKILL.md) | Choose and form English tenses accurately from time clues and context. |
| [english-vocabulary-building-system](skills/english-vocabulary-building-system/SKILL.md) | Grow usable vocabulary through word families, collocations, and spaced review. |
| [essay-exam-planning](skills/essay-exam-planning/SKILL.md) | Plan and write timed exam essays with structure under pressure. |
| [exam-day-strategy-legitimate](skills/exam-day-strategy-legitimate/SKILL.md) | Plan sleep, materials, timing, and in-exam pacing for honest best performance. |
| [fractions-decimals-mastery](skills/fractions-decimals-mastery/SKILL.md) | Master equivalence, operations, and estimation with fractions, decimals, and percents. |
| [geography-climate-zones-study](skills/geography-climate-zones-study/SKILL.md) | Classify climates from temperature and rainfall data and explain their causes. |
| [geometry-proof-writing-drills](skills/geometry-proof-writing-drills/SKILL.md) | Build two-column and paragraph proofs step by step from given facts to conclusion. |
| [group-study-session-facilitation](skills/group-study-session-facilitation/SKILL.md) | Run peer study groups that teach, quiz, and stay on task. |
| [history-timeline-building](skills/history-timeline-building/SKILL.md) | Organise events into timelines that show causation, not just chronology. |
| [homework-routine-support](skills/homework-routine-support/SKILL.md) | Support children's homework with a set time and place, planning skills, and help that builds independence. |
| [homework-routine-system](skills/homework-routine-system/SKILL.md) | Build a sustainable daily homework routine for students and families. |
| [indonesian-grammar-tata-bahasa](skills/indonesian-grammar-tata-bahasa/SKILL.md) | Master Indonesian affixes, sentence structure, and effective sentences (kalimat efektif). |
| [library-research-skills](skills/library-research-skills/SKILL.md) | Search catalogues and databases with keywords, filters, and citation chasing. |
| [linear-equations-drills](skills/linear-equations-drills/SKILL.md) | Solve one- and two-step equations and inequalities with balance reasoning and checks. |
| [literature-novel-character-study](skills/literature-novel-character-study/SKILL.md) | Track character development, motivation, and relationships across a novel. |
| [literature-poetry-analysis](skills/literature-poetry-analysis/SKILL.md) | Analyse imagery, sound, structure, and theme in poems with textual evidence. |
| [math-exam-error-log](skills/math-exam-error-log/SKILL.md) | Classify and fix recurring math mistakes from marked work and practice tests. |
| [multiple-choice-test-strategy](skills/multiple-choice-test-strategy/SKILL.md) | Approach multiple-choice items with elimination, evidence, and pacing discipline. |
| [paragraph-writing-cohesion](skills/paragraph-writing-cohesion/SKILL.md) | Write unified paragraphs with topic sentences, support, and smooth transitions. |
| [physics-electric-circuits-study](skills/physics-electric-circuits-study/SKILL.md) | Analyse series and parallel circuits with Ohm's law, Kirchhoff rules, and power. |
| [physics-kinematics-graphs](skills/physics-kinematics-graphs/SKILL.md) | Read position-time and velocity-time graphs to extract velocity, acceleration, and displacement. |
| [pomodoro-study-sessions](skills/pomodoro-study-sessions/SKILL.md) | Use timed focus blocks with planned breaks to sustain deep study. |
| [probability-counting-basics](skills/probability-counting-basics/SKILL.md) | Count outcomes with trees, tables, permutations, and combinations for school probability. |
| [public-speaking-student-confidence](skills/public-speaking-student-confidence/SKILL.md) | Build speaking confidence through graded practice and structure. |
| [reading-comprehension-strategies](skills/reading-comprehension-strategies/SKILL.md) | Answer literal, inferential, and evaluative questions from passages efficiently. |
| [research-source-evaluation](skills/research-source-evaluation/SKILL.md) | Judge credibility, bias, and relevance of sources for academic work. |
| [salary-negotiation-research](skills/salary-negotiation-research/SKILL.md) | Salary Negotiation Research — practical workflow for preparing a pay conversation with market evidence, with quality checks and common pitfalls. |
| [scholarship-search-planning](skills/scholarship-search-planning/SKILL.md) | Find and apply for scholarships systematically without falling for scams. |
| [school-organization-backpack-system](skills/school-organization-backpack-system/SKILL.md) | Organise materials, deadlines, and digital files so nothing gets lost. |
| [science-lab-report-writing](skills/science-lab-report-writing/SKILL.md) | Write clear lab reports: question, method, data, analysis, and honest conclusions. |
| [spaced-repetition-schedule](skills/spaced-repetition-schedule/SKILL.md) | Plan expanding review intervals so material survives past the exam week. |
| [study-motivation-habit-building](skills/study-motivation-habit-building/SKILL.md) | Build study habits through cues, small wins, and environment design. |
| [teacher-assistant-classroom-support](skills/teacher-assistant-classroom-support/SKILL.md) | Teacher Assistant Classroom Support — practical workflow for helping learners without doing the work, with quality checks and common pitfalls. |
| [teaching-explain-like-check](skills/teaching-explain-like-check/SKILL.md) | Explain concepts clearly and verify understanding with targeted questions. |
| [text-expander-snippet-library](skills/text-expander-snippet-library/SKILL.md) | Build text-expansion snippets for emails, support replies and forms with safe triggers. |
| [thesis-statement-workshop](skills/thesis-statement-workshop/SKILL.md) | Craft arguable, specific thesis statements that structure an entire essay. |
| [tutoring-session-planning](skills/tutoring-session-planning/SKILL.md) | Plan one-to-one tutoring that diagnoses gaps and builds independence. |
| [university-application-essay-honest](skills/university-application-essay-honest/SKILL.md) | Write authentic application essays in your own voice with real experiences. |
| [vocabulary-spaced-repetition-system](skills/vocabulary-spaced-repetition-system/SKILL.md) | Build a spaced-repetition vocabulary system that sticks beyond the app. |

### Languages & communication (43)

| Skill | What it does |
|---|---|
| [apology-letter-writing](skills/apology-letter-writing/SKILL.md) | Write a sincere apology letter that owns harm and offers repair. |
| [balinese-language-etiquette](skills/balinese-language-etiquette/SKILL.md) | Speak Balinese with attention to speech levels and ceremonial courtesy. |
| [batak-toba-language-basics](skills/batak-toba-language-basics/SKILL.md) | Learn Batak Toba greetings, kinship terms, and everyday conversation. |
| [betawi-dialect-communication](skills/betawi-dialect-communication/SKILL.md) | Understand and use Betawi dialect naturally in Jakarta-area conversation. |
| [cantonese-learning-plan](skills/cantonese-learning-plan/SKILL.md) | Learn spoken Cantonese tones and everyday phrases for Hong Kong and Guangdong connections. |
| [complaint-letter-writing-polite](skills/complaint-letter-writing-polite/SKILL.md) | Write firm, polite complaint letters that get problems solved. |
| [conversation-partner-practice](skills/conversation-partner-practice/SKILL.md) | Run productive language conversation sessions with a partner or tutor. |
| [dayak-ngaju-language-basics](skills/dayak-ngaju-language-basics/SKILL.md) | Begin Ngaju Dayak language learning with community respect in Central Kalimantan. |
| [dictation-listening-practice](skills/dictation-listening-practice/SKILL.md) | Train precise listening through dictation and error analysis. |
| [dutch-learning-plan](skills/dutch-learning-plan/SKILL.md) | Learn Dutch for family heritage, study, work, or life in the Netherlands and Flanders. |
| [eulogy-writing-sensitive](skills/eulogy-writing-sensitive/SKILL.md) | Write a eulogy that honours a life with honesty and tenderness. |
| [foreshadowing-payoff-tracking](skills/foreshadowing-payoff-tracking/SKILL.md) | Plant clues, promises, and motifs early and track them to satisfying payoffs. |
| [formal-indonesian-letter-writing](skills/formal-indonesian-letter-writing/SKILL.md) | Write formal Indonesian letters for institutions, schools, and offices. |
| [giving-constructive-feedback-words](skills/giving-constructive-feedback-words/SKILL.md) | Give feedback that is specific, kind, and actually usable. |
| [graduation-speech-writing](skills/graduation-speech-writing/SKILL.md) | Write a graduation speech that celebrates without cliches. |
| [hindi-learning-plan](skills/hindi-learning-plan/SKILL.md) | Learn spoken Hindi for family, travel, work, or media enjoyment. |
| [idiom-translation-handling](skills/idiom-translation-handling/SKILL.md) | Translate idioms and expressions by meaning, not word for word. |
| [invented-language-naming-systems](skills/invented-language-naming-systems/SKILL.md) | Create naming systems for people and places that sound coherent, distinct, and pronounceable. |
| [italian-learning-plan](skills/italian-learning-plan/SKILL.md) | Learn Italian for travel, family, food culture, or work with a speaking-first plan. |
| [javanese-ngoko-krama-basics](skills/javanese-ngoko-krama-basics/SKILL.md) | Use Javanese speech levels appropriately, from ngoko to krama inggil. |
| [journaling-in-target-language](skills/journaling-in-target-language/SKILL.md) | Write a daily journal in your target language to build active vocabulary. |
| [language-exchange-safety-etiquette](skills/language-exchange-safety-etiquette/SKILL.md) | Set up language exchanges that are safe, fair, and effective. |
| [master-of-ceremonies-scripting](skills/master-of-ceremonies-scripting/SKILL.md) | Script and deliver MC work that keeps events smooth and lively. |
| [meeting-facilitation-language](skills/meeting-facilitation-language/SKILL.md) | Use facilitation language that keeps meetings focused and inclusive. |
| [panel-discussion-moderation](skills/panel-discussion-moderation/SKILL.md) | Moderate panel discussions that stay balanced, sharp, and on time. |
| [paraphrasing-summarizing-skills](skills/paraphrasing-summarizing-skills/SKILL.md) | Paraphrase and summarise accurately for study, work, and conversation. |
| [phone-call-etiquette-professional](skills/phone-call-etiquette-professional/SKILL.md) | Handle professional phone calls clearly, politely, and efficiently. |
| [portuguese-learning-plan](skills/portuguese-learning-plan/SKILL.md) | Learn Portuguese, choosing Brazilian or European variants deliberately. |
| [pronunciation-minimal-pairs-drills](skills/pronunciation-minimal-pairs-drills/SKILL.md) | Fix confusing sound pairs with focused minimal-pair pronunciation drills. |
| [reading-aloud-fluency-practice](skills/reading-aloud-fluency-practice/SKILL.md) | Build fluency, phrasing, and confidence by reading aloud daily. |
| [receiving-criticism-calmly](skills/receiving-criticism-calmly/SKILL.md) | Receive criticism without shutting down or counterattacking. |
| [russian-learning-plan](skills/russian-learning-plan/SKILL.md) | Learn Russian from Cyrillic literacy to everyday conversation. |
| [saying-no-politely-boundaries](skills/saying-no-politely-boundaries/SKILL.md) | Say no clearly and kindly without over-explaining or guilt. |
| [shadowing-listening-drills](skills/shadowing-listening-drills/SKILL.md) | Use shadowing to improve listening, rhythm, and pronunciation in any language. |
| [sibi-sign-language-basics](skills/sibi-sign-language-basics/SKILL.md) | Learn SIBI, the Indonesian sign system used in many schools, and how it differs from BISINDO. |
| [small-talk-skills](skills/small-talk-skills/SKILL.md) | Make friendly small talk without awkwardness at work and social events. |
| [sundanese-learning-plan](skills/sundanese-learning-plan/SKILL.md) | Learn conversational Sundanese for daily life in West Java with polite registers. |
| [tagalog-learning-plan](skills/tagalog-learning-plan/SKILL.md) | Learn Tagalog conversation for Filipino friends, family, work, or travel. |
| [thai-learning-plan](skills/thai-learning-plan/SKILL.md) | Learn spoken Thai with tones and polite particles from day one. |
| [thank-you-note-writing](skills/thank-you-note-writing/SKILL.md) | Write thank-you notes that feel personal for gifts, help, and opportunities. |
| [turkish-learning-plan](skills/turkish-learning-plan/SKILL.md) | Learn Turkish vowel harmony and agglutinative suffixes through speaking practice. |
| [vietnamese-learning-plan](skills/vietnamese-learning-plan/SKILL.md) | Learn Vietnamese tones, pronouns, and everyday conversation systematically. |
| [wedding-toast-speech-writing](skills/wedding-toast-speech-writing/SKILL.md) | Write a warm, tight wedding toast that honours the couple. |

### Career, freelance & workplace (45)

| Skill | What it does |
|---|---|
| [amigurumi-plush-construction](skills/amigurumi-plush-construction/SKILL.md) | Crochet amigurumi plush toys with tight stitches, shaped parts, and secure assembly. |
| [barista-workplace-skills](skills/barista-workplace-skills/SKILL.md) | Barista Workplace Skills — practical workflow for consistent drinks during a morning rush, with quality checks and common pitfalls. |
| [career-portfolio-evidence-log](skills/career-portfolio-evidence-log/SKILL.md) | Career Portfolio Evidence Log — practical workflow for proof of work ready for any review, with quality checks and common pitfalls. |
| [childcare-worker-daily-routines](skills/childcare-worker-daily-routines/SKILL.md) | Childcare Worker Daily Routines — practical workflow for predictable days that keep children secure, with quality checks and common pitfalls. |
| [cleaning-staff-quality-checks](skills/cleaning-staff-quality-checks/SKILL.md) | Cleaning Staff Quality Checks — practical workflow for repeatable cleanliness in offices and rentals, with quality checks and common pitfalls. |
| [construction-site-safety-briefing](skills/construction-site-safety-briefing/SKILL.md) | Construction Site Safety Briefing — practical workflow for daily toolbox talks workers actually hear, with quality checks and common pitfalls. |
| [customer-support-ticket-triage](skills/customer-support-ticket-triage/SKILL.md) | Customer Support Ticket Triage — practical workflow for sorting support queues by harm and urgency, with quality checks and common pitfalls. |
| [delivery-driver-route-planning](skills/delivery-driver-route-planning/SKILL.md) | Delivery Driver Route Planning — practical workflow for multi-stop routes that finish on time, with quality checks and common pitfalls. |
| [elder-care-companion-work](skills/elder-care-companion-work/SKILL.md) | Elder Care Companion Work — practical workflow for dignified support at home, with quality checks and common pitfalls. |
| [electrician-apprentice-career](skills/electrician-apprentice-career/SKILL.md) | Electrician Apprentice Career — practical workflow for learning the trade safely under supervision, with quality checks and common pitfalls. |
| [factory-quality-inspector-basics](skills/factory-quality-inspector-basics/SKILL.md) | Factory Quality Inspector Basics — practical workflow for catching defects before they ship, with quality checks and common pitfalls. |
| [freelance-bookkeeper-clients](skills/freelance-bookkeeper-clients/SKILL.md) | Freelance Bookkeeper Clients — practical workflow for monthly records for small shops and sole traders, with quality checks and common pitfalls. |
| [freelance-client-discovery-call](skills/freelance-client-discovery-call/SKILL.md) | Freelance Client Discovery Call — practical workflow for qualifying projects in thirty minutes, with quality checks and common pitfalls. |
| [freelance-contract-scope-creep](skills/freelance-contract-scope-creep/SKILL.md) | Freelance Contract Scope Creep — practical workflow for stopping unpaid extras politely, with quality checks and common pitfalls. |
| [freelance-copywriter-niche](skills/freelance-copywriter-niche/SKILL.md) | Freelance Copywriter Niche — practical workflow for selling pages and emails for one clear market, with quality checks and common pitfalls. |
| [freelance-data-entry-quality](skills/freelance-data-entry-quality/SKILL.md) | Freelance Data Entry Quality — practical workflow for accurate bulk entry from messy source files, with quality checks and common pitfalls. |
| [freelance-illustrator-commissions](skills/freelance-illustrator-commissions/SKILL.md) | Freelance Illustrator Commissions — practical workflow for paid custom artwork with clear usage rights, with quality checks and common pitfalls. |
| [freelance-portfolio-case-study](skills/freelance-portfolio-case-study/SKILL.md) | Freelance Portfolio Case Study — practical workflow for proof pieces that win similar work, with quality checks and common pitfalls. |
| [freelance-rate-calculation](skills/freelance-rate-calculation/SKILL.md) | Price freelance work from costs, time, and taxes instead of copying random rates. Education only, not financial advice. |
| [freelance-retainer-packages](skills/freelance-retainer-packages/SKILL.md) | Freelance Retainer Packages — practical workflow for predictable monthly income from packages, with quality checks and common pitfalls. |
| [freelance-spreadsheet-consultant](skills/freelance-spreadsheet-consultant/SKILL.md) | Freelance Spreadsheet Consultant — practical workflow for operational sheets owners can maintain alone, with quality checks and common pitfalls. |
| [freelance-subcontracting-team](skills/freelance-subcontracting-team/SKILL.md) | Freelance Subcontracting Team — practical workflow for scaling beyond solo capacity safely, with quality checks and common pitfalls. |
| [hotel-front-desk-service](skills/hotel-front-desk-service/SKILL.md) | Hotel Front Desk Service — practical workflow for calm check-ins and problem recovery, with quality checks and common pitfalls. |
| [hybrid-work-schedule-planning](skills/hybrid-work-schedule-planning/SKILL.md) | Hybrid Work Schedule Planning — practical workflow for office days that serve collaboration, not habit, with quality checks and common pitfalls. |
| [internship-to-job-conversion](skills/internship-to-job-conversion/SKILL.md) | Internship To Job Conversion — practical workflow for turning a placement into an offer, with quality checks and common pitfalls. |
| [job-application-tracking-system](skills/job-application-tracking-system/SKILL.md) | Job Application Tracking System — practical workflow for a search run like a pipeline, with quality checks and common pitfalls. |
| [mechanic-apprentice-career](skills/mechanic-apprentice-career/SKILL.md) | Mechanic Apprentice Career — practical workflow for workshop learning without costly mistakes, with quality checks and common pitfalls. |
| [nurse-shift-handover](skills/nurse-shift-handover/SKILL.md) | Nurse Shift Handover — practical workflow for safe transfer of patient information, with quality checks and common pitfalls. |
| [one-on-one-meeting-manager](skills/one-on-one-meeting-manager/SKILL.md) | One-on-One Meeting Manager — practical workflow for regular private meetings that build trust, with quality checks and common pitfalls. |
| [performance-review-self-assessment](skills/performance-review-self-assessment/SKILL.md) | Performance Review Self-Assessment — practical workflow for evidence-based reviews without bragging or shrinking, with quality checks and common pitfalls. |
| [plumber-apprentice-career](skills/plumber-apprentice-career/SKILL.md) | Plumber Apprentice Career — practical workflow for building diagnostic habits on real jobs, with quality checks and common pitfalls. |
| [professional-networking-events](skills/professional-networking-events/SKILL.md) | Professional Networking Events — practical workflow for meeting people without being transactional, with quality checks and common pitfalls. |
| [promotion-case-building](skills/promotion-case-building/SKILL.md) | Promotion Case Building — practical workflow for showing readiness for the next level, with quality checks and common pitfalls. |
| [raja-ampat-remote-trip-planning](skills/raja-ampat-remote-trip-planning/SKILL.md) | Plan a remote Raja Ampat trip covering permits, homestays, boat transfers, cash, and low-impact reef behaviour. |
| [remote-onboarding-new-hire](skills/remote-onboarding-new-hire/SKILL.md) | Remote Onboarding New Hire — practical workflow for first 30 days for a fully remote employee, with quality checks and common pitfalls. |
| [remote-team-async-communication](skills/remote-team-async-communication/SKILL.md) | Remote Team Async Communication — practical workflow for distributed teams across time zones, with quality checks and common pitfalls. |
| [restaurant-server-service-skills](skills/restaurant-server-service-skills/SKILL.md) | Restaurant Server Service Skills — practical workflow for attentive tables without hovering, with quality checks and common pitfalls. |
| [salary-negotiation-preparation](skills/salary-negotiation-preparation/SKILL.md) | Prepare evidence and a range before discussing pay, without bluffing or burning bridges. Education only, not financial advice. |
| [security-guard-report-writing](skills/security-guard-report-writing/SKILL.md) | Security Guard Report Writing — practical workflow for incident reports that hold up later, with quality checks and common pitfalls. |
| [shift-work-sleep-scheduling](skills/shift-work-sleep-scheduling/SKILL.md) | Shift Work Sleep Scheduling — practical workflow for rotating shifts with protected rest, with quality checks and common pitfalls. |
| [virtual-assistant-inbox-management](skills/virtual-assistant-inbox-management/SKILL.md) | Virtual Assistant Inbox Management — practical workflow for executive inboxes kept at a trusted zero, with quality checks and common pitfalls. |
| [warehouse-picker-accuracy](skills/warehouse-picker-accuracy/SKILL.md) | Warehouse Picker Accuracy — practical workflow for fast picking with near-zero mis-ships, with quality checks and common pitfalls. |
| [workplace-boundaries-burnout-prevention](skills/workplace-boundaries-burnout-prevention/SKILL.md) | Workplace Boundaries Burnout Prevention — practical workflow for sustainable pace during heavy seasons, with quality checks and common pitfalls. |
| [workplace-chat-etiquette](skills/workplace-chat-etiquette/SKILL.md) | Workplace Chat Etiquette — practical workflow for fast messaging without creating noise or offence, with quality checks and common pitfalls. |
| [workplace-phishing-reporting-culture](skills/workplace-phishing-reporting-culture/SKILL.md) | Build a no-blame workplace habit of reporting suspicious messages quickly. |

### Money & personal finance education (54)

| Skill | What it does |
|---|---|
| [big-purchase-saving-plan](skills/big-purchase-saving-plan/SKILL.md) | Save for a large purchase in stages with a target date and price checks. Education only, not financial advice. |
| [bill-calendar-due-date-system](skills/bill-calendar-due-date-system/SKILL.md) | Map every bill's due date and amount so late fees and service cutoffs stop surprising you. Education only, not financial advice. |
| [bpjs-ketenagakerjaan-education](skills/bpjs-ketenagakerjaan-education/SKILL.md) | Understand employment social security programs: JHT, JP, JKK, JKM, and JKP basics. Education only, not financial advice. |
| [buy-now-vs-wait-decision](skills/buy-now-vs-wait-decision/SKILL.md) | Decide whether to buy now, wait for a sale, or skip, using need, price history, and cash position. Education only, not financial advice. |
| [compound-interest-explained](skills/compound-interest-explained/SKILL.md) | See how returns earn returns over time, in savings and in debt, with simple examples. Education only, not financial advice. |
| [couples-money-conversation](skills/couples-money-conversation/SKILL.md) | Talk about income, debt, and goals with a partner without blame or secrecy. Education only, not financial advice. |
| [creator-revenue-diversification](skills/creator-revenue-diversification/SKILL.md) | Reduce dependence on one platform or sponsor with a realistic income mix. |
| [credit-card-basics-education](skills/credit-card-basics-education/SKILL.md) | Learn how billing cycles, grace periods, limits, and minimum payments work before using a card. Education only, not financial advice. |
| [credit-card-interest-math](skills/credit-card-interest-math/SKILL.md) | Calculate how revolving balances grow so the true cost of carrying debt is clear. Education only, not financial advice. |
| [deposito-time-deposit-education](skills/deposito-time-deposit-education/SKILL.md) | Compare deposito rates, penalties, tax, and deposit insurance before locking money away. Education only, not financial advice. |
| [digital-product-refund-policy](skills/digital-product-refund-policy/SKILL.md) | Write refund policies for digital products that are fair and clearly communicated. |
| [discount-promo-math-checks](skills/discount-promo-math-checks/SKILL.md) | Verify percentage discounts, cashback caps, and minimum spends before a promo decides for you. Education only, not financial advice. |
| [diversification-explained](skills/diversification-explained/SKILL.md) | Spread risk across assets and income sources so one failure cannot wipe out a plan. Education only, not financial advice. |
| [e-wallet-fee-comparison](skills/e-wallet-fee-comparison/SKILL.md) | Compare e-wallet top-up, transfer, and withdrawal fees so small charges stop adding up. Education only, not financial advice. |
| [e-wallet-fraud-prevention](skills/e-wallet-fraud-prevention/SKILL.md) | Protect e-wallet balances from fake top-ups, QR tricks, and account drain attempts. |
| [fake-investment-red-flags](skills/fake-investment-red-flags/SKILL.md) | Recognise guaranteed-profit schemes and unlicensed investment offers before money is sent. Education only, not financial advice. |
| [fifty-thirty-twenty-rule](skills/fifty-thirty-twenty-rule/SKILL.md) | Use needs, wants, and savings percentages as a starting lens, then adapt them to local costs. Education only, not financial advice. |
| [financial-statement-reading-basics](skills/financial-statement-reading-basics/SKILL.md) | Read income statements, balance sheets, and cash flow at a beginner level before judging a company. Education only, not financial advice. |
| [first-paycheck-plan](skills/first-paycheck-plan/SKILL.md) | Decide what your first salary must cover before lifestyle upgrades claim it. Education only, not financial advice. |
| [gig-work-income-tracking](skills/gig-work-income-tracking/SKILL.md) | Track platform gig earnings, costs, and taxes so hourly profit is visible. Education only, not financial advice. |
| [government-bond-sbn-education](skills/government-bond-sbn-education/SKILL.md) | Understand Indonesian retail government securities, coupons, tenor, and official purchase channels. Education only, not financial advice. |
| [high-interest-debt-priority](skills/high-interest-debt-priority/SKILL.md) | Rank debts by cost and risk so extra payments cut the most expensive burden first. Education only, not financial advice. |
| [household-shared-expenses](skills/household-shared-expenses/SKILL.md) | Split rent, food, and utilities fairly among housemates or family with a clear record. Education only, not financial advice. |
| [illegal-online-loan-risks](skills/illegal-online-loan-risks/SKILL.md) | Understand pinjol ilegal dangers: data theft, threats, and runaway charges, and safer alternatives. Education only, not financial advice. |
| [index-fund-education](skills/index-fund-education/SKILL.md) | Learn what index funds track, their fees, and tracking difference, without hype. Education only, not financial advice. |
| [inflation-purchasing-power](skills/inflation-purchasing-power/SKILL.md) | Understand why idle cash loses buying power and how prices change planning. Education only, not financial advice. |
| [kids-allowance-money-lessons](skills/kids-allowance-money-lessons/SKILL.md) | Teach children saving, waiting, and choosing with a small regular allowance. Education only, not financial advice. |
| [life-insurance-types-education](skills/life-insurance-types-education/SKILL.md) | Compare term, whole life, endowment, and unit-linked structures and their costs. Education only, not financial advice. |
| [minimum-payment-trap](skills/minimum-payment-trap/SKILL.md) | See why paying only the minimum stretches debt for years and how to escape it. Education only, not financial advice. |
| [money-market-fund-education](skills/money-market-fund-education/SKILL.md) | Learn how reksadana pasar uang works, its risks, fees, and settlement timing. Education only, not financial advice. |
| [npwp-registration-education](skills/npwp-registration-education/SKILL.md) | Learn who needs a tax ID, how registration works, and how to keep tax data updated. Education only, not financial advice. |
| [online-loan-scam-spotting](skills/online-loan-scam-spotting/SKILL.md) | Avoid illegal online lenders that harvest contacts and demand upfront fees. |
| [online-shopping-scam-checks](skills/online-shopping-scam-checks/SKILL.md) | Spot fake shops, fake transfer proofs, and phishing links before paying online. Education only, not financial advice. |
| [overtime-income-planning](skills/overtime-income-planning/SKILL.md) | Treat overtime as variable income so fixed commitments never depend on extra hours. Education only, not financial advice. |
| [payslip-reading-indonesia](skills/payslip-reading-indonesia/SKILL.md) | Understand gross pay, allowances, BPJS and tax deductions, and take-home pay on a payslip. Education only, not financial advice. |
| [ponzi-scheme-recognition](skills/ponzi-scheme-recognition/SKILL.md) | Understand how Ponzi schemes pay early members with new members' money until collapse. Education only, not financial advice. |
| [pph21-employee-tax-education](skills/pph21-employee-tax-education/SKILL.md) | Understand how employee income tax is withheld, TER rates, and annual reconciliation basics. Education only, not financial advice. |
| [price-comparison-shopping](skills/price-comparison-shopping/SKILL.md) | Compare total cost across sellers, including shipping, fees, and warranty, before buying. Education only, not financial advice. |
| [refund-return-consumer-rights](skills/refund-return-consumer-rights/SKILL.md) | Use seller policies and Indonesian consumer protection channels when goods are faulty or misdescribed. Education only, not financial advice. |
| [risk-return-investing-basics](skills/risk-return-investing-basics/SKILL.md) | Match investment risk to time horizon and loss capacity before choosing any product. Education only, not financial advice. |
| [selling-unused-items-guide](skills/selling-unused-items-guide/SKILL.md) | Turn unused belongings into money safely with honest listings and meetup care. Education only, not financial advice. |
| [side-income-idea-validation](skills/side-income-idea-validation/SKILL.md) | Test a legitimate side-income idea cheaply before spending on stock, ads, or courses. Education only, not financial advice. |
| [sinking-funds-planning](skills/sinking-funds-planning/SKILL.md) | Save gradually for predictable irregular costs like school fees, repairs, and celebrations. Education only, not financial advice. |
| [stock-dividend-basics-education](skills/stock-dividend-basics-education/SKILL.md) | Understand dividend yield, cum and ex dates, tax, and why price adjusts after payment. Education only, not financial advice. |
| [student-budgeting-dorm-life](skills/student-budgeting-dorm-life/SKILL.md) | Stretch a student allowance across food, transport, data, and study needs away from home. Education only, not financial advice. |
| [thr-bonus-windfall-planning](skills/thr-bonus-windfall-planning/SKILL.md) | Plan holiday allowance and bonuses before they arrive so they cover needs and goals. Education only, not financial advice. |
| [thriller-suspense-escalation](skills/thriller-suspense-escalation/SKILL.md) | Escalate thriller tension with deadlines, narrowing options, and costs that keep rising. |
| [travel-insurance-comparison](skills/travel-insurance-comparison/SKILL.md) | Compare travel insurance by medical cover, evacuation, exclusions, activities, and claim process. |
| [umkm-final-tax-education](skills/umkm-final-tax-education/SKILL.md) | Learn the basics of final income tax for small businesses, turnover records, and official payment. Education only, not financial advice. |
| [unit-price-grocery-math](skills/unit-price-grocery-math/SKILL.md) | Compare groceries by price per gram, litre, or piece to see real value. Education only, not financial advice. |
| [vehicle-insurance-education](skills/vehicle-insurance-education/SKILL.md) | Understand all-risk versus total-loss-only cover, deductibles, and claim steps for vehicles. Education only, not financial advice. |
| [warranty-receipt-organization](skills/warranty-receipt-organization/SKILL.md) | Store receipts and warranty cards so claims succeed months later. Education only, not financial advice. |
| [weekly-cash-allowance-system](skills/weekly-cash-allowance-system/SKILL.md) | Cap flexible spending with a weekly allowance so daily choices stay visible. Education only, not financial advice. |
| [zero-based-budgeting](skills/zero-based-budgeting/SKILL.md) | Give every rupiah a planned job so income minus planned outflows equals zero, without forcing spending. Education only, not financial advice. |

### Health, fitness & wellness (53)

| Skill | What it does |
|---|---|
| [active-commuting-habits](skills/active-commuting-habits/SKILL.md) | General wellness guidance on walking or cycling part of everyday journeys, with safe, practical habits and clear limits. |
| [balance-training-exercises](skills/balance-training-exercises/SKILL.md) | General wellness guidance on practising steadiness near support for everyday confidence, with safe, practical habits and clear limits. |
| [balanced-plate-meal-building](skills/balanced-plate-meal-building/SKILL.md) | General wellness guidance on composing meals with vegetables, protein, and staples, with safe, practical habits and clear limits. |
| [bedroom-sleep-environment](skills/bedroom-sleep-environment/SKILL.md) | General wellness guidance on making the bedroom cool, dark, and quiet, with safe, practical habits and clear limits. |
| [beginner-gym-etiquette-guide](skills/beginner-gym-etiquette-guide/SKILL.md) | General wellness guidance on sharing equipment and space respectfully, with safe, practical habits and clear limits. |
| [bleeding-control-awareness](skills/bleeding-control-awareness/SKILL.md) | General wellness guidance on basic awareness for severe bleeding until help arrives, with safe, practical habits and clear limits. |
| [bodyweight-exercise-progression](skills/bodyweight-exercise-progression/SKILL.md) | General wellness guidance on progressing push-ups, squats, rows, and hinges without equipment, with safe, practical habits and clear limits. |
| [breakfast-routine-nutrition](skills/breakfast-routine-nutrition/SKILL.md) | General wellness guidance on building a morning meal that fits appetite and schedule, with safe, practical habits and clear limits. |
| [breathing-exercises-relaxation](skills/breathing-exercises-relaxation/SKILL.md) | General wellness guidance on slow breathing practices for calming everyday stress, with safe, practical habits and clear limits. |
| [burns-and-scalds-awareness](skills/burns-and-scalds-awareness/SKILL.md) | General wellness guidance on first response awareness for minor and serious burns, with safe, practical habits and clear limits. |
| [cardio-training-zones-education](skills/cardio-training-zones-education/SKILL.md) | General wellness guidance on understanding easy, moderate, and hard effort by feel, with safe, practical habits and clear limits. |
| [choking-response-awareness](skills/choking-response-awareness/SKILL.md) | General wellness guidance on recognising choking and knowing to act and call for help, with safe, practical habits and clear limits. |
| [cooking-methods-healthier-choices](skills/cooking-methods-healthier-choices/SKILL.md) | General wellness guidance on choosing grilling, steaming, air-frying, and other methods, with safe, practical habits and clear limits. |
| [core-strengthening-basics](skills/core-strengthening-basics/SKILL.md) | General wellness guidance on training trunk muscles for posture and lifting support, with safe, practical habits and clear limits. |
| [dance-fitness-workouts](skills/dance-fitness-workouts/SKILL.md) | General wellness guidance on using music and simple choreography for enjoyable cardio, with safe, practical habits and clear limits. |
| [dumbbell-training-safety](skills/dumbbell-training-safety/SKILL.md) | General wellness guidance on basic dumbbell handling, setup, and load selection, with safe, practical habits and clear limits. |
| [egg-cooking-methods](skills/egg-cooking-methods/SKILL.md) | Master boiled, fried, scrambled, poached, and steamed eggs with reliable timing and texture control. |
| [exercise-form-checking](skills/exercise-form-checking/SKILL.md) | General wellness guidance on reviewing technique with video and simple cues, with safe, practical habits and clear limits. |
| [fiber-rich-eating-habits](skills/fiber-rich-eating-habits/SKILL.md) | General wellness guidance on adding fibre gradually through familiar foods, with safe, practical habits and clear limits. |
| [flexibility-stretching-routine](skills/flexibility-stretching-routine/SKILL.md) | General wellness guidance on gentle stretching for comfortable everyday range of motion, with safe, practical habits and clear limits. |
| [gratitude-journaling-wellness](skills/gratitude-journaling-wellness/SKILL.md) | General wellness guidance on a brief reflective writing habit for perspective, with safe, practical habits and clear limits. |
| [grocery-shopping-nutrition-labels](skills/grocery-shopping-nutrition-labels/SKILL.md) | General wellness guidance on reading labels to compare packaged foods, with safe, practical habits and clear limits. |
| [healthy-snacking-ideas](skills/healthy-snacking-ideas/SKILL.md) | General wellness guidance on planning satisfying snacks that support energy, with safe, practical habits and clear limits. |
| [hiking-fitness-preparation](skills/hiking-fitness-preparation/SKILL.md) | General wellness guidance on preparing legs, feet, and pack for trail days, with safe, practical habits and clear limits. |
| [interval-training-introduction](skills/interval-training-introduction/SKILL.md) | General wellness guidance on adding short faster efforts with generous recovery, with safe, practical habits and clear limits. |
| [jump-rope-training-basics](skills/jump-rope-training-basics/SKILL.md) | General wellness guidance on skipping rope for coordination and cardio in short bouts, with safe, practical habits and clear limits. |
| [martial-arts-fitness-introduction](skills/martial-arts-fitness-introduction/SKILL.md) | General wellness guidance on starting a martial art for fitness, skill, and discipline, with safe, practical habits and clear limits. |
| [meditation-mindfulness-introduction](skills/meditation-mindfulness-introduction/SKILL.md) | General wellness guidance on beginning a simple attention practice, with safe, practical habits and clear limits. |
| [mindful-eating-practices](skills/mindful-eating-practices/SKILL.md) | General wellness guidance on paying attention to hunger, taste, and fullness cues, with safe, practical habits and clear limits. |
| [nap-habits-education](skills/nap-habits-education/SKILL.md) | General wellness guidance on using short naps without harming night sleep, with safe, practical habits and clear limits. |
| [nature-time-wellness-habits](skills/nature-time-wellness-habits/SKILL.md) | General wellness guidance on spending regular time outdoors for mood and movement, with safe, practical habits and clear limits. |
| [outdoor-exercise-safety](skills/outdoor-exercise-safety/SKILL.md) | General wellness guidance on exercising outside in heat, traffic, and changing weather, with safe, practical habits and clear limits. |
| [pet-feeding-portion-planning](skills/pet-feeding-portion-planning/SKILL.md) | Plan pet food portions by weight, activity, and body condition with measured meals and treat limits. |
| [pilates-fundamentals-guide](skills/pilates-fundamentals-guide/SKILL.md) | General wellness guidance on mat Pilates principles of control and breathing, with safe, practical habits and clear limits. |
| [plant-based-meal-basics](skills/plant-based-meal-basics/SKILL.md) | General wellness guidance on building satisfying meals around legumes, grains, and vegetables, with safe, practical habits and clear limits. |
| [portion-awareness-education](skills/portion-awareness-education/SKILL.md) | General wellness guidance on using hand guides and serving habits to notice amounts, with safe, practical habits and clear limits. |
| [protein-intake-education](skills/protein-intake-education/SKILL.md) | General wellness guidance on understanding everyday protein sources and meal balance, with safe, practical habits and clear limits. |
| [recovery-days-and-rest](skills/recovery-days-and-rest/SKILL.md) | General wellness guidance on using rest, sleep, and light movement between sessions, with safe, practical habits and clear limits. |
| [resistance-band-training-basics](skills/resistance-band-training-basics/SKILL.md) | General wellness guidance on using bands safely for strength at home or while travelling, with safe, practical habits and clear limits. |
| [screen-time-and-sleep-habits](skills/screen-time-and-sleep-habits/SKILL.md) | General wellness guidance on managing devices in the evening for better rest, with safe, practical habits and clear limits. |
| [screen-time-limit-configuration](skills/screen-time-limit-configuration/SKILL.md) | Set app limits and downtime that survive workarounds and still allow essentials. |
| [sedentary-break-movement-habits](skills/sedentary-break-movement-habits/SKILL.md) | General wellness guidance on breaking up long sitting with brief movement, with safe, practical habits and clear limits. |
| [sleep-schedule-consistency](skills/sleep-schedule-consistency/SKILL.md) | General wellness guidance on keeping wake and sleep times steady across the week, with safe, practical habits and clear limits. |
| [social-connection-wellness](skills/social-connection-wellness/SKILL.md) | General wellness guidance on maintaining supportive relationships as a health habit, with safe, practical habits and clear limits. |
| [sodium-awareness-eating](skills/sodium-awareness-eating/SKILL.md) | General wellness guidance on noticing salt in sauces, processed foods, and restaurant meals, with safe, practical habits and clear limits. |
| [sprains-and-strains-awareness](skills/sprains-and-strains-awareness/SKILL.md) | General wellness guidance on general care awareness for common soft-tissue injuries, with safe, practical habits and clear limits. |
| [sugar-reduction-habits](skills/sugar-reduction-habits/SKILL.md) | General wellness guidance on cutting added sugar gradually without misery, with safe, practical habits and clear limits. |
| [tai-chi-qigong-introduction](skills/tai-chi-qigong-introduction/SKILL.md) | General wellness guidance on slow, flowing movement for balance and calm focus, with safe, practical habits and clear limits. |
| [walking-for-health-routine](skills/walking-for-health-routine/SKILL.md) | General wellness guidance on building a sustainable daily walking habit, with safe, practical habits and clear limits. |
| [warm-up-and-cooldown-routine](skills/warm-up-and-cooldown-routine/SKILL.md) | General wellness guidance on preparing for and winding down from exercise, with safe, practical habits and clear limits. |
| [wind-down-evening-routine](skills/wind-down-evening-routine/SKILL.md) | General wellness guidance on transitioning from busy evenings to sleep, with safe, practical habits and clear limits. |
| [work-break-recovery-habits](skills/work-break-recovery-habits/SKILL.md) | General wellness guidance on restoring energy and focus during the workday, with safe, practical habits and clear limits. |
| [workout-scheduling-consistency](skills/workout-scheduling-consistency/SKILL.md) | General wellness guidance on fitting exercise into a realistic week, with safe, practical habits and clear limits. |

### Home, family & life skills (51)

| Skill | What it does |
|---|---|
| [bedtime-routine-children](skills/bedtime-routine-children/SKILL.md) | Create a consistent bedtime routine that helps children wind down, feel secure, and sleep enough. |
| [brand-deal-brief-clarification](skills/brand-deal-brief-clarification/SKILL.md) | Turn a vague brand brief into a clear, deliverable agreement before creating. |
| [cable-cord-organization-home](skills/cable-cord-organization-home/SKILL.md) | Tame charging cables, TV cords, and power strips with labeling, routing, and safe load practices. |
| [cast-iron-pan-care](skills/cast-iron-pan-care/SKILL.md) | Clean, dry, season, and store cast-iron cookware so it stays rust-free and naturally nonstick. |
| [cat-litter-box-management](skills/cat-litter-box-management/SKILL.md) | Set up and maintain litter boxes that cats use reliably, with odor control and health monitoring. |
| [child-location-safety-agreement](skills/child-location-safety-agreement/SKILL.md) | Create a transparent family agreement for location sharing, check-ins, and emergencies. |
| [chili-plant-growing](skills/chili-plant-growing/SKILL.md) | Grow chili plants from seed or seedlings through flowering and harvest with heat, feeding, and pest control. |
| [closet-seasonal-rotation](skills/closet-seasonal-rotation/SKILL.md) | Rotate seasonal clothing with cleaning, repair, and storage steps that protect fabrics from moths and moisture. |
| [curry-home-cooking](skills/curry-home-cooking/SKILL.md) | Build layered home curries with bloomed spices, balanced coconut or tomato bases, and correctly timed ingredients. |
| [decluttering-one-room](skills/decluttering-one-room/SKILL.md) | Declutter a single room in timed sessions with clear keep, donate, recycle, and trash decisions. |
| [dog-bathing-grooming-home](skills/dog-bathing-grooming-home/SKILL.md) | Bathe and groom a dog at home with coat-appropriate products, calm handling, and skin checks. |
| [door-hinge-lock-maintenance](skills/door-hinge-lock-maintenance/SKILL.md) | Fix squeaky hinges, sticking doors, and stiff locks with lubrication, tightening, and alignment checks. |
| [drain-clog-prevention-clearing](skills/drain-clog-prevention-clearing/SKILL.md) | Prevent and clear sink, shower, and tub clogs with mechanical methods before resorting to chemicals. |
| [dumpling-wrapping-home](skills/dumpling-wrapping-home/SKILL.md) | Wrap, seal, and cook homemade dumplings with juicy filling, intact skins, and safe handling of raw meat. |
| [entryway-organization](skills/entryway-organization/SKILL.md) | Design an entryway that captures shoes, keys, bags, and mail before they spread through the home. |
| [family-chore-chart-system](skills/family-chore-chart-system/SKILL.md) | Assign household chores fairly by age and ability with a visible chart, rotation, and completion checks. |
| [faucet-drip-diagnosis](skills/faucet-drip-diagnosis/SKILL.md) | Diagnose and fix a dripping faucet by identifying its type, shutting off water, and replacing worn seals. |
| [floor-care-by-material](skills/floor-care-by-material/SKILL.md) | Clean tile, wood, laminate, vinyl, and stone floors with methods matched to each material. |
| [garden-pest-organic-control](skills/garden-pest-organic-control/SKILL.md) | Identify and manage common garden pests with monitoring, barriers, and low-toxicity controls that protect pollinators. |
| [guest-hosting-home-preparation](skills/guest-hosting-home-preparation/SKILL.md) | Prepare a home for overnight or dinner guests with cleaning priorities, sleeping arrangements, and supplies. |
| [herb-container-gardening](skills/herb-container-gardening/SKILL.md) | Grow kitchen herbs in containers with suitable pots, soil, light, and harvesting that keeps plants productive. |
| [indoor-plant-watering-schedule](skills/indoor-plant-watering-schedule/SKILL.md) | Water houseplants by species, soil moisture, pot size, and season instead of a rigid calendar. |
| [kitchen-grease-cleaning](skills/kitchen-grease-cleaning/SKILL.md) | Remove cooking grease from stovetops, range hoods, backsplashes, and cabinets without damaging finishes. |
| [location-sharing-privacy-controls](skills/location-sharing-privacy-controls/SKILL.md) | Share location with family for safety while limiting always-on tracking exposure. |
| [mattress-pillow-care](skills/mattress-pillow-care/SKILL.md) | Clean, deodorize, protect, and rotate mattresses and pillows for hygiene and longer life. |
| [noodle-dish-home-cooking](skills/noodle-dish-home-cooking/SKILL.md) | Build balanced home noodle dishes with correct noodle handling, sauce ratios, and topping order. |
| [notification-overload-taming](skills/notification-overload-taming/SKILL.md) | Redesign phone notifications so only human and urgent alerts interrupt, the rest wait quietly. |
| [paint-touch-up-walls](skills/paint-touch-up-walls/SKILL.md) | Touch up wall paint invisibly with color matching, surface prep, and feathered application. |
| [pancake-crepe-home](skills/pancake-crepe-home/SKILL.md) | Make fluffy pancakes and thin crepes with rested batter, correct pan heat, and varied fillings. |
| [paper-mail-sorting-home](skills/paper-mail-sorting-home/SKILL.md) | Sort household mail and documents into action, file, and shred streams with a simple retention system. |
| [picture-frame-hanging](skills/picture-frame-hanging/SKILL.md) | Hang pictures and mirrors level and secure with correct anchors for wall type and weight. |
| [rainwater-garden-storage](skills/rainwater-garden-storage/SKILL.md) | Collect and store rainwater for garden use with safe barrels, mosquito control, and overflow planning. |
| [refrigerator-organization-food](skills/refrigerator-organization-food/SKILL.md) | Arrange the refrigerator by temperature zones to keep food safer, visible, and less wasteful. |
| [school-morning-routine-family](skills/school-morning-routine-family/SKILL.md) | Build a calm school-morning routine with evening preparation, visual checklists, and realistic wake times. |
| [scuba-diving-certification-path](skills/scuba-diving-certification-path/SKILL.md) | Choose a scuba certification path sensibly: medical fitness, course structure, instructor quality, and costs. |
| [seed-starting-indoors](skills/seed-starting-indoors/SKILL.md) | Start vegetable and flower seeds indoors with correct depth, light, warmth, and hardening off. |
| [silicone-sealant-replacement](skills/silicone-sealant-replacement/SKILL.md) | Remove failed bathroom or kitchen sealant and apply a smooth, mold-resistant new bead. |
| [small-pet-habitat-cleaning](skills/small-pet-habitat-cleaning/SKILL.md) | Clean habitats for rabbits, guinea pigs, hamsters, or birds with species-safe routines and enrichment. |
| [stir-fry-wok-technique](skills/stir-fry-wok-technique/SKILL.md) | Cook fast, crisp stir-fries at home with proper prep, heat control, and sauce timing. |
| [succulent-care-propagation](skills/succulent-care-propagation/SKILL.md) | Keep succulents compact and propagate new plants from leaves and offsets without rot. |
| [tempeh-tofu-home-cooking](skills/tempeh-tofu-home-cooking/SKILL.md) | Cook tempeh and tofu with crisp edges, deep seasoning, and textures suited to stir-fries, curries, and grills. |
| [tile-grout-cleaning-repair](skills/tile-grout-cleaning-repair/SKILL.md) | Clean, seal, and patch grout lines to restore tile surfaces and prevent water damage behind walls. |
| [toilet-flush-troubleshooting](skills/toilet-flush-troubleshooting/SKILL.md) | Diagnose running, weak, or double-flushing toilets and replace common tank parts safely. |
| [tomato-container-growing](skills/tomato-container-growing/SKILL.md) | Grow tomatoes in large containers with support, consistent watering, and pruning suited to the variety. |
| [toy-storage-organization](skills/toy-storage-organization/SKILL.md) | Organize children's toys by category with rotation, labels, and safe storage that children can maintain. |
| [two-factor-authentication-setup](skills/two-factor-authentication-setup/SKILL.md) | Enable strong two-factor authentication on important accounts and store recovery options safely. |
| [upholstery-sofa-cleaning](skills/upholstery-sofa-cleaning/SKILL.md) | Vacuum, spot-clean, and refresh fabric sofas and chairs according to their cleaning codes. |
| [utility-bill-tracking-home](skills/utility-bill-tracking-home/SKILL.md) | Track electricity, water, gas, and internet bills to spot leaks, waste, and billing errors early. |
| [vegetable-side-dishes](skills/vegetable-side-dishes/SKILL.md) | Turn everyday vegetables into appealing side dishes using roasting, blanching, sauteing, and simple dressings. |
| [window-glass-cleaning](skills/window-glass-cleaning/SKILL.md) | Clean windows, mirrors, and glass doors streak-free with safe reach methods and correct cloth technique. |
| [wooden-furniture-polishing](skills/wooden-furniture-polishing/SKILL.md) | Clean and polish wooden furniture according to its finish, removing buildup without harming patina. |

### Travel, outdoors & transport (43)

| Skill | What it does |
|---|---|
| [accessible-travel-planning](skills/accessible-travel-planning/SKILL.md) | Plan accessible travel by verifying step-free routes, transport, lodging, and assistance in advance. |
| [airport-layover-planning](skills/airport-layover-planning/SKILL.md) | Plan airport layovers well: minimum connection times, transit visas, rest options, and baggage rules. |
| [backpacker-hostel-etiquette](skills/backpacker-hostel-etiquette/SKILL.md) | Use backpacker hostels well: dorm etiquette, security, shared kitchens, and choosing good hostels. |
| [bali-slow-travel-itinerary](skills/bali-slow-travel-itinerary/SKILL.md) | Design a slow Bali itinerary that clusters areas, respects ceremonies, and avoids traffic-heavy day hopping. |
| [bicycle-commuting-city](skills/bicycle-commuting-city/SKILL.md) | Commute by bicycle in the city with route choice, visibility, locking, weather kit, and traffic skills. |
| [camping-tropical-rain](skills/camping-tropical-rain/SKILL.md) | Camp comfortably in tropical rain with site choice, tarp systems, dry storage, and insect management. |
| [car-road-trip-checklist](skills/car-road-trip-checklist/SKILL.md) | Prepare a car road trip with vehicle checks, documents, packing, navigation, and emergency kit. |
| [driving-in-heavy-rain](skills/driving-in-heavy-rain/SKILL.md) | Drive safely in heavy rain with speed control, visibility, aquaplaning response, and flood judgement. |
| [elderly-friendly-travel-planning](skills/elderly-friendly-travel-planning/SKILL.md) | Plan elderly-friendly travel with step-free access, medical preparation, gentle pacing, and comfortable transport. |
| [electric-vehicle-trip-planning](skills/electric-vehicle-trip-planning/SKILL.md) | Plan electric vehicle trips with charging stops, range buffers, connector checks, and backup chargers. |
| [family-trip-with-kids-indonesia](skills/family-trip-with-kids-indonesia/SKILL.md) | Plan family trips in Indonesia with kids: pacing, transport comfort, food, health, and downtime. |
| [ferry-crossing-indonesia](skills/ferry-crossing-indonesia/SKILL.md) | Take Indonesian ferries safely: schedules, vehicle decks, life jackets, weather, and port procedures. |
| [flood-season-commuting-safety](skills/flood-season-commuting-safety/SKILL.md) | Commute safely in flood season by route planning, water-depth judgement, and protecting documents and electronics. |
| [group-hiking-leader-duties](skills/group-hiking-leader-duties/SKILL.md) | Lead a hiking group responsibly: briefing, pacing, headcounts, weather calls, and turnaround decisions. |
| [halal-food-travel-planning](skills/halal-food-travel-planning/SKILL.md) | Plan halal food while travelling: certification checks, local dishes, prayer breaks, and backup options. |
| [hammock-camping-setup](skills/hammock-camping-setup/SKILL.md) | Set up hammock camping correctly: tree choice, hang angle, insulation, bug net, and leave-no-trace straps. |
| [hiking-first-aid-kit](skills/hiking-first-aid-kit/SKILL.md) | Pack and use a hiking first-aid kit matched to group size, remoteness, and common trail injuries. |
| [homestay-guest-etiquette-indonesia](skills/homestay-guest-etiquette-indonesia/SKILL.md) | Be a good homestay guest in Indonesia: greetings, dress, meals, gifts, and respecting household routines. |
| [honeymoon-trip-planning](skills/honeymoon-trip-planning/SKILL.md) | Plan a honeymoon balancing romance, rest, budget, and logistics without over-scheduling. |
| [indonesia-volcano-hiking-safety](skills/indonesia-volcano-hiking-safety/SKILL.md) | Hike Indonesian volcanoes safely with activity checks, guides, gear, turnaround rules, and summit timing. |
| [intercity-bus-travel-indonesia](skills/intercity-bus-travel-indonesia/SKILL.md) | Ride intercity buses in Indonesia comfortably: operator choice, terminals, luggage, and night-bus safety. |
| [jakarta-commuter-rail-guide](skills/jakarta-commuter-rail-guide/SKILL.md) | Use Jakarta commuter rail efficiently: routes, payment cards, peak strategy, and station transfers. |
| [java-overland-road-trip](skills/java-overland-road-trip/SKILL.md) | Plan a Java overland road trip by car or train-and-rental mix, pacing cities, toll roads, and rest stops. |
| [komodo-flores-boat-trip](skills/komodo-flores-boat-trip/SKILL.md) | Plan a Komodo and Flores boat trip with park rules, ranger guidance, sea safety, and honest fitness expectations. |
| [leave-no-trace-indonesia](skills/leave-no-trace-indonesia/SKILL.md) | Apply leave-no-trace principles in Indonesian nature: waste, trails, wildlife, water, and campfires. |
| [lombok-gili-island-hopping](skills/lombok-gili-island-hopping/SKILL.md) | Plan Lombok and Gili island hopping with boat safety, reef etiquette, and realistic transfer times. |
| [luggage-loss-prevention](skills/luggage-loss-prevention/SKILL.md) | Prevent and handle lost luggage with tags, trackers, packing strategy, and claim documentation. |
| [motorcycle-touring-indonesia](skills/motorcycle-touring-indonesia/SKILL.md) | Tour Indonesia by motorcycle with licensing, protective gear, route pacing, and mechanical preparation. |
| [papua-highlands-travel-caution](skills/papua-highlands-travel-caution/SKILL.md) | Plan Papua highlands travel cautiously with permits, local guides, altitude, weather, and community respect. |
| [public-transport-etiquette](skills/public-transport-etiquette/SKILL.md) | Use public transport considerately: boarding, seats, bags, noise, and helping fellow passengers. |
| [ride-hailing-commute-optimization](skills/ride-hailing-commute-optimization/SKILL.md) | Optimise ride-hailing commutes by timing, pickup points, fare comparison, and safety habits. |
| [small-business-ransomware-readiness](skills/small-business-ransomware-readiness/SKILL.md) | Prepare a small business to survive ransomware with backups, roles, and communication plans. |
| [snorkeling-beginner-guide](skills/snorkeling-beginner-guide/SKILL.md) | Learn snorkelling as a beginner: gear fit, breathing, buoyancy, reef etiquette, and calm-water practice. |
| [solo-travel-safety-planning](skills/solo-travel-safety-planning/SKILL.md) | Plan solo travel safely with check-ins, lodging choices, transport habits, and emergency preparation. |
| [street-food-travel-safety](skills/street-food-travel-safety/SKILL.md) | Enjoy street food while travelling by choosing busy stalls, watching hygiene, and pacing adventurous eating. |
| [tire-care-and-replacement](skills/tire-care-and-replacement/SKILL.md) | Care for tyres correctly: pressure, rotation, tread depth, alignment signs, and replacement timing. |
| [trail-navigation-offline-maps](skills/trail-navigation-offline-maps/SKILL.md) | Navigate trails with offline maps, GPS tracks, compass basics, and battery discipline. |
| [travel-document-backup-system](skills/travel-document-backup-system/SKILL.md) | Build a travel document backup system with copies, cloud access, and emergency contacts. |
| [tropical-beach-safety](skills/tropical-beach-safety/SKILL.md) | Stay safe at tropical beaches by reading currents, flags, sun, and marine hazards before swimming. |
| [ultralight-backpacking-gear](skills/ultralight-backpacking-gear/SKILL.md) | Build an ultralight backpacking kit by weighing gear, cutting duplicates, and keeping safety essentials. |
| [vegetarian-travel-indonesia](skills/vegetarian-travel-indonesia/SKILL.md) | Travel vegetarian in Indonesia by knowing local dishes, hidden shrimp paste, and how to ask clearly. |
| [waterfall-trekking-safety](skills/waterfall-trekking-safety/SKILL.md) | Trek to waterfalls safely by checking rain upstream, slippery rocks, flash-flood signs, and swim limits. |
| [yogyakarta-cultural-trip](skills/yogyakarta-cultural-trip/SKILL.md) | Plan a Yogyakarta cultural trip covering temples, palace area, crafts, and day trips with respectful etiquette. |

### Community, creator economy & events (42)

| Skill | What it does |
|---|---|
| [affiliate-disclosure-audit](skills/affiliate-disclosure-audit/SKILL.md) | Audit affiliate links and recommendations for honesty and disclosure quality. |
| [collab-revenue-split-agreement](skills/collab-revenue-split-agreement/SKILL.md) | Agree revenue splits and ownership before a collaboration earns money. |
| [comment-section-culture](skills/comment-section-culture/SKILL.md) | Shape comment sections into places worth reading and safe to join. |
| [community-conflict-deescalation](skills/community-conflict-deescalation/SKILL.md) | Cool down member conflicts while protecting people and preserving trust. |
| [community-feedback-loop](skills/community-feedback-loop/SKILL.md) | Collect, triage, and visibly close the loop on member feedback. |
| [community-health-metrics](skills/community-health-metrics/SKILL.md) | Measure community health with signals beyond raw member count. |
| [community-rituals-calendar](skills/community-rituals-calendar/SKILL.md) | Plan recurring rituals that give a community rhythm without moderator burnout. |
| [community-rules-co-creation](skills/community-rules-co-creation/SKILL.md) | Build enforceable community rules with member input instead of top-down decrees. |
| [community-welcome-onboarding](skills/community-welcome-onboarding/SKILL.md) | Design a first-week welcome path that helps new members participate confidently. |
| [cosplay-community-etiquette](skills/cosplay-community-etiquette/SKILL.md) | Foster cosplay spaces where consent, credit, and craftsmanship are respected. |
| [creator-burnout-boundaries](skills/creator-burnout-boundaries/SKILL.md) | Set sustainable boundaries so a creator career survives bad weeks. |
| [creator-collab-outreach](skills/creator-collab-outreach/SKILL.md) | Reach out to potential collaborators with a clear, respectful, specific pitch. |
| [creator-contract-red-flags](skills/creator-contract-red-flags/SKILL.md) | Spot risky clauses in creator contracts before signing. |
| [creator-newsletter-monetization](skills/creator-newsletter-monetization/SKILL.md) | Monetize a newsletter through trust: sponsorships, paid tiers, and products. |
| [creator-portfolio-case-studies](skills/creator-portfolio-case-studies/SKILL.md) | Present creator work as case studies brands can evaluate honestly. |
| [creator-rate-card-building](skills/creator-rate-card-building/SKILL.md) | Build a clear rate card brands and clients can understand at a glance. |
| [creator-tax-recordkeeping-basics](skills/creator-tax-recordkeeping-basics/SKILL.md) | Keep creator income records organized for tax time without giving tax advice. |
| [cross-promo-without-spam](skills/cross-promo-without-spam/SKILL.md) | Promote with partners in ways audiences welcome instead of tolerating. |
| [digital-product-launch-checklist](skills/digital-product-launch-checklist/SKILL.md) | Launch a digital product with honest claims, working delivery, and support ready. |
| [ebook-presale-validation](skills/ebook-presale-validation/SKILL.md) | Validate an ebook idea with real presales before writing the whole book. |
| [event-accessibility-planning](skills/event-accessibility-planning/SKILL.md) | Plan events so disabled attendees can participate fully, not as an afterthought. |
| [event-run-of-show-planning](skills/event-run-of-show-planning/SKILL.md) | Build a minute-by-minute run of show that keeps an event on time. |
| [event-safety-risk-assessment](skills/event-safety-risk-assessment/SKILL.md) | Assess event risks and prepare proportionate safety measures. |
| [event-sponsor-package-honest](skills/event-sponsor-package-honest/SKILL.md) | Build sponsor packages with real audience data and deliverable benefits. |
| [event-ticketing-fair-access](skills/event-ticketing-fair-access/SKILL.md) | Sell tickets fairly with transparent pricing and anti-scalping measures. |
| [event-volunteer-coordination](skills/event-volunteer-coordination/SKILL.md) | Recruit, brief, and care for event volunteers so they return next time. |
| [fan-event-merch-planning](skills/fan-event-merch-planning/SKILL.md) | Plan fan event merchandise legally and logistically, from designs to leftovers. |
| [fandom-fanart-guidelines](skills/fandom-fanart-guidelines/SKILL.md) | Set fanart sharing guidelines that credit artists and respect boundaries. |
| [fanfiction-archive-tagging](skills/fanfiction-archive-tagging/SKILL.md) | Tag fanfiction so readers find what they want and avoid what they do not. |
| [guest-appearance-preparation](skills/guest-appearance-preparation/SKILL.md) | Prepare for podcast, stream, or panel guest spots that serve the host's audience. |
| [hybrid-event-production](skills/hybrid-event-production/SKILL.md) | Run an event for in-room and online audiences without neglecting either. |
| [laptop-fan-noise-thermal-paste](skills/laptop-fan-noise-thermal-paste/SKILL.md) | Reduce laptop fan noise through cleaning, airflow and, when justified, thermal paste renewal. |
| [meetup-venue-selection](skills/meetup-venue-selection/SKILL.md) | Choose meetup venues that fit group size, budget, and accessibility needs. |
| [member-spotlight-program](skills/member-spotlight-program/SKILL.md) | Feature community members in a fair rotation that rewards contribution, not popularity. |
| [moderator-shift-handover](skills/moderator-shift-handover/SKILL.md) | Hand over moderation duty between shifts without losing context on open cases. |
| [online-grooming-prevention-parents](skills/online-grooming-prevention-parents/SKILL.md) | Recognise grooming warning signs and keep children safe in games and chat apps. |
| [ransomware-prevention-home](skills/ransomware-prevention-home/SKILL.md) | Reduce home ransomware risk with backups, updates, and cautious downloads. |
| [spam-raid-response-playbook](skills/spam-raid-response-playbook/SKILL.md) | Prepare a calm, rehearsed response to spam waves and coordinated raids. |
| [sponsorship-disclosure-checklist](skills/sponsorship-disclosure-checklist/SKILL.md) | Disclose paid partnerships clearly so audiences and regulators can trust the content. |
| [template-product-packaging](skills/template-product-packaging/SKILL.md) | Package templates so buyers can use them in minutes without support tickets. |
| [tip-jar-and-membership-ethics](skills/tip-jar-and-membership-ethics/SKILL.md) | Accept tips and memberships gratefully without guilt tactics or broken promises. |
| [volunteer-moderator-training](skills/volunteer-moderator-training/SKILL.md) | Recruit and train volunteer moderators with clear scope, support, and off-ramps. |

### Writing, storytelling & creative crafts (39)

| Skill | What it does |
|---|---|
| [alternate-history-worldbuilding](skills/alternate-history-worldbuilding/SKILL.md) | Build alternate histories from a clear divergence point with cascading, researched consequences. |
| [antihero-character-arcs](skills/antihero-character-arcs/SKILL.md) | Write compelling antiheroes whose flaws drive plot, charm has costs, and change is earned or refused. |
| [candle-making-scent-blending](skills/candle-making-scent-blending/SKILL.md) | Make container candles with safe fragrance loads, wick sizing, and scent blends that throw well. |
| [chapter-cliffhanger-craft](skills/chapter-cliffhanger-craft/SKILL.md) | End chapters with hooks that promise payoff, vary in type, and respect reader trust. |
| [comic-color-scripting](skills/comic-color-scripting/SKILL.md) | Plan a comic's color script so palette shifts track emotion, time, and story turns. |
| [comic-lettering-balloon-placement](skills/comic-lettering-balloon-placement/SKILL.md) | Letter comics with readable balloons, clear tails, and placement that guides the eye. |
| [cozy-mystery-writing](skills/cozy-mystery-writing/SKILL.md) | Write gentle mysteries with an amateur sleuth, community cast, fair clues, and low gore. |
| [cross-stitch-pattern-charting](skills/cross-stitch-pattern-charting/SKILL.md) | Chart cross-stitch patterns with readable symbols, color discipline, and fabric count math. |
| [dialogue-cleanup-noise-reduction](skills/dialogue-cleanup-noise-reduction/SKILL.md) | Clean dialogue tracks: hum, hiss, room echo, and mouth clicks, without making voices robotic. |
| [dialogue-subtext-techniques](skills/dialogue-subtext-techniques/SKILL.md) | Write dialogue where characters pursue goals, dodge questions, and say one thing while meaning another. |
| [earned-plot-twist-reveals](skills/earned-plot-twist-reveals/SKILL.md) | Build twists that surprise in the moment and feel inevitable in hindsight. |
| [ensemble-cast-balancing](skills/ensemble-cast-balancing/SKILL.md) | Balance a large cast so each member has desire, function, voice, and a moment that matters. |
| [epistolary-fiction-letters](skills/epistolary-fiction-letters/SKILL.md) | Tell a story through letters, emails, chats, and documents with distinct voices and deliberate gaps. |
| [fair-play-red-herrings](skills/fair-play-red-herrings/SKILL.md) | Design misleading clues that are honest, character-driven, and satisfying when resolved. |
| [fictional-economy-trade-systems](skills/fictional-economy-trade-systems/SKILL.md) | Design believable fictional economies: currency, scarcity, trade routes, and who profits. |
| [flash-fiction-micro-stories](skills/flash-fiction-micro-stories/SKILL.md) | Write complete stories in under 1,000 words with a sharp turn, vivid image, and resonant ending. |
| [four-panel-comic-gag-structure](skills/four-panel-comic-gag-structure/SKILL.md) | Build four-panel comics with setup, development, turn, and punchline that also work as character moments. |
| [frame-story-nested-tales](skills/frame-story-nested-tales/SKILL.md) | Structure stories within stories so inner tales change the outer narrator and the listener. |
| [free-verse-line-breaks](skills/free-verse-line-breaks/SKILL.md) | Use line breaks, stanza gaps, and white space to control breath, emphasis, and meaning. |
| [macrame-wall-hanging-knots](skills/macrame-wall-hanging-knots/SKILL.md) | Make macrame wall hangings with measured cords, core knots, and balanced fringe. |
| [manga-oneshot-story-structure](skills/manga-oneshot-story-structure/SKILL.md) | Structure a manga oneshot that introduces, escalates, and resolves within a single chapter. |
| [myth-retelling-original-spin](skills/myth-retelling-original-spin/SKILL.md) | Retell myths with a fresh viewpoint, respect for sources, and transformation rather than copy. |
| [novella-structure-pacing](skills/novella-structure-pacing/SKILL.md) | Shape a 20,000–50,000 word novella with a single strong arc, tight subplots, and chapter rhythm. |
| [one-act-stage-play-structure](skills/one-act-stage-play-structure/SKILL.md) | Structure a one-act play with a single location, rising pressure, and a decisive final moment. |
| [pantun-and-gurindam-forms](skills/pantun-and-gurindam-forms/SKILL.md) | Write pantun and gurindam with rhyme, sampiran imagery, and advice or wit in compact lines. |
| [paper-quilling-art-craft](skills/paper-quilling-art-craft/SKILL.md) | Create quilled paper art with coils, shapes, and composition from simple strips and glue. |
| [poetry-chapbook-sequencing](skills/poetry-chapbook-sequencing/SKILL.md) | Order poems into a chapbook with an arc, echoes, and breathing room between intensities. |
| [poetry-imagery-and-metaphor](skills/poetry-imagery-and-metaphor/SKILL.md) | Craft fresh images and metaphors that carry emotion without cliché or mixed signals. |
| [polymer-clay-sculpting-basics](skills/polymer-clay-sculpting-basics/SKILL.md) | Sculpt polymer clay figures and charms with conditioning, armature thinking, and correct baking. |
| [pottery-wheel-centering-basics](skills/pottery-wheel-centering-basics/SKILL.md) | Center clay on the pottery wheel with posture, water control, and steady pressure for even vessels. |
| [prose-poetry-hybrid-forms](skills/prose-poetry-hybrid-forms/SKILL.md) | Write prose poems and hybrids that borrow lyric intensity, narrative hints, and document forms. |
| [resin-craft-safety-basics](skills/resin-craft-safety-basics/SKILL.md) | Make resin crafts safely with ventilation, correct ratios, curing discipline, and clean finishing. |
| [scene-and-sequel-rhythm](skills/scene-and-sequel-rhythm/SKILL.md) | Alternate action scenes with reaction sequels so plot and emotion both advance without exhausting readers. |
| [scrapbook-memory-layouts](skills/scrapbook-memory-layouts/SKILL.md) | Design scrapbook layouts that pair photos, journaling, and ephemera without overwhelming the memory. |
| [second-person-narrative-craft](skills/second-person-narrative-craft/SKILL.md) | Use 'you' narration deliberately for immersion, accusation, instruction, or dissociation without alienating readers. |
| [sitcom-episode-structure](skills/sitcom-episode-structure/SKILL.md) | Structure a sitcom episode with A/B stories, escalating complications, and a tag that buttons the theme. |
| [soft-magic-mystery-balance](skills/soft-magic-mystery-balance/SKILL.md) | Use soft magic systems that preserve wonder while keeping story stakes fair and readable. |
| [solarpunk-hopeful-futures](skills/solarpunk-hopeful-futures/SKILL.md) | Imagine hopeful, ecological futures with working systems, community agency, and honest friction. |
| [unreliable-narrator-techniques](skills/unreliable-narrator-techniques/SKILL.md) | Build narrators whose distortions are fair, detectable, and emotionally truthful beneath the lies. |

### Tech support & productivity (44)

| Skill | What it does |
|---|---|
| [android-safe-mode-isolation](skills/android-safe-mode-isolation/SKILL.md) | Use safe mode to prove whether a third-party app causes crashes, ads or battery drain. |
| [app-permission-audit-android](skills/app-permission-audit-android/SKILL.md) | Audit Android app permissions and remove access that apps do not need. |
| [app-permission-audit-ios](skills/app-permission-audit-ios/SKILL.md) | Review iPhone privacy permissions, tracking prompts, and photo access. |
| [app-permission-audit-mobile](skills/app-permission-audit-mobile/SKILL.md) | Audit camera, microphone, location and photo permissions against what each app actually needs. |
| [browser-tab-session-management](skills/browser-tab-session-management/SKILL.md) | Tame tab overload with session saving, grouping and a close-without-fear routine. |
| [calendar-time-blocking-template](skills/calendar-time-blocking-template/SKILL.md) | Build a weekly time-block template that protects deep work, admin and recovery. |
| [camera-focus-blur-diagnosis](skills/camera-focus-blur-diagnosis/SKILL.md) | Separate dirty lenses, stabilisation faults and focus hunting from real camera damage. |
| [clipboard-manager-workflow](skills/clipboard-manager-workflow/SKILL.md) | Use clipboard history, pinned snippets and plain-text pasting to speed repetitive work safely. |
| [dhcp-ip-conflict-resolution](skills/dhcp-ip-conflict-resolution/SKILL.md) | Fix duplicate IP addresses and exhausted DHCP pools that cause random disconnects. |
| [digital-file-naming-convention](skills/digital-file-naming-convention/SKILL.md) | Create file naming rules that sort correctly, search well and survive sharing across systems. |
| [dns-filtering-family-network](skills/dns-filtering-family-network/SKILL.md) | Use DNS filtering to block malware and adult domains at home router level. |
| [dns-resolution-failure-triage](skills/dns-resolution-failure-triage/SKILL.md) | Diagnose 'connected but no websites' by separating DNS, gateway and raw connectivity faults. |
| [dual-boot-partition-planning](skills/dual-boot-partition-planning/SKILL.md) | Plan disk partitions, bootloaders and shared data for a safe Windows and Linux dual boot. |
| [dual-monitor-dock-troubleshooting](skills/dual-monitor-dock-troubleshooting/SKILL.md) | Fix docks that drop displays, limit refresh rates or fail to wake monitors. |
| [dual-sim-call-routing-setup](skills/dual-sim-call-routing-setup/SKILL.md) | Configure which SIM calls, texts and data use, with per-contact defaults that prevent bill surprises. |
| [eisenhower-matrix-prioritization](skills/eisenhower-matrix-prioritization/SKILL.md) | Sort tasks by urgency and importance, then schedule, delegate or delete with intent. |
| [esim-activation-failure-help](skills/esim-activation-failure-help/SKILL.md) | Work through eSIM QR, carrier-lock and provisioning failures without losing the profile. |
| [ethernet-cable-fault-isolation](skills/ethernet-cable-fault-isolation/SKILL.md) | Isolate bad cables, ports and negotiation faults when a wired link drops or falls to 100 Mbps. |
| [gtd-weekly-review-routine](skills/gtd-weekly-review-routine/SKILL.md) | Run a weekly review that empties inboxes, updates projects and restores trust in your system. |
| [guest-wifi-network-isolation](skills/guest-wifi-network-isolation/SKILL.md) | Set up guest Wi-Fi so visitors and smart devices cannot reach private computers. |
| [keyboard-switch-keycap-maintenance](skills/keyboard-switch-keycap-maintenance/SKILL.md) | Clean and maintain mechanical keyboards, fix chatter and replace switches safely. |
| [linux-package-manager-recovery](skills/linux-package-manager-recovery/SKILL.md) | Recover apt or dnf from broken dependencies, held packages and interrupted upgrades. |
| [macos-time-machine-restore-drill](skills/macos-time-machine-restore-drill/SKILL.md) | Prove a Time Machine backup actually restores files, and rehearse full recovery steps. |
| [mesh-wifi-node-placement](skills/mesh-wifi-node-placement/SKILL.md) | Place mesh nodes for strong backhaul and even coverage instead of chasing dead spots to the edge. |
| [mobile-data-apn-repair](skills/mobile-data-apn-repair/SKILL.md) | Restore mobile data after SIM swaps or updates by correcting APN settings safely. |
| [monitor-color-calibration-basics](skills/monitor-color-calibration-basics/SKILL.md) | Calibrate a monitor by eye and settings for consistent colour across photo and design work. |
| [mouse-double-click-repair](skills/mouse-double-click-repair/SKILL.md) | Diagnose and fix mice that double-click from switch wear, debounce or software settings. |
| [password-vault-emergency-access](skills/password-vault-emergency-access/SKILL.md) | Set up emergency access and recovery for a password vault without weakening daily security. |
| [pdf-form-filling-signing-workflow](skills/pdf-form-filling-signing-workflow/SKILL.md) | Fill, sign and return PDF forms legibly while keeping an editable master copy. |
| [phone-charging-port-diagnosis](skills/phone-charging-port-diagnosis/SKILL.md) | Tell apart lint, cable, charger and port damage when charging becomes intermittent. |
| [printer-spooler-queue-clearing](skills/printer-spooler-queue-clearing/SKILL.md) | Clear stuck print jobs and restart the spooler without losing drivers or settings. |
| [ram-upgrade-compatibility-check](skills/ram-upgrade-compatibility-check/SKILL.md) | Match RAM type, speed, voltage and slot layout before buying memory for a laptop or PC. |
| [screenshot-annotation-workflow](skills/screenshot-annotation-workflow/SKILL.md) | Capture, annotate and share screenshots that pinpoint issues without exposing private data. |
| [spreadsheet-pivot-table-audit](skills/spreadsheet-pivot-table-audit/SKILL.md) | Audit pivot tables for stale caches, wrong aggregations and hidden filters before trusting totals. |
| [ssd-health-smart-monitoring](skills/ssd-health-smart-monitoring/SKILL.md) | Read SSD SMART data and endurance ratings to replace drives before they fail. |
| [stolen-laptop-response-plan](skills/stolen-laptop-response-plan/SKILL.md) | Protect data and accounts after laptop theft, from remote lock to password rotation. |
| [touchscreen-ghost-touch-triage](skills/touchscreen-ghost-touch-triage/SKILL.md) | Diagnose phantom taps from screen protectors, chargers, moisture and digitiser damage. |
| [two-device-sync-conflict-resolution](skills/two-device-sync-conflict-resolution/SKILL.md) | Resolve sync conflicts between phone and computer without losing the newest work. |
| [vpn-split-tunnel-troubleshooting](skills/vpn-split-tunnel-troubleshooting/SKILL.md) | Repair split-tunnel VPNs where local printers, LAN devices or selected sites stop working. |
| [webcam-lighting-privacy-setup](skills/webcam-lighting-privacy-setup/SKILL.md) | Position webcam and lighting for clear calls, with physical privacy controls. |
| [wifi-channel-interference-diagnosis](skills/wifi-channel-interference-diagnosis/SKILL.md) | Find crowded Wi-Fi channels and neighbour interference, then retune bands for stable throughput. |
| [windows-blue-screen-minidump-reading](skills/windows-blue-screen-minidump-reading/SKILL.md) | Read blue-screen stop codes and minidumps to find the faulty driver or hardware. |
| [windows-driver-rollback-procedure](skills/windows-driver-rollback-procedure/SKILL.md) | Roll back a bad Windows driver cleanly and stop Windows reinstalling it immediately. |
| [wireless-charging-alignment-fix](skills/wireless-charging-alignment-fix/SKILL.md) | Fix slow or interrupted wireless charging caused by alignment, cases and heat. |

### Defensive security, privacy & safety (25)

| Skill | What it does |
|---|---|
| [banking-app-security-habits](skills/banking-app-security-habits/SKILL.md) | Use mobile banking safely on everyday phones without risky shortcuts. |
| [delivery-parcel-scam-spotting](skills/delivery-parcel-scam-spotting/SKILL.md) | Check parcel and customs messages without paying fake fees or installing apps. |
| [device-encryption-setup](skills/device-encryption-setup/SKILL.md) | Turn on full-disk encryption on phones and computers and safeguard recovery keys. |
| [document-shredding-privacy](skills/document-shredding-privacy/SKILL.md) | Dispose of paper and digital documents containing personal data safely. |
| [elderly-scam-defense-coaching](skills/elderly-scam-defense-coaching/SKILL.md) | Coach older relatives to pause, verify, and call family before acting on urgent requests. |
| [emergency-contact-card-family](skills/emergency-contact-card-family/SKILL.md) | Create wallet and phone emergency contact cards for every family member. |
| [encrypted-messaging-habits](skills/encrypted-messaging-habits/SKILL.md) | Use end-to-end encrypted messaging features correctly, including disappearing messages and backups. |
| [fake-bank-call-spotting](skills/fake-bank-call-spotting/SKILL.md) | Recognise callers impersonating bank staff and end the call safely. |
| [fake-charity-donation-checks](skills/fake-charity-donation-checks/SKILL.md) | Verify disaster and charity appeals before donating money or sharing them. |
| [family-password-sharing-safely](skills/family-password-sharing-safely/SKILL.md) | Share streaming, Wi-Fi, and household passwords with family without spreading risk. |
| [fire-extinguisher-home-readiness](skills/fire-extinguisher-home-readiness/SKILL.md) | Place, inspect, and learn to use home fire extinguishers and alarms safely. |
| [flood-earthquake-preparedness](skills/flood-earthquake-preparedness/SKILL.md) | Prepare household plans, kits, and meeting points for floods and earthquakes. |
| [identity-theft-recovery-steps](skills/identity-theft-recovery-steps/SKILL.md) | Act methodically when someone uses your identity for loans, accounts, or purchases. |
| [investment-group-scam-defense](skills/investment-group-scam-defense/SKILL.md) | Spot fake investment groups promising guaranteed returns through chat apps. |
| [lost-phone-response-plan](skills/lost-phone-response-plan/SKILL.md) | Prepare and execute steps to locate, lock, and protect accounts on a lost phone. |
| [passkey-adoption-guide](skills/passkey-adoption-guide/SKILL.md) | Adopt passkeys for phishing-resistant sign-in while keeping a workable fallback. |
| [school-device-safety-rules](skills/school-device-safety-rules/SKILL.md) | Set practical safety rules for school laptops, tablets, and student accounts. |
| [secure-cloud-backup-privacy](skills/secure-cloud-backup-privacy/SKILL.md) | Back up files to cloud storage with encryption, sharing control, and restore tests. |
| [security-key-hardware-setup](skills/security-key-hardware-setup/SKILL.md) | Set up hardware security keys for high-value accounts with a spare key plan. |
| [sim-swap-defense](skills/sim-swap-defense/SKILL.md) | Reduce the risk of phone-number takeover and respond fast if signal suddenly disappears. |
| [smart-tv-privacy-settings](skills/smart-tv-privacy-settings/SKILL.md) | Configure smart TV data collection, voice, and camera settings for household privacy. |
| [social-media-hacked-recovery](skills/social-media-hacked-recovery/SKILL.md) | Regain a hacked social account and limit damage to friends and followers. |
| [teen-social-media-safety-plan](skills/teen-social-media-safety-plan/SKILL.md) | Build a teen social media plan covering privacy, strangers, images, and reporting. |
| [usb-drive-malware-defense](skills/usb-drive-malware-defense/SKILL.md) | Use USB drives safely between computers without spreading malware or losing files. |
| [vpn-selection-privacy-basics](skills/vpn-selection-privacy-basics/SKILL.md) | Choose and use a VPN realistically without trusting exaggerated privacy claims. |

### More specialties (12)

| Skill | What it does |
|---|---|
| [acehnese-learning-basics](skills/acehnese-learning-basics/SKILL.md) | Begin Acehnese for respectful communication in Aceh communities. |
| [banjarese-learning-basics](skills/banjarese-learning-basics/SKILL.md) | Learn Banjarese for everyday communication in South Kalimantan. |
| [buginese-learning-basics](skills/buginese-learning-basics/SKILL.md) | Begin Buginese conversation and courtesy for South Sulawesi communities. |
| [kalimantan-river-journey](skills/kalimantan-river-journey/SKILL.md) | Plan a Kalimantan river journey for jungle lodges and orangutan viewing with permits, boats, and insect protection. |
| [live-looping-performance-setup](skills/live-looping-performance-setup/SKILL.md) | Build a reliable live-looping rig with sync, foot control, and recovery plans. |
| [madurese-learning-basics](skills/madurese-learning-basics/SKILL.md) | Begin Madurese for family, travel, and community connection in Madura and East Java. |
| [makassarese-learning-basics](skills/makassarese-learning-basics/SKILL.md) | Start Makassarese for daily life and rapport in South Sulawesi. |
| [minangkabau-learning-basics](skills/minangkabau-learning-basics/SKILL.md) | Learn Minangkabau conversation for West Sumatra family and community life. |
| [room-tone-continuity-editing](skills/room-tone-continuity-editing/SKILL.md) | Record and lay room tone so dialogue edits do not jump between silence and background noise. |
| [software-license-compliance-basics](skills/software-license-compliance-basics/SKILL.md) | Keep software use legal across personal, business, fonts, and open-source components. |
| [sulawesi-overland-exploration](skills/sulawesi-overland-exploration/SKILL.md) | Plan Sulawesi overland exploration across Toraja, lakes, and coasts with long transfers and cultural sensitivity. |
| [sumatra-highlands-road-route](skills/sumatra-highlands-road-route/SKILL.md) | Plan a Sumatra highlands road route through lakes, volcano towns, and long winding drives with realistic pacing. |

### UX research, design systems & short-form video specialties (50)

| Skill | What it does |
|---|---|
| [affinity-diagram-synthesis](skills/affinity-diagram-synthesis/SKILL.md) | Synthesize qualitative research into an affinity diagram that groups evidence into defensible themes, not topic buckets. |
| [card-sorting-information-architecture](skills/card-sorting-information-architecture/SKILL.md) | Run open, closed, and hybrid card sorts to learn users' mental models for navigation and content grouping. |
| [cognitive-walkthrough-method](skills/cognitive-walkthrough-method/SKILL.md) | Apply cognitive walkthroughs to test whether first-time users can learn a flow by exploration, step by step. |
| [component-api-documentation](skills/component-api-documentation/SKILL.md) | Document component APIs (props, slots, events, accessibility) so designers and developers use components correctly the first time. |
| [contextual-inquiry-fieldwork](skills/contextual-inquiry-fieldwork/SKILL.md) | Plan contextual inquiry sessions that observe people doing real work in their environment and interpret findings with them. |
| [design-system-audit-inventory](skills/design-system-audit-inventory/SKILL.md) | Audit a design system inventory to find duplicate, orphaned, and inconsistent components across products. |
| [diary-study-design-analysis](skills/diary-study-design-analysis/SKILL.md) | Design diary studies that capture behavior over time without exhausting participants or drowning in unstructured entries. |
| [figma-branching-version-control](skills/figma-branching-version-control/SKILL.md) | Use Figma branching and version history to explore design changes safely and merge without overwriting teammates' work. |
| [figma-component-properties](skills/figma-component-properties/SKILL.md) | Use Figma component properties (boolean, text, instance swap, variant) to make components flexible without variant explosion. |
| [figma-dev-mode-handoff](skills/figma-dev-mode-handoff/SKILL.md) | Prepare Figma files for Dev Mode handoff so engineers get specs, tokens, and assets without designer archaeology. |
| [figma-variants-state-matrix](skills/figma-variants-state-matrix/SKILL.md) | Build complete variant state matrices in Figma covering interaction, validation, and responsive states without gaps. |
| [first-click-testing-analysis](skills/first-click-testing-analysis/SKILL.md) | Use first-click tests to check whether users start tasks in the right place, since first clicks predict eventual success. |
| [five-second-test-interpretation](skills/five-second-test-interpretation/SKILL.md) | Run five-second tests to measure first impressions, message clarity, and what users remember from a screen. |
| [heuristic-evaluation-reporting](skills/heuristic-evaluation-reporting/SKILL.md) | Conduct heuristic evaluations that produce prioritized, evidence-based findings instead of opinion lists. |
| [jobs-to-be-done-interviews](skills/jobs-to-be-done-interviews/SKILL.md) | Run Jobs-to-Be-Done switch interviews that reconstruct the timeline, forces, and trade-offs behind a purchase or change. |
| [journey-map-facilitation](skills/journey-map-facilitation/SKILL.md) | Facilitate journey mapping that aligns teams on the end-to-end experience, pain points, and opportunity ownership. |
| [moderated-interview-guide-design](skills/moderated-interview-guide-design/SKILL.md) | Design a moderated interview guide with funnel questions, neutral probes, and time-boxed sections that surface real behavior. |
| [participant-recruitment-screening](skills/participant-recruitment-screening/SKILL.md) | Recruit the right UX research participants with screeners that filter behavior without leaking the desired answers. |
| [persona-evidence-auditing](skills/persona-evidence-auditing/SKILL.md) | Audit personas for evidence quality so teams stop designing for fictional characters with invented details. |
| [reels-audio-mix-voiceover](skills/reels-audio-mix-voiceover/SKILL.md) | Mix voiceover, music, and natural sound for Reels so speech stays clear on phone speakers. |
| [reels-before-after-transformation](skills/reels-before-after-transformation/SKILL.md) | Film a before/after transformation Reel with matched angles and honest lighting. |
| [reels-cover-frame-design](skills/reels-cover-frame-design/SKILL.md) | Choose and design a Reel cover frame that stays legible in the profile grid and search results. |
| [reels-insights-metric-review](skills/reels-insights-metric-review/SKILL.md) | Review Instagram Reels insights weekly to decide topics, lengths, and formats with data. |
| [service-blueprint-mapping](skills/service-blueprint-mapping/SKILL.md) | Build service blueprints that connect customer actions to frontstage, backstage, and support processes and failure points. |
| [short-form-retention-graph-reading](skills/short-form-retention-graph-reading/SKILL.md) | Read a retention graph to find exactly where viewers leave and what to change next time. |
| [short-form-script-beats-30s](skills/short-form-script-beats-30s/SKILL.md) | Write a 30-second short-form script in timed beats: hook, tension, steps, payoff, and call to action. |
| [short-form-series-episode-planning](skills/short-form-series-episode-planning/SKILL.md) | Plan a short-form series with a repeatable format, episode arc, and numbering viewers can binge. |
| [shorts-audience-retention-fixes](skills/shorts-audience-retention-fixes/SKILL.md) | Fix specific Shorts retention problems: weak opens, mid-video sag, and abrupt endings. |
| [shorts-loop-ending-design](skills/shorts-loop-ending-design/SKILL.md) | End a YouTube Short so the final frame and sentence flow naturally back into the opening for replays. |
| [shorts-pov-camera-angles](skills/shorts-pov-camera-angles/SKILL.md) | Use POV and over-shoulder angles in Shorts to put the viewer inside the action. |
| [shorts-title-hashtag-pack](skills/shorts-title-hashtag-pack/SKILL.md) | Write a Shorts title and hashtag set that clarifies topic for search without stuffing keywords. |
| [stitch-commentary-structure](skills/stitch-commentary-structure/SKILL.md) | Build a Stitch that quotes a short clip fairly, then answers it with evidence or a better method. |
| [tiktok-analytics-video-diagnosis](skills/tiktok-analytics-video-diagnosis/SKILL.md) | Diagnose a single TikTok's performance using traffic source, watch time, and audience data. |
| [tiktok-comment-prompt-design](skills/tiktok-comment-prompt-design/SKILL.md) | Write comment prompts that invite specific, answerable replies instead of generic engagement bait. |
| [tiktok-duet-response-format](skills/tiktok-duet-response-format/SKILL.md) | Structure a Duet that adds reaction, correction, or demonstration value beside the original video. |
| [tiktok-hook-first-3-seconds](skills/tiktok-hook-first-3-seconds/SKILL.md) | Design a first-three-seconds hook that states the payoff, shows motion, and earns the next swipe-stop. |
| [tiktok-live-repurpose-clips](skills/tiktok-live-repurpose-clips/SKILL.md) | Turn a TikTok LIVE session into standalone clips with context, captions, and clean starts and ends. |
| [tiktok-trending-sound-selection](skills/tiktok-trending-sound-selection/SKILL.md) | Pick a trending sound that fits your niche and timing instead of chasing every viral audio. |
| [tiktok-tutorial-step-reveal](skills/tiktok-tutorial-step-reveal/SKILL.md) | Teach a multi-step process on TikTok with numbered reveals paced for saves and replays. |
| [tree-testing-navigation-validation](skills/tree-testing-navigation-validation/SKILL.md) | Validate navigation labels and hierarchy with tree tests that measure findability without visual design distractions. |
| [unmoderated-test-task-writing](skills/unmoderated-test-task-writing/SKILL.md) | Write unmoderated usability test tasks that are realistic, unbiased, and scorable without a moderator present. |
| [user-flow-diagramming](skills/user-flow-diagramming/SKILL.md) | Diagram user flows that cover decisions, errors, and edge cases so screens are designed as a system, not isolated pages. |
| [ux-research-plan-writing](skills/ux-research-plan-writing/SKILL.md) | Write a decision-focused UX research plan that ties questions, methods, participants, and deadlines to a product decision. |
| [vertical-broll-shot-list](skills/vertical-broll-shot-list/SKILL.md) | Plan a vertical B-roll shot list that covers every script line with 9:16-safe framing. |
| [vertical-product-demo-15s](skills/vertical-product-demo-15s/SKILL.md) | Demo a product in 15 vertical seconds: problem, use, result, and one proof detail. |
| [vertical-video-caption-burn-in](skills/vertical-video-caption-burn-in/SKILL.md) | Burn in readable captions for vertical video with correct timing, line breaks, and safe-zone placement. |
| [vertical-video-color-grade-mobile](skills/vertical-video-color-grade-mobile/SKILL.md) | Grade vertical phone footage for consistent skin tones and contrast across clips and lighting changes. |
| [vertical-video-text-hierarchy](skills/vertical-video-text-hierarchy/SKILL.md) | Design on-screen text hierarchy for vertical video: headline, support line, and caption roles. |
| [vertical-video-thumbnail-ab-test](skills/vertical-video-thumbnail-ab-test/SKILL.md) | A/B test vertical video covers or opening frames with one variable changed at a time. |
| [wireframe-fidelity-decisions](skills/wireframe-fidelity-decisions/SKILL.md) | Choose wireframe fidelity deliberately so stakeholders review structure and flow instead of arguing about colors. |

### Short-form video, databases, APIs & backend specialties (50)

| Skill | What it does |
|---|---|
| [api-idempotency-key-design](skills/api-idempotency-key-design/SKILL.md) | Design idempotency keys for unsafe API operations so retries never double-charge or double-create. |
| [api-pagination-cursor-design](skills/api-pagination-cursor-design/SKILL.md) | Design cursor-based API pagination that stays stable under inserts and scales past offset limits. |
| [api-rate-limiting-strategy](skills/api-rate-limiting-strategy/SKILL.md) | Design API rate limits by tier, endpoint cost, and abuse signals with clear 429 responses. |
| [api-versioning-migration-plan](skills/api-versioning-migration-plan/SKILL.md) | Plan API versioning and client migration with deprecation headers, telemetry, and sunset dates. |
| [background-job-queue-design](skills/background-job-queue-design/SKILL.md) | Design background job queues with visibility timeouts, dead letters, and per-queue concurrency. |
| [cron-job-idempotency-audit](skills/cron-job-idempotency-audit/SKILL.md) | Audit cron and scheduled jobs for idempotency, overlap locking, and missed-run recovery. |
| [dockerfile-layer-optimization](skills/dockerfile-layer-optimization/SKILL.md) | Optimize Dockerfiles for cache hits, small images, and reproducible builds with multi-stage patterns. |
| [elasticsearch-mapping-design](skills/elasticsearch-mapping-design/SKILL.md) | Design Elasticsearch/OpenSearch mappings with correct field types, analyzers, and shard sizing. |
| [graphql-n-plus-one-detection](skills/graphql-n-plus-one-detection/SKILL.md) | Detect and fix GraphQL N+1 queries with DataLoader batching and query logging. |
| [graphql-schema-federation-planning](skills/graphql-schema-federation-planning/SKILL.md) | Plan GraphQL federation boundaries, entity keys, and ownership across services. |
| [grpc-service-contract-design](skills/grpc-service-contract-design/SKILL.md) | Design gRPC protobuf contracts with backward-compatible evolution and deadline-aware clients. |
| [mongodb-aggregation-pipeline-review](skills/mongodb-aggregation-pipeline-review/SKILL.md) | Review MongoDB aggregation pipelines for index use, stage ordering, and memory limits. |
| [mongodb-schema-migration-plan](skills/mongodb-schema-migration-plan/SKILL.md) | Plan MongoDB schema migrations with dual-write or lazy migration and validation rules. |
| [mysql-innodb-lock-debugging](skills/mysql-innodb-lock-debugging/SKILL.md) | Debug MySQL InnoDB lock waits and deadlocks using performance_schema and SHOW ENGINE INNODB STATUS. |
| [mysql-replication-lag-diagnosis](skills/mysql-replication-lag-diagnosis/SKILL.md) | Diagnose MySQL replica lag from long transactions, single-threaded apply, or network and disk bottlenecks. |
| [postgres-connection-pool-sizing](skills/postgres-connection-pool-sizing/SKILL.md) | Size PostgreSQL connection pools (PgBouncer or app pools) from concurrency, query time, and database limits. |
| [postgres-index-design-review](skills/postgres-index-design-review/SKILL.md) | Review PostgreSQL index proposals for column order, selectivity, partial predicates, and write overhead. |
| [postgres-slow-query-triage](skills/postgres-slow-query-triage/SKILL.md) | Triage slow PostgreSQL queries using EXPLAIN ANALYZE, pg_stat_statements, and wait events before changing indexes or code. |
| [postgres-vacuum-bloat-check](skills/postgres-vacuum-bloat-check/SKILL.md) | Diagnose PostgreSQL table and index bloat and tune autovacuum for update-heavy tables. |
| [redis-cache-stampede-prevention](skills/redis-cache-stampede-prevention/SKILL.md) | Prevent Redis cache stampedes with request coalescing, early refresh, and jittered TTLs on hot keys. |
| [redis-memory-eviction-audit](skills/redis-memory-eviction-audit/SKILL.md) | Audit Redis memory use, eviction policy, and big keys before hitting maxmemory in production. |
| [reels-brand-safety-review](skills/reels-brand-safety-review/SKILL.md) | Review a Reel for brand safety: claims, music rights, disclosures, and comment-risk before posting. |
| [reels-collab-post-planning](skills/reels-collab-post-planning/SKILL.md) | Plan an Instagram Collab Reel with shared roles, credit, timing, and audience fit. |
| [reels-cross-post-adaptation](skills/reels-cross-post-adaptation/SKILL.md) | Adapt one video for TikTok, Reels, and Shorts with platform-specific captions, covers, and UI safe zones. |
| [reels-myth-busting-format](skills/reels-myth-busting-format/SKILL.md) | Bust a niche myth on Reels by stating it fairly, testing it visibly, and giving the correct practice. |
| [reels-save-worthy-checklist-video](skills/reels-save-worthy-checklist-video/SKILL.md) | Design a checklist Reel viewers save: clear items, readable pacing, and a screenshot-friendly summary. |
| [reels-transition-match-cut](skills/reels-transition-match-cut/SKILL.md) | Execute match-cut transitions in Reels by aligning shape, movement, and framing between shots. |
| [rest-error-response-standard](skills/rest-error-response-standard/SKILL.md) | Standardize REST error responses with stable codes, request IDs, and safe messages. |
| [short-form-content-batch-shooting](skills/short-form-content-batch-shooting/SKILL.md) | Batch-shoot a week of short-form videos in one session without them looking identical. |
| [short-form-content-calendar-30day](skills/short-form-content-calendar-30day/SKILL.md) | Build a 30-day short-form content calendar balancing pillars, series, trends, and rest days. |
| [short-form-ugc-brief-writing](skills/short-form-ugc-brief-writing/SKILL.md) | Write a UGC brief for short-form creators covering hook options, must-show shots, claims, and deliverables. |
| [shorts-listicle-countdown-format](skills/shorts-listicle-countdown-format/SKILL.md) | Format a countdown listicle Short with escalating value and a strongest-item finale. |
| [shorts-playlist-series-organization](skills/shorts-playlist-series-organization/SKILL.md) | Organize Shorts into playlists and series shelves so binge-watching is effortless. |
| [shorts-remix-trend-adaptation](skills/shorts-remix-trend-adaptation/SKILL.md) | Adapt a trending Shorts format to your niche while adding an original twist viewers remember. |
| [shorts-voiceover-pacing-edit](skills/shorts-voiceover-pacing-edit/SKILL.md) | Edit voiceover pacing for Shorts by cutting breaths, tightening pauses, and matching cuts to emphasis. |
| [sqlite-wal-mode-tuning](skills/sqlite-wal-mode-tuning/SKILL.md) | Tune SQLite WAL mode, synchronous settings, and checkpointing for embedded and small-server workloads. |
| [tiktok-challenge-original-design](skills/tiktok-challenge-original-design/SKILL.md) | Design an original TikTok challenge with a simple repeatable action, clear rules, and a branded sound or hashtag. |
| [tiktok-comment-reply-video](skills/tiktok-comment-reply-video/SKILL.md) | Turn a viewer comment into a reply video that answers fully and credits the asker. |
| [tiktok-green-screen-explainer](skills/tiktok-green-screen-explainer/SKILL.md) | Use TikTok green screen to explain screenshots, charts, maps, and articles with clear pointing and pacing. |
| [tiktok-posting-time-experiment](skills/tiktok-posting-time-experiment/SKILL.md) | Run a posting-time experiment that separates time-of-day effects from topic and hook quality. |
| [tiktok-search-seo-captions](skills/tiktok-search-seo-captions/SKILL.md) | Write TikTok captions and on-screen text for search discovery using phrases viewers actually type. |
| [tiktok-storytime-arc-structure](skills/tiktok-storytime-arc-structure/SKILL.md) | Structure a TikTok storytime with stakes, escalation, a turning point, and a payoff within minutes. |
| [vertical-video-accessibility-captions](skills/vertical-video-accessibility-captions/SKILL.md) | Make vertical video accessible with captions, contrast, flashing safety, and audio description choices. |
| [vertical-video-export-settings](skills/vertical-video-export-settings/SKILL.md) | Export vertical video with resolution, bitrate, frame rate, and color settings that survive platform compression. |
| [vertical-video-lighting-small-room](skills/vertical-video-lighting-small-room/SKILL.md) | Light vertical video in a small room with one key light, window control, and background separation. |
| [vertical-video-prop-styling](skills/vertical-video-prop-styling/SKILL.md) | Style props and set dressing for vertical video so the frame reads clearly at phone size. |
| [vertical-video-speed-ramp](skills/vertical-video-speed-ramp/SKILL.md) | Use speed ramps in vertical video to compress waiting and emphasize key action moments. |
| [vertical-video-teleprompter-delivery](skills/vertical-video-teleprompter-delivery/SKILL.md) | Deliver scripted vertical video from a teleprompter while keeping eye contact and natural expression. |
| [webhook-delivery-reliability](skills/webhook-delivery-reliability/SKILL.md) | Build reliable webhook delivery with signing, retries, ordering notes, and receiver debugging tools. |
| [websocket-reconnection-strategy](skills/websocket-reconnection-strategy/SKILL.md) | Design WebSocket reconnection with backoff, resume tokens, and missed-message recovery. |

### DevOps, infrastructure & fitness habit specialties (50)

| Skill | What it does |
|---|---|
| [active-recovery-day-planning](skills/active-recovery-day-planning/SKILL.md) | Plan active recovery days with easy movement that supports training without adding fatigue. |
| [ankle-mobility-balance-drills](skills/ankle-mobility-balance-drills/SKILL.md) | Improve ankle movement and steadiness with simple drills that support walking, stairs, and sport. |
| [api-contract-testing-setup](skills/api-contract-testing-setup/SKILL.md) | Set up API contract tests between consumers and providers to catch breaking changes in CI. |
| [balance-training-for-beginners](skills/balance-training-for-beginners/SKILL.md) | Develop everyday balance safely with progressive standing drills and environmental supports. |
| [beginner-bodyweight-circuit-planning](skills/beginner-bodyweight-circuit-planning/SKILL.md) | Plan a safe beginner bodyweight circuit using foundational movements, sensible work-rest ratios, and gradual progression. |
| [blue-green-deployment-plan](skills/blue-green-deployment-plan/SKILL.md) | Plan blue-green deployments with traffic switching, DB compatibility, and instant rollback. |
| [canary-release-monitoring](skills/canary-release-monitoring/SKILL.md) | Run canary releases with progressive traffic, SLO comparison, and automatic halt criteria. |
| [ci-flaky-test-quarantine](skills/ci-flaky-test-quarantine/SKILL.md) | Quarantine and fix flaky CI tests with detection, ownership, and expiry dates. |
| [ci-pipeline-cache-optimization](skills/ci-pipeline-cache-optimization/SKILL.md) | Speed up CI pipelines with dependency caching, parallelism, and fail-fast job ordering. |
| [core-stability-foundations](skills/core-stability-foundations/SKILL.md) | Build foundational core stability with breathing, bracing, and low-risk exercises that support daily movement. |
| [database-backup-restore-drill](skills/database-backup-restore-drill/SKILL.md) | Run database backup and restore drills proving RPO/RTO with timed, verified recovery. |
| [database-migration-rollback-plan](skills/database-migration-rollback-plan/SKILL.md) | Write database migration plans with expand-contract steps and tested rollback for each change. |
| [docker-compose-local-dev-setup](skills/docker-compose-local-dev-setup/SKILL.md) | Set up Docker Compose local development that mirrors production services without production secrets. |
| [docker-image-security-scan-triage](skills/docker-image-security-scan-triage/SKILL.md) | Triage container image vulnerability scans by exploitability, base image updates, and fix SLAs. |
| [dumbbell-home-workout-structure](skills/dumbbell-home-workout-structure/SKILL.md) | Structure effective dumbbell workouts at home with exercise selection, sets, and progression using limited weights. |
| [evening-wind-down-checklist](skills/evening-wind-down-checklist/SKILL.md) | Design a repeatable 60-minute evening wind-down that signals bedtime and protects sleep quality. |
| [exercise-soreness-general-education](skills/exercise-soreness-general-education/SKILL.md) | Understand normal post-exercise muscle soreness, its typical timeline, and red flags that need medical attention. |
| [feature-flag-cleanup-audit](skills/feature-flag-cleanup-audit/SKILL.md) | Audit and remove stale feature flags to reduce code paths and testing burden. |
| [firewall-ufw-rule-design](skills/firewall-ufw-rule-design/SKILL.md) | Design UFW firewall rules with default deny, least-privilege ports, and safe remote changes. |
| [hip-mobility-daily-routine](skills/hip-mobility-daily-routine/SKILL.md) | Maintain comfortable hip movement for walking, squatting, and sitting with a short daily routine. |
| [home-workout-space-setup](skills/home-workout-space-setup/SKILL.md) | Set up a compact, safe home workout corner that removes friction from daily exercise. |
| [hydration-during-exercise-planning](skills/hydration-during-exercise-planning/SKILL.md) | Plan fluid intake before, during, and after exercise for comfort and performance in different conditions. |
| [incident-postmortem-backend](skills/incident-postmortem-backend/SKILL.md) | Write blameless backend incident postmortems with timeline, root cause, and tracked action items. |
| [jump-rope-beginner-technique](skills/jump-rope-beginner-technique/SKILL.md) | Learn jump rope from scratch with sizing, footwork, and short intervals that build coordination and fitness. |
| [kubernetes-pod-crashloop-debugging](skills/kubernetes-pod-crashloop-debugging/SKILL.md) | Debug Kubernetes CrashLoopBackOff pods via logs, events, probes, and resource limits. |
| [kubernetes-resource-requests-tuning](skills/kubernetes-resource-requests-tuning/SKILL.md) | Tune Kubernetes CPU/memory requests and limits from real usage to stop throttling and OOMKills. |
| [kubernetes-rolling-update-safety](skills/kubernetes-rolling-update-safety/SKILL.md) | Make Kubernetes rolling updates safe with readiness gates, surge settings, and rollback triggers. |
| [linux-disk-full-incident-response](skills/linux-disk-full-incident-response/SKILL.md) | Respond to Linux disk-full incidents by finding culprits safely without deleting needed data. |
| [linux-log-rotation-setup](skills/linux-log-rotation-setup/SKILL.md) | Set up logrotate and journald limits so logs never fill the disk while retaining needed history. |
| [linux-systemd-service-authoring](skills/linux-systemd-service-authoring/SKILL.md) | Author systemd units with restart policy, sandboxing, resource limits, and journal logging. |
| [linux-user-permission-audit](skills/linux-user-permission-audit/SKILL.md) | Audit Linux users, sudo rights, SSH keys, and file permissions on a server. |
| [load-testing-capacity-planning](skills/load-testing-capacity-planning/SKILL.md) | Plan load tests that find capacity limits safely with realistic traffic models and SLO thresholds. |
| [low-impact-cardio-options-guide](skills/low-impact-cardio-options-guide/SKILL.md) | Choose and rotate low-impact cardio options that raise heart rate while being kind to joints. |
| [mobility-flow-for-desk-workers](skills/mobility-flow-for-desk-workers/SKILL.md) | Use a short daily mobility flow to counteract hours of sitting and restore comfortable movement. |
| [morning-light-wake-routine](skills/morning-light-wake-routine/SKILL.md) | Build a gentle morning routine using daylight, movement, and a consistent wake time to start the day alert. |
| [neck-and-shoulder-movement-breaks](skills/neck-and-shoulder-movement-breaks/SKILL.md) | Relieve everyday neck and shoulder stiffness from screens with gentle movement breaks and workspace tweaks. |
| [nginx-reverse-proxy-config](skills/nginx-reverse-proxy-config/SKILL.md) | Configure Nginx as reverse proxy with correct headers, timeouts, buffering, and upstream health handling. |
| [nginx-tls-certificate-renewal](skills/nginx-tls-certificate-renewal/SKILL.md) | Automate TLS certificate issuance and renewal for Nginx with monitoring before expiry. |
| [observability-logging-standard](skills/observability-logging-standard/SKILL.md) | Define structured logging standards with correlation IDs, levels, and PII rules across services. |
| [post-workout-cool-down-routine](skills/post-workout-cool-down-routine/SKILL.md) | Use a short cool-down to bring breathing down, restore comfortable range, and transition out of training. |
| [pre-workout-snack-timing-guide](skills/pre-workout-snack-timing-guide/SKILL.md) | Time and choose pre-workout snacks for energy and stomach comfort across different session types. |
| [progressive-overload-logging-basics](skills/progressive-overload-logging-basics/SKILL.md) | Track workouts so small, planned increases in reps, load, or time drive steady fitness progress. |
| [resistance-band-workout-planning](skills/resistance-band-workout-planning/SKILL.md) | Plan full-body resistance band workouts with anchoring safety, tension selection, and progression. |
| [rest-day-routine-design](skills/rest-day-routine-design/SKILL.md) | Design rest days that genuinely restore energy through sleep, food, light activity, and mental downtime. |
| [secrets-rotation-runbook](skills/secrets-rotation-runbook/SKILL.md) | Rotate application secrets and API keys with dual-credential overlap and zero downtime. |
| [ssh-hardening-checklist-server](skills/ssh-hardening-checklist-server/SKILL.md) | Harden SSH on a Linux server with key-only auth, fail2ban, and safe lockout prevention. |
| [stair-climbing-fitness-habit](skills/stair-climbing-fitness-habit/SKILL.md) | Build cardiovascular fitness and leg strength by adding planned stair climbing to everyday routes. |
| [walking-meeting-route-planning](skills/walking-meeting-route-planning/SKILL.md) | Turn suitable meetings and calls into walks with planned routes, timing, and note-taking safeguards. |
| [workout-warm-up-sequence-design](skills/workout-warm-up-sequence-design/SKILL.md) | Design a five-to-ten-minute warm-up that prepares joints, muscles, and focus for the session ahead. |
| [wrist-and-hand-mobility-breaks](skills/wrist-and-hand-mobility-breaks/SKILL.md) | Keep wrists and hands comfortable during typing-heavy days with mobility, stretch, and workload pacing. |

### Nutrition, sleep, wellness & defensive security specialties (50)

| Skill | What it does |
|---|---|
| [account-recovery-kit-design](skills/account-recovery-kit-design/SKILL.md) | Build an offline recovery kit so account loss does not become permanent lockout. |
| [activity-tracker-data-review](skills/activity-tracker-data-review/SKILL.md) | Review activity tracker data weekly to spot trends and make one useful adjustment without obsessing over numbers. |
| [alcohol-free-evening-routine-ideas](skills/alcohol-free-evening-routine-ideas/SKILL.md) | Design satisfying alcohol-free evenings with alternative drinks, activities, and social scripts. |
| [bedroom-temperature-comfort-setup](skills/bedroom-temperature-comfort-setup/SKILL.md) | Set up bedroom temperature, bedding, and airflow for comfortable, uninterrupted sleep. |
| [body-scan-relaxation-practice](skills/body-scan-relaxation-practice/SKILL.md) | Use a guided body scan to release physical tension and build awareness from head to toe. |
| [border-crossing-device-privacy](skills/border-crossing-device-privacy/SKILL.md) | Understand lawful options to protect device data when crossing borders. |
| [browser-extension-risk-audit](skills/browser-extension-risk-audit/SKILL.md) | Audit browser extensions for excessive permissions, abandonment, and data collection. |
| [caffeine-timing-and-sleep](skills/caffeine-timing-and-sleep/SKILL.md) | Adjust caffeine timing and amount to protect sleep while keeping the morning ritual you enjoy. |
| [child-online-safety-settings](skills/child-online-safety-settings/SKILL.md) | Set age-appropriate device, app, and platform controls with the child involved. |
| [community-fitness-class-selection](skills/community-fitness-class-selection/SKILL.md) | Choose community fitness classes that match your level, schedule, budget, and social preferences. |
| [cookie-consent-privacy-review](skills/cookie-consent-privacy-review/SKILL.md) | Review cookie banners and trackers so consent choices are real and honored. |
| [cooking-at-home-frequency-habit](skills/cooking-at-home-frequency-habit/SKILL.md) | Increase home cooking gradually with simple repeatable meals, batch strategies, and realistic scheduling. |
| [credential-stuffing-defense-basics](skills/credential-stuffing-defense-basics/SKILL.md) | Defend accounts and login pages against automated reuse of leaked passwords. |
| [data-breach-notification-playbook](skills/data-breach-notification-playbook/SKILL.md) | Prepare a calm, lawful notification process before a breach forces improvisation. |
| [digital-footprint-reduction-plan](skills/digital-footprint-reduction-plan/SKILL.md) | Shrink a person's public data trail across search results, brokers, and old accounts. |
| [digital-sunset-evening-habit](skills/digital-sunset-evening-habit/SKILL.md) | Create a digital sunset that ends recreational screen time before bed to protect sleep and attention. |
| [doxxing-prevention-for-creators](skills/doxxing-prevention-for-creators/SKILL.md) | Protect a public creator's home, family, and routine from being identified. |
| [elder-fraud-prevention-coaching](skills/elder-fraud-prevention-coaching/SKILL.md) | Coach older adults to recognize and resist common financial scams. |
| [email-alias-privacy-system](skills/email-alias-privacy-system/SKILL.md) | Use email aliases to contain spam, track leaks, and protect the primary address. |
| [fitness-goal-setting-framework](skills/fitness-goal-setting-framework/SKILL.md) | Set fitness goals that are specific, measurable, and process-based so progress survives motivation swings. |
| [grocery-list-for-balanced-meals](skills/grocery-list-for-balanced-meals/SKILL.md) | Build a grocery list template that makes balanced meals easy and reduces impulse buys and waste. |
| [investment-scam-red-flags](skills/investment-scam-red-flags/SKILL.md) | Evaluate investment offers for fraud signals before any money moves. |
| [jet-lag-general-adjustment-tips](skills/jet-lag-general-adjustment-tips/SKILL.md) | Reduce jet lag with light, meal, and sleep timing strategies before, during, and after long flights. |
| [journaling-for-stress-reflection](skills/journaling-for-stress-reflection/SKILL.md) | Use structured journaling to process stress, spot patterns, and turn rumination into next steps. |
| [lost-device-remote-lock-drill](skills/lost-device-remote-lock-drill/SKILL.md) | Rehearse the first hour after a phone or laptop goes missing. |
| [mindful-eating-practice-guide](skills/mindful-eating-practice-guide/SKILL.md) | Practise mindful eating to notice hunger, fullness, and flavour, and to make meals more satisfying. |
| [mindfulness-meditation-beginner-guide](skills/mindfulness-meditation-beginner-guide/SKILL.md) | Start a sustainable mindfulness meditation practice with short sessions, posture basics, and handling a wandering mind. |
| [nature-walk-mindfulness-practice](skills/nature-walk-mindfulness-practice/SKILL.md) | Combine walking in green spaces with mindful attention for restoration, gentle exercise, and mood support. |
| [outdoor-exercise-weather-safety](skills/outdoor-exercise-weather-safety/SKILL.md) | Exercise outdoors safely across heat, cold, rain, and poor air quality with clothing and route adjustments. |
| [pantry-staples-for-quick-meals](skills/pantry-staples-for-quick-meals/SKILL.md) | Stock a pantry and freezer that can produce a balanced meal in 15 minutes on low-energy days. |
| [passkey-migration-planning](skills/passkey-migration-planning/SKILL.md) | Plan a phased move from passwords to passkeys without locking users out of critical accounts. |
| [phishing-simulation-training-design](skills/phishing-simulation-training-design/SKILL.md) | Design ethical phishing simulations that teach rather than shame employees. |
| [post-workout-meal-planning-basics](skills/post-workout-meal-planning-basics/SKILL.md) | Plan post-workout meals with protein, carbohydrate, and fluids to support recovery and daily nutrition. |
| [progressive-muscle-relaxation-guide](skills/progressive-muscle-relaxation-guide/SKILL.md) | Practise progressive muscle relaxation by tensing and releasing muscle groups to learn the feeling of letting go. |
| [protein-at-breakfast-habit-building](skills/protein-at-breakfast-habit-building/SKILL.md) | Add a reliable protein source to breakfast to support satiety, muscle, and steadier morning energy. |
| [public-wifi-safety-protocol](skills/public-wifi-safety-protocol/SKILL.md) | Use public Wi-Fi safely for work and personal tasks while traveling. |
| [qr-code-scam-awareness](skills/qr-code-scam-awareness/SKILL.md) | Teach people to verify QR codes before scanning and paying. |
| [quit-smoking-support-planning](skills/quit-smoking-support-planning/SKILL.md) | Plan a quit-smoking attempt with trigger mapping, support options, and relapse-prevention strategies. |
| [ransomware-prevention-for-families](skills/ransomware-prevention-for-families/SKILL.md) | Protect household computers and photos from ransomware with backups and habits. |
| [ransomware-recovery-readiness](skills/ransomware-recovery-readiness/SKILL.md) | Prepare an organization to recover from ransomware without paying under pressure. |
| [romance-scam-recognition-guide](skills/romance-scam-recognition-guide/SKILL.md) | Spot romance-scam patterns early and exit safely before money is sent. |
| [secure-dns-configuration-guide](skills/secure-dns-configuration-guide/SKILL.md) | Configure encrypted, filtered DNS for a home or small office without breaking services. |
| [session-token-hygiene-review](skills/session-token-hygiene-review/SKILL.md) | Review active sessions and tokens across accounts and revoke stale or risky access. |
| [sim-swap-defense-checklist](skills/sim-swap-defense-checklist/SKILL.md) | Reduce the risk and impact of a fraudulent SIM swap on phone-number-based accounts. |
| [stolen-laptop-data-protection](skills/stolen-laptop-data-protection/SKILL.md) | Limit damage after a laptop theft through encryption, revocation, and reporting. |
| [travel-device-security-prep](skills/travel-device-security-prep/SKILL.md) | Prepare phones and laptops before travel to limit loss, theft, and account exposure. |
| [travel-sleep-routine-preservation](skills/travel-sleep-routine-preservation/SKILL.md) | Keep sleep steady while travelling with portable routines, light management, and hotel room setup. |
| [vegetable-variety-weekly-challenge](skills/vegetable-variety-weekly-challenge/SKILL.md) | Increase vegetable variety week by week with shopping, cooking, and flavour strategies that make it enjoyable. |
| [weekly-wellness-review-check-in](skills/weekly-wellness-review-check-in/SKILL.md) | Run a 20-minute weekly wellness review covering movement, sleep, food, mood, and one adjustment for next week. |
| [workout-buddy-accountability-system](skills/workout-buddy-accountability-system/SKILL.md) | Set up a workout buddy system with shared schedules, check-ins, and kind accountability that lasts. |

### Security governance, privacy & frontend framework specialties (50)

| Skill | What it does |
|---|---|
| [angular-signals-migration](skills/angular-signals-migration/SKILL.md) | Migrate Angular components from RxJS/zone-heavy patterns to signals, computed, and effects incrementally. |
| [angular-standalone-components](skills/angular-standalone-components/SKILL.md) | Structure Angular apps with standalone components, lazy routes, and functional providers instead of NgModules. |
| [anonymization-deidentification-basics](skills/anonymization-deidentification-basics/SKILL.md) | De-identify datasets while understanding re-identification limits. |
| [astro-islands-architecture](skills/astro-islands-architecture/SKILL.md) | Build content sites with Astro islands: zero JS by default, hydrate only interactive components with the right directive. |
| [business-email-compromise-defense](skills/business-email-compromise-defense/SKILL.md) | Prevent and detect mailbox takeover and payment-diversion fraud in a business. |
| [byod-security-policy-design](skills/byod-security-policy-design/SKILL.md) | Balance personal-device convenience with company data protection. |
| [consent-management-design](skills/consent-management-design/SKILL.md) | Design consent flows that are informed, granular, and revocable. |
| [css-anchor-positioning-tooltips](skills/css-anchor-positioning-tooltips/SKILL.md) | Position tooltips, popovers, and menus relative to their trigger with CSS anchor positioning instead of JavaScript measurement. |
| [css-cascade-layers-architecture](skills/css-cascade-layers-architecture/SKILL.md) | Organize CSS specificity with cascade layers so utilities, components, and overrides win predictably without !important wars. |
| [css-container-queries-layout](skills/css-container-queries-layout/SKILL.md) | Build component layouts that respond to their container size instead of the viewport using CSS container queries. |
| [css-custom-properties-theming](skills/css-custom-properties-theming/SKILL.md) | Build a themeable design system with CSS custom properties, color-scheme, and scoped overrides for dark mode and brands. |
| [css-grid-subgrid-patterns](skills/css-grid-subgrid-patterns/SKILL.md) | Align nested card content across rows using CSS subgrid so titles, bodies, and footers line up. |
| [css-has-selector-patterns](skills/css-has-selector-patterns/SKILL.md) | Use :has() as a parent/relational selector for form states, card highlighting, and quantity queries without JavaScript. |
| [css-logical-properties-i18n](skills/css-logical-properties-i18n/SKILL.md) | Write direction-agnostic CSS with logical properties so layouts flip correctly for RTL languages. |
| [css-nesting-authoring](skills/css-nesting-authoring/SKILL.md) | Author maintainable nested CSS natively, mirroring component structure while avoiding specificity traps. |
| [css-scroll-driven-animations](skills/css-scroll-driven-animations/SKILL.md) | Create scroll-linked progress bars, reveals, and parallax with CSS scroll-timeline and view-timeline without JavaScript scroll handlers. |
| [css-view-transitions-spa](skills/css-view-transitions-spa/SKILL.md) | Animate route and state changes with the View Transitions API for smooth shared-element morphs in SPAs and MPAs. |
| [data-classification-policy-design](skills/data-classification-policy-design/SKILL.md) | Design data labels people actually use to protect information appropriately. |
| [data-retention-deletion-schedule](skills/data-retention-deletion-schedule/SKILL.md) | Create retention periods and deletion routines that reduce breach impact. |
| [end-of-life-software-risk-plan](skills/end-of-life-software-risk-plan/SKILL.md) | Plan migration away from unsupported software before it becomes an incident. |
| [htmx-progressive-enhancement](skills/htmx-progressive-enhancement/SKILL.md) | Add interactivity with htmx attributes and server-rendered fragments while keeping pages working without JavaScript. |
| [insider-risk-awareness-program](skills/insider-risk-awareness-program/SKILL.md) | Reduce insider risk through culture, access design, and early support. |
| [invoice-fraud-verification-workflow](skills/invoice-fraud-verification-workflow/SKILL.md) | Verify invoices and payment instructions before money leaves the business. |
| [least-privilege-access-review](skills/least-privilege-access-review/SKILL.md) | Run recurring reviews that trim excessive permissions to what jobs need. |
| [nextjs-app-router-caching](skills/nextjs-app-router-caching/SKILL.md) | Control Next.js App Router caching layers — data cache, full route cache, router cache — and revalidation precisely. |
| [nextjs-image-optimization](skills/nextjs-image-optimization/SKILL.md) | Use next/image correctly with sizes, priority, placeholders, and remote patterns to cut LCP and bandwidth. |
| [patch-management-scheduling](skills/patch-management-scheduling/SKILL.md) | Schedule OS and application patching that balances security and uptime. |
| [privacy-impact-assessment-basics](skills/privacy-impact-assessment-basics/SKILL.md) | Assess privacy risk before launching a product, feature, or vendor. |
| [privacy-rights-request-handling](skills/privacy-rights-request-handling/SKILL.md) | Handle access, correction, and deletion requests accurately and on time. |
| [privileged-account-monitoring](skills/privileged-account-monitoring/SKILL.md) | Monitor admin and service accounts for misuse and dormant risk. |
| [react-concurrent-features-tuning](skills/react-concurrent-features-tuning/SKILL.md) | Keep React UIs responsive during heavy updates using transitions, deferred values, and Suspense-aware rendering. |
| [react-error-boundary-recovery](skills/react-error-boundary-recovery/SKILL.md) | Contain render errors with error boundaries, fallback UIs, and retry/reset strategies per region. |
| [react-hook-form-validation](skills/react-hook-form-validation/SKILL.md) | Build performant accessible forms with React Hook Form, schema validation, and server error mapping. |
| [react-suspense-data-boundaries](skills/react-suspense-data-boundaries/SKILL.md) | Design Suspense boundaries and data-fetching patterns so loading states are granular, not full-page spinners. |
| [react-virtualized-lists](skills/react-virtualized-lists/SKILL.md) | Render thousands of rows smoothly with list virtualization, dynamic heights, and keyboard accessibility. |
| [remix-loader-action-patterns](skills/remix-loader-action-patterns/SKILL.md) | Structure Remix/React Router data flow with loaders, actions, optimistic UI, and progressive enhancement. |
| [secure-remote-work-policy](skills/secure-remote-work-policy/SKILL.md) | Write a remote-work security policy employees can actually follow. |
| [secure-sdlc-checklist](skills/secure-sdlc-checklist/SKILL.md) | Embed security checks into software delivery from design to release. |
| [security-awareness-training-calendar](skills/security-awareness-training-calendar/SKILL.md) | Plan a year of short, relevant security training instead of one annual lecture. |
| [security-log-review-basics](skills/security-log-review-basics/SKILL.md) | Build a sustainable routine for reviewing security logs that matter. |
| [siem-alert-triage-fundamentals](skills/siem-alert-triage-fundamentals/SKILL.md) | Triage SIEM alerts consistently from first look to closure or escalation. |
| [spear-phishing-defense-executives](skills/spear-phishing-defense-executives/SKILL.md) | Protect executives and assistants from targeted impersonation and urgent-payment lures. |
| [svelte-runes-state](skills/svelte-runes-state/SKILL.md) | Model reactive state in Svelte 5 with $state, $derived, and $effect, including shared state in .svelte.ts modules. |
| [third-party-risk-assessment-basics](skills/third-party-risk-assessment-basics/SKILL.md) | Assess and monitor risks from suppliers, contractors, and integrated apps. |
| [threat-modeling-workshop-facilitation](skills/threat-modeling-workshop-facilitation/SKILL.md) | Facilitate a focused threat-modeling session that produces actionable mitigations. |
| [vendor-security-questionnaire-review](skills/vendor-security-questionnaire-review/SKILL.md) | Review vendor security answers critically instead of filing them unread. |
| [vue-nuxt-hydration-debugging](skills/vue-nuxt-hydration-debugging/SKILL.md) | Diagnose and fix Nuxt/Vue hydration mismatches from dates, random values, browser APIs, and invalid HTML. |
| [vue-pinia-store-design](skills/vue-pinia-store-design/SKILL.md) | Design Pinia stores with clear state/getters/actions boundaries, persistence, and testing strategy. |
| [vulnerability-prioritization-framework](skills/vulnerability-prioritization-framework/SKILL.md) | Prioritize patching by exploitability and exposure, not raw severity scores alone. |
| [zero-trust-access-basics](skills/zero-trust-access-basics/SKILL.md) | Apply zero-trust principles to a small network without buying a platform first. |

### Frontend performance, accessibility & tech support specialties (50)

| Skill | What it does |
|---|---|
| [accessibility-aria-live-regions](skills/accessibility-aria-live-regions/SKILL.md) | Announce dynamic updates to screen readers with aria-live regions, roles status/alert, and timing discipline. |
| [accessibility-color-contrast-audit](skills/accessibility-color-contrast-audit/SKILL.md) | Audit and fix color contrast for text, UI components, and states to WCAG AA/AAA ratios. |
| [accessibility-focus-management-modals](skills/accessibility-focus-management-modals/SKILL.md) | Manage focus correctly in modals/dialogs: trap, initial focus, return focus, and background inertness. |
| [accessibility-keyboard-navigation](skills/accessibility-keyboard-navigation/SKILL.md) | Make all interactive elements keyboard operable with visible focus, logical tab order, and skip links. |
| [accessibility-reduced-motion](skills/accessibility-reduced-motion/SKILL.md) | Honor prefers-reduced-motion by disabling parallax, autoplay animation, and large transitions while keeping meaning. |
| [accessibility-screen-reader-testing](skills/accessibility-screen-reader-testing/SKILL.md) | Test with real screen readers (NVDA, JAWS, VoiceOver) using structured passes for headings, landmarks, forms, and widgets. |
| [android-storage-cleanup-safe](skills/android-storage-cleanup-safe/SKILL.md) | Reclaim Android storage safely without deleting photos, chats, or app data that matters. |
| [bluetooth-pairing-loop-fix](skills/bluetooth-pairing-loop-fix/SKILL.md) | Break Bluetooth pairing loops where a device connects, drops, and asks to pair again. |
| [bundle-splitting-code-splitting](skills/bundle-splitting-code-splitting/SKILL.md) | Reduce initial JavaScript with route/component code splitting, dynamic imports, and bundle analysis. |
| [corrupted-zip-archive-recovery](skills/corrupted-zip-archive-recovery/SKILL.md) | Recover usable files from corrupted ZIP archives and verify what could not be saved. |
| [critical-css-extraction](skills/critical-css-extraction/SKILL.md) | Extract and inline above-the-fold critical CSS while deferring the rest to speed first paint. |
| [dhcp-address-conflict-resolution](skills/dhcp-address-conflict-resolution/SKILL.md) | Find and fix IP address conflicts caused by duplicate static addresses and overlapping DHCP pools. |
| [dns-over-https-setup-audit](skills/dns-over-https-setup-audit/SKILL.md) | Enable and verify DNS over HTTPS in browsers and operating systems without breaking local services. |
| [dual-band-steering-troubleshooting](skills/dual-band-steering-troubleshooting/SKILL.md) | Fix devices clinging to the wrong 2.4 GHz or 5 GHz band on a combined-SSID router. |
| [ethernet-link-speed-negotiation](skills/ethernet-link-speed-negotiation/SKILL.md) | Diagnose wired links stuck at 100 Mbps instead of gigabit and restore full link speed. |
| [file-duplicate-cleanup-workflow](skills/file-duplicate-cleanup-workflow/SKILL.md) | Remove duplicate files safely using hashes and review, keeping the best copy of each. |
| [font-loading-performance](skills/font-loading-performance/SKILL.md) | Load web fonts fast without FOIT/FOUT layout shift using subsetting, preload, and metric-matched fallbacks. |
| [form-accessibility-error-handling](skills/form-accessibility-error-handling/SKILL.md) | Design form validation errors that are identified in text, associated with fields, summarized, and focus-managed. |
| [frontend-design-system-tokens](skills/frontend-design-system-tokens/SKILL.md) | Define design tokens (color, spacing, type, radius) as single source of truth generating CSS variables and platform outputs. |
| [frontend-feature-flags-rollout](skills/frontend-feature-flags-rollout/SKILL.md) | Roll out frontend features safely with feature flags, percentage ramps, kill switches, and cleanup discipline. |
| [hdmi-handshake-troubleshooting](skills/hdmi-handshake-troubleshooting/SKILL.md) | Fix HDMI no-signal and flickering caused by handshake, cable bandwidth, and input settings. |
| [image-responsive-srcset-pipeline](skills/image-responsive-srcset-pipeline/SKILL.md) | Generate and serve responsive images with srcset/sizes, modern formats, and CDN resizing pipeline. |
| [iphone-photo-backup-verification](skills/iphone-photo-backup-verification/SKILL.md) | Verify iPhone photos are truly backed up and restorable, not just syncing somewhere. |
| [laptop-overheating-diagnosis](skills/laptop-overheating-diagnosis/SKILL.md) | Diagnose laptop overheating by separating dust, paste, workload, and blocked airflow causes. |
| [linux-disk-space-triage](skills/linux-disk-space-triage/SKILL.md) | Find what filled a Linux disk using safe, read-only inspection before deleting anything. |
| [lit-element-component-library](skills/lit-element-component-library/SKILL.md) | Build a Lit-based web component library with reactive properties, templates, and distribution for multiple frameworks. |
| [macos-login-item-audit](skills/macos-login-item-audit/SKILL.md) | Audit macOS login items and background agents to cut slow boots and mystery pop-ups. |
| [mesh-backhaul-wired-vs-wireless](skills/mesh-backhaul-wired-vs-wireless/SKILL.md) | Decide between wired and wireless mesh backhaul and verify the real throughput at each node. |
| [modem-sync-loss-logging](skills/modem-sync-loss-logging/SKILL.md) | Log modem sync losses with timestamps and line stats to prove intermittent line faults to an ISP. |
| [monitor-flicker-refresh-rate-fix](skills/monitor-flicker-refresh-rate-fix/SKILL.md) | Diagnose monitor flicker from refresh rate, cable, adaptive sync, and driver settings. |
| [pdf-form-field-repair](skills/pdf-form-field-repair/SKILL.md) | Fix PDF forms whose fields do not tab correctly, print blank, or lose entered data. |
| [phone-battery-drain-audit](skills/phone-battery-drain-audit/SKILL.md) | Find what is actually draining a phone battery using built-in stats before replacing hardware. |
| [printer-offline-status-diagnosis](skills/printer-offline-status-diagnosis/SKILL.md) | Diagnose why a printer shows offline when it is powered on and reachable. |
| [pwa-install-prompt-ux](skills/pwa-install-prompt-ux/SKILL.md) | Implement installable PWA criteria and a respectful custom install prompt with dismissal handling. |
| [pwa-offline-sync-queue](skills/pwa-offline-sync-queue/SKILL.md) | Queue user mutations offline with Background Sync / IndexedDB and replay them safely on reconnect. |
| [pwa-push-notifications](skills/pwa-push-notifications/SKILL.md) | Implement Web Push with VAPID, permission UX, notification handling, and subscription lifecycle. |
| [pwa-service-worker-caching](skills/pwa-service-worker-caching/SKILL.md) | Design service worker caching strategies per resource type with versioning and safe updates. |
| [qwik-resumability-patterns](skills/qwik-resumability-patterns/SKILL.md) | Build Qwik apps that resume from server state without hydration, using lazy-loaded event handlers. |
| [ram-memory-error-testing-plan](skills/ram-memory-error-testing-plan/SKILL.md) | Test RAM methodically to confirm or rule out memory errors behind random crashes. |
| [scanner-driver-mismatch-fix](skills/scanner-driver-mismatch-fix/SKILL.md) | Fix scanners that print fine but fail to scan due to driver or protocol mismatches. |
| [semantic-html-landmark-structure](skills/semantic-html-landmark-structure/SKILL.md) | Structure pages with semantic landmarks and heading hierarchy for accessibility, SEO, and maintainability. |
| [solidjs-fine-grained-reactivity](skills/solidjs-fine-grained-reactivity/SKILL.md) | Write SolidJS components with signals, memos, and effects understanding run-once component semantics. |
| [ssd-health-check-interpretation](skills/ssd-health-check-interpretation/SKILL.md) | Interpret SSD health reports to decide whether a drive is safe, aging, or about to fail. |
| [usb-device-not-recognized-triage](skills/usb-device-not-recognized-triage/SKILL.md) | Triage USB devices that are not recognized, separating cable, port, power, and driver causes. |
| [web-components-shadow-dom](skills/web-components-shadow-dom/SKILL.md) | Build encapsulated custom elements with Shadow DOM, slots, CSS custom properties, and proper lifecycle cleanup. |
| [web-vitals-cls-prevention](skills/web-vitals-cls-prevention/SKILL.md) | Eliminate Cumulative Layout Shift from images, fonts, ads, embeds, and injected content. |
| [web-vitals-inp-optimization](skills/web-vitals-inp-optimization/SKILL.md) | Diagnose and improve Interaction to Next Paint by breaking long tasks and optimizing event handlers. |
| [web-vitals-lcp-optimization](skills/web-vitals-lcp-optimization/SKILL.md) | Optimize Largest Contentful Paint by prioritizing hero resource, reducing server time, and removing render blocking. |
| [wifi-coverage-walk-test-plan](skills/wifi-coverage-walk-test-plan/SKILL.md) | Map real WiFi coverage room by room with repeatable signal and speed tests before moving hardware. |
| [windows-update-failure-recovery](skills/windows-update-failure-recovery/SKILL.md) | Recover from stuck or failing Windows updates without losing files or reinstalling blindly. |

### Tech support, productivity & personal finance specialties (50)

| Skill | What it does |
|---|---|
| [accessibility-settings-device-setup](skills/accessibility-settings-device-setup/SKILL.md) | Set up device accessibility settings for vision, hearing, motor, and cognitive needs. |
| [atm-withdrawal-safety-and-fees](skills/atm-withdrawal-safety-and-fees/SKILL.md) | Teach safer ATM use, fee awareness, and what to do when a card is retained or cash is short. |
| [backup-restore-test-drill](skills/backup-restore-test-drill/SKILL.md) | Test that backups actually restore, on a schedule, before a real disaster demands it. |
| [bank-fee-avoidance-guide](skills/bank-fee-avoidance-guide/SKILL.md) | Identify common bank account fees and the account habits or product choices that avoid them. |
| [bill-due-date-calendar-system](skills/bill-due-date-calendar-system/SKILL.md) | Build a bill calendar that maps due dates, amounts, autopay status, and reminders to prevent late fees. |
| [bonus-and-thr-budgeting](skills/bonus-and-thr-budgeting/SKILL.md) | Plan annual bonus or holiday allowance money across debt, savings, family obligations, and celebration. |
| [browser-profile-corruption-recovery](skills/browser-profile-corruption-recovery/SKILL.md) | Recover a corrupted browser profile while preserving bookmarks, passwords, and sessions. |
| [charging-port-intermittent-diagnosis](skills/charging-port-intermittent-diagnosis/SKILL.md) | Diagnose intermittent charging from lint, cable wear, port damage, and battery faults. |
| [cloud-sync-conflict-resolution](skills/cloud-sync-conflict-resolution/SKILL.md) | Resolve cloud sync conflicts without losing the newest work from any device. |
| [compound-interest-visualization-lesson](skills/compound-interest-visualization-lesson/SKILL.md) | Teach compound growth with tables and charts showing time, rate, and contribution effects. |
| [data-migration-new-laptop-checklist](skills/data-migration-new-laptop-checklist/SKILL.md) | Migrate to a new laptop without losing files, licences, browser data, or two-factor access. |
| [digital-declutter-weekly-system](skills/digital-declutter-weekly-system/SKILL.md) | Run a weekly digital declutter that keeps files, downloads, and inboxes under control. |
| [e-wallet-balance-sweeping](skills/e-wallet-balance-sweeping/SKILL.md) | Set a routine to sweep leftover e-wallet and app balances into savings instead of letting them leak. |
| [email-attachment-size-reduction](skills/email-attachment-size-reduction/SKILL.md) | Shrink email attachments to fit size limits while keeping documents readable. |
| [envelope-cash-stuffing-guide](skills/envelope-cash-stuffing-guide/SKILL.md) | Teach the cash-envelope method for variable spending categories with clear refill and tracking rules. |
| [fifty-thirty-twenty-rule-education](skills/fifty-thirty-twenty-rule-education/SKILL.md) | Explain the 50/30/20 needs-wants-savings split, how to classify spending, and how to adapt it to local costs. |
| [freelance-income-smoothing](skills/freelance-income-smoothing/SKILL.md) | Smooth irregular freelance income by paying yourself a steady salary from a holding account. |
| [game-console-nat-type-fix](skills/game-console-nat-type-fix/SKILL.md) | Fix strict NAT on game consoles that blocks parties, matchmaking, and voice chat. |
| [gig-worker-expense-tracking](skills/gig-worker-expense-tracking/SKILL.md) | Track fuel, maintenance, data, and platform fees so gig workers know their true hourly earnings. |
| [government-bond-basics-education](skills/government-bond-basics-education/SKILL.md) | Explain government bonds, coupons, maturity, price movement, and how retail investors typically buy them. |
| [home-network-security-audit](skills/home-network-security-audit/SKILL.md) | Audit a home network for exposed services, weak settings, and forgotten devices. |
| [impulse-buying-cooldown-system](skills/impulse-buying-cooldown-system/SKILL.md) | Set up waiting-period rules, wish lists, and friction that reduce impulse purchases without banning treats. |
| [inflation-impact-on-savings-education](skills/inflation-impact-on-savings-education/SKILL.md) | Explain how inflation erodes cash purchasing power and what that means for where savings sit. |
| [keyboard-key-chatter-diagnosis](skills/keyboard-key-chatter-diagnosis/SKILL.md) | Diagnose keyboard chatter where one press types double letters. |
| [meeting-room-av-checklist](skills/meeting-room-av-checklist/SKILL.md) | Prepare meeting room audio-visual equipment with a repeatable pre-meeting checklist. |
| [microphone-echo-cancellation-setup](skills/microphone-echo-cancellation-setup/SKILL.md) | Set up microphone echo cancellation so call partners stop hearing themselves. |
| [mobile-wallet-topup-fee-comparison](skills/mobile-wallet-topup-fee-comparison/SKILL.md) | Compare e-wallet top-up channels and fees to find the cheapest reliable way to load balance. |
| [mouse-double-click-fault-check](skills/mouse-double-click-fault-check/SKILL.md) | Check whether mouse double-clicks are switch wear, settings, or software. |
| [no-spend-challenge-design](skills/no-spend-challenge-design/SKILL.md) | Design a realistic no-spend challenge with allowed essentials, rules, tracking, and a use for the money saved. |
| [office-printer-toner-cost-tracking](skills/office-printer-toner-cost-tracking/SKILL.md) | Track printer toner use and cost per page to budget supplies and spot waste. |
| [password-manager-migration-plan](skills/password-manager-migration-plan/SKILL.md) | Migrate passwords into a manager safely, including cleanup of weak and reused entries. |
| [paycheck-to-paycheck-escape-plan](skills/paycheck-to-paycheck-escape-plan/SKILL.md) | Build a staged plan to create a one-paycheck buffer by stabilizing bills, leaks, and a starter cushion. |
| [payday-routine-checklist](skills/payday-routine-checklist/SKILL.md) | Create a repeatable payday routine that pays bills, moves savings, and sets spending money in the right order. |
| [phone-screen-touch-ghosting-test](skills/phone-screen-touch-ghosting-test/SKILL.md) | Test phone screens for ghost touches, dead zones, and digitizer faults. |
| [powerpoint-template-consistency-fix](skills/powerpoint-template-consistency-fix/SKILL.md) | Fix PowerPoint decks where slides ignore the template and fonts shift between computers. |
| [remote-desktop-lag-tuning](skills/remote-desktop-lag-tuning/SKILL.md) | Tune remote desktop settings to reduce lag on slow or high-latency connections. |
| [round-up-savings-habit](skills/round-up-savings-habit/SKILL.md) | Use purchase round-ups, manual or automatic, to build savings from small everyday amounts. |
| [savings-automation-setup](skills/savings-automation-setup/SKILL.md) | Set up automatic transfers to savings with the right amount, timing, and safeguards against overdraft. |
| [side-income-tax-record-basics](skills/side-income-tax-record-basics/SKILL.md) | Keep clean records for side income so tax filing is accurate, with education on common obligations. |
| [simple-vs-compound-interest-math](skills/simple-vs-compound-interest-math/SKILL.md) | Calculate and compare simple and compound interest for loans and savings with worked examples. |
| [sinking-fund-planner](skills/sinking-fund-planner/SKILL.md) | Plan sinking funds for predictable irregular costs like school fees, vehicle service, holidays, and annual bills. |
| [smart-tv-app-crashing-fix](skills/smart-tv-app-crashing-fix/SKILL.md) | Fix smart TV apps that crash, freeze, or refuse to sign in. |
| [spreadsheet-formula-error-audit](skills/spreadsheet-formula-error-audit/SKILL.md) | Audit spreadsheet formulas for errors, broken references, and silent wrong answers. |
| [time-deposit-ladder-education](skills/time-deposit-ladder-education/SKILL.md) | Explain deposit laddering across maturities for liquidity, rate capture, and reinvestment discipline. |
| [two-factor-authenticator-backup](skills/two-factor-authenticator-backup/SKILL.md) | Back up two-factor authentication so a lost phone does not lock you out of every account. |
| [utility-bill-reduction-audit](skills/utility-bill-reduction-audit/SKILL.md) | Audit electricity, water, gas, and internet bills to find tariff, usage, and standby-power savings. |
| [vpn-connection-drop-diagnosis](skills/vpn-connection-drop-diagnosis/SKILL.md) | Diagnose VPN connections that drop, stall, or only fail on certain networks. |
| [webcam-audio-sync-troubleshooting](skills/webcam-audio-sync-troubleshooting/SKILL.md) | Fix webcam and microphone sync problems in video calls and recordings. |
| [windfall-money-allocation-guide](skills/windfall-money-allocation-guide/SKILL.md) | Allocate unexpected money such as refunds, prizes, or inheritance with a calm percentage framework. |
| [word-document-style-cleanup](skills/word-document-style-cleanup/SKILL.md) | Clean up Word documents with inconsistent styles so formatting survives edits and exports. |

### Investing education, scam defense & sports specialties (50)

| Skill | What it does |
|---|---|
| [amateur-referee-game-management](skills/amateur-referee-game-management/SKILL.md) | Manage amateur matches as a referee with positioning, communication, and consistent foul thresholds. |
| [asset-allocation-basics-education](skills/asset-allocation-basics-education/SKILL.md) | Explain asset allocation by goal horizon and risk capacity across cash, bonds, and equities. |
| [badminton-footwork-drill-planner](skills/badminton-footwork-drill-planner/SKILL.md) | Plan badminton footwork drills that build split-step timing, lunge recovery, and six-corner court coverage. |
| [basketball-pick-and-roll-reads](skills/basketball-pick-and-roll-reads/SKILL.md) | Teach basketball ball-handlers and screeners to read coverages and choose the right pick-and-roll counter. |
| [bnpl-paylater-cost-education](skills/bnpl-paylater-cost-education/SKILL.md) | Calculate buy-now-pay-later total cost, late fees, and credit impact before splitting purchases. |
| [brokerage-account-opening-checklist](skills/brokerage-account-opening-checklist/SKILL.md) | Prepare documents, verify licensing, understand account types, and secure a new brokerage account. |
| [calisthenics-muscle-up-progression](skills/calisthenics-muscle-up-progression/SKILL.md) | Progress toward a strict bar muscle-up through pulling strength, transition drills, and dip support work. |
| [credit-score-myths-education](skills/credit-score-myths-education/SKILL.md) | Debunk common credit score myths and explain behaviors that actually build a healthy credit record. |
| [cycling-cadence-gear-selection-practice](skills/cycling-cadence-gear-selection-practice/SKILL.md) | Choose cycling gears and cadence deliberately for climbs, flats, and accelerations instead of grinding one gear. |
| [debt-collector-scam-verification](skills/debt-collector-scam-verification/SKILL.md) | Verify debt collection claims, demand written proof, and avoid paying fraudulent or inflated debts. |
| [diversification-principle-education](skills/diversification-principle-education/SKILL.md) | Teach diversification across assets, sectors, and regions and its limits during market-wide falls. |
| [dividend-basics-education](skills/dividend-basics-education/SKILL.md) | Explain dividends, yield, ex-dividend dates, payout ratio, and why high yield can be a warning. |
| [dollar-cost-averaging-education](skills/dollar-cost-averaging-education/SKILL.md) | Explain regular fixed-amount investing, its behavioral benefits, and how it compares with lump-sum investing. |
| [esports-team-communication-callouts](skills/esports-team-communication-callouts/SKILL.md) | Build concise esports callouts for positions, utility, economy, and rotations that teammates can act on instantly. |
| [esports-vod-review-note-system](skills/esports-vod-review-note-system/SKILL.md) | Review esports match recordings with a note system that turns mistakes into focused practice goals. |
| [expense-ratio-fee-education](skills/expense-ratio-fee-education/SKILL.md) | Explain fund expense ratios, compounding fee drag, and comparing total cost across similar funds. |
| [fake-charity-donation-scam-checks](skills/fake-charity-donation-scam-checks/SKILL.md) | Verify charity appeals, disaster fundraisers, and donation accounts before giving. |
| [fake-trading-app-scam-spotting](skills/fake-trading-app-scam-spotting/SKILL.md) | Identify fake trading platforms with manipulated dashboards, deposit pressure, and blocked withdrawals. |
| [fantasy-league-trade-evaluation](skills/fantasy-league-trade-evaluation/SKILL.md) | Evaluate fantasy league trades using role, schedule, and replacement value instead of name recognition. |
| [fighting-game-frame-data-study-method](skills/fighting-game-frame-data-study-method/SKILL.md) | Study fighting game frame data to build punish lists, pressure strings, and defensive options. |
| [football-set-piece-defending-organization](skills/football-set-piece-defending-organization/SKILL.md) | Organize football set-piece defending with clear marking jobs, zonal responsibilities, and second-ball reactions. |
| [fps-crosshair-placement-habit-training](skills/fps-crosshair-placement-habit-training/SKILL.md) | Train FPS crosshair placement so your aim starts at head height and pre-aims common angles. |
| [futsal-rotation-system-coaching](skills/futsal-rotation-system-coaching/SKILL.md) | Coach a futsal team to rotate positions fluidly without losing defensive balance or court width. |
| [goalkeeper-distribution-decision-training](skills/goalkeeper-distribution-decision-training/SKILL.md) | Train a goalkeeper to choose throws, short passes, and long kicks based on pressure, scoreline, and teammate positions. |
| [guaranteed-return-scam-warning](skills/guaranteed-return-scam-warning/SKILL.md) | Spot investments promising guaranteed high returns and apply verification steps before sending money. |
| [index-fund-basics-education](skills/index-fund-basics-education/SKILL.md) | Explain index funds, tracking an index, low costs, and why they differ from actively managed funds. |
| [investment-risk-tolerance-questionnaire-guide](skills/investment-risk-tolerance-questionnaire-guide/SKILL.md) | Use risk tolerance and capacity questions honestly to match investments with horizon and loss reaction. |
| [loan-apr-comparison-education](skills/loan-apr-comparison-education/SKILL.md) | Compare loans by annual percentage rate, total repayment, fees, and term rather than monthly installment. |
| [lottery-prize-scam-spotting](skills/lottery-prize-scam-spotting/SKILL.md) | Recognize fake prize notifications that demand fees, taxes, or personal data to release winnings. |
| [marathon-pacing-negative-split-plan](skills/marathon-pacing-negative-split-plan/SKILL.md) | Plan marathon pacing, fueling, and checkpoint decisions so the second half stays controlled instead of fading. |
| [minimum-payment-trap-education](skills/minimum-payment-trap-education/SKILL.md) | Show how paying only credit card minimums stretches debt and multiplies interest over years. |
| [moba-laning-phase-decision-review](skills/moba-laning-phase-decision-review/SKILL.md) | Review MOBA laning decisions around wave state, trading windows, and jungle tracking to die less early. |
| [mobility-routine-for-desk-athletes](skills/mobility-routine-for-desk-athletes/SKILL.md) | Design a short mobility routine for desk workers who train, targeting hips, thoracic spine, and ankles. |
| [mutual-fund-types-education](skills/mutual-fund-types-education/SKILL.md) | Explain money market, fixed income, balanced, and equity mutual funds and their typical risk profiles. |
| [open-water-swimming-sighting-skills](skills/open-water-swimming-sighting-skills/SKILL.md) | Swim straight and calmly in open water using sighting rhythm, drafting awareness, and buoy turns. |
| [otp-code-scam-defense](skills/otp-code-scam-defense/SKILL.md) | Protect one-time passwords from social engineering and know what to do if a code was shared. |
| [pawnshop-loan-cost-education](skills/pawnshop-loan-cost-education/SKILL.md) | Explain pawn loan costs, redemption deadlines, auction risk, and comparing with other emergency options. |
| [phishing-bank-message-defense](skills/phishing-bank-message-defense/SKILL.md) | Recognize phishing messages impersonating banks and respond through official channels only. |
| [ponzi-scheme-red-flags](skills/ponzi-scheme-red-flags/SKILL.md) | Recognize Ponzi structures where new investors' money pays old investors, and verify before investing. |
| [pyramid-scheme-recognition](skills/pyramid-scheme-recognition/SKILL.md) | Distinguish legitimate direct selling from pyramid schemes driven by recruitment fees and inventory loading. |
| [racing-game-racing-line-consistency](skills/racing-game-racing-line-consistency/SKILL.md) | Improve racing game lap consistency by braking references, apex discipline, and throttle control. |
| [rebalancing-portfolio-education](skills/rebalancing-portfolio-education/SKILL.md) | Explain portfolio rebalancing by calendar or threshold, using new contributions first to limit costs and taxes. |
| [return-to-play-communication-plan](skills/return-to-play-communication-plan/SKILL.md) | Coordinate a return to sport after injury with clear roles for athlete, coach, and medical professionals. |
| [sports-tournament-bracket-seeding-fairness](skills/sports-tournament-bracket-seeding-fairness/SKILL.md) | Seed a sports tournament bracket fairly using results, tiebreakers, and transparent scheduling rules. |
| [sprint-start-block-technique-checklist](skills/sprint-start-block-technique-checklist/SKILL.md) | Build a repeatable sprint block start with set position angles, first-step projection, and early acceleration posture. |
| [stock-market-order-types-education](skills/stock-market-order-types-education/SKILL.md) | Explain market, limit, and stop orders, bid-ask spread, and execution risks for beginners. |
| [trail-running-downhill-technique](skills/trail-running-downhill-technique/SKILL.md) | Run technical trail descents faster and safer with foot placement, cadence, and line choice skills. |
| [volleyball-serve-receive-positioning](skills/volleyball-serve-receive-positioning/SKILL.md) | Set volleyball serve-receive formations that protect seams, respect server tendencies, and give the setter a clean first contact. |
| [weightlifting-snatch-catch-position-drills](skills/weightlifting-snatch-catch-position-drills/SKILL.md) | Improve the snatch catch position with overhead stability, footwork, and receiving-depth drills. |
| [youth-sports-practice-session-design](skills/youth-sports-practice-session-design/SKILL.md) | Design youth sports practices that maximise touches, decision-making, and enjoyment in limited time. |

### Games, hobbies, collecting & Indonesia travel specialties (50)

| Skill | What it does |
|---|---|
| [angkot-route-navigation-indonesia](skills/angkot-route-navigation-indonesia/SKILL.md) | Navigate Indonesian angkot routes by trayek code, fare etiquette, and safe boarding and alighting. |
| [archery-anchor-point-consistency](skills/archery-anchor-point-consistency/SKILL.md) | Make archery shots consistent through anchor point, back tension, and a calm shot sequence. |
| [arus-balik-traffic-avoidance-planning](skills/arus-balik-traffic-avoidance-planning/SKILL.md) | Plan arus balik return journeys after Lebaran to avoid peak congestion and unsafe fatigue. |
| [bali-nyepi-travel-blackout-planning](skills/bali-nyepi-travel-blackout-planning/SKILL.md) | Plan Bali travel around Nyepi silence day, airport closure, hotel restrictions, and respectful observance. |
| [bandung-public-transport-navigation](skills/bandung-public-transport-navigation/SKILL.md) | Combine Bandung angkot, DAMRI buses, trains, and ride-hailing for hills, campuses, and tourist areas. |
| [billiards-cue-ball-position-play](skills/billiards-cue-ball-position-play/SKILL.md) | Plan billiards shots around cue ball position, choosing speed and spin to leave the next shot simple. |
| [board-game-teach-in-five-minutes](skills/board-game-teach-in-five-minutes/SKILL.md) | Teach a board game in five minutes with goal-first explanation, a demo turn, and just-in-time rules. |
| [brick-set-sorting-storage-system](skills/brick-set-sorting-storage-system/SKILL.md) | Sort and store interlocking brick sets so building, rebuilding, and finding pieces stay enjoyable. |
| [bridge-bidding-partnership-notes](skills/bridge-bidding-partnership-notes/SKILL.md) | Build bridge bidding partnership notes covering conventions, responses, and agreements after interference. |
| [bromo-sunrise-trip-logistics](skills/bromo-sunrise-trip-logistics/SKILL.md) | Organise a Mount Bromo sunrise trip covering jeep booking, viewpoint choice, cold layers, and volcanic advisories. |
| [chess-endgame-rook-pawn-study-plan](skills/chess-endgame-rook-pawn-study-plan/SKILL.md) | Study rook and pawn chess endgames through key positions, active rook principles, and sparring practice. |
| [chess-opening-repertoire-maintenance](skills/chess-opening-repertoire-maintenance/SKILL.md) | Maintain a chess opening repertoire with model games, trap awareness, and regular review of your own losses. |
| [coin-collection-cataloging-and-provenance](skills/coin-collection-cataloging-and-provenance/SKILL.md) | Catalog a coin collection with identification, condition, and provenance notes that preserve its history. |
| [darts-throw-consistency-routine](skills/darts-throw-consistency-routine/SKILL.md) | Build a consistent darts throw through stance, grip, release point, and a repeatable pre-throw routine. |
| [ferry-port-queue-management-indonesia](skills/ferry-port-queue-management-indonesia/SKILL.md) | Plan Indonesian ferry port arrival, vehicle queues, and ticket checks to avoid missing a sailing. |
| [game-clan-recruitment-trial-process](skills/game-clan-recruitment-trial-process/SKILL.md) | Run a fair clan recruitment trial that tests skill, communication, and attitude over several sessions. |
| [gaming-community-moderation-playbook](skills/gaming-community-moderation-playbook/SKILL.md) | Moderate a gaming community fairly with clear rules, escalating responses, and transparent appeals. |
| [gaming-server-event-hosting-guide](skills/gaming-server-event-hosting-guide/SKILL.md) | Host gaming server events with sign-ups, balanced teams, clear formats, and a friendly post-event recap. |
| [go-territory-counting-practice](skills/go-territory-counting-practice/SKILL.md) | Practise counting territory and influence in Go so endgame decisions and invasions are based on numbers. |
| [ijen-blue-fire-night-hike-planning](skills/ijen-blue-fire-night-hike-planning/SKILL.md) | Plan a Kawah Ijen night hike with gas mask, guide, sulphur-gas awareness, and crater access rules. |
| [interisland-flight-connection-buffer](skills/interisland-flight-connection-buffer/SKILL.md) | Set safe connection buffers for Indonesian inter-island flights involving weather, separate tickets, and terminal changes. |
| [jakarta-krl-commuter-crowd-strategy](skills/jakarta-krl-commuter-crowd-strategy/SKILL.md) | Ride Jakarta KRL commuter trains with peak-hour strategy, station exits, and personal-space safety. |
| [jakarta-transjakarta-transfer-guide](skills/jakarta-transjakarta-transfer-guide/SKILL.md) | Use Jakarta Transjakarta BRT corridors, shelters, tap cards, and transfers without getting lost. |
| [java-toll-road-rest-area-planning](skills/java-toll-road-rest-area-planning/SKILL.md) | Plan Java toll-road rest areas for fuel, prayer, food, and driver rotation on long drives. |
| [jigsaw-puzzle-sorting-strategy](skills/jigsaw-puzzle-sorting-strategy/SKILL.md) | Solve large jigsaw puzzles efficiently with sorting, edge discipline, and section-by-section assembly. |
| [kai-train-seat-class-selection](skills/kai-train-seat-class-selection/SKILL.md) | Choose between KAI economy, business, executive, and luxury classes by journey length, luggage, and sleep needs. |
| [karimunjawa-boat-weather-window](skills/karimunjawa-boat-weather-window/SKILL.md) | Time Karimunjawa crossings around sea conditions, ferry versus fast-boat choices, and island tour weather. |
| [labuan-bajo-komodo-boat-charter](skills/labuan-bajo-komodo-boat-charter/SKILL.md) | Charter a Labuan Bajo boat for Komodo National Park with permits, ranger rules, and sea-safety checks. |
| [makassar-trans-mamminasata-guide](skills/makassar-trans-mamminasata-guide/SKILL.md) | Use Makassar Trans Mamminasata buses linking the city, airport, port, and Gowa-Maros corridors. |
| [medan-airport-rail-link-guide](skills/medan-airport-rail-link-guide/SKILL.md) | Use Medan's airport rail link and alternatives between Kualanamu Airport and Medan city station. |
| [merapi-lava-tour-safety-briefing](skills/merapi-lava-tour-safety-briefing/SKILL.md) | Brief visitors for Merapi lava tours by jeep, covering exclusion zones, river crossings, and eruption updates. |
| [model-kit-building-sprue-to-display](skills/model-kit-building-sprue-to-display/SKILL.md) | Build a scale model kit from sprue to display with clean assembly, painting order, and decal technique. |
| [mudik-lebaran-route-timing](skills/mudik-lebaran-route-timing/SKILL.md) | Time mudik Lebaran journeys around one-way schemes, contraflow, ferry peaks, and rest requirements. |
| [ojek-online-safety-briefing](skills/ojek-online-safety-briefing/SKILL.md) | Brief riders and passengers on ojek online helmet use, pickup verification, and wet-weather limits. |
| [pelni-ship-voyage-planning](skills/pelni-ship-voyage-planning/SKILL.md) | Plan multi-day Pelni voyages with cabin class, meal, seasickness, and port-call preparation. |
| [raja-ampat-homestay-transfer-planning](skills/raja-ampat-homestay-transfer-planning/SKILL.md) | Coordinate Raja Ampat homestay transfers by ferry, speedboat, tides, and village pickup points. |
| [rinjani-summit-permit-planning](skills/rinjani-summit-permit-planning/SKILL.md) | Plan a Mount Rinjani trek with e-ticket quotas, licensed guides, fitness, and summit-day turnaround rules. |
| [semeru-basecamp-registration-check](skills/semeru-basecamp-registration-check/SKILL.md) | Verify Mount Semeru registration, health checks, briefing, and eruption advisories before a Mahameru trek. |
| [sneaker-collection-rotation-care](skills/sneaker-collection-rotation-care/SKILL.md) | Care for a sneaker collection through rotation, cleaning, and storage that prevents yellowing and sole damage. |
| [speedrun-route-practice-segmenting](skills/speedrun-route-practice-segmenting/SKILL.md) | Practise a speedrun route in segments with reset rules, backup strategies, and honest timing splits. |
| [stamp-collection-mounting-organization](skills/stamp-collection-mounting-organization/SKILL.md) | Organize a stamp collection with safe mounting, country order, and condition awareness. |
| [strategy-game-build-order-notebook](skills/strategy-game-build-order-notebook/SKILL.md) | Keep a strategy game build-order notebook with timings, scouting triggers, and adaptation branches. |
| [surabaya-suroboyo-bus-navigation](skills/surabaya-suroboyo-bus-navigation/SKILL.md) | Navigate Surabaya's Suroboyo Bus and feeder services with payment apps, stops, and transfer points. |
| [table-tennis-serve-spin-reading](skills/table-tennis-serve-spin-reading/SKILL.md) | Read table tennis serve spin from contact, trajectory, and bounce to return with control. |
| [tabletop-miniature-painting-batch-workflow](skills/tabletop-miniature-painting-batch-workflow/SKILL.md) | Paint tabletop miniatures in batches with consistent colours, efficient stages, and tabletop-ready finishes. |
| [tabletop-rpg-session-zero-agreements](skills/tabletop-rpg-session-zero-agreements/SKILL.md) | Run a tabletop RPG session zero covering tone, boundaries, scheduling, and character connections. |
| [trading-card-collection-storage-and-catalog](skills/trading-card-collection-storage-and-catalog/SKILL.md) | Store and catalog a trading card collection with condition notes, set organization, and safe handling. |
| [trick-taking-card-game-suit-counting](skills/trick-taking-card-game-suit-counting/SKILL.md) | Count suits and key cards in trick-taking card games to plan endplays and safe discards. |
| [vinyl-record-collection-cleaning-catalog](skills/vinyl-record-collection-cleaning-catalog/SKILL.md) | Clean, store, and catalog vinyl records so playback quality and collection value are protected. |
| [yogyakarta-heritage-walking-route](skills/yogyakarta-heritage-walking-route/SKILL.md) | Design a Yogyakarta heritage walking route linking Kraton, Taman Sari, Malioboro, and museums with heat management. |

### Indonesia travel safety, creator & community event specialties (50)

| Skill | What it does |
|---|---|
| [altitude-sickness-volcano-awareness](skills/altitude-sickness-volcano-awareness/SKILL.md) | Recognise altitude sickness on Indonesian volcanoes and apply ascent, hydration, and descent rules. |
| [beginner-surf-beach-selection-bali](skills/beginner-surf-beach-selection-bali/SKILL.md) | Pick beginner surf beaches in Bali by swell, tide, reef versus sand, and lesson quality. |
| [car-rental-with-driver-indonesia](skills/car-rental-with-driver-indonesia/SKILL.md) | Rent a car with driver in Indonesia with clear pricing, fuel, overtime, and route agreements. |
| [community-ambassador-program-design](skills/community-ambassador-program-design/SKILL.md) | Design an ambassador program that rewards genuine community contribution, not spammy promotion. |
| [community-book-club-facilitation](skills/community-book-club-facilitation/SKILL.md) | Facilitate a community book club with fair picks, good discussion, and spoiler care. |
| [community-crowdfunding-reward-fulfillment](skills/community-crowdfunding-reward-fulfillment/SKILL.md) | Fulfill crowdfunding rewards accurately and communicate delays before backers ask. |
| [community-mentorship-matching](skills/community-mentorship-matching/SKILL.md) | Match community mentors and mentees with clear goals, boundaries, and review points. |
| [community-moderator-training-program](skills/community-moderator-training-program/SKILL.md) | Train community moderators in consistent, humane enforcement and escalation. |
| [community-office-hours-design](skills/community-office-hours-design/SKILL.md) | Design recurring community office hours that give members predictable access without burning out hosts. |
| [community-showcase-night-curation](skills/community-showcase-night-curation/SKILL.md) | Curate a community showcase night that spotlights members fairly and keeps the show tight. |
| [creator-ama-question-curation](skills/creator-ama-question-curation/SKILL.md) | Curate AMA questions for depth, fairness, and safety while keeping answers honest. |
| [creator-brand-safety-audit](skills/creator-brand-safety-audit/SKILL.md) | Audit a creator's public presence for brand safety before sponsorships or partnerships. |
| [creator-content-calendar-sustainability](skills/creator-content-calendar-sustainability/SKILL.md) | Build a creator content calendar that sustains quality and health instead of chasing every trend. |
| [creator-course-cohort-launch](skills/creator-course-cohort-launch/SKILL.md) | Launch a creator-led course cohort with clear outcomes, support limits, and honest marketing. |
| [creator-fan-mail-triage-system](skills/creator-fan-mail-triage-system/SKILL.md) | Build a safe, kind system for sorting and answering fan mail without exposing private details. |
| [creator-live-shopping-demo-ethics](skills/creator-live-shopping-demo-ethics/SKILL.md) | Host live shopping demos that inform buyers honestly instead of pressuring impulse purchases. |
| [creator-merch-drop-planning](skills/creator-merch-drop-planning/SKILL.md) | Plan a creator merch drop with realistic inventory, clear sizing, and honest scarcity. |
| [creator-sponsorship-deliverable-tracking](skills/creator-sponsorship-deliverable-tracking/SKILL.md) | Track sponsorship deliverables so creators deliver on time and brands get what was promised. |
| [diving-liveaboard-briefing-basics](skills/diving-liveaboard-briefing-basics/SKILL.md) | Prepare for Indonesian diving liveaboards with certification, insurance, currents, and boat safety routines. |
| [domestic-baggage-allowance-indonesia](skills/domestic-baggage-allowance-indonesia/SKILL.md) | Compare Indonesian domestic airline baggage allowances, cabin limits, and excess fees before booking. |
| [emoney-toll-transit-topup-planning](skills/emoney-toll-transit-topup-planning/SKILL.md) | Manage Indonesian e-money cards for tolls, Transjakarta, KRL, and parking without balance failures. |
| [event-registration-waitlist-fairness](skills/event-registration-waitlist-fairness/SKILL.md) | Run event registration and waitlists that feel fair and prevent scalping or hoarding. |
| [event-speaker-briefing-packet](skills/event-speaker-briefing-packet/SKILL.md) | Prepare speaker briefing packets that prevent day-of confusion and respect speakers' time. |
| [event-vendor-load-in-scheduling](skills/event-vendor-load-in-scheduling/SKILL.md) | Schedule event vendor load-in so docks, elevators, and crews do not collide. |
| [fan-convention-panel-proposal](skills/fan-convention-panel-proposal/SKILL.md) | Write a fan convention panel proposal that programmers can accept and audiences will enjoy. |
| [fan-meetup-safety-briefing](skills/fan-meetup-safety-briefing/SKILL.md) | Plan fan meetups that are welcoming, public, and safe for attendees and the creator. |
| [fan-submission-rights-release](skills/fan-submission-rights-release/SKILL.md) | Handle fan submissions with clear rights, credit, and consent for any reuse. |
| [indonesia-airport-rail-link-comparison](skills/indonesia-airport-rail-link-comparison/SKILL.md) | Compare airport rail links in Jakarta, Medan, Yogyakarta, and Palembang by time, cost, and station access. |
| [indonesia-national-park-permit-guide](skills/indonesia-national-park-permit-guide/SKILL.md) | Obtain Indonesian national park entry, research, filming, and climbing permits through official channels. |
| [java-coastal-cycling-tour-planning](skills/java-coastal-cycling-tour-planning/SKILL.md) | Plan Java coastal cycling tours with heat, traffic, support vehicles, and village stops. |
| [jungle-trekking-river-crossing-safety](skills/jungle-trekking-river-crossing-safety/SKILL.md) | Trek Indonesian jungle trails with river-crossing technique, leech care, and flash-flood awareness. |
| [livestream-charity-fundraiser-compliance](skills/livestream-charity-fundraiser-compliance/SKILL.md) | Run a livestream charity fundraiser with transparent totals, verified recipients, and clean receipts. |
| [livestream-raid-etiquette-handoff](skills/livestream-raid-etiquette-handoff/SKILL.md) | Hand off livestream audiences with raids that respect the receiving creator and viewers. |
| [long-distance-bus-terminal-safety](skills/long-distance-bus-terminal-safety/SKILL.md) | Use Indonesian long-distance bus terminals safely with ticket verification, luggage, and night arrivals. |
| [lost-luggage-airport-claim-process](skills/lost-luggage-airport-claim-process/SKILL.md) | Handle delayed or lost luggage at Indonesian and international airports with PIR reports and follow-up. |
| [mangrove-kayaking-tour-safety](skills/mangrove-kayaking-tour-safety/SKILL.md) | Plan mangrove kayaking with tides, wildlife distance, heat, and capsize preparation. |
| [mosque-temple-visitor-etiquette-indonesia](skills/mosque-temple-visitor-etiquette-indonesia/SKILL.md) | Visit Indonesian mosques and temples respectfully with dress, timing, photography, and guide norms. |
| [motion-sickness-travel-management](skills/motion-sickness-travel-management/SKILL.md) | Prevent and manage motion sickness on boats, buses, and winding mountain roads. |
| [motorbike-rain-riding-tropical-safety](skills/motorbike-rain-riding-tropical-safety/SKILL.md) | Ride motorbikes safely in tropical downpours with visibility, braking, flooding, and lightning rules. |
| [night-train-sleep-and-security-tips](skills/night-train-sleep-and-security-tips/SKILL.md) | Sleep safely on night trains with seat choice, valuables security, and arrival preparation. |
| [podcast-guest-booking-pipeline](skills/podcast-guest-booking-pipeline/SKILL.md) | Build a podcast guest pipeline that books fitting guests and prepares them well. |
| [podcast-listener-survey-insights](skills/podcast-listener-survey-insights/SKILL.md) | Survey podcast listeners to guide topics and formats without skewing results. |
| [porter-and-guide-negotiation-ethics](skills/porter-and-guide-negotiation-ethics/SKILL.md) | Negotiate porter and guide services ethically with fair loads, wages, insurance, and clear inclusions. |
| [prayer-stop-road-trip-planning](skills/prayer-stop-road-trip-planning/SKILL.md) | Plan prayer and rest stops on Indonesian road trips using rest areas, mosques, and schedule buffers. |
| [self-drive-rental-inspection-indonesia](skills/self-drive-rental-inspection-indonesia/SKILL.md) | Inspect self-drive rental cars and motorbikes in Indonesia for damage, documents, and insurance before leaving. |
| [simaksi-mountain-registration-guide](skills/simaksi-mountain-registration-guide/SKILL.md) | Complete SIMAKSI mountain registration accurately with group data, gear lists, and basecamp briefing. |
| [snorkeling-reef-etiquette-indonesia](skills/snorkeling-reef-etiquette-indonesia/SKILL.md) | Snorkel Indonesian reefs without damaging coral, with current, boat, and marine-life safety. |
| [village-homestay-etiquette-indonesia](skills/village-homestay-etiquette-indonesia/SKILL.md) | Stay in Indonesian village homestays respectfully with greetings, dress, food, and contribution norms. |
| [waterfall-swimming-safety-indonesia](skills/waterfall-swimming-safety-indonesia/SKILL.md) | Assess Indonesian waterfall pools for currents, submerged rocks, flash floods, and safe entry points. |
| [wetland-birdwatching-field-ethics](skills/wetland-birdwatching-field-ethics/SKILL.md) | Watch wetland birds ethically with distance, playback restraint, hide use, and habitat protection. |

### Creator/community events & Indonesian civic service specialties (50)

| Skill | What it does |
|---|---|
| [akta-kelahiran-late-registration-guide](skills/akta-kelahiran-late-registration-guide/SKILL.md) | Prepare a late birth-certificate (akta kelahiran) registration for a child or adult with witness and supporting-document planning. |
| [akta-kematian-family-paperwork](skills/akta-kematian-family-paperwork/SKILL.md) | Handle death-certificate (akta kematian) paperwork and the follow-on updates to KK, BPJS, bank, and inheritance administration. |
| [bantuan-sosial-eligibility-check-education](skills/bantuan-sosial-eligibility-check-education/SKILL.md) | Understand social-assistance (bansos) eligibility checks through official DTKS and Kemensos channels without falling for scams. |
| [bpjs-health-referral-pathway-explainer](skills/bpjs-health-referral-pathway-explainer/SKILL.md) | Explain the BPJS Kesehatan tiered referral pathway from faskes tingkat pertama to hospital specialist care and emergency exceptions. |
| [community-archive-preservation](skills/community-archive-preservation/SKILL.md) | Preserve a community's history with organized archives members can actually search. |
| [community-crisis-communication-playbook](skills/community-crisis-communication-playbook/SKILL.md) | Prepare a community crisis communication playbook for outages, incidents, and misinformation. |
| [community-gamification-without-manipulation](skills/community-gamification-without-manipulation/SKILL.md) | Use points and badges to recognize contribution without manipulative engagement traps. |
| [community-local-chapter-launch](skills/community-local-chapter-launch/SKILL.md) | Launch a local chapter of an online community with hosts, norms, and a first event. |
| [community-newcomer-buddy-system](skills/community-newcomer-buddy-system/SKILL.md) | Pair newcomers with buddies who help them find their footing in the community. |
| [community-translation-volunteer-coordination](skills/community-translation-volunteer-coordination/SKILL.md) | Coordinate volunteer translators so community content reaches more languages accurately. |
| [community-volunteer-recognition-program](skills/community-volunteer-recognition-program/SKILL.md) | Recognize community volunteers in ways that feel meaningful and fair. |
| [creator-affiliate-product-testing-protocol](skills/creator-affiliate-product-testing-protocol/SKILL.md) | Test affiliate products rigorously before recommending them to an audience. |
| [creator-comment-section-boundaries](skills/creator-comment-section-boundaries/SKILL.md) | Set comment section boundaries that keep discussion useful without silencing fair criticism. |
| [creator-cross-platform-repurposing-system](skills/creator-cross-platform-repurposing-system/SKILL.md) | Repurpose creator content across platforms while respecting each format and audience. |
| [creator-digital-product-launch-checklist](skills/creator-digital-product-launch-checklist/SKILL.md) | Launch a creator digital product with working delivery, support, and honest sales pages. |
| [creator-fan-community-migration](skills/creator-fan-community-migration/SKILL.md) | Migrate a fan community between platforms without losing members or trust. |
| [creator-negotiation-preparation](skills/creator-negotiation-preparation/SKILL.md) | Prepare for creator deal negotiations with numbers, alternatives, and clear walk-away points. |
| [creator-short-form-series-bible](skills/creator-short-form-series-bible/SKILL.md) | Create a short-form video series bible that keeps episodes consistent and producible. |
| [dukcapil-online-queue-preparation](skills/dukcapil-online-queue-preparation/SKILL.md) | Prepare for Dukcapil online queues and document uploads so an appointment is not wasted by rejected files or missing originals. |
| [event-afterparty-networking-design](skills/event-afterparty-networking-design/SKILL.md) | Design event afterparties and networking that include newcomers instead of cliquish corners. |
| [event-child-safeguarding-policy](skills/event-child-safeguarding-policy/SKILL.md) | Write an event safeguarding policy that protects children and gives staff clear steps. |
| [event-emergency-communications-plan](skills/event-emergency-communications-plan/SKILL.md) | Build an event emergency communications plan for weather, medical, and safety incidents. |
| [event-food-vendor-coordination](skills/event-food-vendor-coordination/SKILL.md) | Coordinate food vendors at events for variety, safety, and smooth service. |
| [event-sponsor-activation-measurement](skills/event-sponsor-activation-measurement/SKILL.md) | Measure sponsor activations at events with honest metrics sponsors can trust. |
| [fan-art-contest-judging-fairness](skills/fan-art-contest-judging-fairness/SKILL.md) | Judge fan art contests fairly with published criteria and conflict-free judges. |
| [fan-community-spoiler-policy](skills/fan-community-spoiler-policy/SKILL.md) | Set spoiler policies that let fans discuss new releases without ruining them for others. |
| [halal-certification-umkm-preparation](skills/halal-certification-umkm-preparation/SKILL.md) | Prepare halal certification for UMKM food products through BPJPH pathways, ingredient traceability, and self-declare vs regular routes. |
| [jkn-mobile-app-task-guide](skills/jkn-mobile-app-task-guide/SKILL.md) | Use the Mobile JKN app for BPJS Kesehatan tasks: membership status, faskes change, queue, screening, and premium information. |
| [kartu-keluarga-update-checklist](skills/kartu-keluarga-update-checklist/SKILL.md) | Plan Kartu Keluarga updates for births, deaths, marriage, divorce, or members moving in or out, in the right document order. |
| [kecamatan-administration-navigation](skills/kecamatan-administration-navigation/SKILL.md) | Navigate kecamatan-level administration such as legalization, recommendations, and forwarded civil documents without repeat trips. |
| [kelurahan-service-visit-preparation](skills/kelurahan-service-visit-preparation/SKILL.md) | Prepare an efficient kelurahan office visit for letters and certificates with a document folder, copies, and polite queue conduct. |
| [kip-kuliah-scholarship-document-prep](skills/kip-kuliah-scholarship-document-prep/SKILL.md) | Prepare KIP Kuliah scholarship applications with economic-condition documents, school data consistency, and campus verification steps. |
| [ktp-el-replacement-navigation](skills/ktp-el-replacement-navigation/SKILL.md) | Guide replacing a lost, damaged, or data-changed Indonesian KTP-el through official Dukcapil channels with document preparation and status tracking. |
| [livestream-accessibility-captions-workflow](skills/livestream-accessibility-captions-workflow/SKILL.md) | Add captions and accessibility features to livestreams that actually help viewers. |
| [livestream-technical-rehearsal-checklist](skills/livestream-technical-rehearsal-checklist/SKILL.md) | Rehearse livestream tech end-to-end so show day failures are rare and recoverable. |
| [nib-oss-microbusiness-registration-prep](skills/nib-oss-microbusiness-registration-prep/SKILL.md) | Prepare NIB business identification through OSS for micro and small businesses with KBLI selection and risk-based licensing basics. |
| [npwp-personal-registration-education](skills/npwp-personal-registration-education/SKILL.md) | Explain personal NPWP registration, NIK integration, and when employees, freelancers, or business owners need tax identity. |
| [passport-application-indonesia-preparation](skills/passport-application-indonesia-preparation/SKILL.md) | Prepare an Indonesian passport application at Kantor Imigrasi with identity documents, M-Paspor queue, and interview readiness. |
| [pindah-domisili-skpwni-guide](skills/pindah-domisili-skpwni-guide/SKILL.md) | Plan an inter-regency domicile move (pindah domisili / SKPWNI) so KK and KTP-el transfer cleanly to the new address. |
| [pirt-home-food-license-preparation](skills/pirt-home-food-license-preparation/SKILL.md) | Prepare PIRT home-industry food licensing with food-safety training, label rules, and Dinas Kesehatan requirements. |
| [podcast-ad-read-authenticity](skills/podcast-ad-read-authenticity/SKILL.md) | Deliver podcast ad reads that are persuasive because they are honest and well-matched. |
| [podcast-transcript-accessibility-publishing](skills/podcast-transcript-accessibility-publishing/SKILL.md) | Publish accurate podcast transcripts that serve accessibility and search. |
| [posyandu-visit-preparation-parents](skills/posyandu-visit-preparation-parents/SKILL.md) | Prepare parents and caregivers for posyandu visits covering child weighing, immunization records, nutrition notes, and cadre communication. |
| [puskesmas-first-visit-navigation](skills/puskesmas-first-visit-navigation/SKILL.md) | Navigate a first puskesmas visit: registration, BPJS or general payment, poli flow, pharmacy, and referral basics. |
| [rt-rw-introduction-letter-etiquette](skills/rt-rw-introduction-letter-etiquette/SKILL.md) | Request RT/RW introduction letters (surat pengantar) politely with correct purpose statements and neighborhood courtesy. |
| [samsat-visit-document-checklist](skills/samsat-visit-document-checklist/SKILL.md) | Plan a Samsat office visit for balik nama, five-year renewal, or lost STNK with cek fisik and file-order preparation. |
| [sekolah-zonasi-ppdb-preparation](skills/sekolah-zonasi-ppdb-preparation/SKILL.md) | Prepare families for PPDB school admission under zonasi and other pathways with domicile documents and timeline tracking. |
| [sim-driving-license-renewal-preparation](skills/sim-driving-license-renewal-preparation/SKILL.md) | Prepare SIM driving-license renewal or new application at Satpas with health, psychology, and document requirements verified officially. |
| [stnk-annual-tax-renewal-guide](skills/stnk-annual-tax-renewal-guide/SKILL.md) | Renew annual vehicle tax and STNK validation through Samsat, drive-thru, or official online channels with ownership documents ready. |
| [village-office-service-etiquette-indonesia](skills/village-office-service-etiquette-indonesia/SKILL.md) | Work respectfully with a desa village office for letters, land administration basics, and community programs in rural Indonesia. |

### Indonesian community life, culture & career specialties (50)

| Skill | What it does |
|---|---|
| [angkot-and-ojek-daily-transport-etiquette](skills/angkot-and-ojek-daily-transport-etiquette/SKILL.md) | Use angkot and conventional ojek daily transport with route knowledge, fare courtesy, and safety habits. |
| [arisan-group-rules-and-records](skills/arisan-group-rules-and-records/SKILL.md) | Run a neighborhood or family arisan with transparent rotation, contribution records, late-payment rules, and dispute prevention. |
| [ats-resume-keyword-mapping](skills/ats-resume-keyword-mapping/SKILL.md) | Map a job posting's required skills to truthful resume evidence so applicant tracking systems and human readers both find a match. |
| [balinese-banjar-community-life-guide](skills/balinese-banjar-community-life-guide/SKILL.md) | Understand Balinese banjar community life: membership, ngayah service, ceremony contributions, and neighbor obligations for residents and guests. |
| [batak-marga-clan-introduction-etiquette](skills/batak-marga-clan-introduction-etiquette/SKILL.md) | Introduce yourself within Batak marga clan customs, kinship terms, and adat event participation respectfully. |
| [behavioral-interview-star-stories](skills/behavioral-interview-star-stories/SKILL.md) | Build a bank of STAR stories that answer behavioral questions with evidence instead of adjectives. |
| [bugis-makassar-siri-values-explainer](skills/bugis-makassar-siri-values-explainer/SKILL.md) | Explain Bugis-Makassar values of siri' (honor/dignity), pacce (empathy), and respectful conduct for guests and colleagues. |
| [career-gap-explanation-script](skills/career-gap-explanation-script/SKILL.md) | Explain an employment gap briefly and confidently in applications and interviews without oversharing or apologizing excessively. |
| [case-interview-market-sizing-drills](skills/case-interview-market-sizing-drills/SKILL.md) | Answer market-sizing case questions with structured estimation and sanity checks under time pressure. |
| [cover-letter-for-internal-transfer](skills/cover-letter-for-internal-transfer/SKILL.md) | Write an internal transfer letter that sells fit for the new team while keeping your current manager as an ally. |
| [cover-letter-hook-personalization](skills/cover-letter-hook-personalization/SKILL.md) | Open a cover letter with a specific, researched hook about the company instead of 'I am writing to apply'. |
| [data-analyst-portfolio-project-selection](skills/data-analyst-portfolio-project-selection/SKILL.md) | Choose and present analyst portfolio projects that demonstrate business questions, clean methods, and communicated findings. |
| [dayak-longhouse-visit-etiquette](skills/dayak-longhouse-visit-etiquette/SKILL.md) | Visit a Dayak longhouse (betang) community respectfully with permission, gift customs, and cultural sensitivity in Kalimantan. |
| [developer-portfolio-readme-showcase](skills/developer-portfolio-readme-showcase/SKILL.md) | Turn GitHub repositories into a portfolio with READMEs that explain problem, architecture, and how to run the project. |
| [e-filing-annual-tax-return-preparation](skills/e-filing-annual-tax-return-preparation/SKILL.md) | Prepare annual individual tax return (SPT Tahunan) e-filing with withholding slips, asset lists, and DJP Online checks. |
| [entry-level-resume-transferable-skills](skills/entry-level-resume-transferable-skills/SKILL.md) | Build a first professional resume from retail, campus, volunteer, and family-business experience that maps to the target job. |
| [executive-resume-achievement-quantification](skills/executive-resume-achievement-quantification/SKILL.md) | Turn senior leadership responsibilities into quantified outcomes that show scope, scale, and business impact. |
| [gotong-royong-community-work-planning](skills/gotong-royong-community-work-planning/SKILL.md) | Plan gotong royong neighborhood work days with task division, tools, consumption, safety, and inclusive participation. |
| [hajatan-wedding-neighborhood-coordination](skills/hajatan-wedding-neighborhood-coordination/SKILL.md) | Coordinate a home wedding hajatan with RT/RW permits, tent and road use, neighbor notice, vendor timing, and cleanup. |
| [idul-fitri-halal-bihalal-etiquette](skills/idul-fitri-halal-bihalal-etiquette/SKILL.md) | Practice Idul Fitri and halal bihalal visiting etiquette with family order, apologies, envelopes, and guest hosting. |
| [informational-interview-request-and-followup](skills/informational-interview-request-and-followup/SKILL.md) | Request, run, and follow up informational interviews that build real relationships and market insight. |
| [interview-questions-to-ask-employer](skills/interview-questions-to-ask-employer/SKILL.md) | Ask interview questions that reveal team health, expectations, and growth while signaling senior judgment. |
| [interview-salary-expectation-deflection](skills/interview-salary-expectation-deflection/SKILL.md) | Handle early salary-expectation questions without lowballing yourself or pricing yourself out. |
| [javanese-krama-speech-levels-practice](skills/javanese-krama-speech-levels-practice/SKILL.md) | Practice Javanese speech levels (ngoko, madya, krama) for respectful conversation with elders and in formal settings. |
| [job-offer-comparison-total-compensation](skills/job-offer-comparison-total-compensation/SKILL.md) | Compare job offers on total compensation, growth, and risk instead of base salary alone. |
| [legalisir-document-copy-navigation](skills/legalisir-document-copy-navigation/SKILL.md) | Get document copies legalized (legalisir) by the issuing institution with copy counts, originals, and purpose planning. |
| [linkedin-recommendation-request-scripts](skills/linkedin-recommendation-request-scripts/SKILL.md) | Ask former managers and clients for LinkedIn recommendations that come back specific instead of generic praise. |
| [materai-e-meterai-document-guide](skills/materai-e-meterai-document-guide/SKILL.md) | Use materai tempel and e-Meterai correctly on Indonesian documents, including placement, signing, and validity misconceptions. |
| [minangkabau-merantau-family-communication](skills/minangkabau-merantau-family-communication/SKILL.md) | Understand Minangkabau merantau culture and maintain family ties, remittances, adat roles, and pulang kampung expectations. |
| [mudik-lebaran-journey-planning](skills/mudik-lebaran-journey-planning/SKILL.md) | Plan mudik Lebaran travel home with ticket timing, route rest stops, house security, and family gift budgeting. |
| [networking-cold-outreach-messages](skills/networking-cold-outreach-messages/SKILL.md) | Write cold outreach to professionals that earns replies through relevance, brevity, and a small specific ask. |
| [ojek-online-driver-passenger-etiquette](skills/ojek-online-driver-passenger-etiquette/SKILL.md) | Be a considerate ojek online passenger: accurate pickup pins, helmet hygiene, chat courtesy, ratings, and safety. |
| [pasar-tradisional-shopping-etiquette](skills/pasar-tradisional-shopping-etiquette/SKILL.md) | Shop at an Indonesian traditional market with bargaining courtesy, freshness checks, cash preparation, and vendor relationships. |
| [pengajian-community-gathering-etiquette](skills/pengajian-community-gathering-etiquette/SKILL.md) | Host or attend neighborhood pengajian respectfully with seating, sound, consumption, and speaker coordination norms. |
| [photographer-client-portfolio-curation](skills/photographer-client-portfolio-curation/SKILL.md) | Curate a photography portfolio that books a specific client type instead of showing everything you can shoot. |
| [qurban-community-distribution-planning](skills/qurban-community-distribution-planning/SKILL.md) | Plan community qurban sacrifice and meat distribution with committee roles, animal welfare, hygiene, and fair recipient lists. |
| [ramadan-neighborhood-etiquette-guide](skills/ramadan-neighborhood-etiquette-guide/SKILL.md) | Navigate Ramadan neighborhood life respectfully: sahur, tarawih, iftar sharing, work hours, and interfaith courtesy. |
| [referral-request-without-awkwardness](skills/referral-request-without-awkwardness/SKILL.md) | Ask a contact for a job referral in a way that protects the relationship whether they say yes or no. |
| [resume-for-career-changers-bridge](skills/resume-for-career-changers-bridge/SKILL.md) | Reframe a previous career so a hiring manager in a new field sees continuity of skill rather than a restart. |
| [selamatan-neighborhood-event-planning](skills/selamatan-neighborhood-event-planning/SKILL.md) | Plan a selamatan for a new house, birth, recovery, or venture with prayer, neighbor invitations, and food sharing customs. |
| [sundanese-politeness-someah-guide](skills/sundanese-politeness-someah-guide/SKILL.md) | Practice Sundanese someah politeness: warm greetings, soft speech, hospitality, and respectful address in West Java social life. |
| [surat-kuasa-drafting-basics-indonesia](skills/surat-kuasa-drafting-basics-indonesia/SKILL.md) | Draft a clear Indonesian surat kuasa (power of attorney) with scope limits, identity details, and when notarial form is needed. |
| [system-design-interview-framework-practice](skills/system-design-interview-framework-practice/SKILL.md) | Practice system design interviews with a repeatable framework covering requirements, scale, data, and failure modes. |
| [tahlilan-hosting-and-guest-etiquette](skills/tahlilan-hosting-and-guest-etiquette/SKILL.md) | Host or attend tahlilan prayers for the deceased with family coordination, guest flow, and modest consumption planning. |
| [take-home-assignment-timeboxing](skills/take-home-assignment-timeboxing/SKILL.md) | Complete take-home interview assignments within a sane time budget while showing professional judgment. |
| [technical-interview-whiteboard-communication](skills/technical-interview-whiteboard-communication/SKILL.md) | Communicate reasoning during coding interviews so partial solutions still demonstrate strong engineering judgment. |
| [technical-resume-project-bullets](skills/technical-resume-project-bullets/SKILL.md) | Write engineering project bullets that show problem, design choice, and measured result instead of a tool list. |
| [ux-designer-portfolio-storytelling](skills/ux-designer-portfolio-storytelling/SKILL.md) | Structure UX case studies around decisions and outcomes so reviewers see thinking, not just polished screens. |
| [warung-kopi-neighborhood-social-guide](skills/warung-kopi-neighborhood-social-guide/SKILL.md) | Understand warung kopi (warkop) as neighborhood social space: ordering, ngobrol etiquette, tabs, and community information flow. |
| [writer-portfolio-clips-organization](skills/writer-portfolio-clips-organization/SKILL.md) | Organize writing clips so editors and clients can verify range, niche expertise, and results quickly. |

### Freelance, remote work, data & automation specialties (50)

| Skill | What it does |
|---|---|
| [ab-test-sample-size-planning](skills/ab-test-sample-size-planning/SKILL.md) | Plan A/B test sample size and duration from baseline rate, minimum detectable effect, power, and traffic reality. |
| [api-data-ingestion-retries](skills/api-data-ingestion-retries/SKILL.md) | Ingest API data reliably with pagination, rate-limit handling, idempotent upserts, and resumable checkpoints. |
| [basket-analysis-market-rules](skills/basket-analysis-market-rules/SKILL.md) | Mine basket association rules with support, confidence, and lift, then sanity-check them before merchandising decisions. |
| [cohort-retention-curve-reading](skills/cohort-retention-curve-reading/SKILL.md) | Read cohort retention curves correctly by separating cohort size, age, calendar effects, and right-censoring. |
| [counteroffer-risk-assessment](skills/counteroffer-risk-assessment/SKILL.md) | Evaluate a counteroffer from your current employer with clear eyes about why you wanted to leave. |
| [csv-messy-import-repair](skills/csv-messy-import-repair/SKILL.md) | Repair messy CSV imports by fixing delimiters, encodings, quoted fields, and inconsistent types before analysis. |
| [customer-segmentation-rfm](skills/customer-segmentation-rfm/SKILL.md) | Segment customers with recency, frequency, and monetary scoring and turn segments into distinct actions. |
| [customer-support-ticket-escalation-writing](skills/customer-support-ticket-escalation-writing/SKILL.md) | Write support escalation notes that let engineering or tier-two act without re-asking the customer everything. |
| [data-quality-sla-monitoring](skills/data-quality-sla-monitoring/SKILL.md) | Set data-quality checks and SLAs for freshness, completeness, validity, and uniqueness with alerting that people trust. |
| [difficult-feedback-receiving-and-response](skills/difficult-feedback-receiving-and-response/SKILL.md) | Receive difficult workplace feedback without defensiveness and turn it into a visible improvement plan. |
| [duplicate-record-deduplication](skills/duplicate-record-deduplication/SKILL.md) | Deduplicate records with deterministic and fuzzy matching, survivorship rules, and an audit trail for merges. |
| [equity-compensation-offer-evaluation](skills/equity-compensation-offer-evaluation/SKILL.md) | Evaluate startup equity in an offer: options, vesting, strike price, dilution, and exercise costs. |
| [excel-pivot-table-audit](skills/excel-pivot-table-audit/SKILL.md) | Audit Excel pivot tables for stale caches, wrong aggregations, hidden filters, and totals that do not reconcile. |
| [freelance-client-offboarding-handoff](skills/freelance-client-offboarding-handoff/SKILL.md) | Offboard a freelance client with documentation, asset transfer, and a door left open for future work. |
| [freelance-client-onboarding-checklist](skills/freelance-client-onboarding-checklist/SKILL.md) | Onboard a new freelance client with contracts, access, communication norms, and a kickoff that prevents chaos. |
| [freelance-deposit-and-milestone-billing](skills/freelance-deposit-and-milestone-billing/SKILL.md) | Structure freelance payments with deposits and milestones that keep cash flow ahead of work delivered. |
| [freelance-fiverr-gig-tier-design](skills/freelance-fiverr-gig-tier-design/SKILL.md) | Design Fiverr gig tiers that upsell scope and speed without creating delivery traps. |
| [freelance-niche-positioning-statement](skills/freelance-niche-positioning-statement/SKILL.md) | Write a freelance positioning statement that names a niche, outcome, and proof so referrals become easy. |
| [freelance-project-brief-intake-form](skills/freelance-project-brief-intake-form/SKILL.md) | Design an intake form that extracts goals, audience, constraints, and budget before you quote freelance work. |
| [freelance-scope-change-order-process](skills/freelance-scope-change-order-process/SKILL.md) | Handle freelance scope changes with a friendly change-order process that protects margin and the relationship. |
| [freelance-service-page-copywriting](skills/freelance-service-page-copywriting/SKILL.md) | Write a freelance service page that converts visitors with problem, process, proof, pricing anchors, and a clear next step. |
| [freelance-upwork-profile-optimization](skills/freelance-upwork-profile-optimization/SKILL.md) | Optimize an Upwork profile title, overview, and portfolio to win relevant invitations instead of competing on price. |
| [funnel-conversion-diagnosis](skills/funnel-conversion-diagnosis/SKILL.md) | Diagnose funnel drop-off by validating step definitions, segmenting converters, and sizing each leak before proposing fixes. |
| [inventory-demand-forecasting-small-shop](skills/inventory-demand-forecasting-small-shop/SKILL.md) | Forecast SKU demand for a small shop using sales history, lead times, and safety stock that fits cash constraints. |
| [keyword-extraction-seo-content](skills/keyword-extraction-seo-content/SKILL.md) | Extract and prioritize keywords from search and content data by intent, volume, difficulty, and topical fit. |
| [kpi-definition-governance](skills/kpi-definition-governance/SKILL.md) | Govern KPI definitions with owners, formulas, and change logs so the same metric means the same thing everywhere. |
| [manager-one-on-one-agenda-preparation](skills/manager-one-on-one-agenda-preparation/SKILL.md) | Prepare one-on-one agendas that surface blockers, growth, and feedback instead of status recitation. |
| [managing-up-communication-style](skills/managing-up-communication-style/SKILL.md) | Adapt communication to your manager's style so decisions, risks, and requests land the first time. |
| [metric-anomaly-investigation](skills/metric-anomaly-investigation/SKILL.md) | Investigate a sudden metric movement by checking data pipelines, segmentation, and external events before declaring a real change. |
| [missing-data-imputation-choices](skills/missing-data-imputation-choices/SKILL.md) | Choose missing-data treatments by diagnosing why values are missing and testing sensitivity of conclusions. |
| [no-code-workflow-error-handling](skills/no-code-workflow-error-handling/SKILL.md) | Harden no-code automations with error routes, retries, human fallback, and run-history reviews. |
| [ocr-receipt-extraction-workflow](skills/ocr-receipt-extraction-workflow/SKILL.md) | Extract structured data from receipts and invoices with OCR, field validation, and human review for low-confidence fields. |
| [outlier-treatment-decisions](skills/outlier-treatment-decisions/SKILL.md) | Decide whether outliers are errors, rare real events, or signal, and treat them transparently in analysis and models. |
| [performance-review-self-assessment-writing](skills/performance-review-self-assessment-writing/SKILL.md) | Write a self-assessment that ties achievements to goals with evidence your manager can reuse in calibration. |
| [price-elasticity-estimation](skills/price-elasticity-estimation/SKILL.md) | Estimate price elasticity from historical price and demand data while controlling for seasonality, promotions, and stock-outs. |
| [promotion-case-documentation](skills/promotion-case-documentation/SKILL.md) | Document a promotion case over time with scope, impact, and sponsorship evidence aligned to the next level's rubric. |
| [qualitative-coding-interviews](skills/qualitative-coding-interviews/SKILL.md) | Code interview transcripts systematically with a codebook, double-coding checks, and themes tied to evidence. |
| [real-estate-agent-listing-presentation](skills/real-estate-agent-listing-presentation/SKILL.md) | Present a home listing plan to sellers with pricing evidence, marketing steps, and honest expectations. |
| [remote-async-standup-updates](skills/remote-async-standup-updates/SKILL.md) | Write async standup updates that unblock teammates across time zones without a daily meeting. |
| [remote-meeting-facilitation-timezones](skills/remote-meeting-facilitation-timezones/SKILL.md) | Facilitate remote meetings across time zones fairly, with agendas, notes, and rotating inconvenient hours. |
| [remote-work-home-office-ergonomics-setup](skills/remote-work-home-office-ergonomics-setup/SKILL.md) | Set up a home office that prevents neck, back, and wrist pain during full-time remote work. |
| [remote-worker-visibility-and-promotion](skills/remote-worker-visibility-and-promotion/SKILL.md) | Build visibility as a remote worker so impact is recognized in reviews and promotion decisions. |
| [retail-shift-lead-opening-checklist](skills/retail-shift-lead-opening-checklist/SKILL.md) | Open a retail store as shift lead with cash, safety, stock, and team checks completed before doors unlock. |
| [sales-discovery-call-question-framework](skills/sales-discovery-call-question-framework/SKILL.md) | Run sales discovery calls that uncover pain, budget, authority, and timeline before pitching anything. |
| [spreadsheet-scenario-modeling](skills/spreadsheet-scenario-modeling/SKILL.md) | Build spreadsheet scenario models with separated inputs, calculations, and outputs so what-if analysis stays auditable. |
| [sql-join-duplication-debugging](skills/sql-join-duplication-debugging/SKILL.md) | Debug SQL joins that duplicate rows by checking key uniqueness, join grain, and fan-out before aggregating. |
| [substitute-teacher-classroom-entry-plan](skills/substitute-teacher-classroom-entry-plan/SKILL.md) | Walk into an unfamiliar classroom as a substitute teacher with a first-ten-minutes plan that establishes calm authority. |
| [survey-question-bias-review](skills/survey-question-bias-review/SKILL.md) | Review survey questions for leading wording, double-barrelled items, unbalanced scales, and ordering effects before fielding. |
| [text-clustering-topic-discovery](skills/text-clustering-topic-discovery/SKILL.md) | Discover topics in large text collections with embeddings or TF-IDF clustering, then label and validate clusters manually. |
| [webhook-automation-reliability](skills/webhook-automation-reliability/SKILL.md) | Build webhook automations that verify signatures, deduplicate deliveries, queue work, and recover from failures. |

### AI automation & school subject specialties (50)

| Skill | What it does |
|---|---|
| [acids-bases-ph-titration-study](skills/acids-bases-ph-titration-study/SKILL.md) | Calculate pH of strong and weak acids and bases and plan titration calculations with indicators and endpoints. |
| [agent-evaluation-test-suites](skills/agent-evaluation-test-suites/SKILL.md) | Build agent evaluation suites with task scenarios, graders, and regression tracking across model or prompt changes. |
| [atomic-structure-electron-configuration](skills/atomic-structure-electron-configuration/SKILL.md) | Write electron configurations, identify groups and periods, and predict ion charges from valence electrons. |
| [calendar-scheduling-agent-design](skills/calendar-scheduling-agent-design/SKILL.md) | Design a scheduling agent that proposes times across timezones, respects buffers and preferences, and confirms before booking. |
| [chemical-bonding-molecular-shapes](skills/chemical-bonding-molecular-shapes/SKILL.md) | Explain ionic, covalent, and metallic bonding and predict molecular geometry and polarity with VSEPR. |
| [circle-theorems-geometry-study](skills/circle-theorems-geometry-study/SKILL.md) | Apply central and inscribed angle, tangent, chord, and cyclic quadrilateral theorems to find unknown angles and lengths. |
| [document-classification-routing](skills/document-classification-routing/SKILL.md) | Classify and route incoming documents to teams or workflows with confidence thresholds and feedback loops. |
| [email-inbox-triage-automation](skills/email-inbox-triage-automation/SKILL.md) | Automate email triage with classification, priority rules, and draft replies while keeping humans in control of sending. |
| [embedding-model-selection-guide](skills/embedding-model-selection-guide/SKILL.md) | Select embedding models by domain fit, language, dimension cost, and measured retrieval quality. |
| [evolution-natural-selection-study](skills/evolution-natural-selection-study/SKILL.md) | Use variation, selection pressure, and inheritance to explain adaptation and interpret fossil and comparative evidence. |
| [geometry-triangles-proof-practice](skills/geometry-triangles-proof-practice/SKILL.md) | Build two-column and paragraph proofs about congruent and similar triangles using marked diagrams and stated theorems. |
| [human-digestive-system-study](skills/human-digestive-system-study/SKILL.md) | Trace food through digestive organs and match enzymes, pH conditions, and absorption sites to each stage. |
| [image-classification-dataset-curation](skills/image-classification-dataset-curation/SKILL.md) | Curate image classification datasets with balanced classes, deduplication, split hygiene, and label audits. |
| [indonesian-argumentative-text-writing](skills/indonesian-argumentative-text-writing/SKILL.md) | Write teks eksposisi and argumentasi with a clear thesis, sequenced arguments, evidence, and a reinforcing conclusion. |
| [indonesian-poetry-puisi-analysis](skills/indonesian-poetry-puisi-analysis/SKILL.md) | Analyse Indonesian poems for theme, imagery, diction, rhyme, and figurative language and write an evidence-based interpretation. |
| [indonesian-procedure-text-writing](skills/indonesian-procedure-text-writing/SKILL.md) | Write teks prosedur with goal, materials, and ordered imperative steps that a reader can actually follow safely. |
| [integrals-area-under-curve-intro](skills/integrals-area-under-curve-intro/SKILL.md) | Compute definite and indefinite integrals of polynomials and simple trig functions and use them for area and displacement. |
| [lead-scoring-model-basics](skills/lead-scoring-model-basics/SKILL.md) | Build a transparent lead-scoring model from fit and engagement signals, validated against actual conversion. |
| [limits-derivatives-intro-calculus](skills/limits-derivatives-intro-calculus/SKILL.md) | Evaluate simple limits and differentiate polynomial, product, quotient, and chain-rule functions with tangent-line applications. |
| [linear-equations-two-variables-graphing](skills/linear-equations-two-variables-graphing/SKILL.md) | Solve systems of two linear equations by elimination, substitution, and graphing and interpret the intersection in context. |
| [llm-cost-latency-optimization](skills/llm-cost-latency-optimization/SKILL.md) | Optimize LLM application cost and latency with model routing, caching, prompt trimming, and streaming. |
| [llm-function-calling-design](skills/llm-function-calling-design/SKILL.md) | Design LLM function/tool calling with clear schemas, safe side effects, confirmation gates, and error recovery. |
| [llm-guardrails-output-filtering](skills/llm-guardrails-output-filtering/SKILL.md) | Add LLM output guardrails for policy, format, PII, and brand safety with measured false-positive rates. |
| [llm-structured-extraction-json](skills/llm-structured-extraction-json/SKILL.md) | Use LLMs for structured JSON extraction with schemas, validation, retries, and fallback rules. |
| [logarithms-exponents-school-drills](skills/logarithms-exponents-school-drills/SKILL.md) | Simplify exponent and logarithm expressions and solve exponential equations using base conversion and domain checks. |
| [microbiology-bacteria-viruses-school](skills/microbiology-bacteria-viruses-school/SKILL.md) | Compare bacteria, viruses, and fungi and explain infection, immunity, antibiotics, and vaccination at school level. |
| [ml-class-imbalance-handling](skills/ml-class-imbalance-handling/SKILL.md) | Handle imbalanced classification with appropriate metrics, resampling, thresholds, and cost-sensitive decisions. |
| [model-card-documentation-writing](skills/model-card-documentation-writing/SKILL.md) | Write model cards documenting intended use, training data, performance by subgroup, limitations, and maintenance. |
| [multi-agent-handoff-protocols](skills/multi-agent-handoff-protocols/SKILL.md) | Design multi-agent handoffs with explicit state, ownership, acceptance criteria, and failure escalation. |
| [named-entity-extraction-documents](skills/named-entity-extraction-documents/SKILL.md) | Extract named entities from documents with type definitions, normalization, and precision-focused validation. |
| [newton-laws-force-diagram-practice](skills/newton-laws-force-diagram-practice/SKILL.md) | Draw free-body diagrams and solve friction, incline, and connected-mass problems with Newton's second law. |
| [object-detection-annotation-guide](skills/object-detection-annotation-guide/SKILL.md) | Write object-detection annotation guidelines covering box tightness, occlusion, small objects, and quality review. |
| [organic-chemistry-functional-groups](skills/organic-chemistry-functional-groups/SKILL.md) | Recognise and name alkanes, alkenes, alcohols, carboxylic acids, and esters and predict simple reaction products. |
| [pdf-table-extraction-validation](skills/pdf-table-extraction-validation/SKILL.md) | Extract tables from PDFs and validate row counts, totals, and column types before using the data. |
| [plant-photosynthesis-respiration-study](skills/plant-photosynthesis-respiration-study/SKILL.md) | Explain light and dark reactions, limiting factors, and how photosynthesis and respiration balance in plants. |
| [probability-combinatorics-school-problems](skills/probability-combinatorics-school-problems/SKILL.md) | Count outcomes with permutations, combinations, and tree diagrams and compute probabilities for cards, dice, and sampling without replacement. |
| [prompt-injection-defense-apps](skills/prompt-injection-defense-apps/SKILL.md) | Defend LLM applications against prompt injection from user input, documents, and tool results. |
| [quadratic-equations-factoring-drills](skills/quadratic-equations-factoring-drills/SKILL.md) | Factor and solve quadratic equations by grouping, difference of squares, and completing the square with checked roots. |
| [rag-citation-grounding-checks](skills/rag-citation-grounding-checks/SKILL.md) | Check RAG answers for citation grounding so every claim traces to retrieved passages. |
| [rag-hybrid-search-tuning](skills/rag-hybrid-search-tuning/SKILL.md) | Tune hybrid RAG search combining keyword and vector retrieval with reranking and measured recall. |
| [recommendation-system-cold-start](skills/recommendation-system-cold-start/SKILL.md) | Handle recommendation cold start for new users and items with onboarding signals, popularity fallbacks, and exploration. |
| [redox-electrochemistry-school-study](skills/redox-electrochemistry-school-study/SKILL.md) | Assign oxidation numbers, balance redox equations, and describe galvanic and electrolytic cells with electrode reactions. |
| [sentiment-aspect-mining-reviews](skills/sentiment-aspect-mining-reviews/SKILL.md) | Mine reviews by aspect and sentiment so product teams see which features drive praise and complaints. |
| [sequences-series-arithmetic-geometric](skills/sequences-series-arithmetic-geometric/SKILL.md) | Find nth terms and sums of arithmetic and geometric sequences and model savings, depreciation, and stacking patterns. |
| [speech-to-text-transcript-cleanup](skills/speech-to-text-transcript-cleanup/SKILL.md) | Clean speech-to-text transcripts with speaker labels, punctuation restoration, and domain vocabulary correction. |
| [synthetic-data-generation-privacy](skills/synthetic-data-generation-privacy/SKILL.md) | Generate synthetic data that preserves statistical utility while protecting privacy of real records. |
| [thermodynamics-heat-transfer-school](skills/thermodynamics-heat-transfer-school/SKILL.md) | Solve calorimetry, thermal expansion, and ideal-gas problems and explain conduction, convection, and radiation with examples. |
| [vector-database-index-maintenance](skills/vector-database-index-maintenance/SKILL.md) | Maintain vector indexes with versioning, deletion handling, compaction, and recall monitoring as data changes. |
| [waves-sound-light-optics-study](skills/waves-sound-light-optics-study/SKILL.md) | Relate frequency, wavelength, and speed and trace reflection and refraction through mirrors, lenses, and prisms. |
| [work-energy-momentum-problems](skills/work-energy-momentum-problems/SKILL.md) | Use work-energy and impulse-momentum principles for collisions, springs, and height-speed conversions. |

### School exam & language specialties (50)

| Skill | What it does |
|---|---|
| [anthropology-culture-diversity-indonesia-study](skills/anthropology-culture-diversity-indonesia-study/SKILL.md) | Describe Indonesian cultural diversity, acculturation, and local wisdom with respectful field-observation methods. |
| [arabic-basic-vocabulary-school](skills/arabic-basic-vocabulary-school/SKILL.md) | Learn foundational Arabic vocabulary and simple sentences for school subjects with script reading and pronunciation practice. |
| [arabic-msa-dialect-choice](skills/arabic-msa-dialect-choice/SKILL.md) | Choose between Modern Standard Arabic and regional dialects based on audience, medium, and learning goals. |
| [arts-music-theory-rhythm-reading](skills/arts-music-theory-rhythm-reading/SKILL.md) | Read rhythms, scales, and simple notation and clap or play patterns in common time signatures. |
| [banjarese-language-basics](skills/banjarese-language-basics/SKILL.md) | Speak basic Banjarese for daily life in South Kalimantan, from greetings to river-market vocabulary. |
| [bugis-language-greetings-etiquette](skills/bugis-language-greetings-etiquette/SKILL.md) | Use Bugis greetings and respectful address appropriately in South Sulawesi social settings. |
| [dutch-g-sound-pronunciation](skills/dutch-g-sound-pronunciation/SKILL.md) | Produce the Dutch g/ch fricative and distinguish it from English h and German ch sounds. |
| [economics-inflation-monetary-policy-school](skills/economics-inflation-monetary-policy-school/SKILL.md) | Explain inflation causes, CPI measurement, and how central bank policy rate and money supply affect prices. |
| [economics-supply-demand-elasticity](skills/economics-supply-demand-elasticity/SKILL.md) | Draw and shift supply-demand curves and calculate price elasticity to predict market and tax effects. |
| [english-conditional-sentences-drills](skills/english-conditional-sentences-drills/SKILL.md) | Form zero, first, second, and third conditionals and choose the type matching real, possible, imaginary, or past situations. |
| [english-listening-note-taking-school](skills/english-listening-note-taking-school/SKILL.md) | Capture main points, numbers, and signpost language in English listening tasks and answer detail questions accurately. |
| [english-reading-inference-question-drills](skills/english-reading-inference-question-drills/SKILL.md) | Answer inference, main idea, and vocabulary-in-context questions by locating textual evidence and eliminating distractors. |
| [french-liaison-pronunciation-drills](skills/french-liaison-pronunciation-drills/SKILL.md) | Produce correct French liaisons and enchaînement so spoken French flows without dropped or invented links. |
| [geography-plate-tectonics-volcanoes-study](skills/geography-plate-tectonics-volcanoes-study/SKILL.md) | Explain plate boundaries, earthquake and volcano formation, and mitigation in Indonesia's Ring of Fire setting. |
| [geography-urbanization-migration-study](skills/geography-urbanization-migration-study/SKILL.md) | Analyse push and pull factors, urban growth, and impacts on housing, transport, and environment in Indonesian cities. |
| [german-case-declension-drills](skills/german-case-declension-drills/SKILL.md) | Automate German nominative, accusative, dative, and genitive endings for articles and adjectives. |
| [hebrew-niqqud-reading-basics](skills/hebrew-niqqud-reading-basics/SKILL.md) | Read Hebrew with niqqud vowel points and transition gradually to unpointed everyday text. |
| [hindi-devanagari-conjunct-reading](skills/hindi-devanagari-conjunct-reading/SKILL.md) | Read Hindi Devanagari conjunct consonants and half-forms fluently in real words and signs. |
| [hsk-mandarin-tone-pairs](skills/hsk-mandarin-tone-pairs/SKILL.md) | Master Mandarin tone pairs and tone sandhi through minimal-pair drilling for HSK speaking and listening. |
| [indonesian-history-independence-era-study](skills/indonesian-history-independence-era-study/SKILL.md) | Sequence events from Japanese occupation to proclamation and early republic and explain causes with source evidence. |
| [informatics-algorithms-flowchart-study](skills/informatics-algorithms-flowchart-study/SKILL.md) | Design algorithms with sequence, selection, and repetition and represent them in flowcharts and simple pseudocode. |
| [informatics-spreadsheet-data-school](skills/informatics-spreadsheet-data-school/SKILL.md) | Clean, calculate, chart, and interpret school survey data in spreadsheets with formulas and absolute references. |
| [italian-auxiliary-verb-choice](skills/italian-auxiliary-verb-choice/SKILL.md) | Choose correctly between essere and avere in Italian compound tenses, including reflexive and movement verbs. |
| [javanese-language-krama-basics](skills/javanese-language-krama-basics/SKILL.md) | Use ngoko and krama levels appropriately in everyday Javanese conversation with elders, peers, and formal settings. |
| [jlpt-n5-kanji-mnemonics](skills/jlpt-n5-kanji-mnemonics/SKILL.md) | Memorize JLPT N5 kanji through radical stories, stroke order, and compound-word anchoring. |
| [minangkabau-language-basics](skills/minangkabau-language-basics/SKILL.md) | Learn conversational Minangkabau for West Sumatra, including its Malay-related vocabulary and polite address. |
| [modern-greek-sign-reading](skills/modern-greek-sign-reading/SKILL.md) | Read Modern Greek signs, menus, and transport boards by mastering the alphabet and common letter combinations. |
| [osn-science-olympiad-study-plan](skills/osn-science-olympiad-study-plan/SKILL.md) | Build a legitimate OSN preparation plan balancing concept depth, problem sets, experiments, and school workload. |
| [persian-farsi-script-basics](skills/persian-farsi-script-basics/SKILL.md) | Read and write Persian (Farsi) script, including letters Arabic does not have and ezafe linking. |
| [physical-education-fitness-test-prep](skills/physical-education-fitness-test-prep/SKILL.md) | Prepare safely for school fitness tests with progressive training, technique, warm-up, and recovery habits. |
| [polish-consonant-cluster-drills](skills/polish-consonant-cluster-drills/SKILL.md) | Pronounce Polish consonant clusters and nasal vowels clearly without inserting extra vowels. |
| [portuguese-nasal-vowel-practice](skills/portuguese-nasal-vowel-practice/SKILL.md) | Pronounce Portuguese nasal vowels and diphthongs distinctly from their oral counterparts. |
| [ppkn-constitution-uud1945-study](skills/ppkn-constitution-uud1945-study/SKILL.md) | Explain structure of UUD 1945, state institutions, rights and obligations, and amendment history for civics exams. |
| [ppkn-pancasila-values-case-study](skills/ppkn-pancasila-values-case-study/SKILL.md) | Analyse school and community cases through the five Pancasila sila and propose actions consistent with each value. |
| [russian-cyrillic-handwriting-fluency](skills/russian-cyrillic-handwriting-fluency/SKILL.md) | Write Russian Cyrillic by hand in both print and cursive forms, including letters that differ between them. |
| [school-exam-revision-timetable-design](skills/school-exam-revision-timetable-design/SKILL.md) | Design a realistic revision timetable balancing subjects, active recall, rest, and past-paper practice before school exams. |
| [school-science-fair-project-method](skills/school-science-fair-project-method/SKILL.md) | Design a school karya ilmiah project with research question, variables, fair test, data analysis, and honest reporting. |
| [snbt-indonesian-literacy-passage-drills](skills/snbt-indonesian-literacy-passage-drills/SKILL.md) | Answer SNBT-style Indonesian literacy questions on main idea, inference, vocabulary, and text evaluation with evidence. |
| [snbt-quantitative-reasoning-drills](skills/snbt-quantitative-reasoning-drills/SKILL.md) | Practise SNBT-style quantitative reasoning with number patterns, ratios, geometry, and data interpretation under timed conditions. |
| [sociology-socialization-deviance-study](skills/sociology-socialization-deviance-study/SKILL.md) | Apply socialization agents, norms, and deviance theories to school and community case studies. |
| [spanish-subjunctive-trigger-map](skills/spanish-subjunctive-trigger-map/SKILL.md) | Decide reliably between Spanish indicative and subjunctive using trigger categories instead of memorized lists. |
| [sundanese-language-conversation-basics](skills/sundanese-language-conversation-basics/SKILL.md) | Build everyday Sundanese conversation with polite vocabulary, greetings, and regional usage awareness. |
| [swedish-pitch-accent-practice](skills/swedish-pitch-accent-practice/SKILL.md) | Distinguish Swedish accent 1 and accent 2 word melodies in common vocabulary pairs. |
| [tamil-spoken-travel-phrases](skills/tamil-spoken-travel-phrases/SKILL.md) | Use spoken Tamil phrases for transport, food, bargaining, and directions while traveling in Tamil Nadu. |
| [thai-tone-mark-reading-rules](skills/thai-tone-mark-reading-rules/SKILL.md) | Decode Thai tones from consonant class, vowel length, and tone marks instead of memorizing each word. |
| [topik-korean-listening-drills](skills/topik-korean-listening-drills/SKILL.md) | Build TOPIK listening accuracy with dictation, shadowing, and question-type strategies for Korean audio. |
| [turkish-vowel-harmony-drills](skills/turkish-vowel-harmony-drills/SKILL.md) | Apply Turkish vowel harmony and consonant alternation when adding suffixes to any stem. |
| [urdu-nastaliq-reading-basics](skills/urdu-nastaliq-reading-basics/SKILL.md) | Read Urdu in Nastaliq script, recognizing its sloped ligatures and Perso-Arabic letter additions. |
| [vietnamese-diacritic-typing-fluency](skills/vietnamese-diacritic-typing-fluency/SKILL.md) | Type Vietnamese diacritics accurately with Telex or VNI input at conversational speed. |
| [world-history-cold-war-study](skills/world-history-cold-war-study/SKILL.md) | Explain origins, proxy conflicts, and end of the Cold War using ideology, deterrence, and decolonisation contexts. |

### Regional languages, translation & UX design specialties (50)

| Skill | What it does |
|---|---|
| [audiobook-narration-pacing](skills/audiobook-narration-pacing/SKILL.md) | Narrate audiobooks with consistent character voices, pacing, and chapter-to-chapter continuity. |
| [betawi-dialect-phrasebook](skills/betawi-dialect-phrasebook/SKILL.md) | Use Betawi dialect phrases naturally in Jakarta conversation without sounding like a caricature. |
| [bilingual-wedding-mc-script](skills/bilingual-wedding-mc-script/SKILL.md) | Write and deliver a bilingual wedding MC script that keeps two language groups equally included. |
| [color-blind-safe-visualization](skills/color-blind-safe-visualization/SKILL.md) | Design charts and status systems distinguishable under color vision deficiency using redundant encoding. |
| [color-system-contrast-palette](skills/color-system-contrast-palette/SKILL.md) | Build a color palette system with accessible contrast pairings, semantic roles, and tested state colors. |
| [commercial-voiceover-reads](skills/commercial-voiceover-reads/SKILL.md) | Record commercial voiceover reads with varied takes, timing to picture, and client-ready delivery. |
| [condolence-speech-etiquette](skills/condolence-speech-etiquette/SKILL.md) | Deliver a short condolence speech that comforts the bereaved without clichés or theological missteps. |
| [court-interpreting-protocol](skills/court-interpreting-protocol/SKILL.md) | Interpret in court settings with first-person accuracy, impartiality, and proper intervention protocol. |
| [dark-mode-color-adaptation](skills/dark-mode-color-adaptation/SKILL.md) | Adapt color systems for dark mode with elevation, contrast, and brand integrity instead of simple color inversion. |
| [dashboard-information-hierarchy](skills/dashboard-information-hierarchy/SKILL.md) | Design dashboards with clear information hierarchy, scannable KPIs, and drill-down paths matched to decisions. |
| [data-table-ux-design](skills/data-table-ux-design/SKILL.md) | Design data tables for scanning, sorting, filtering, and bulk action across dense operational workflows. |
| [design-critique-facilitation](skills/design-critique-facilitation/SKILL.md) | Facilitate design critiques that produce actionable feedback tied to goals instead of taste arguments. |
| [design-token-naming-taxonomy](skills/design-token-naming-taxonomy/SKILL.md) | Design a token naming taxonomy (primitive, semantic, component) that scales across themes, platforms, and teams. |
| [error-message-writing-system](skills/error-message-writing-system/SKILL.md) | Build an error message system with consistent voice, structure, and recovery guidance across a product. |
| [form-validation-ux-patterns](skills/form-validation-ux-patterns/SKILL.md) | Design form validation timing, messages, and recovery that help users finish instead of punishing mistakes. |
| [game-localization-string-budgets](skills/game-localization-string-budgets/SKILL.md) | Localize game UI strings within character limits while preserving variables, tone, and context. |
| [grant-proposal-narrative-writing](skills/grant-proposal-narrative-writing/SKILL.md) | Write grant proposal narratives that align need, activities, outcomes, and budget into one fundable story. |
| [icon-system-consistency](skills/icon-system-consistency/SKILL.md) | Build an icon system with consistent grid, stroke, metaphor, and naming so icons are recognizable and maintainable. |
| [keyboard-navigation-audit](skills/keyboard-navigation-audit/SKILL.md) | Audit keyboard navigation for logical tab order, visible focus, skip links, and trap-free interactive widgets. |
| [lampung-language-basics](skills/lampung-language-basics/SKILL.md) | Use Lampung language basics, including its script awareness and respectful address in Lampung province. |
| [legal-translation-verification-checklist](skills/legal-translation-verification-checklist/SKILL.md) | Verify legal translations for terminology, numbers, names, and formatting before certification or filing. |
| [madurese-speech-levels-etiquette](skills/madurese-speech-levels-etiquette/SKILL.md) | Navigate Madurese speech levels (engghi-bhunten, engghi-enten, enja'-iya) for respectful interaction. |
| [medical-interpreting-ethics](skills/medical-interpreting-ethics/SKILL.md) | Interpret medical encounters accurately while protecting confidentiality and patient autonomy. |
| [microinteraction-design-spec](skills/microinteraction-design-spec/SKILL.md) | Specify microinteractions (trigger, rules, feedback, loops) for buttons, toggles, likes, and other small moments. |
| [mobile-thumb-zone-design](skills/mobile-thumb-zone-design/SKILL.md) | Design mobile layouts around thumb reach, one-handed use, and safe zones for primary actions. |
| [motion-design-ui-transitions](skills/motion-design-ui-transitions/SKILL.md) | Design UI motion and transitions that communicate spatial relationships, state change, and feedback without slowing users down. |
| [papuan-malay-phrase-basics](skills/papuan-malay-phrase-basics/SKILL.md) | Communicate in Papuan Malay basics for respectful interaction in Papua's towns and markets. |
| [permission-request-ux-design](skills/permission-request-ux-design/SKILL.md) | Design permission requests (notifications, location, camera) that earn consent through timing, context, and honest value exchange. |
| [plain-language-public-forms](skills/plain-language-public-forms/SKILL.md) | Rewrite government and public-service forms in plain language that residents complete correctly first time. |
| [plain-language-ux-content](skills/plain-language-ux-content/SKILL.md) | Write UX content in plain language that users understand on first read, across literacy levels and languages. |
| [podcast-interview-question-design](skills/podcast-interview-question-design/SKILL.md) | Design podcast interview questions that draw stories instead of yes/no answers. |
| [poetry-translation-form-keeping](skills/poetry-translation-form-keeping/SKILL.md) | Translate poetry while balancing meter, rhyme, imagery, and line breaks against literal meaning. |
| [press-release-structure-writing](skills/press-release-structure-writing/SKILL.md) | Write press releases journalists can publish from, with a news lead, quotes, and verifiable facts. |
| [radio-host-voice-delivery](skills/radio-host-voice-delivery/SKILL.md) | Deliver radio hosting segments with timing, energy control, and listener-focused scripting. |
| [recommendation-letter-writing-guide](skills/recommendation-letter-writing-guide/SKILL.md) | Write specific, credible recommendation letters for students and colleagues with evidence over adjectives. |
| [reduced-motion-accessibility-design](skills/reduced-motion-accessibility-design/SKILL.md) | Design reduced-motion alternatives that remove vestibular triggers while preserving comprehension and feedback. |
| [responsive-breakpoint-strategy](skills/responsive-breakpoint-strategy/SKILL.md) | Set responsive breakpoints from content needs, with layout, navigation, and component behavior defined per range. |
| [rtl-website-localization-checks](skills/rtl-website-localization-checks/SKILL.md) | Localize websites for right-to-left languages with correct mirroring, bidi text, and numeral handling. |
| [sasak-language-basics](skills/sasak-language-basics/SKILL.md) | Learn conversational Sasak for Lombok, including greetings, numbers, and village etiquette. |
| [screen-reader-testing-protocol](skills/screen-reader-testing-protocol/SKILL.md) | Test with screen readers (NVDA, JAWS, VoiceOver, TalkBack) using task-based protocols and defect reporting. |
| [simultaneous-conference-interpreting](skills/simultaneous-conference-interpreting/SKILL.md) | Work simultaneous interpreting at conferences with booth discipline, relay, and terminology preparation. |
| [skeleton-screen-loading-design](skills/skeleton-screen-loading-design/SKILL.md) | Design skeleton screens and loading states that reduce perceived wait and prevent layout shift. |
| [spacing-grid-layout-system](skills/spacing-grid-layout-system/SKILL.md) | Define spacing, grid, and layout rules that produce consistent alignment and rhythm across screens and breakpoints. |
| [spoken-word-poetry-performance](skills/spoken-word-poetry-performance/SKILL.md) | Perform spoken-word poetry with breath control, pacing, gesture, and audience connection. |
| [toastmasters-table-topics-practice](skills/toastmasters-table-topics-practice/SKILL.md) | Practice impromptu speaking with table-topics structure: point, reason, example, point. |
| [toraja-language-greetings](skills/toraja-language-greetings/SKILL.md) | Use Toraja greetings and ceremonial vocabulary respectfully during visits to Tana Toraja. |
| [touch-target-sizing-audit](skills/touch-target-sizing-audit/SKILL.md) | Audit touch target size and spacing against WCAG and platform guidelines across dense interfaces. |
| [typography-scale-system](skills/typography-scale-system/SKILL.md) | Create a typography scale with hierarchy, line-height, and responsive rules that keep text readable across devices. |
| [ux-metrics-sus-umux-scoring](skills/ux-metrics-sus-umux-scoring/SKILL.md) | Measure perceived usability with SUS and UMUX-Lite correctly, including scoring, benchmarking, and honest reporting. |
| [wcag-contrast-audit-workflow](skills/wcag-contrast-audit-workflow/SKILL.md) | Audit interfaces against WCAG contrast requirements systematically, including text, UI components, and states. |

### Agriculture, farming & rural resilience specialties (50)

| Skill | What it does |
|---|---|
| [agroforestry-alley-cropping-design](skills/agroforestry-alley-cropping-design/SKILL.md) | Design alley cropping with hedgerow trees between crop rows for fodder, mulch, and erosion control. |
| [aquaponics-system-balancing](skills/aquaponics-system-balancing/SKILL.md) | Balance fish, bacteria, and plants in a small aquaponics system so ammonia stays safe and plants stay fed. |
| [backyard-poultry-layer-care](skills/backyard-poultry-layer-care/SKILL.md) | Keep a small backyard layer flock healthy and laying with sound housing, feed, and egg handling. |
| [banana-bunch-care-harvest-timing](skills/banana-bunch-care-harvest-timing/SKILL.md) | Care for banana bunches from emergence to harvest for fuller fingers and better market grade. |
| [beekeeping-hive-inspection-basics](skills/beekeeping-hive-inspection-basics/SKILL.md) | Inspect a managed beehive calmly and read frames for queen status, brood health, stores, and space. |
| [biochar-production-soil-application](skills/biochar-production-soil-application/SKILL.md) | Produce biochar in a simple kiln and charge it with nutrients before applying to soil. |
| [black-soldier-fly-waste-to-feed](skills/black-soldier-fly-waste-to-feed/SKILL.md) | Rear black soldier fly larvae on organic waste as a protein feed for poultry and fish. |
| [cassava-planting-material-selection](skills/cassava-planting-material-selection/SKILL.md) | Select, treat, and store cassava stem cuttings that establish evenly and carry less disease. |
| [cattle-feed-ration-basics](skills/cattle-feed-ration-basics/SKILL.md) | Balance a basic cattle ration from forage, energy, protein, and minerals for maintenance, growth, or milk. |
| [chili-pepper-nursery-transplanting](skills/chili-pepper-nursery-transplanting/SKILL.md) | Raise sturdy chili seedlings and transplant them with minimal shock for an even, early-bearing stand. |
| [climate-smart-planting-calendar](skills/climate-smart-planting-calendar/SKILL.md) | Build a planting calendar that shifts sowing dates and varieties as seasons change. |
| [community-seed-bank-management](skills/community-seed-bank-management/SKILL.md) | Run a community seed bank that stores, tests, lends, and replenishes local seed varieties fairly. |
| [compost-tea-brewing-application](skills/compost-tea-brewing-application/SKILL.md) | Brew aerated compost tea safely and apply it as a foliar or soil drench without spreading pathogens. |
| [cover-crop-rotation-planning](skills/cover-crop-rotation-planning/SKILL.md) | Plan cover crops and rotations that protect soil, fix nitrogen, and break pest cycles between cash crops. |
| [drip-irrigation-layout-small-plots](skills/drip-irrigation-layout-small-plots/SKILL.md) | Design a low-cost drip layout for a small vegetable plot, from water source to emitter spacing and flushing points. |
| [drought-resilient-crop-selection](skills/drought-resilient-crop-selection/SKILL.md) | Choose crops and varieties that yield acceptably under unreliable rainfall and limited irrigation. |
| [duck-rice-paddy-integration](skills/duck-rice-paddy-integration/SKILL.md) | Integrate ducks into rice paddies for pest and weed control without damaging young rice. |
| [earthquake-safe-grain-storage](skills/earthquake-safe-grain-storage/SKILL.md) | Store household and seed grain so earthquakes, moisture, and pests do not destroy food security. |
| [farm-chemical-safety-handling](skills/farm-chemical-safety-handling/SKILL.md) | Handle, store, mix, and dispose of farm chemicals to protect applicators, families, water, and buyers. |
| [farm-pond-water-quality-testing](skills/farm-pond-water-quality-testing/SKILL.md) | Test farm pond water for fish, irrigation, and livestock use with simple field measurements. |
| [farm-recordkeeping-cost-per-bed](skills/farm-recordkeeping-cost-per-bed/SKILL.md) | Keep simple farm records that reveal true cost and profit per bed, plot, or enterprise. |
| [farm-to-market-transport-planning](skills/farm-to-market-transport-planning/SKILL.md) | Plan produce transport from farm to market to cut damage, cost, and missed selling windows. |
| [fermented-plant-juice-fertilizer-making](skills/fermented-plant-juice-fertilizer-making/SKILL.md) | Make fermented plant juice from vigorous local plants as a supplementary foliar and soil input. |
| [flood-recovery-farm-cleanup](skills/flood-recovery-farm-cleanup/SKILL.md) | Recover a flooded farm safely: sanitation, soil assessment, crop salvage, and replanting decisions. |
| [freshwater-fish-pond-management](skills/freshwater-fish-pond-management/SKILL.md) | Manage a small freshwater fish pond for tilapia or catfish: stocking, feeding, and water quality basics. |
| [goat-herd-health-basics](skills/goat-herd-health-basics/SKILL.md) | Run basic preventive health care for a small goat herd: parasites, hooves, minerals, and kidding readiness. |
| [greenhouse-ventilation-heat-management](skills/greenhouse-ventilation-heat-management/SKILL.md) | Manage greenhouse heat with ventilation, shading, and crop placement to prevent heat stress and disease. |
| [heatwave-livestock-cooling-plan](skills/heatwave-livestock-cooling-plan/SKILL.md) | Protect livestock during heatwaves with shade, water, feeding shifts, and emergency cooling. |
| [household-disaster-go-bag-rural](skills/household-disaster-go-bag-rural/SKILL.md) | Pack a household disaster go-bag and family plan suited to rural flood, storm, or earthquake evacuation. |
| [hydroponic-nutrient-solution-ec-ph-tuning](skills/hydroponic-nutrient-solution-ec-ph-tuning/SKILL.md) | Mix, measure, and adjust hydroponic nutrient solution EC and pH for a specific crop and growth stage. |
| [integrated-pest-management-vegetables](skills/integrated-pest-management-vegetables/SKILL.md) | Build an IPM plan for vegetables that combines scouting, thresholds, cultural controls, and targeted sprays. |
| [leafy-greens-hydroponic-harvest-scheduling](skills/leafy-greens-hydroponic-harvest-scheduling/SKILL.md) | Schedule hydroponic leafy greens in staggered batches for continuous weekly harvests. |
| [mangrove-restoration-community-planting](skills/mangrove-restoration-community-planting/SKILL.md) | Restore mangroves with community planting that matches species to tidal zones and survives beyond planting day. |
| [mushroom-substrate-cultivation](skills/mushroom-substrate-cultivation/SKILL.md) | Grow oyster or similar mushrooms on pasteurized straw or sawdust substrate in bags, from spawn to harvest flushes. |
| [organic-certification-readiness-small-farms](skills/organic-certification-readiness-small-farms/SKILL.md) | Prepare a small farm for organic certification: inputs audit, buffer zones, records, and inspection readiness. |
| [pig-pen-sanitation-waste-handling](skills/pig-pen-sanitation-waste-handling/SKILL.md) | Keep pig pens clean and handle manure to cut disease, flies, and neighbour complaints. |
| [postharvest-vegetable-handling-storage](skills/postharvest-vegetable-handling-storage/SKILL.md) | Handle harvested vegetables to cut postharvest losses through sorting, cooling, packaging, and storage discipline. |
| [rabbitry-breeding-record-management](skills/rabbitry-breeding-record-management/SKILL.md) | Manage rabbit breeding with records for kindling dates, litter performance, and doe replacement decisions. |
| [rainwater-harvesting-farm-ponds](skills/rainwater-harvesting-farm-ponds/SKILL.md) | Size and site a farm pond or tank to capture rainy-season runoff for dry-season irrigation and livestock. |
| [rural-cooperative-marketing-basics](skills/rural-cooperative-marketing-basics/SKILL.md) | Organize small farmers into a marketing group that aggregates produce and negotiates better prices. |
| [salinity-management-coastal-farms](skills/salinity-management-coastal-farms/SKILL.md) | Manage salt-affected coastal soils and irrigation water so crops yield despite brackish conditions. |
| [seed-saving-open-pollinated-crops](skills/seed-saving-open-pollinated-crops/SKILL.md) | Save viable, true-to-type seed from open-pollinated vegetables and grains for next season's planting. |
| [smallholder-rice-paddy-water-scheduling](skills/smallholder-rice-paddy-water-scheduling/SKILL.md) | Schedule alternate wetting and drying in small rice paddies to save water without stressing the crop. |
| [soil-erosion-control-contour-bunds](skills/soil-erosion-control-contour-bunds/SKILL.md) | Build contour bunds, grass strips, and terraces that slow runoff and keep topsoil on sloping fields. |
| [soil-fertility-testing-interpretation](skills/soil-fertility-testing-interpretation/SKILL.md) | Take representative soil samples and turn lab or kit results into a practical fertilizer and lime plan. |
| [solar-irrigation-pump-sizing](skills/solar-irrigation-pump-sizing/SKILL.md) | Size a solar pump, panels, and storage for a small farm's daily irrigation demand. |
| [tomato-trellising-pruning-systems](skills/tomato-trellising-pruning-systems/SKILL.md) | Trellis and prune indeterminate tomatoes for airflow, fruit quality, and efficient harvest. |
| [vermicomposting-worm-bin-management](skills/vermicomposting-worm-bin-management/SKILL.md) | Run a worm bin that turns kitchen and farm scraps into castings without odour, flies, or worm die-offs. |
| [weather-forecast-farm-decision-making](skills/weather-forecast-farm-decision-making/SKILL.md) | Turn weather forecasts into farm decisions on planting, spraying, irrigation, and harvest timing. |
| [wildfire-defensible-space-farmstead](skills/wildfire-defensible-space-farmstead/SKILL.md) | Create defensible space around a farmstead so wildfire or field burning does not take house, barns, and stored feed. |

### Game engines, genres & game system specialties (50)

| Skill | What it does |
|---|---|
| [achievement-trophy-design-systems](skills/achievement-trophy-design-systems/SKILL.md) | Design achievements that teach, challenge, and commemorate without becoming a grind checklist. |
| [auto-battler-synergy-balancing](skills/auto-battler-synergy-balancing/SKILL.md) | Balance auto-battler units, traits, and economies so multiple compositions can win. |
| [battle-royale-zone-shrink-design](skills/battle-royale-zone-shrink-design/SKILL.md) | Design battle royale zone timing and loot distribution that pace matches from drop to final circle. |
| [city-builder-service-coverage-design](skills/city-builder-service-coverage-design/SKILL.md) | Design city-builder service coverage for fire, health, and education that shapes how players lay out districts. |
| [colony-sim-needs-mood-systems](skills/colony-sim-needs-mood-systems/SKILL.md) | Design colony-sim needs and mood systems where colonists feel like people, not production units. |
| [companion-ai-follow-behavior](skills/companion-ai-follow-behavior/SKILL.md) | Design companion AI that follows, helps in combat, and never blocks doors or steals the player's moments. |
| [cooking-game-recipe-scoring](skills/cooking-game-recipe-scoring/SKILL.md) | Design cooking game recipes and scoring around timing, ingredient quality, and customer orders. |
| [crafting-recipe-tech-tree-design](skills/crafting-recipe-tech-tree-design/SKILL.md) | Design crafting recipes and tech trees that pace progression and make resources meaningful. |
| [danmaku-bullet-pattern-choreography](skills/danmaku-bullet-pattern-choreography/SKILL.md) | Choreograph danmaku bullet patterns that look overwhelming but always leave readable escape routes. |
| [dialogue-bark-system-design](skills/dialogue-bark-system-design/SKILL.md) | Design dialogue barks for NPCs and companions with triggers, cooldowns, and variation that avoid repetition. |
| [difficulty-assist-mode-design](skills/difficulty-assist-mode-design/SKILL.md) | Design difficulty and assist options that welcome more players without removing challenge for others. |
| [enemy-ai-state-machine-design](skills/enemy-ai-state-machine-design/SKILL.md) | Design enemy AI state machines for patrol, alert, combat, and retreat that players can read and exploit. |
| [extraction-shooter-loot-risk-design](skills/extraction-shooter-loot-risk-design/SKILL.md) | Design extraction shooter loot, insurance, and raid pacing around risk-versus-reward decisions. |
| [fishing-minigame-mechanics-design](skills/fishing-minigame-mechanics-design/SKILL.md) | Design fishing minigames with casting, hooking, and reeling phases that stay relaxing but skill-based. |
| [fps-weapon-recoil-spread-tuning](skills/fps-weapon-recoil-spread-tuning/SKILL.md) | Tune FPS weapon recoil, spread, and damage falloff so each gun has a range and skill ceiling. |
| [gacha-pity-rate-transparency](skills/gacha-pity-rate-transparency/SKILL.md) | Design gacha rates, pity systems, and disclosure that players can understand and trust. |
| [godot-autoload-singleton-patterns](skills/godot-autoload-singleton-patterns/SKILL.md) | Use Godot autoloads for global state and services without turning them into a tangled god object. |
| [godot-multiplayer-replication-rpc](skills/godot-multiplayer-replication-rpc/SKILL.md) | Build Godot multiplayer with MultiplayerSpawner, synchronizers, and RPCs that resist cheating and lag. |
| [godot-physics-layers-collision](skills/godot-physics-layers-collision/SKILL.md) | Organize Godot physics layers and masks so bodies, areas, and raycasts interact only as intended. |
| [godot-shader-language-effects](skills/godot-shader-language-effects/SKILL.md) | Write Godot shaders for water, outlines, dissolve, and hit-flash effects in 2D and 3D. |
| [godot-ui-theme-styling](skills/godot-ui-theme-styling/SKILL.md) | Style Godot Control UI with themes, styleboxes, and font variations for a consistent interface. |
| [horror-sanity-system-design](skills/horror-sanity-system-design/SKILL.md) | Design horror sanity systems that distort perception without stealing player control unfairly. |
| [isometric-tactics-grid-combat](skills/isometric-tactics-grid-combat/SKILL.md) | Design isometric tactics combat with grid movement, height, facing, and turn order that rewards planning. |
| [metroidvania-ability-gating-map](skills/metroidvania-ability-gating-map/SKILL.md) | Design metroidvania maps where new abilities reopen old areas with shortcuts and secrets. |
| [minecraft-command-block-adventure-maps](skills/minecraft-command-block-adventure-maps/SKILL.md) | Build Minecraft adventure maps with command blocks, scoreboards, and tellraw for guided experiences. |
| [minecraft-redstone-circuit-design](skills/minecraft-redstone-circuit-design/SKILL.md) | Design Minecraft redstone circuits with clocks, logic gates, and piston mechanisms that stay reliable. |
| [minecraft-resource-pack-texturing](skills/minecraft-resource-pack-texturing/SKILL.md) | Create Minecraft resource packs with consistent textures, models, and sounds that load without errors. |
| [minecraft-structure-template-builds](skills/minecraft-structure-template-builds/SKILL.md) | Save and reuse Minecraft builds with structure blocks, templates, and data pack placement. |
| [new-game-plus-design](skills/new-game-plus-design/SKILL.md) | Design new game plus modes that remix encounters and carry progress without trivializing the replay. |
| [parry-dodge-timing-windows](skills/parry-dodge-timing-windows/SKILL.md) | Tune parry and dodge timing windows, i-frames, and input buffering for responsive defensive combat. |
| [roguelite-meta-progression-design](skills/roguelite-meta-progression-design/SKILL.md) | Design roguelite meta-progression that rewards runs without making early attempts feel hopeless. |
| [rts-unit-counter-design](skills/rts-unit-counter-design/SKILL.md) | Design RTS unit counters and economy so armies diversify instead of massing one unit. |
| [seasonal-pass-reward-track-design](skills/seasonal-pass-reward-track-design/SKILL.md) | Design seasonal pass reward tracks with pacing, free tiers, and catch-up that respect player time. |
| [shopkeeping-game-pricing-customers](skills/shopkeeping-game-pricing-customers/SKILL.md) | Design shopkeeping games around pricing, stock, and customer personalities that create daily decisions. |
| [soulslike-stamina-combat-tuning](skills/soulslike-stamina-combat-tuning/SKILL.md) | Tune soulslike stamina, poise, and recovery frames so combat feels deliberate and fair. |
| [speedrunning-route-skip-design](skills/speedrunning-route-skip-design/SKILL.md) | Design levels and movement with speedrunning routes, skips, and time trials in mind. |
| [stealth-light-shadow-visibility](skills/stealth-light-shadow-visibility/SKILL.md) | Design stealth visibility from light, posture, and movement so players can read how hidden they are. |
| [twin-stick-shooter-arena-design](skills/twin-stick-shooter-arena-design/SKILL.md) | Design twin-stick shooter arenas and enemy mixes that keep movement and aiming constantly interesting. |
| [unity-audio-mixer-snapshots](skills/unity-audio-mixer-snapshots/SKILL.md) | Use Unity Audio Mixer groups and snapshots for ducking, menus, and underwater or pause states. |
| [unity-navmesh-agent-tuning](skills/unity-navmesh-agent-tuning/SKILL.md) | Tune Unity NavMeshAgents so NPCs navigate crowds and doorways without jitter or stacking. |
| [unity-object-pooling-patterns](skills/unity-object-pooling-patterns/SKILL.md) | Reuse Unity GameObjects from pools to eliminate Instantiate and Destroy spikes in gameplay. |
| [unity-particle-system-vfx](skills/unity-particle-system-vfx/SKILL.md) | Build readable, performant Unity Particle System effects for hits, spells, and environment ambience. |
| [unity-terrain-sculpting-texturing](skills/unity-terrain-sculpting-texturing/SKILL.md) | Sculpt and texture Unity Terrain with heightmaps, splat layers, and detail scatter that performs well. |
| [unreal-control-rig-animation](skills/unreal-control-rig-animation/SKILL.md) | Animate procedural motion in Unreal with Control Rig for IK, aiming, and secondary motion. |
| [unreal-gameplay-tags-queries](skills/unreal-gameplay-tags-queries/SKILL.md) | Organize Unreal state and abilities with Gameplay Tags and tag queries instead of booleans and enums. |
| [unreal-landscape-foliage-workflow](skills/unreal-landscape-foliage-workflow/SKILL.md) | Sculpt Unreal landscapes and paint foliage with layers, grass types, and performance budgets. |
| [unreal-lumen-nanite-performance](skills/unreal-lumen-nanite-performance/SKILL.md) | Use Unreal Lumen global illumination and Nanite geometry within a realistic performance budget. |
| [unreal-save-game-slot-system](skills/unreal-save-game-slot-system/SKILL.md) | Implement Unreal SaveGame slots with versioning, settings separation, and corruption recovery. |
| [visual-novel-choice-flag-tracking](skills/visual-novel-choice-flag-tracking/SKILL.md) | Track visual novel choices with flags and variables so branches remember what the player did. |
| [wave-function-collapse-tiles](skills/wave-function-collapse-tiles/SKILL.md) | Generate tile maps with wave function collapse using adjacency rules and constraint propagation. |

### Roblox advanced systems & performance specialties (50)

| Skill | What it does |
|---|---|
| [roblox-ability-cooldown-server-clock](skills/roblox-ability-cooldown-server-clock/SKILL.md) | Implement ability cooldowns measured on the server clock so clients cannot reset or shorten them. |
| [roblox-animation-event-marker-sync](skills/roblox-animation-event-marker-sync/SKILL.md) | Sync gameplay events to animation markers so hits, sounds, and effects land on the right frame. |
| [roblox-anti-duplication-transaction-audit](skills/roblox-anti-duplication-transaction-audit/SKILL.md) | Audit item and currency transactions to detect and reverse duplication exploits. |
| [roblox-astar-grid-pathfinding-custom](skills/roblox-astar-grid-pathfinding-custom/SKILL.md) | Implement custom A* grid pathfinding in Luau for cases PathfindingService cannot handle. |
| [roblox-behavior-tree-npc-design](skills/roblox-behavior-tree-npc-design/SKILL.md) | Design NPC behavior trees in Luau with selector, sequence, and decorator nodes. |
| [roblox-boat-buoyancy-water-physics](skills/roblox-boat-buoyancy-water-physics/SKILL.md) | Implement boat buoyancy with sample points, drag, and wave response. |
| [roblox-boss-encounter-phase-scripting](skills/roblox-boss-encounter-phase-scripting/SKILL.md) | Script multi-phase boss encounters with health thresholds, adds, and arena mechanics. |
| [roblox-buff-debuff-dispel-rules](skills/roblox-buff-debuff-dispel-rules/SKILL.md) | Design buff and debuff stacking, refresh, and dispel rules that stay predictable. |
| [roblox-camera-lockon-target-switching](skills/roblox-camera-lockon-target-switching/SKILL.md) | Implement lock-on targeting with target switching, range checks, and camera smoothing. |
| [roblox-client-prediction-reconciliation](skills/roblox-client-prediction-reconciliation/SKILL.md) | Predict movement and actions on the client, then reconcile with server authority. |
| [roblox-crafting-recipe-dependency-graph](skills/roblox-crafting-recipe-dependency-graph/SKILL.md) | Model crafting recipes as a dependency graph to compute costs, unlocks, and cycles. |
| [roblox-cross-server-party-matchmaking](skills/roblox-cross-server-party-matchmaking/SKILL.md) | Matchmake parties across servers using MessagingService and reserved servers. |
| [roblox-cutscene-timeline-skipping](skills/roblox-cutscene-timeline-skipping/SKILL.md) | Build cutscenes on a timeline that supports skipping, multiplayer sync, and clean cleanup. |
| [roblox-datastore-backup-version-recovery](skills/roblox-datastore-backup-version-recovery/SKILL.md) | Keep rolling DataStore backups per player so corruption or bad updates can be rolled back. |
| [roblox-dialogue-tree-conditional-nodes](skills/roblox-dialogue-tree-conditional-nodes/SKILL.md) | Build dialogue trees with conditional nodes, variables, and server-validated choices. |
| [roblox-economy-sink-source-balancing](skills/roblox-economy-sink-source-balancing/SKILL.md) | Balance a Roblox game economy by measuring currency sources and sinks per player hour. |
| [roblox-ecs-entity-component-architecture](skills/roblox-ecs-entity-component-architecture/SKILL.md) | Structure large Luau simulations with entities, components, and systems instead of per-object scripts. |
| [roblox-error-telemetry-crash-reporting](skills/roblox-error-telemetry-crash-reporting/SKILL.md) | Collect Luau errors and telemetry to find live bugs players never report. |
| [roblox-grapple-swing-rope-mechanics](skills/roblox-grapple-swing-rope-mechanics/SKILL.md) | Build grapple and swing mechanics with rope constraints and momentum preservation. |
| [roblox-hitstun-knockback-physics](skills/roblox-hitstun-knockback-physics/SKILL.md) | Tune hitstun, knockback, and launch physics so combat feels weighty and stays server-consistent. |
| [roblox-input-buffer-combo-queue](skills/roblox-input-buffer-combo-queue/SKILL.md) | Buffer player inputs so combos and actions feel responsive without executing early. |
| [roblox-inventory-stack-transaction-logic](skills/roblox-inventory-stack-transaction-logic/SKILL.md) | Implement stackable inventory add, remove, split, and merge operations as atomic server transactions. |
| [roblox-lag-compensation-hit-registration](skills/roblox-lag-compensation-hit-registration/SKILL.md) | Compensate for latency in hit registration while keeping victims' cover meaningful. |
| [roblox-lighting-performance-shadow-budget](skills/roblox-lighting-performance-shadow-budget/SKILL.md) | Balance lighting quality and shadow cost across desktop and mobile devices. |
| [roblox-loot-table-weighted-rolls](skills/roblox-loot-table-weighted-rolls/SKILL.md) | Build weighted loot tables with pity timers and server-side rolls players can trust. |
| [roblox-luau-coroutine-task-library-patterns](skills/roblox-luau-coroutine-task-library-patterns/SKILL.md) | Use Luau task library and coroutines correctly for delays, cancellation, and cleanup. |
| [roblox-luau-table-serialization-safety](skills/roblox-luau-table-serialization-safety/SKILL.md) | Design safe, versioned serialization for nested Luau tables sent to DataStores and remotes. |
| [roblox-luau-unit-testing-mocks](skills/roblox-luau-unit-testing-mocks/SKILL.md) | Unit test Luau game logic with mocks for DataStores, players, and time. |
| [roblox-melee-swing-timing-windows](skills/roblox-melee-swing-timing-windows/SKILL.md) | Design melee swing timing with startup, active, and recovery frames validated on the server. |
| [roblox-memory-store-sorted-map-leaderboard](skills/roblox-memory-store-sorted-map-leaderboard/SKILL.md) | Build live cross-server leaderboards with MemoryStore sorted maps and expiry. |
| [roblox-module-dependency-circular-breaks](skills/roblox-module-dependency-circular-breaks/SKILL.md) | Break circular ModuleScript dependencies with interfaces, events, and lazy loading. |
| [roblox-object-pooling-instance-reuse](skills/roblox-object-pooling-instance-reuse/SKILL.md) | Pool frequently spawned Instances like projectiles and effects to avoid allocation hitches. |
| [roblox-particle-emitter-budgeting-mobile](skills/roblox-particle-emitter-budgeting-mobile/SKILL.md) | Budget particle emitters so effects look rich on desktop and survive on low-end mobile. |
| [roblox-perception-sight-hearing-ai](skills/roblox-perception-sight-hearing-ai/SKILL.md) | Build NPC perception with view cones, line-of-sight checks, and noise events. |
| [roblox-player-data-merge-conflict-resolution](skills/roblox-player-data-merge-conflict-resolution/SKILL.md) | Resolve player data conflicts when sessions overlap across servers or devices. |
| [roblox-procedural-animation-foot-ik](skills/roblox-procedural-animation-foot-ik/SKILL.md) | Add procedural foot IK and body leaning so characters ground naturally on uneven terrain. |
| [roblox-procedural-dungeon-room-graph](skills/roblox-procedural-dungeon-room-graph/SKILL.md) | Generate dungeons from a room graph so layouts are varied but always completable. |
| [roblox-projectile-server-rewind-validation](skills/roblox-projectile-server-rewind-validation/SKILL.md) | Validate projectile hits on the server with position history rewind for fair hit registration. |
| [roblox-quest-state-branching-logic](skills/roblox-quest-state-branching-logic/SKILL.md) | Implement branching quest state with objectives, choices, and server-tracked completion. |
| [roblox-ragdoll-death-physics-tuning](skills/roblox-ragdoll-death-physics-tuning/SKILL.md) | Tune ragdoll death physics with joint limits, collision groups, and respawn cleanup. |
| [roblox-remote-function-timeout-handling](skills/roblox-remote-function-timeout-handling/SKILL.md) | Handle RemoteFunction timeouts and errors so clients never hang waiting on the server. |
| [roblox-reserved-server-instance-lifecycle](skills/roblox-reserved-server-instance-lifecycle/SKILL.md) | Manage reserved server lifecycles: creation, population, shutdown, and cleanup. |
| [roblox-sound-spatialization-mixing-groups](skills/roblox-sound-spatialization-mixing-groups/SKILL.md) | Organize game audio with SoundGroups, 3D falloff, and priority-based voice limits. |
| [roblox-spatial-hash-neighbor-queries](skills/roblox-spatial-hash-neighbor-queries/SKILL.md) | Use spatial hashing for fast neighbor queries among many moving entities. |
| [roblox-state-machine-character-controller](skills/roblox-state-machine-character-controller/SKILL.md) | Build a finite state machine for character movement states with clean transitions and server checks. |
| [roblox-streaming-target-radius-tuning](skills/roblox-streaming-target-radius-tuning/SKILL.md) | Tune StreamingEnabled radius and target positions for large maps without pop-in or hitches. |
| [roblox-task-scheduler-frame-budgeting](skills/roblox-task-scheduler-frame-budgeting/SKILL.md) | Budget per-frame work in Luau so heavy systems spread across frames instead of spiking. |
| [roblox-teleport-data-handoff-validation](skills/roblox-teleport-data-handoff-validation/SKILL.md) | Validate teleport data on arrival so players cannot forge mode, rewards, or party state. |
| [roblox-vehicle-chassis-suspension-tuning](skills/roblox-vehicle-chassis-suspension-tuning/SKILL.md) | Tune vehicle chassis, suspension, and steering for stable driving in Roblox physics. |
| [roblox-wallrun-climb-movement-states](skills/roblox-wallrun-climb-movement-states/SKILL.md) | Implement wall-running and climbing as movement states with stamina and surface rules. |

### Marketplace, SEO, ads & marketing growth specialties (50)

| Skill | What it does |
|---|---|
| [ad-fatigue-detection-refresh](skills/ad-fatigue-detection-refresh/SKILL.md) | Detect creative fatigue in paid social before costs spike, using frequency, CTR decay, and comment sentiment as early signals. |
| [cart-abandonment-reason-research](skills/cart-abandonment-reason-research/SKILL.md) | Research why shoppers abandon carts using exit surveys, session patterns, and checkout data before assuming discounts are the fix. |
| [creator-whitelisting-ads-setup](skills/creator-whitelisting-ads-setup/SKILL.md) | Set up creator whitelisting so ads run from the creator's handle with proper permissions, disclosure, and performance access. |
| [ecommerce-cohort-ltv-analysis](skills/ecommerce-cohort-ltv-analysis/SKILL.md) | Analyse ecommerce customer cohorts by acquisition month and channel to see which buyers return and what lifetime value really is. |
| [email-deliverability-reputation-repair](skills/email-deliverability-reputation-repair/SKILL.md) | Repair email sender reputation after spam complaints or bounces by cleaning lists, fixing authentication, and ramping volume gradually. |
| [email-post-purchase-cross-sell](skills/email-post-purchase-cross-sell/SKILL.md) | Build post-purchase emails that help buyers succeed with what they bought and suggest genuinely compatible next items. |
| [email-winback-sequence-design](skills/email-winback-sequence-design/SKILL.md) | Design an email winback sequence for lapsed customers that earns a second chance with relevance before resorting to discounts. |
| [google-ads-negative-keyword-mining](skills/google-ads-negative-keyword-mining/SKILL.md) | Mine Google Ads search terms systematically to add negative keywords that stop irrelevant spend without blocking buyers. |
| [google-ads-performance-max-asset-groups](skills/google-ads-performance-max-asset-groups/SKILL.md) | Build Google Performance Max asset groups around product themes with audience signals and assets that match each landing page. |
| [influencer-seeding-no-strings](skills/influencer-seeding-no-strings/SKILL.md) | Seed products to creators with no posting obligation, tracking genuine interest and converting warm creators into disclosed partnerships. |
| [lead-gen-form-friction-tuning](skills/lead-gen-form-friction-tuning/SKILL.md) | Tune lead-generation forms so qualification improves without killing completion, using field order and intent-matched questions. |
| [lead-magnet-to-tripwire-funnel](skills/lead-magnet-to-tripwire-funnel/SKILL.md) | Connect a free lead magnet to a low-priced tripwire offer so new subscribers become buyers through genuine value, not pressure. |
| [loyalty-points-liability-modeling](skills/loyalty-points-liability-modeling/SKILL.md) | Model loyalty points as a financial liability so earn rates, expiry, and redemption rewards stay generous but sustainable. |
| [marketing-mix-budget-allocation-small](skills/marketing-mix-budget-allocation-small/SKILL.md) | Allocate a small marketing budget across channels using marginal returns and test budgets instead of copying big-brand media mixes. |
| [marketplace-affiliate-commission-design](skills/marketplace-affiliate-commission-design/SKILL.md) | Design marketplace affiliate commissions that attract genuine promoters while protecting margin and disclosure standards. |
| [marketplace-bundle-pricing-architecture](skills/marketplace-bundle-pricing-architecture/SKILL.md) | Design marketplace bundles that raise basket size with clear per-item value instead of confusing variant tricks. |
| [marketplace-chat-response-sla-system](skills/marketplace-chat-response-sla-system/SKILL.md) | Build a marketplace chat response system with templates and escalation rules that lifts response rate without robotic, misleading replies. |
| [marketplace-dead-stock-clearance-honest](skills/marketplace-dead-stock-clearance-honest/SKILL.md) | Clear dead marketplace stock with honest clearance positioning, staged markdowns, and bundle routes that recover cash. |
| [marketplace-live-flash-deal-runbook](skills/marketplace-live-flash-deal-runbook/SKILL.md) | Run a timed marketplace live-selling flash deal with stock, pricing, and host cues prepared so the drop sells without overselling. |
| [marketplace-new-seller-30day-ramp](skills/marketplace-new-seller-30day-ramp/SKILL.md) | Plan a new marketplace seller's first 30 days around listing quality, first reviews earned honestly, and fulfilment reliability. |
| [marketplace-penalty-points-recovery-plan](skills/marketplace-penalty-points-recovery-plan/SKILL.md) | Recover from marketplace penalty points by fixing root causes in fulfilment, listings, and chat before the next review cycle. |
| [marketplace-preorder-promise-management](skills/marketplace-preorder-promise-management/SKILL.md) | Manage marketplace preorders with honest ship dates, capacity caps, and buyer updates that prevent cancellations and penalties. |
| [marketplace-search-ads-budget-pacing](skills/marketplace-search-ads-budget-pacing/SKILL.md) | Pace marketplace keyword ads through the day and month so budget lasts for peak buying hours instead of burning out early. |
| [marketplace-voucher-margin-guardrails](skills/marketplace-voucher-margin-guardrails/SKILL.md) | Set voucher and discount caps on marketplaces so promotions grow orders without quietly erasing product margin. |
| [meta-ads-advantage-plus-structure](skills/meta-ads-advantage-plus-structure/SKILL.md) | Structure Meta Advantage+ sales campaigns with clean product sets, creative variety, and budget rules that keep learning stable. |
| [offline-conversion-import-hygiene](skills/offline-conversion-import-hygiene/SKILL.md) | Import offline conversions from CRM or point-of-sale into ad platforms cleanly so bidding optimises toward real revenue. |
| [paid-search-landing-page-message-match](skills/paid-search-landing-page-message-match/SKILL.md) | Align paid-search ads and landing pages so the headline, offer, and proof a click promised are the first things a visitor sees. |
| [pricing-page-anchoring-experiments](skills/pricing-page-anchoring-experiments/SKILL.md) | Test pricing-page plan presentation and anchoring so visitors understand tiers and choose fitting plans without deceptive decoys. |
| [product-feed-title-optimization](skills/product-feed-title-optimization/SKILL.md) | Optimise product feed titles for shopping ads and marketplaces with structured attributes buyers actually search for. |
| [push-notification-frequency-capping](skills/push-notification-frequency-capping/SKILL.md) | Cap and schedule web or app push notifications by user value so alerts stay welcome instead of triggering opt-outs. |
| [referral-program-fraud-controls](skills/referral-program-fraud-controls/SKILL.md) | Run a customer referral programme with fraud controls that reward genuine recommendations without paying for self-referrals and fake accounts. |
| [retargeting-audience-window-design](skills/retargeting-audience-window-design/SKILL.md) | Design retargeting audience windows by intent depth so visitors see relevant reminders without being stalked for months. |
| [review-solicitation-compliant-system](skills/review-solicitation-compliant-system/SKILL.md) | Ask for customer reviews compliantly with neutral timing and wording that earns honest ratings without gating or incentives for positivity. |
| [seo-cannibalization-diagnosis](skills/seo-cannibalization-diagnosis/SKILL.md) | Diagnose keyword cannibalization where multiple pages compete for one query and consolidate signals without losing traffic. |
| [seo-content-pruning-decision](skills/seo-content-pruning-decision/SKILL.md) | Decide which underperforming content to improve, merge, or remove using traffic, revenue, and topical value instead of gut feeling. |
| [seo-ecommerce-faceted-navigation](skills/seo-ecommerce-faceted-navigation/SKILL.md) | Decide which ecommerce filter combinations deserve indexable landing pages and which should stay crawl-controlled parameters. |
| [seo-image-search-optimization](skills/seo-image-search-optimization/SKILL.md) | Optimise product and editorial images for image search with descriptive filenames, alt text, and surrounding context that matches the picture. |
| [seo-log-file-crawl-waste-audit](skills/seo-log-file-crawl-waste-audit/SKILL.md) | Audit server logs to find crawl waste on parameter, faceted, and dead URLs so search engines spend budget on pages that matter. |
| [seo-multilingual-hreflang-audit](skills/seo-multilingual-hreflang-audit/SKILL.md) | Audit hreflang tags across language and region versions so search engines serve the right locale without duplicate-content confusion. |
| [seo-programmatic-page-quality-gate](skills/seo-programmatic-page-quality-gate/SKILL.md) | Set quality gates for programmatic SEO pages so location or comparison pages launch only where they offer unique, accurate value. |
| [seo-redirect-chain-cleanup](skills/seo-redirect-chain-cleanup/SKILL.md) | Clean up redirect chains and loops from site migrations so link equity and users reach final URLs in one hop. |
| [seo-schema-markup-validation](skills/seo-schema-markup-validation/SKILL.md) | Add and validate structured data for products, FAQs, and local business pages so rich results reflect what is visibly on the page. |
| [seo-search-console-query-mining](skills/seo-search-console-query-mining/SKILL.md) | Mine Search Console queries for content and product opportunities hidden in impressions you already earn but do not yet win. |
| [sms-whatsapp-marketing-consent-flow](skills/sms-whatsapp-marketing-consent-flow/SKILL.md) | Set up SMS and WhatsApp marketing with explicit opt-in, clear frequency promises, and easy opt-out that keeps numbers unblocked. |
| [subscription-churn-save-offers](skills/subscription-churn-save-offers/SKILL.md) | Design subscription cancellation save flows that offer genuine alternatives like pause or plan change without dark patterns. |
| [tiktok-ads-creative-hook-testing](skills/tiktok-ads-creative-hook-testing/SKILL.md) | Test TikTok ad hooks systematically with native short videos so winning openings are found from data, not opinions. |
| [ugc-licensing-for-ads-workflow](skills/ugc-licensing-for-ads-workflow/SKILL.md) | License customer and creator content for ad use with written permission, usage scope, and expiry tracked before campaigns launch. |
| [utm-taxonomy-governance](skills/utm-taxonomy-governance/SKILL.md) | Govern UTM parameters with a naming taxonomy and builder template so campaign reporting stays comparable across channels and teams. |
| [webinar-funnel-show-up-rate](skills/webinar-funnel-show-up-rate/SKILL.md) | Raise webinar registration-to-attendance rates with reminders, calendar holds, and a session structure that rewards showing up live. |
| [youtube-title-curiosity-gap-audit](skills/youtube-title-curiosity-gap-audit/SKILL.md) | Audit YouTube titles for an honest curiosity gap that matches the video payoff without clickbait mismatch. |

### YouTube, livestream, art & craft specialties (50)

| Skill | What it does |
|---|---|
| [acrylic-pour-cell-control](skills/acrylic-pour-cell-control/SKILL.md) | Control cells, lacing, and muddiness in acrylic pour painting through paint density, silicone, and tilt technique. |
| [alcohol-marker-blending-technique](skills/alcohol-marker-blending-technique/SKILL.md) | Blend alcohol markers smoothly with layering order, paper choice, and controlled bleed. |
| [bead-weaving-loom-bracelets](skills/bead-weaving-loom-bracelets/SKILL.md) | Plan and weave loom bead bracelets with graphed patterns, even tension, and secure warp finishing. |
| [botanical-illustration-observation](skills/botanical-illustration-observation/SKILL.md) | Illustrate plants accurately from life with measured proportions, vein structure, and colour notes. |
| [ceramic-glaze-test-tiles](skills/ceramic-glaze-test-tiles/SKILL.md) | Run systematic glaze test tiles so colour, melt, and fit are known before glazing finished pottery. |
| [charcoal-portrait-value-study](skills/charcoal-portrait-value-study/SKILL.md) | Build a charcoal portrait from a five-value scale before chasing likeness or detail. |
| [checkout-one-click-wallet-adoption](skills/checkout-one-click-wallet-adoption/SKILL.md) | Increase checkout completion by offering trusted one-click wallets and measuring adoption without forcing account creation. |
| [colored-pencil-burnishing-portraits](skills/colored-pencil-burnishing-portraits/SKILL.md) | Layer and burnish coloured pencil portraits for smooth skin tones without waxy bloom or muddy shadows. |
| [cyanotype-sun-printing](skills/cyanotype-sun-printing/SKILL.md) | Make cyanotype blueprints with iron-salt chemistry, UV exposure tests, and thorough washing. |
| [fused-glass-kiln-schedules](skills/fused-glass-kiln-schedules/SKILL.md) | Plan fused glass kiln schedules with controlled ramp, soak, and annealing for crack-free pieces. |
| [gesture-drawing-timed-poses](skills/gesture-drawing-timed-poses/SKILL.md) | Use timed gesture drawing to capture pose energy, weight, and rhythm before anatomy detail. |
| [gouache-flat-color-illustration](skills/gouache-flat-color-illustration/SKILL.md) | Paint opaque, matte gouache illustrations with flat shapes, controlled rewetting, and clean edges. |
| [hand-built-pottery-coil-pinch](skills/hand-built-pottery-coil-pinch/SKILL.md) | Hand-build sturdy pottery with pinch and coil methods, even walls, and safe drying before firing. |
| [ink-wash-landscape-layering](skills/ink-wash-landscape-layering/SKILL.md) | Create layered ink-wash landscapes using graded dilutions, reserved whites, and timed wet-into-wet edges. |
| [leather-saddle-stitching-seam](skills/leather-saddle-stitching-seam/SKILL.md) | Sew strong leather seams by hand with saddle stitch, pricking irons, and waxed thread. |
| [leather-tooling-carving-basics](skills/leather-tooling-carving-basics/SKILL.md) | Carve and tool vegetable-tanned leather with cased moisture, swivel knife control, and bevelled depth. |
| [livestream-backup-encoder-failover](skills/livestream-backup-encoder-failover/SKILL.md) | Set up a backup encoder path so a hardware or software failure does not end the stream. |
| [livestream-bonded-cellular-uplink-testing](skills/livestream-bonded-cellular-uplink-testing/SKILL.md) | Test bonded cellular uplinks before a mobile livestream so bitrate choices match real coverage. |
| [livestream-call-in-screening-workflow](skills/livestream-call-in-screening-workflow/SKILL.md) | Screen live call-ins so viewer voices add energy without derailing or endangering the show. |
| [livestream-multistream-chat-unification](skills/livestream-multistream-chat-unification/SKILL.md) | Unify chat from multiple platforms so the host can follow one conversation while streaming everywhere. |
| [livestream-remote-guest-return-feed](skills/livestream-remote-guest-return-feed/SKILL.md) | Give remote livestream guests a clean return feed and talkback so they can perform naturally. |
| [mosaic-tile-grouting-design](skills/mosaic-tile-grouting-design/SKILL.md) | Design and grout mosaic panels with planned andamento, consistent gaps, and colour-fast materials. |
| [oil-painting-fat-over-lean](skills/oil-painting-fat-over-lean/SKILL.md) | Layer oil paintings fat over lean so each layer dries soundly without cracking, sinking, or wrinkling. |
| [paper-marbling-ebru-technique](skills/paper-marbling-ebru-technique/SKILL.md) | Float pigments on a marbling bath to create ebru-style patterned papers for covers and cards. |
| [perspective-drawing-vanishing-points](skills/perspective-drawing-vanishing-points/SKILL.md) | Construct believable rooms, streets, and objects with one- and two-point perspective and consistent eye level. |
| [plein-air-sketching-kit](skills/plein-air-sketching-kit/SKILL.md) | Assemble a light plein air kit and run a 60-minute outdoor painting session that finishes before the light changes. |
| [pyrography-wood-burning-shading](skills/pyrography-wood-burning-shading/SKILL.md) | Shade pyrography designs with temperature control, tip choice, and grain-aware strokes on prepared wood. |
| [resin-jewelry-bubble-removal](skills/resin-jewelry-bubble-removal/SKILL.md) | Cast clear resin jewellery with minimal bubbles, correct ratios, and skin-safe curing. |
| [scratchboard-art-technique](skills/scratchboard-art-technique/SKILL.md) | Create high-contrast scratchboard art by incising white lines into a black inked surface with controlled tools. |
| [screen-printing-home-setup](skills/screen-printing-home-setup/SKILL.md) | Set up home screen printing with photo emulsion, registration, and water-based inks for fabric or paper. |
| [silversmithing-soldering-basics](skills/silversmithing-soldering-basics/SKILL.md) | Solder sterling silver jewellery with correct flux, solder grades, and pickle safety for clean joins. |
| [soft-pastel-portrait-blending](skills/soft-pastel-portrait-blending/SKILL.md) | Blend soft pastel portraits with layered strokes, limited finger blending, and dust-safe studio habits. |
| [stained-glass-copper-foil](skills/stained-glass-copper-foil/SKILL.md) | Build copper-foil stained glass panels with accurate cutting, even foil, and clean solder lines. |
| [urban-sketching-street-scenes](skills/urban-sketching-street-scenes/SKILL.md) | Sketch busy street scenes on location with fast framing, moving people, and limited palettes. |
| [wire-wrapped-pendant-making](skills/wire-wrapped-pendant-making/SKILL.md) | Wrap stones into secure pendants with measured wire gauges, tidy bails, and no sharp ends. |
| [youtube-cards-click-timing-strategy](skills/youtube-cards-click-timing-strategy/SKILL.md) | Time YouTube info cards to moments of peak curiosity so they help viewers instead of interrupting them. |
| [youtube-description-first-200-characters](skills/youtube-description-first-200-characters/SKILL.md) | Write the opening of a YouTube description so search snippets and the collapsed view sell the video accurately. |
| [youtube-dubbing-voice-casting-brief](skills/youtube-dubbing-voice-casting-brief/SKILL.md) | Write a casting and direction brief for dubbing voices that match the original performance energy. |
| [youtube-end-screen-element-timing](skills/youtube-end-screen-element-timing/SKILL.md) | Place end screen elements so they appear when the viewer is satisfied, not while the payoff is still landing. |
| [youtube-homepage-browse-packaging](skills/youtube-homepage-browse-packaging/SKILL.md) | Package videos for the home feed, where viewers choose on curiosity rather than a typed query. |
| [youtube-intro-30-second-promise-delivery](skills/youtube-intro-30-second-promise-delivery/SKILL.md) | Structure the first 30 seconds to confirm the click, preview the payoff, and start delivering immediately. |
| [youtube-live-poll-question-design](skills/youtube-live-poll-question-design/SKILL.md) | Design live poll questions that produce useful audience insight and on-air discussion. |
| [youtube-live-vertical-format-planning](skills/youtube-live-vertical-format-planning/SKILL.md) | Plan a vertical livestream that reads well on phones without alienating desktop viewers. |
| [youtube-localized-thumbnail-text](skills/youtube-localized-thumbnail-text/SKILL.md) | Adapt thumbnail text for other languages without losing punch or readability. |
| [youtube-midroll-ad-break-placement](skills/youtube-midroll-ad-break-placement/SKILL.md) | Place mid-roll ad breaks at natural act breaks so monetization does not cost retention. |
| [youtube-multilingual-audio-track-planning](skills/youtube-multilingual-audio-track-planning/SKILL.md) | Plan multi-language audio tracks so a proven video can reach new language audiences without a reshoot. |
| [youtube-pinned-comment-discussion-design](skills/youtube-pinned-comment-discussion-design/SKILL.md) | Design a pinned comment that starts a genuine, on-topic discussion viewers want to join. |
| [youtube-search-intent-keyword-mapping](skills/youtube-search-intent-keyword-mapping/SKILL.md) | Map viewer search intent to video topics so each upload targets one clear query type. |
| [youtube-sponsor-read-retention-bridge](skills/youtube-sponsor-read-retention-bridge/SKILL.md) | Write sponsor segments that viewers watch through instead of skipping, without misleading them. |
| [youtube-suggested-video-cluster-planning](skills/youtube-suggested-video-cluster-planning/SKILL.md) | Plan a cluster of related videos that recommend each other through suggested traffic. |

### Crafts, livestream & long-form video specialties (50)

| Skill | What it does |
|---|---|
| [applique-fabric-layering](skills/applique-fabric-layering/SKILL.md) | Layer applique shapes onto fabric with turned edges, fusible web, or raw-edge stitching that survives washing. |
| [basket-weaving-rattan-reed](skills/basket-weaving-rattan-reed/SKILL.md) | Weave baskets from rattan reed with soaked stakes, even tension, and a secure rim. |
| [beeswax-food-wrap-making](skills/beeswax-food-wrap-making/SKILL.md) | Make reusable beeswax food wraps with even wax coating, resin tack, and honest care limits. |
| [block-printing-fabric-repeat](skills/block-printing-fabric-repeat/SKILL.md) | Carve linoleum blocks and print repeating fabric patterns with registration guides and fabric ink. |
| [cold-process-soap-safety](skills/cold-process-soap-safety/SKILL.md) | Make cold-process soap with lye safety, accurate formulation, and full cure before use or sale. |
| [craft-fair-booth-display](skills/craft-fair-booth-display/SKILL.md) | Design a craft fair booth that shows prices clearly, survives weather, and lets shoppers browse without pressure. |
| [drop-spindle-yarn-spinning](skills/drop-spindle-yarn-spinning/SKILL.md) | Spin consistent yarn on a drop spindle with drafted fibre, controlled twist, and balanced plying. |
| [eco-printing-leaf-contact](skills/eco-printing-leaf-contact/SKILL.md) | Eco-print leaves onto fabric or paper with mordants, tight bundling, and steam for contact prints. |
| [frame-loom-tapestry-weaving](skills/frame-loom-tapestry-weaving/SKILL.md) | Weave tapestry wall hangings on a frame loom with even warp tension and clean colour joins. |
| [friendship-bracelet-knot-patterns](skills/friendship-bracelet-knot-patterns/SKILL.md) | Design knotted friendship bracelets with forward and backward knots, graphed patterns, and tidy closures. |
| [handmade-listing-photography-honest](skills/handmade-listing-photography-honest/SKILL.md) | Photograph handmade listings accurately with true colour, scale references, and flaw disclosure. |
| [handmade-pricing-honest-costing](skills/handmade-pricing-honest-costing/SKILL.md) | Price handmade goods from materials, time, fees, and overhead without underpaying yourself or misleading buyers. |
| [knitting-fair-isle-colorwork](skills/knitting-fair-isle-colorwork/SKILL.md) | Knit Fair Isle stranded colourwork with managed floats, consistent tension, and steek-free planning. |
| [livestream-brb-screen-information-design](skills/livestream-brb-screen-information-design/SKILL.md) | Design a be-right-back screen that holds viewers during breaks instead of losing them. |
| [livestream-charity-fundraiser-compliance-checklist](skills/livestream-charity-fundraiser-compliance-checklist/SKILL.md) | Run a charity fundraiser livestream with donation handling that is transparent and rule-compliant. |
| [livestream-countdown-scene-audio-bed](skills/livestream-countdown-scene-audio-bed/SKILL.md) | Build a countdown scene whose audio bed sets tone without triggering copyright claims. |
| [livestream-product-launch-demo-runbook](skills/livestream-product-launch-demo-runbook/SKILL.md) | Run a product launch livestream demo from a rehearsed runbook with failure fallbacks. |
| [livestream-q-and-a-queue-triage](skills/livestream-q-and-a-queue-triage/SKILL.md) | Triage live Q&A questions so the best ones get answered and repeat askers do not dominate. |
| [livestream-replay-chapter-marking-live](skills/livestream-replay-chapter-marking-live/SKILL.md) | Mark chapters during a livestream so the replay is navigable the moment the show ends. |
| [livestream-screen-share-privacy-sweep](skills/livestream-screen-share-privacy-sweep/SKILL.md) | Sweep your screen and notifications before sharing so private information never reaches the stream. |
| [livestream-tech-check-run-of-show](skills/livestream-tech-check-run-of-show/SKILL.md) | Run a pre-stream tech check against a written run-of-show so problems surface before viewers arrive. |
| [livestream-vod-trim-and-republish](skills/livestream-vod-trim-and-republish/SKILL.md) | Turn a raw livestream replay into a clean, discoverable VOD without reshooting anything. |
| [longform-video-act-structure-pacing](skills/longform-video-act-structure-pacing/SKILL.md) | Pace a long-form video in acts so energy rises and falls deliberately instead of flattening. |
| [longform-video-archival-footage-rights-log](skills/longform-video-archival-footage-rights-log/SKILL.md) | Log rights for archival and third-party footage so long-form videos stay monetizable and defensible. |
| [longform-video-case-study-narrative-arc](skills/longform-video-case-study-narrative-arc/SKILL.md) | Structure a case-study video as a story with stakes, setbacks, and verifiable results. |
| [longform-video-cold-open-scene](skills/longform-video-cold-open-scene/SKILL.md) | Open a long-form video with a cold scene that dramatizes the problem before any explanation. |
| [longform-video-data-chart-reveal-sequence](skills/longform-video-data-chart-reveal-sequence/SKILL.md) | Reveal data charts step by step so viewers grasp the story before the full complexity lands. |
| [longform-video-finale-callback-payoff](skills/longform-video-finale-callback-payoff/SKILL.md) | Design finale callbacks that reward long-time viewers by paying off early details. |
| [longform-video-objection-segment-placement](skills/longform-video-objection-segment-placement/SKILL.md) | Place objection-handling segments where skeptical viewers actually raise them, not at the end. |
| [longform-video-on-screen-source-citations](skills/longform-video-on-screen-source-citations/SKILL.md) | Cite sources on screen in long-form videos so claims are checkable without breaking flow. |
| [longform-video-open-loop-tracking](skills/longform-video-open-loop-tracking/SKILL.md) | Track open loops in a script so every question raised is answered at the right time. |
| [longform-video-pattern-interrupt-placement](skills/longform-video-pattern-interrupt-placement/SKILL.md) | Place pattern interrupts to reset attention before retention decays, without turning the video frantic. |
| [longform-video-payoff-ladder-design](skills/longform-video-payoff-ladder-design/SKILL.md) | Design a ladder of escalating payoffs so a long video rewards viewers at every stage. |
| [longform-video-screen-recording-zoom-pan](skills/longform-video-screen-recording-zoom-pan/SKILL.md) | Direct screen recordings with zooms and pans so viewers can follow software actions on any screen. |
| [longform-video-series-recap-bridge](skills/longform-video-series-recap-bridge/SKILL.md) | Write recap bridges that onboard new viewers to a series without boring returning fans. |
| [longform-video-teleprompter-eyeline](skills/longform-video-teleprompter-eyeline/SKILL.md) | Use a teleprompter without looking like you are reading, by managing eyeline, pace, and script style. |
| [longform-video-tutorial-error-recovery-segment](skills/longform-video-tutorial-error-recovery-segment/SKILL.md) | Build error-recovery segments into tutorials so viewers who hit problems stay instead of quitting. |
| [longform-video-two-camera-interview-cutting](skills/longform-video-two-camera-interview-cutting/SKILL.md) | Cut a two-camera interview so coverage hides edits and reactions carry the story. |
| [longform-video-voiceover-punch-in-recording](skills/longform-video-voiceover-punch-in-recording/SKILL.md) | Record voiceover punch-ins that match the original take so fixes are invisible. |
| [natural-dye-plant-fibers](skills/natural-dye-plant-fibers/SKILL.md) | Dye wool and cotton with plant materials using mordants, test skeins, and lightfastness checks. |
| [needle-felting-sculpture](skills/needle-felting-sculpture/SKILL.md) | Sculpt wool figures by needle felting with barbed needles, core wool, and firm, even compaction. |
| [quilting-patchwork-precision-seams](skills/quilting-patchwork-precision-seams/SKILL.md) | Sew patchwork quilts with accurate quarter-inch seams, pressed allowances, and squared blocks. |
| [sashiko-visible-mending](skills/sashiko-visible-mending/SKILL.md) | Repair garments visibly with sashiko running stitch, reinforcing weak cloth while creating pattern. |
| [tie-dye-color-fastness](skills/tie-dye-color-fastness/SKILL.md) | Tie-dye cotton garments with soda ash preparation and fibre-reactive dyes for wash-fast colour. |
| [tunisian-crochet-texture](skills/tunisian-crochet-texture/SKILL.md) | Crochet Tunisian fabric with forward and return passes for woven-look texture without curling edges. |
| [wet-felting-soap-water](skills/wet-felting-soap-water/SKILL.md) | Wet-felt wool into fabric, vessels, or scarves using soap, water, agitation, and controlled shrinkage. |
| [woodcarving-whittling-grain](skills/woodcarving-whittling-grain/SKILL.md) | Whittle small wooden objects reading grain direction, with sharp knives and safe cutting grips. |
| [youtube-analytics-impression-source-segmentation](skills/youtube-analytics-impression-source-segmentation/SKILL.md) | Segment YouTube analytics by impression source before deciding what to fix. |
| [youtube-comment-topic-mining](skills/youtube-comment-topic-mining/SKILL.md) | Mine your own comments for video topics, objections, and language viewers actually use. |
| [youtube-returning-vs-new-viewer-packaging](skills/youtube-returning-vs-new-viewer-packaging/SKILL.md) | Package and open videos differently for returning subscribers versus new viewers, without splitting the video. |

### Android, Flutter, React Native & desktop app specialties (50)

| Skill | What it does |
|---|---|
| [android-accessibility-talkback-testing](skills/android-accessibility-talkback-testing/SKILL.md) | Test Android screens with TalkBack, switch access, and large fonts so every flow works without sight or precise touch. |
| [android-app-links-deep-linking](skills/android-app-links-deep-linking/SKILL.md) | Verify Android App Links so HTTPS URLs open the right app screen, with a web fallback when the app is absent. |
| [android-biometric-auth-prompt](skills/android-biometric-auth-prompt/SKILL.md) | Gate sensitive Android actions with BiometricPrompt, strong authenticators, and a safe PIN or password fallback. |
| [android-bluetooth-le-scanning](skills/android-bluetooth-le-scanning/SKILL.md) | Scan, connect, and exchange data with Bluetooth Low Energy peripherals on Android with correct permissions per API level. |
| [android-camera2-capture-pipeline](skills/android-camera2-capture-pipeline/SKILL.md) | Build an Android Camera2 capture flow with preview, still capture, orientation handling, and permission recovery. |
| [android-foreground-service-media](skills/android-foreground-service-media/SKILL.md) | Run Android foreground services for media playback, recording, and transfers with correct types and user-visible notifications. |
| [android-gradle-build-variants-flavors](skills/android-gradle-build-variants-flavors/SKILL.md) | Configure Android Gradle product flavors and build types for free/paid, staging/production, and white-label variants. |
| [android-instrumented-ui-testing-espresso](skills/android-instrumented-ui-testing-espresso/SKILL.md) | Write Android instrumented UI tests with Espresso, idling resources, and hermetic test data. |
| [android-navigation-component-graphs](skills/android-navigation-component-graphs/SKILL.md) | Structure Android screen flow with the Navigation Component, safe arguments, nested graphs, and deep links. |
| [android-notification-channels-actions](skills/android-notification-channels-actions/SKILL.md) | Build Android notifications with channels, actions, reply input, and permission handling that respect user control. |
| [android-play-store-release-track](skills/android-play-store-release-track/SKILL.md) | Ship Android releases through Play Console tracks with staged rollout, pre-launch reports, and halt criteria. |
| [android-proguard-r8-shrink-rules](skills/android-proguard-r8-shrink-rules/SKILL.md) | Shrink and obfuscate Android release builds with R8 while keeping reflection, serialization, and JNI entry points intact. |
| [android-room-database-migrations](skills/android-room-database-migrations/SKILL.md) | Evolve an Android Room database schema safely with explicit migrations, schema export, and migration tests. |
| [android-widget-glance-home-screen](skills/android-widget-glance-home-screen/SKILL.md) | Build Android home-screen widgets with Jetpack Glance, responsive sizes, and efficient update strategies. |
| [android-workmanager-background-sync](skills/android-workmanager-background-sync/SKILL.md) | Schedule reliable deferrable Android background work with WorkManager constraints, backoff, and unique work policies. |
| [compose-lazy-list-state-restoration](skills/compose-lazy-list-state-restoration/SKILL.md) | Preserve Jetpack Compose lazy list scroll position and item state across navigation, rotation, and process death. |
| [compose-material3-theming-dynamic-color](skills/compose-material3-theming-dynamic-color/SKILL.md) | Theme a Jetpack Compose app with Material 3 colour schemes, dynamic colour, typography, and dark-mode support. |
| [compose-navigation-type-safe-routes](skills/compose-navigation-type-safe-routes/SKILL.md) | Define type-safe Jetpack Compose navigation routes with serializable destinations and validated arguments. |
| [desktop-global-shortcuts-hotkeys](skills/desktop-global-shortcuts-hotkeys/SKILL.md) | Register desktop global shortcuts that work system-wide without stealing keys other apps and users depend on. |
| [desktop-system-tray-menus](skills/desktop-system-tray-menus/SKILL.md) | Add system tray or menu-bar presence to desktop apps with status icons, context menus, and background behaviour users control. |
| [discord-bot-slash-commands](skills/discord-bot-slash-commands/SKILL.md) | Build a Discord bot with slash commands, permissions checks, and interaction responses within Discord's developer terms. |
| [electron-auto-update-code-signing](skills/electron-auto-update-code-signing/SKILL.md) | Ship Electron desktop apps with code signing, notarization, and auto-updates users can trust. |
| [flutter-accessibility-semantics-audit](skills/flutter-accessibility-semantics-audit/SKILL.md) | Audit Flutter screens for semantics labels, focus order, contrast, and tap targets with TalkBack and VoiceOver. |
| [flutter-animations-implicit-explicit](skills/flutter-animations-implicit-explicit/SKILL.md) | Choose between Flutter implicit and explicit animations, with controllers, curves, and reduced-motion support. |
| [flutter-app-size-optimization](skills/flutter-app-size-optimization/SKILL.md) | Measure and reduce Flutter app download size with deferred components, asset hygiene, and build analysis. |
| [flutter-custom-painter-canvas](skills/flutter-custom-painter-canvas/SKILL.md) | Draw charts, gauges, and custom visuals in Flutter with CustomPainter, efficient repaint logic, and accessibility semantics. |
| [flutter-flavor-environment-config](skills/flutter-flavor-environment-config/SKILL.md) | Configure Flutter flavors for development, staging, and production with separate endpoints, icons, and app identities. |
| [flutter-golden-tests-visual-regression](skills/flutter-golden-tests-visual-regression/SKILL.md) | Catch Flutter UI regressions with golden tests across themes, sizes, and text scales. |
| [flutter-offline-first-drift-cache](skills/flutter-offline-first-drift-cache/SKILL.md) | Build offline-first Flutter data with Drift SQLite storage, sync queues, and conflict handling. |
| [flutter-platform-channels-native](skills/flutter-platform-channels-native/SKILL.md) | Call Android and iOS native APIs from Flutter through MethodChannel and EventChannel with typed, tested contracts. |
| [kotlin-coroutines-flow-patterns](skills/kotlin-coroutines-flow-patterns/SKILL.md) | Model asynchronous Kotlin streams with Flow, StateFlow, and SharedFlow, choosing the right operator and sharing strategy. |
| [kotlin-multiplatform-expect-actual](skills/kotlin-multiplatform-expect-actual/SKILL.md) | Share Kotlin code across Android and iOS with expect/actual declarations kept small and platform behaviour isolated. |
| [kotlin-sealed-result-error-handling](skills/kotlin-sealed-result-error-handling/SKILL.md) | Represent Kotlin success and failure with sealed result types instead of exceptions crossing layer boundaries. |
| [kotlin-serialization-json-models](skills/kotlin-serialization-json-models/SKILL.md) | Define Kotlin JSON models with kotlinx.serialization, tolerant parsing, and explicit handling of unknown or missing fields. |
| [mobile-crash-reporting-sentry-setup](skills/mobile-crash-reporting-sentry-setup/SKILL.md) | Add mobile crash and error reporting with Sentry, symbolication, release tracking, and privacy-conscious data scrubbing. |
| [react-native-detox-e2e-testing](skills/react-native-detox-e2e-testing/SKILL.md) | Test React Native flows end to end with Detox on real simulators and emulators, synchronised without sleeps. |
| [react-native-eas-build-submit](skills/react-native-eas-build-submit/SKILL.md) | Build and submit React Native apps with Expo EAS Build profiles, credentials, and store submission automation. |
| [react-native-list-performance-flashlist](skills/react-native-list-performance-flashlist/SKILL.md) | Fix React Native list jank with FlashList, memoised rows, stable keys, and measured item sizes. |
| [react-native-native-module-bridging](skills/react-native-native-module-bridging/SKILL.md) | Expose native Android and iOS functionality to React Native as a typed module with events and error handling. |
| [react-native-new-architecture-migration](skills/react-native-new-architecture-migration/SKILL.md) | Migrate a React Native app to the New Architecture with Fabric, TurboModules, and bridgeless mode checks. |
| [react-native-offline-storage-mmkv](skills/react-native-offline-storage-mmkv/SKILL.md) | Persist React Native state fast with MMKV, encryption, and a clear boundary between cache and source of truth. |
| [react-native-push-notifications-setup](skills/react-native-push-notifications-setup/SKILL.md) | Set up React Native push notifications with FCM and APNs, permission timing, token lifecycle, and deep-link handling. |
| [react-native-reanimated-gestures](skills/react-native-reanimated-gestures/SKILL.md) | Build 60fps React Native gestures and animations with Reanimated worklets and Gesture Handler. |
| [tauri-rust-commands-ipc](skills/tauri-rust-commands-ipc/SKILL.md) | Build Tauri desktop apps with Rust commands, typed IPC, and a least-privilege capability model. |
| [telegram-bot-webhook-deployment](skills/telegram-bot-webhook-deployment/SKILL.md) | Deploy a Telegram bot with webhooks or long polling, secret tokens, and graceful handling of updates and rate limits. |
| [termux-api-device-automation](skills/termux-api-device-automation/SKILL.md) | Automate Android device tasks from Termux with Termux:API for notifications, clipboard, sensors, and battery checks. |
| [termux-cron-scheduled-scripts](skills/termux-cron-scheduled-scripts/SKILL.md) | Schedule recurring Termux scripts with cronie or termux-job-scheduler, handling wake locks and Android background limits. |
| [termux-python-bot-hosting](skills/termux-python-bot-hosting/SKILL.md) | Run a small personal Python bot or script service in Termux with process supervision, logging, and restart behaviour. |
| [termux-ssh-remote-dev-setup](skills/termux-ssh-remote-dev-setup/SKILL.md) | Set up SSH access to and from Termux for remote development, file transfer, and port forwarding on your own devices. |
| [whatsapp-business-api-bot-rules](skills/whatsapp-business-api-bot-rules/SKILL.md) | Design WhatsApp customer messaging with the official Business Platform: templates, 24-hour windows, and opt-in consent. |

### Music production, podcasting & cooking specialties (50)

| Skill | What it does |
|---|---|
| [acoustic-guitar-stereo-miking](skills/acoustic-guitar-stereo-miking/SKILL.md) | Capture acoustic guitar in stereo with spaced-pair or XY placement that balances body, string detail, and phase coherence. |
| [air-fryer-crisping-science](skills/air-fryer-crisping-science/SKILL.md) | Crisp food reliably in an air fryer by managing moisture, spacing, coating, and shake timing. |
| [ambient-pad-drone-textures](skills/ambient-pad-drone-textures/SKILL.md) | Design evolving ambient pads and drones with slow modulation, layered harmonics, and space that supports without demanding attention. |
| [bass-guitar-di-amp-blending](skills/bass-guitar-di-amp-blending/SKILL.md) | Blend bass guitar DI and amplifier signals for low-end solidity, midrange character, and phase-coherent punch. |
| [brass-horn-section-miking](skills/brass-horn-section-miking/SKILL.md) | Mic trumpets, trombones, and saxophones for punch and blend while handling extreme SPL and directional bell radiation. |
| [breath-noise-vocal-editing](skills/breath-noise-vocal-editing/SKILL.md) | Edit breaths, mouth clicks, and lip smacks in vocals and voiceover so they support intimacy without distracting. |
| [cast-iron-seasoning-restoration](skills/cast-iron-seasoning-restoration/SKILL.md) | Strip, reseason, and maintain cast-iron cookware so the coating is thin, hard, and nonstick without sticky buildup. |
| [choir-ensemble-recording-blend](skills/choir-ensemble-recording-blend/SKILL.md) | Record a choir for unified blend and intelligible diction, balancing section balance, room, and soloist features. |
| [chorus-flanger-modulation-design](skills/chorus-flanger-modulation-design/SKILL.md) | Design chorus, flanger, and phaser modulation with rate, depth, and feedback tuned to source and tempo. |
| [cinematic-impact-hit-design](skills/cinematic-impact-hit-design/SKILL.md) | Design trailer and cinematic impact hits from layered booms, metals, and reverse elements with controlled sub weight. |
| [creative-autotune-effect-styling](skills/creative-autotune-effect-styling/SKILL.md) | Style hard-tuned vocals as a deliberate effect with scale settings, retune speed, and formant choices per genre. |
| [de-essing-sibilance-control](skills/de-essing-sibilance-control/SKILL.md) | Tame harsh s, sh, and t sounds with split-band or dynamic de-essing that keeps vocals bright and intelligible. |
| [delay-throw-vocal-effects](skills/delay-throw-vocal-effects/SKILL.md) | Use delay throws, ping-pong echoes, and rhythmic repeats as vocal effects that fill gaps without cluttering lines. |
| [distortion-saturation-harmonic-color](skills/distortion-saturation-harmonic-color/SKILL.md) | Apply saturation and distortion by harmonic type and gain staging to add warmth, aggression, or presence without fizz. |
| [drum-kit-overhead-phase-alignment](skills/drum-kit-overhead-phase-alignment/SKILL.md) | Position and time-align overhead microphones so cymbals, snare, and toms image coherently without comb filtering. |
| [drum-programming-swing-pocket](skills/drum-programming-swing-pocket/SKILL.md) | Program drums with swing, shuffle, and laid-back pocket placement that match genre and tempo. |
| [edm-drop-arrangement-energy](skills/edm-drop-arrangement-energy/SKILL.md) | Arrange EDM builds and drops with tension, impact, and energy curves that work on club systems and streaming alike. |
| [electric-guitar-reamping-workflow](skills/electric-guitar-reamping-workflow/SKILL.md) | Record a clean DI guitar performance and re-amp it through real amplifiers or modelers later without losing feel or tone options. |
| [freezer-burn-prevention-system](skills/freezer-burn-prevention-system/SKILL.md) | Package, label, and rotate frozen food to prevent ice crystals, oxidation, and mystery packages. |
| [house-bassline-groove-design](skills/house-bassline-groove-design/SKILL.md) | Design house basslines with offbeat placement, octave bounce, and kick interplay that keep a dancefloor moving. |
| [kick-drum-layering-design](skills/kick-drum-layering-design/SKILL.md) | Layer kick drum samples and recordings by assigning click, body, and sub roles to separate sources that sum coherently. |
| [leftover-rice-revival-dishes](skills/leftover-rice-revival-dishes/SKILL.md) | Turn safely stored leftover rice into fried rice, congee, rice cakes, and soups with correct reheating and texture control. |
| [lofi-sample-chop-production](skills/lofi-sample-chop-production/SKILL.md) | Chop, pitch, and texture samples into lo-fi hip-hop beats with swing, vinyl character, and melodic loops that hold together. |
| [midi-groove-humanization](skills/midi-groove-humanization/SKILL.md) | Humanize MIDI performances with controlled timing, velocity, and duration variation that feels played, not random. |
| [parallel-drum-bus-compression](skills/parallel-drum-bus-compression/SKILL.md) | Blend a heavily compressed copy of the drum bus under the dry kit for punch and sustain without losing transients. |
| [pickle-brine-fermentation-safety](skills/pickle-brine-fermentation-safety/SKILL.md) | Make crisp, safe fermented and vinegar pickles by controlling salt, acidity, submersion, and storage temperature. |
| [podcast-dynamic-ad-insertion-planning](skills/podcast-dynamic-ad-insertion-planning/SKILL.md) | Plan dynamic ad insertion for podcasts with marker placement, campaign rules, and listener-experience guardrails. |
| [podcast-guest-prep-briefing-pack](skills/podcast-guest-prep-briefing-pack/SKILL.md) | Prepare podcast guests with a briefing pack covering topic, tech check, timing, and release expectations. |
| [podcast-listener-qa-episode-format](skills/podcast-listener-qa-episode-format/SKILL.md) | Produce listener Q&A podcast episodes by collecting, curating, and answering questions with pacing and community payoff. |
| [podcast-solo-episode-outline](skills/podcast-solo-episode-outline/SKILL.md) | Outline solo podcast episodes with a hook, structured segments, and a closing call to action that holds attention. |
| [podcast-trailer-teaser-production](skills/podcast-trailer-teaser-production/SKILL.md) | Produce podcast trailers and season teasers that hook new listeners in under two minutes with clips and clear positioning. |
| [podcast-true-crime-research-ethics](skills/podcast-true-crime-research-ethics/SKILL.md) | Research true-crime podcast episodes with source verification, victim-centered ethics, and legal risk awareness. |
| [pressure-cooker-release-timing](skills/pressure-cooker-release-timing/SKILL.md) | Choose natural, quick, or hybrid pressure release by food type to protect texture and prevent foaming or splatter. |
| [reverb-tail-eq-decay-shaping](skills/reverb-tail-eq-decay-shaping/SKILL.md) | Shape reverb tails with EQ, decay time, and pre-delay so space supports the source instead of washing it out. |
| [riser-downlifter-transition-design](skills/riser-downlifter-transition-design/SKILL.md) | Build risers, downlifters, and whoosh transitions that signal section changes without stealing the moment they introduce. |
| [sidechain-compression-pumping-control](skills/sidechain-compression-pumping-control/SKILL.md) | Use sidechain compression to create space and rhythmic pumping without swallowing the trigger or the ducked signal. |
| [slow-cooker-protein-tenderness](skills/slow-cooker-protein-tenderness/SKILL.md) | Get tender, safe slow-cooker meats by choosing cuts, liquid levels, and timing that avoid dry, stringy results. |
| [snare-drum-tuning-recording](skills/snare-drum-tuning-recording/SKILL.md) | Tune, dampen, and mic a snare drum for the crack, body, and ring the song needs before reaching for samples. |
| [sourdough-starter-rescue](skills/sourdough-starter-rescue/SKILL.md) | Revive a sluggish, acidic, or hooch-covered sourdough starter with measured feedings and rise tests before baking. |
| [spice-blend-balancing-home](skills/spice-blend-balancing-home/SKILL.md) | Build balanced homemade spice blends by layering base, heat, brightness, and aroma instead of copying random ratios. |
| [stereo-widening-mono-safety](skills/stereo-widening-mono-safety/SKILL.md) | Widen stereo image with mid-side, delay, and doubling techniques that survive mono fold-down without hollowing out. |
| [string-section-recording-balance](skills/string-section-recording-balance/SKILL.md) | Record violins, violas, and cellos so section blend, bow noise, and room reverb balance like an ensemble, not soloists. |
| [sub-bass-mono-compatibility-check](skills/sub-bass-mono-compatibility-check/SKILL.md) | Verify sub-bass stays powerful and centered in mono for clubs, phones, and single-speaker playback. |
| [techno-rumble-bass-design](skills/techno-rumble-bass-design/SKILL.md) | Create techno rumble bass from reverberated, distorted kick tails that fill the low end between hits. |
| [trap-hihat-pattern-programming](skills/trap-hihat-pattern-programming/SKILL.md) | Program trap hi-hats with rolls, triplets, velocity shaping, and pitch variation that drive energy without clutter. |
| [upright-piano-home-recording](skills/upright-piano-home-recording/SKILL.md) | Record an upright piano at home by managing wall reflections, pedal noise, and the instrument's uneven register balance. |
| [vocal-comping-take-selection](skills/vocal-comping-take-selection/SKILL.md) | Comp a lead vocal from multiple takes by phrase, balancing pitch, emotion, timing, and tone into one believable performance. |
| [vocal-harmony-arrangement-recording](skills/vocal-harmony-arrangement-recording/SKILL.md) | Arrange and record vocal harmonies that support the lead, with voicing, doubling, and panning choices per section. |
| [vocoder-talkbox-vocal-design](skills/vocoder-talkbox-vocal-design/SKILL.md) | Create vocoder and talkbox vocals by balancing carrier synth, modulator voice, and intelligibility settings. |
| [wok-hei-home-stove-technique](skills/wok-hei-home-stove-technique/SKILL.md) | Approximate restaurant wok hei on a home burner through preheating, dry ingredients, small batches, and sauce timing. |

### Home, family, kitchen & photography specialties (50)

| Skill | What it does |
|---|---|
| [allowance-jar-budgeting-kids](skills/allowance-jar-budgeting-kids/SKILL.md) | Teach children money skills with spend, save, and give jars tied to goals, choices, and natural consequences. |
| [appliance-filter-replacement-calendar](skills/appliance-filter-replacement-calendar/SKILL.md) | Track and replace home appliance filters on schedule to protect air quality, water taste, and machine efficiency. |
| [baby-led-weaning-texture-progression](skills/baby-led-weaning-texture-progression/SKILL.md) | Introduce finger foods safely by progressing textures, shapes, and allergens while distinguishing gagging from choking. |
| [backlit-silhouette-photography](skills/backlit-silhouette-photography/SKILL.md) | Create clean silhouettes by exposing for a bright background and shaping the subject's outline. |
| [balcony-herb-pest-identification](skills/balcony-herb-pest-identification/SKILL.md) | Identify and treat common balcony herb pests such as aphids, whiteflies, and spider mites without harsh chemicals. |
| [bathroom-mold-remediation-safe](skills/bathroom-mold-remediation-safe/SKILL.md) | Remove small bathroom mold safely, fix the moisture source, and prevent regrowth on grout, ceilings, and seals. |
| [blue-hour-cityscapes](skills/blue-hour-cityscapes/SKILL.md) | Capture city scenes in the blue-hour window when sky, streetlights and windows balance in one exposure. |
| [bulk-buying-perishable-math](skills/bulk-buying-perishable-math/SKILL.md) | Decide whether bulk packs truly save money by calculating usable cost after spoilage, storage, and appetite. |
| [capsule-wardrobe-closet-rotation](skills/capsule-wardrobe-closet-rotation/SKILL.md) | Build a rotating capsule wardrobe that fits storage, climate, and real life while ending daily outfit indecision. |
| [compost-odor-troubleshooting](skills/compost-odor-troubleshooting/SKILL.md) | Diagnose and fix smelly home compost by balancing greens and browns, moisture, and airflow. |
| [cutting-board-sanitation-rotation](skills/cutting-board-sanitation-rotation/SKILL.md) | Prevent cross-contamination at home with board rotation, cleaning, and storage that keeps raw and ready foods apart. |
| [drain-clog-prevention-kitchen-bath](skills/drain-clog-prevention-kitchen-bath/SKILL.md) | Prevent kitchen and bathroom drain clogs with grease discipline, hair capture, and enzyme maintenance instead of harsh chemicals. |
| [elderly-parent-fall-proofing-home](skills/elderly-parent-fall-proofing-home/SKILL.md) | Reduce fall risk for an aging parent by fixing lighting, cords, rugs, bathroom supports, and daily pathways. |
| [entryway-drop-zone-design](skills/entryway-drop-zone-design/SKILL.md) | Design an entryway drop zone that captures keys, bags, shoes, and mail so clutter stops spreading through the home. |
| [family-meeting-agenda-facilitation](skills/family-meeting-agenda-facilitation/SKILL.md) | Run short, calm family meetings with an agenda, speaking turns, and decisions children can actually follow. |
| [flash-bounce-indoor-portraits](skills/flash-bounce-indoor-portraits/SKILL.md) | Use bounced on-camera flash indoors for soft, natural light without a studio setup. |
| [fridge-temperature-zone-mapping](skills/fridge-temperature-zone-mapping/SKILL.md) | Organize refrigerator zones by actual temperature and contamination risk so food stays safe and visible. |
| [golden-hour-portrait-session](skills/golden-hour-portrait-session/SKILL.md) | Plan and shoot warm, flattering portraits in the last hour before sunset without losing focus or skin tone. |
| [grocery-list-aisle-routing](skills/grocery-list-aisle-routing/SKILL.md) | Build grocery lists ordered by store layout and meal plan to cut forgotten items, impulse buys, and repeat trips. |
| [guest-room-turnover-checklist](skills/guest-room-turnover-checklist/SKILL.md) | Reset a guest room between visitors with fresh linens, surfaces, supplies, and small comforts in under an hour. |
| [hardwood-floor-scratch-repair](skills/hardwood-floor-scratch-repair/SKILL.md) | Repair scratches, dents, and worn patches in hardwood floors with methods matched to finish type and damage depth. |
| [harsh-sun-portrait-rescue](skills/harsh-sun-portrait-rescue/SKILL.md) | Salvage midday portraits under hard overhead sun with shade, fill and exposure discipline. |
| [holiday-meal-backward-timeline](skills/holiday-meal-backward-timeline/SKILL.md) | Plan a large holiday meal backward from serving time so oven space, resting, and side dishes finish together calmly. |
| [home-inventory-insurance-photos](skills/home-inventory-insurance-photos/SKILL.md) | Document household possessions with photos and records so insurance claims after theft, fire, or flood are provable. |
| [homemade-yogurt-incubation-control](skills/homemade-yogurt-incubation-control/SKILL.md) | Make consistent homemade yogurt by controlling milk temperature, starter ratio, and incubation warmth and time. |
| [houseplant-vacation-watering-plan](skills/houseplant-vacation-watering-plan/SKILL.md) | Keep houseplants alive during travel with pre-watering, grouping, wicks, and realistic expectations per plant type. |
| [kids-bedtime-routine-sleep-hygiene](skills/kids-bedtime-routine-sleep-hygiene/SKILL.md) | Build a bedtime routine that helps children fall asleep independently with consistent timing, light, and wind-down cues. |
| [mattress-dust-mite-reduction](skills/mattress-dust-mite-reduction/SKILL.md) | Cut dust mite exposure in bedding through encasements, hot washing, humidity control, and vacuuming routines. |
| [moving-day-family-survival-kit](skills/moving-day-family-survival-kit/SKILL.md) | Pack a moving-day kit so a family can eat, sleep, wash, and find documents during the first 24 hours in a new home. |
| [multigenerational-household-boundaries](skills/multigenerational-household-boundaries/SKILL.md) | Set workable boundaries when grandparents, adult children, and grandchildren share one home, covering space, chores, and parenting roles. |
| [off-camera-flash-basics](skills/off-camera-flash-basics/SKILL.md) | Set up a single off-camera flash with a modifier for controlled portrait and product light anywhere. |
| [pantry-moth-eradication-plan](skills/pantry-moth-eradication-plan/SKILL.md) | Eliminate pantry moths by finding infested goods, deep cleaning, and sealing dry foods against reinfestation. |
| [power-outage-food-safety-timeline](skills/power-outage-food-safety-timeline/SKILL.md) | Decide what food stays safe during and after a power outage using temperature thresholds and elapsed time. |
| [product-flat-lay-styling](skills/product-flat-lay-styling/SKILL.md) | Style and shoot overhead flat-lay product photos that read clearly in a shop grid. |
| [rain-barrel-mosquito-prevention](skills/rain-barrel-mosquito-prevention/SKILL.md) | Store rainwater for the garden without breeding mosquitoes, using screens, sealed lids, and overflow management. |
| [reflective-product-photography](skills/reflective-product-photography/SKILL.md) | Photograph chrome, glass and glossy products without ugly reflections of room and camera. |
| [reflector-diffusion-outdoors](skills/reflector-diffusion-outdoors/SKILL.md) | Control outdoor portrait light with reflectors and diffusers instead of powered lights. |
| [school-lunchbox-thermal-safety](skills/school-lunchbox-thermal-safety/SKILL.md) | Pack school lunches that stay cold or hot safely until eating time with insulation, ice packs, and food choices. |
| [screen-time-transition-scripts](skills/screen-time-transition-scripts/SKILL.md) | End screen sessions without meltdowns using warnings, timers, and replacement activities children help choose. |
| [sewing-button-and-hemming-repairs](skills/sewing-button-and-hemming-repairs/SKILL.md) | Handle common clothing repairs at home: sewing buttons that stay on and hemming trousers or skirts invisibly. |
| [shirt-ironing-collar-technique](skills/shirt-ironing-collar-technique/SKILL.md) | Iron dress shirts efficiently with a sequence for collar, cuffs, yoke, and body that avoids new creases and shine. |
| [sibling-rivalry-deescalation-home](skills/sibling-rivalry-deescalation-home/SKILL.md) | Reduce sibling conflict by separating safety from fairness, coaching negotiation, and avoiding referee traps. |
| [small-apartment-vertical-storage](skills/small-apartment-vertical-storage/SKILL.md) | Use vertical space in a small apartment with tall shelving, door storage, and wall systems that keep floors clear. |
| [stain-removal-fabric-matrix](skills/stain-removal-fabric-matrix/SKILL.md) | Match stain type to fabric and treatment sequence so food, ink, grease, and dye stains lift without setting or spreading. |
| [teen-laundry-independence-training](skills/teen-laundry-independence-training/SKILL.md) | Teach teenagers to run their own laundry end to end, from sorting and stain checks to folding and machine care. |
| [toddler-picky-eater-exposure](skills/toddler-picky-eater-exposure/SKILL.md) | Expand a toddler palate through repeated low-pressure exposure, predictable meals, and safe textures without food battles. |
| [water-heater-flush-maintenance](skills/water-heater-flush-maintenance/SKILL.md) | Flush sediment from a tank water heater safely to restore efficiency, reduce rumbling, and extend tank life. |
| [whetstone-knife-sharpening-angles](skills/whetstone-knife-sharpening-angles/SKILL.md) | Sharpen kitchen knives on a whetstone by holding a consistent angle, raising a burr, and refining the edge safely. |
| [window-condensation-mold-prevention](skills/window-condensation-mold-prevention/SKILL.md) | Stop window condensation from feeding mold by managing indoor humidity, airflow, and cold glass surfaces. |
| [window-light-portraits](skills/window-light-portraits/SKILL.md) | Make soft, directional portraits using a single window as a large, free softbox. |

### Photography & Blender 3D specialties (50)

| Skill | What it does |
|---|---|
| [batch-color-grading-presets](skills/batch-color-grading-presets/SKILL.md) | Build and apply consistent colour grades across a photo series without flattening each image. |
| [blender-compositor-color-management](skills/blender-compositor-color-management/SKILL.md) | Grade renders in the Blender compositor with AgX, denoising, and layered passes. |
| [blender-geometry-nodes-scatter](skills/blender-geometry-nodes-scatter/SKILL.md) | Scatter instanced props, foliage, or debris procedurally with Geometry Nodes density, masks, and random transforms. |
| [blender-grease-pencil-2d-animation](skills/blender-grease-pencil-2d-animation/SKILL.md) | Animate hand-drawn 2D in Blender Grease Pencil with layers, onion skinning, and modifiers. |
| [blender-hard-surface-bevel-workflow](skills/blender-hard-surface-bevel-workflow/SKILL.md) | Model crisp hard-surface props with bevel weights, weighted normals, and non-destructive modifier stacks. |
| [blender-nla-editor-action-strips](skills/blender-nla-editor-action-strips/SKILL.md) | Layer and blend animation actions in the NLA editor to build cycles, idles, and layered performances. |
| [blender-retopology-for-animation](skills/blender-retopology-for-animation/SKILL.md) | Rebuild clean quad topology over a sculpt so it deforms well at joints and subdivides predictably. |
| [blender-rigging-ik-fk-switch](skills/blender-rigging-ik-fk-switch/SKILL.md) | Build an IK/FK switchable limb rig with pole targets, stretch, and seamless pose matching. |
| [blender-sculpting-multires-detail](skills/blender-sculpting-multires-detail/SKILL.md) | Sculpt primary, secondary, and tertiary detail across Multiresolution levels without destroying lower-level forms. |
| [blender-shape-keys-facial-expressions](skills/blender-shape-keys-facial-expressions/SKILL.md) | Sculpt facial expression shape keys and drive them with bones or sliders for believable performance. |
| [blender-uv-unwrapping-seams](skills/blender-uv-unwrapping-seams/SKILL.md) | Plan UV seams and pack islands so textures paint cleanly with even texel density and minimal stretching. |
| [bright-airy-food-photography](skills/bright-airy-food-photography/SKILL.md) | Shoot clean, bright food photos with soft shadows and fresh colour for menus and feeds. |
| [candid-children-photography](skills/candid-children-photography/SKILL.md) | Photograph children candidly at play with sharp focus and genuine expression. |
| [clothing-ghost-mannequin-photos](skills/clothing-ghost-mannequin-photos/SKILL.md) | Create invisible-mannequin clothing photos showing fit and shape without a model. |
| [color-gel-portrait-lighting](skills/color-gel-portrait-lighting/SKILL.md) | Add coloured gels to portrait lights for creative, cinematic colour contrast. |
| [corporate-team-headshots](skills/corporate-team-headshots/SKILL.md) | Photograph a whole team consistently across people, days and locations for a company website. |
| [couple-engagement-session](skills/couple-engagement-session/SKILL.md) | Plan an engagement session showing a couple's connection in a meaningful location. |
| [dark-moody-food-photography](skills/dark-moody-food-photography/SKILL.md) | Create low-key, painterly food images with deep shadows and single directional light. |
| [dodge-burn-portrait-editing](skills/dodge-burn-portrait-editing/SKILL.md) | Shape portraits with dodge and burn guiding light, contour and attention in editing. |
| [environmental-portrait-storytelling](skills/environmental-portrait-storytelling/SKILL.md) | Make portraits where place, tools and light reveal who the subject is and what they do. |
| [focus-stacking-macro](skills/focus-stacking-macro/SKILL.md) | Stack multiple focus slices for macro and product shots needing deep sharpness. |
| [food-overhead-table-scenes](skills/food-overhead-table-scenes/SKILL.md) | Compose overhead food table scenes that tell a meal story without looking staged or messy. |
| [freeze-action-splash-photography](skills/freeze-action-splash-photography/SKILL.md) | Freeze splashes, droplets and impacts with fast shutter or short flash duration. |
| [frequency-separation-retouching](skills/frequency-separation-retouching/SKILL.md) | Retouch skin with frequency separation removing blemishes while preserving real texture. |
| [group-portrait-posing](skills/group-portrait-posing/SKILL.md) | Pose groups of three to thirty so everyone is visible, relaxed and evenly lit. |
| [headshot-session-workflow](skills/headshot-session-workflow/SKILL.md) | Run a headshot session delivering consistent, flattering, brand-ready portraits efficiently. |
| [high-key-portrait-lighting](skills/high-key-portrait-lighting/SKILL.md) | Create bright, airy high-key portraits with minimal shadow and clean white feel. |
| [jewelry-macro-product-shots](skills/jewelry-macro-product-shots/SKILL.md) | Shoot small jewellery sharp, sparkly and true to metal and stone colour for online sales. |
| [lifestyle-brand-portraits](skills/lifestyle-brand-portraits/SKILL.md) | Shoot lifestyle portraits showing a founder or creator at work in their real environment. |
| [light-painting-portraits](skills/light-painting-portraits/SKILL.md) | Paint portraits with moving light during long exposure for trails, outlines and glow effects. |
| [low-key-portrait-lighting](skills/low-key-portrait-lighting/SKILL.md) | Create dramatic low-key portraits with mostly dark tones and sculpted facial highlight. |
| [maternity-portrait-session](skills/maternity-portrait-session/SKILL.md) | Photograph expectant parents comfortably and elegantly at the right stage of pregnancy. |
| [panning-motion-photography](skills/panning-motion-photography/SKILL.md) | Pan with moving subjects keeping them sharp against streaked, speed-filled background. |
| [phone-astrophotography-settings](skills/phone-astrophotography-settings/SKILL.md) | Capture stars and Milky Way with a phone using manual controls and stable mount. |
| [phone-macro-closeups](skills/phone-macro-closeups/SKILL.md) | Shoot detailed close-ups with phone macro mode or clip-on lens without distortion or shadow. |
| [phone-night-mode-mastery](skills/phone-night-mode-mastery/SKILL.md) | Get clean, sharp phone photos at night by controlling stability, exposure and subject motion. |
| [phone-panorama-stitching](skills/phone-panorama-stitching/SKILL.md) | Shoot seamless phone panoramas without warped people, broken lines or exposure banding. |
| [phone-portrait-mode-fixes](skills/phone-portrait-mode-fixes/SKILL.md) | Fix phone portrait-mode failures around hair, glasses and busy backgrounds. |
| [rain-street-photography](skills/rain-street-photography/SKILL.md) | Photograph city streets in rain using reflections, umbrellas and moody light. |
| [rembrandt-lighting-portraits](skills/rembrandt-lighting-portraits/SKILL.md) | Use Rembrandt lighting to model faces with a triangle of light on the shadow cheek. |
| [restaurant-menu-photography](skills/restaurant-menu-photography/SKILL.md) | Photograph a restaurant menu efficiently on site with consistent style across every dish. |
| [seascape-long-exposure-filters](skills/seascape-long-exposure-filters/SKILL.md) | Use neutral-density filters for silky seascape long exposures in daylight. |
| [senior-graduation-portraits](skills/senior-graduation-portraits/SKILL.md) | Create graduation portraits mixing formal achievement shots with personal style. |
| [skin-tone-color-correction](skills/skin-tone-color-correction/SKILL.md) | Correct skin tones accurately across lighting conditions and diverse subjects in editing. |
| [split-lighting-dramatic-portraits](skills/split-lighting-dramatic-portraits/SKILL.md) | Split the face into lit and shadow halves for bold, graphic portrait drama. |
| [steam-and-sizzle-food-shots](skills/steam-and-sizzle-food-shots/SKILL.md) | Capture steam, sizzle and pour action that makes hot food look freshly cooked. |
| [urban-night-neon-portraits](skills/urban-night-neon-portraits/SKILL.md) | Shoot portraits lit by neon signs and city lights with cinematic colour and reflections. |
| [waterfall-silky-water-shots](skills/waterfall-silky-water-shots/SKILL.md) | Photograph waterfalls with shutter speeds balancing silky flow and retained texture. |
| [wedding-detail-flat-lays](skills/wedding-detail-flat-lays/SKILL.md) | Style wedding detail flat lays of rings, invitations and heirlooms matching day's design. |
| [wedding-reception-low-light](skills/wedding-reception-low-light/SKILL.md) | Photograph wedding receptions in dim, mixed light without killing atmosphere with flash. |

### 3D, animation, VFX & audio production specialties (50)

| Skill | What it does |
|---|---|
| [after-effects-expressions-automation](skills/after-effects-expressions-automation/SKILL.md) | Automate After Effects animation with expressions for wiggle, loops, linking, and data-driven motion. |
| [after-effects-shape-layer-morphs](skills/after-effects-shape-layer-morphs/SKILL.md) | Morph icons and logos in After Effects with shape-layer paths, trim paths, and vertex matching. |
| [ar-3d-model-viewer-usdz-gltf](skills/ar-3d-model-viewer-usdz-gltf/SKILL.md) | Deliver AR-ready 3D models in glTF and USDZ with correct scale, materials, and web viewer fallback. |
| [audiobook-character-voice-consistency](skills/audiobook-character-voice-consistency/SKILL.md) | Maintain distinct, consistent character voices across an audiobook with reference recordings and sustainable vocal choices. |
| [blender-camera-tracking-matchmove](skills/blender-camera-tracking-matchmove/SKILL.md) | Track live-action footage in Blender and solve camera motion for seamless CG integration. |
| [blender-cloth-simulation-garments](skills/blender-cloth-simulation-garments/SKILL.md) | Simulate cloth garments and flags in Blender with pinning, sewing, and collision settings that hold up in animation. |
| [blender-cycles-light-paths-noise](skills/blender-cycles-light-paths-noise/SKILL.md) | Cut Cycles render noise and time by tuning light paths, clamping, and adaptive sampling per scene type. |
| [blender-eevee-realtime-lighting](skills/blender-eevee-realtime-lighting/SKILL.md) | Light scenes in Eevee for real-time preview and stylized renders with shadows, AO, and volumetrics balanced. |
| [blender-fluid-simulation-mantaflow](skills/blender-fluid-simulation-mantaflow/SKILL.md) | Simulate liquid and smoke in Blender Mantaflow with domain resolution, inflow, and cache discipline. |
| [blender-particle-hair-grooming](skills/blender-particle-hair-grooming/SKILL.md) | Groom particle hair and fur in Blender with guides, clumping, and children settings for characters and animals. |
| [blender-rigid-body-destruction](skills/blender-rigid-body-destruction/SKILL.md) | Stage rigid-body destruction in Blender with fractured pieces, constraints, and controlled collapse timing. |
| [blender-video-sequencer-editing](skills/blender-video-sequencer-editing/SKILL.md) | Edit video in Blender's Video Sequencer with strips, transitions, audio sync, and color strips for quick cuts. |
| [character-walk-cycle-animation](skills/character-walk-cycle-animation/SKILL.md) | Animate a convincing walk cycle with contact, passing, and weight shifts in 2D or 3D. |
| [chroma-key-green-screen-compositing](skills/chroma-key-green-screen-compositing/SKILL.md) | Key green/blue screen footage cleanly with spill suppression, edge refinement, and background integration. |
| [dialogue-adr-replacement-recording](skills/dialogue-adr-replacement-recording/SKILL.md) | Record ADR dialogue replacement that matches original performance, lip sync, room tone, and microphone perspective. |
| [dj-harmonic-mixing-set-prep](skills/dj-harmonic-mixing-set-prep/SKILL.md) | Prepare DJ sets with harmonic key matching, energy planning, and cue points that make live mixing musical. |
| [dj-mashup-tempo-key-matching](skills/dj-mashup-tempo-key-matching/SKILL.md) | Create DJ mashups and bootleg edits by matching tempo, key, and phrasing of vocals and instrumentals. |
| [facial-capture-blendshape-mapping](skills/facial-capture-blendshape-mapping/SKILL.md) | Map facial capture (ARKit/iPhone or markerless) to character blendshapes with calibration and smoothing. |
| [guided-meditation-audio-production](skills/guided-meditation-audio-production/SKILL.md) | Produce guided meditation audio with calm pacing, voice placement, and background beds that support relaxation. |
| [houdini-procedural-modeling-networks](skills/houdini-procedural-modeling-networks/SKILL.md) | Build procedural models in Houdini SOP networks driven by parameters, attributes, and copy-to-points logic. |
| [houdini-pyro-fire-simulation](skills/houdini-pyro-fire-simulation/SKILL.md) | Simulate fire and smoke in Houdini Pyro with sourcing, shaping, and render-ready shading. |
| [karaoke-backing-track-production](skills/karaoke-backing-track-production/SKILL.md) | Produce karaoke backing tracks with guide melody options, clear structure cues, and singer-friendly keys and mixes. |
| [kinetic-typography-motion-design](skills/kinetic-typography-motion-design/SKILL.md) | Animate kinetic typography that reinforces meaning with timing, hierarchy, and readable motion. |
| [lip-sync-animation-dialogue](skills/lip-sync-animation-dialogue/SKILL.md) | Animate lip sync to dialogue with phoneme charts, jaw movement, and expression acting. |
| [logo-animation-principles-reveal](skills/logo-animation-principles-reveal/SKILL.md) | Design logo reveals and stings that express brand character in two to four seconds. |
| [marvelous-designer-clothing-patterns](skills/marvelous-designer-clothing-patterns/SKILL.md) | Create garments in Marvelous Designer from sewing patterns, simulate drape, and export for characters. |
| [maya-rigging-deformers-skinning](skills/maya-rigging-deformers-skinning/SKILL.md) | Rig and skin characters in Maya with joints, skin weights, and corrective deformers for clean deformation. |
| [motion-capture-cleanup-retargeting](skills/motion-capture-cleanup-retargeting/SKILL.md) | Clean motion-capture data and retarget it to characters with foot locking and root-motion handling. |
| [nuke-compositing-node-workflow](skills/nuke-compositing-node-workflow/SKILL.md) | Composite VFX shots in Nuke with node organization, premultiplication discipline, and color pipeline awareness. |
| [podcast-analytics-retention-review](skills/podcast-analytics-retention-review/SKILL.md) | Review podcast analytics for retention drop-off points, episode comparisons, and format decisions grounded in listening data. |
| [podcast-chapter-markers-metadata](skills/podcast-chapter-markers-metadata/SKILL.md) | Create podcast chapter markers with titles, timestamps, and artwork that help listeners navigate long episodes. |
| [podcast-double-ender-backup-recording](skills/podcast-double-ender-backup-recording/SKILL.md) | Record remote podcast guests locally on both ends and sync the files for studio-quality audio despite call connections. |
| [podcast-rss-feed-migration-checklist](skills/podcast-rss-feed-migration-checklist/SKILL.md) | Migrate a podcast RSS feed to a new host without losing subscribers, reviews, or episode history. |
| [rotoscoping-mask-animation](skills/rotoscoping-mask-animation/SKILL.md) | Rotoscoping subjects frame by frame with animated masks, feathering, and edge refinement for compositing. |
| [spine-2d-skeletal-animation](skills/spine-2d-skeletal-animation/SKILL.md) | Rig and animate 2D characters in Spine with meshes, weights, IK constraints, and game-ready exports. |
| [squash-and-stretch-timing-charts](skills/squash-and-stretch-timing-charts/SKILL.md) | Apply squash and stretch with volume preservation and timing charts for weight and elasticity. |
| [substance-painter-texturing-workflow](skills/substance-painter-texturing-workflow/SKILL.md) | Texture PBR assets in Substance Painter with layers, masks, generators, and export presets per engine. |
| [threejs-custom-shader-materials](skills/threejs-custom-shader-materials/SKILL.md) | Write custom GLSL ShaderMaterials in Three.js with uniforms, varying, and lighting integration trade-offs. |
| [threejs-environment-lighting-hdri](skills/threejs-environment-lighting-hdri/SKILL.md) | Light Three.js PBR scenes with HDRI environment maps, PMREM, and tone mapping for realistic materials. |
| [threejs-gltf-loading-optimization](skills/threejs-gltf-loading-optimization/SKILL.md) | Load and optimize glTF/GLB models in Three.js with Draco/meshopt compression, texture resizing, and loading UX. |
| [threejs-instanced-mesh-performance](skills/threejs-instanced-mesh-performance/SKILL.md) | Render thousands of repeated objects in Three.js with InstancedMesh, per-instance color, and frustum-culling strategy. |
| [threejs-orbit-controls-touch-ux](skills/threejs-orbit-controls-touch-ux/SKILL.md) | Tune OrbitControls for touch and mouse so 3D viewers feel deliberate, constrained, and accessible. |
| [threejs-particle-systems-points](skills/threejs-particle-systems-points/SKILL.md) | Build GPU particle systems in Three.js with Points, custom shaders, and soft round sprites. |
| [threejs-postprocessing-bloom-dof](skills/threejs-postprocessing-bloom-dof/SKILL.md) | Add bloom, depth of field, and color grading passes in Three.js with EffectComposer without tanking frame rate. |
| [threejs-raycasting-interactive-objects](skills/threejs-raycasting-interactive-objects/SKILL.md) | Build reliable pointer interaction in Three.js with raycasting, hover states, and click-vs-drag discrimination. |
| [threejs-scroll-driven-3d-scenes](skills/threejs-scroll-driven-3d-scenes/SKILL.md) | Drive Three.js camera and object animation from page scroll with easing, pinning, and performance safeguards. |
| [threejs-webgpu-renderer-migration](skills/threejs-webgpu-renderer-migration/SKILL.md) | Migrate a Three.js scene from WebGLRenderer to WebGPURenderer with TSL materials and graceful fallback. |
| [toon-boom-cutout-rigging](skills/toon-boom-cutout-rigging/SKILL.md) | Build cutout character rigs in Toon Boom Harmony with pegs, deformers, and master controllers. |
| [vr-3d-asset-optimization-quest](skills/vr-3d-asset-optimization-quest/SKILL.md) | Optimize 3D assets for standalone VR headsets with triangle, texture, and draw-call budgets. |
| [zbrush-sculpting-character-busts](skills/zbrush-sculpting-character-busts/SKILL.md) | Sculpt character busts in ZBrush with primary forms, anatomy, and presentation-ready finishing. |

### Print, packaging & brand design specialties (50)

| Skill | What it does |
|---|---|
| [apparel-neck-print-labels](skills/apparel-neck-print-labels/SKILL.md) | Design printed neck labels and size marks that stay soft, legible, and correctly placed inside garments. |
| [beverage-can-artwork](skills/beverage-can-artwork/SKILL.md) | Wrap beverage can artwork around a cylinder so the design reads from every angle and prints cleanly on metal. |
| [book-spine-cover-system](skills/book-spine-cover-system/SKILL.md) | Design book covers as a system of front, spine, and back that sells in store and online thumbnails. |
| [brand-icon-set-design](skills/brand-icon-set-design/SKILL.md) | Design a brand icon set with consistent grids, stroke logic, and metaphors people understand instantly. |
| [branded-tissue-paper-pattern](skills/branded-tissue-paper-pattern/SKILL.md) | Design branded tissue paper patterns that look intentional at any fold, tear, or wrap angle. |
| [business-card-print-ready](skills/business-card-print-ready/SKILL.md) | Design business cards that survive trimming, wallet wear, and quick scanning at arm's length. |
| [candle-label-design](skills/candle-label-design/SKILL.md) | Design candle labels and warning stickers that sell scent and story while meeting burn-safety labeling needs. |
| [cap-embroidery-layout](skills/cap-embroidery-layout/SKILL.md) | Adapt logos and lettering for cap embroidery within curved panels, stitch limits, and small sizes. |
| [clear-label-white-ink-design](skills/clear-label-white-ink-design/SKILL.md) | Design clear labels with white ink planning so colors stay vivid on glass, plastic, and dark products. |
| [cmyk-soft-proofing](skills/cmyk-soft-proofing/SKILL.md) | Soft-proof CMYK print work on screen so colors, blacks, and skin tones survive the press. |
| [coffee-bag-label-system](skills/coffee-bag-label-system/SKILL.md) | Build a coffee bag label system that distinguishes origins and roasts while keeping shelf recognition. |
| [cosmetic-container-labels](skills/cosmetic-container-labels/SKILL.md) | Design cosmetic jar and bottle labels that stay legible, compliant, and beautiful on curved wet surfaces. |
| [custom-lettering-wordmark](skills/custom-lettering-wordmark/SKILL.md) | Draw a custom lettering wordmark that is ownable, legible, and reproducible at any size. |
| [data-table-typography](skills/data-table-typography/SKILL.md) | Set data tables in reports, menus, and packaging so numbers align, compare, and scan without errors. |
| [die-cut-sticker-sheet-design](skills/die-cut-sticker-sheet-design/SKILL.md) | Design die-cut sticker sheets where cut lines, spacing, and peelability work for users and printers. |
| [display-type-kerning](skills/display-type-kerning/SKILL.md) | Kern display headlines and logos letter by letter so large type looks even instead of gappy. |
| [duotone-print-imagery](skills/duotone-print-imagery/SKILL.md) | Create duotone and tritone print imagery that adds depth and brand color within limited ink budgets. |
| [editorial-grid-layout-systems](skills/editorial-grid-layout-systems/SKILL.md) | Build editorial grid systems for magazines, reports, and catalogs that keep long documents coherent. |
| [enamel-pin-artwork-prep](skills/enamel-pin-artwork-prep/SKILL.md) | Prepare enamel pin artwork with metal lines, color fills, and sizes that manufacture cleanly. |
| [floor-graphic-decal-design](skills/floor-graphic-decal-design/SKILL.md) | Design floor graphics and decals that guide, promote, and survive foot traffic without becoming hazards. |
| [folding-carton-sleeve-design](skills/folding-carton-sleeve-design/SKILL.md) | Design carton sleeves and belly bands that brand plain boxes while sliding on, stacking, and shipping well. |
| [greeting-card-print-design](skills/greeting-card-print-design/SKILL.md) | Design greeting cards that read on a rack, fold cleanly, and leave room for a handwritten message. |
| [insulated-bottle-wrap-design](skills/insulated-bottle-wrap-design/SKILL.md) | Design wraps and prints for insulated bottles that survive curvature, condensation, and daily handling. |
| [knit-sock-pattern-design](skills/knit-sock-pattern-design/SKILL.md) | Design knitted sock patterns within stitch grids, yarn color limits, and stretch distortion. |
| [letterpress-print-design](skills/letterpress-print-design/SKILL.md) | Design for letterpress printing where impression, paper, and limited color create the luxury. |
| [magazine-masthead-design](skills/magazine-masthead-design/SKILL.md) | Design a magazine masthead and cover system that stays recognizable issue after issue. |
| [mascot-brand-identity](skills/mascot-brand-identity/SKILL.md) | Create a mascot brand identity with poses, expressions, and rules that keep the character consistent everywhere. |
| [monogram-logo-system](skills/monogram-logo-system/SKILL.md) | Design a monogram logo system from initials that works as avatar, stamp, favicon, and signage. |
| [mug-wrap-print-design](skills/mug-wrap-print-design/SKILL.md) | Design mug wraps that read in hand and in photos, with the handle gap and curvature planned in. |
| [multilingual-typography-layout](skills/multilingual-typography-layout/SKILL.md) | Lay out multilingual documents and packaging where scripts, direction, and expansion are planned, not patched. |
| [notebook-cover-print-design](skills/notebook-cover-print-design/SKILL.md) | Design notebook covers that sell on a shelf and survive bags, desks, and daily handling. |
| [pantone-color-matching](skills/pantone-color-matching/SKILL.md) | Match brand colors across Pantone, CMYK, RGB, vinyl, thread, and paint without unpleasant surprises. |
| [qr-code-brand-integration](skills/qr-code-brand-integration/SKILL.md) | Integrate QR codes into packaging and print design so they scan reliably and look intentional. |
| [restaurant-menu-typography](skills/restaurant-menu-typography/SKILL.md) | Set restaurant menus so guests scan categories, prices, and dietary marks without friction or sticker shock. |
| [retail-shopping-bag-design](skills/retail-shopping-bag-design/SKILL.md) | Design retail shopping bags that advertise on the street and carry weight without tearing or looking cheap. |
| [retractable-banner-design](skills/retractable-banner-design/SKILL.md) | Design pull-up banner stands that read top to bottom in a crowded aisle and pack away without damage. |
| [seamless-pattern-repeat-design](skills/seamless-pattern-repeat-design/SKILL.md) | Create seamless pattern repeats for packaging, textiles, and brand backgrounds that tile invisibly. |
| [shelf-talker-retail-design](skills/shelf-talker-retail-design/SKILL.md) | Design shelf talkers and wobblers that interrupt shoppers at the exact product they promote. |
| [shipping-box-brand-design](skills/shipping-box-brand-design/SKILL.md) | Turn plain shipping boxes into branded unboxing moments without blowing the print budget. |
| [snack-pouch-packaging-design](skills/snack-pouch-packaging-design/SKILL.md) | Design snack pouch packaging that pops on shelf and respects seals, zips, and gussets. |
| [spot-color-separation](skills/spot-color-separation/SKILL.md) | Prepare spot-color separations for screen print, packaging, and labels where exact ink colors matter. |
| [storefront-window-lettering](skills/storefront-window-lettering/SKILL.md) | Design shop window lettering and decals that pull passersby in without blocking light or sightlines. |
| [trade-show-booth-graphics](skills/trade-show-booth-graphics/SKILL.md) | Plan trade show booth graphics as a hierarchy from aisle magnet to close-up conversation support. |
| [trifold-brochure-layout](skills/trifold-brochure-layout/SKILL.md) | Lay out a six-panel trifold brochure where panel order, folds, and reading flow work in the hand. |
| [unboxing-insert-design](skills/unboxing-insert-design/SKILL.md) | Design unboxing inserts that thank, instruct, and convert without feeling like junk mail. |
| [vehicle-wrap-graphics](skills/vehicle-wrap-graphics/SKILL.md) | Design vehicle wraps and livery that stay legible in traffic and survive panels, curves, and door handles. |
| [wall-calendar-print-layout](skills/wall-calendar-print-layout/SKILL.md) | Lay out wall calendars where date grids, holidays, and imagery stay accurate and legible all year. |
| [wayfinding-signage-system](skills/wayfinding-signage-system/SKILL.md) | Design a wayfinding signage family that gets strangers to the right door without asking for help. |
| [wedding-invitation-suite](skills/wedding-invitation-suite/SKILL.md) | Design a wedding invitation suite where typography, paper, and assembly feel considered and information is unmissable. |
| [wine-bottle-label-design](skills/wine-bottle-label-design/SKILL.md) | Design wine bottle labels that signal region, varietal, and price tier on a crowded shelf. |

### Fiction, comics, screenwriting & publishing specialties (50)

| Skill | What it does |
|---|---|
| [animation-script-visual-gag-writing](skills/animation-script-visual-gag-writing/SKILL.md) | Write animation scripts where visual gags, squash-and-stretch logic, and timing are specified for animators. |
| [autofiction-fact-fiction-boundaries](skills/autofiction-fact-fiction-boundaries/SKILL.md) | Write autofiction that uses lived experience honestly while protecting real people and shaping a narrative arc. |
| [book-metadata-isbn-cataloging](skills/book-metadata-isbn-cataloging/SKILL.md) | Prepare book metadata and ISBN records so retailers, libraries, and readers can find and catalogue a title correctly. |
| [book-query-letter-agent-submission](skills/book-query-letter-agent-submission/SKILL.md) | Write a book query letter that hooks an agent with premise, stakes, comparable titles, and professional brevity. |
| [comic-anthology-editorial-curation](skills/comic-anthology-editorial-curation/SKILL.md) | Curate a comics anthology with a theme, contributor mix, sequencing, and contracts that respect creators. |
| [comic-page-turn-reveal-design](skills/comic-page-turn-reveal-design/SKILL.md) | Design comic page-turn reveals so the physical turn delivers surprise, scale, or emotional reversal. |
| [comic-thumbnail-rough-to-clean](skills/comic-thumbnail-rough-to-clean/SKILL.md) | Move comic pages from rough thumbnails to clean art while preserving acting, clarity, and page rhythm. |
| [cozy-fantasy-low-stakes-conflict](skills/cozy-fantasy-low-stakes-conflict/SKILL.md) | Craft cozy fantasy where small stakes, found family, and sensory comfort still produce a satisfying arc. |
| [creative-nonfiction-braided-essay](skills/creative-nonfiction-braided-essay/SKILL.md) | Braid a creative nonfiction essay from two or three strands that illuminate each other without forcing a thesis. |
| [documentary-narration-script-editing](skills/documentary-narration-script-editing/SKILL.md) | Edit documentary narration so voice-over adds context and argument without narrating what viewers already see. |
| [ekphrastic-poetry-from-artwork](skills/ekphrastic-poetry-from-artwork/SKILL.md) | Write ekphrastic poetry that responds to visual art with argument and imagination rather than mere description. |
| [epub-accessibility-quality-checks](skills/epub-accessibility-quality-checks/SKILL.md) | Check an EPUB for accessibility, navigation, image descriptions, and reading-order quality across devices. |
| [food-memoir-recipe-narrative](skills/food-memoir-recipe-narrative/SKILL.md) | Write food memoir where recipes carry family history, migration, and identity instead of interrupting the story. |
| [found-poetry-source-transformation](skills/found-poetry-source-transformation/SKILL.md) | Transform found text into poetry by selection, erasure, and arrangement while crediting and respecting the source. |
| [ghazal-couplet-craft](skills/ghazal-couplet-craft/SKILL.md) | Write a ghazal with autonomous couplets, a radif and qafia, and a closing signature that earns its turn. |
| [gothic-fiction-decay-setting](skills/gothic-fiction-decay-setting/SKILL.md) | Build gothic fiction where a decaying place actively pressures characters and reveals buried guilt. |
| [graphic-novel-chapter-arc-planning](skills/graphic-novel-chapter-arc-planning/SKILL.md) | Plan graphic novel chapters with visual motifs, page budgets, and arcs that work in both serial and collected form. |
| [heist-novel-ensemble-planning](skills/heist-novel-ensemble-planning/SKILL.md) | Plan a heist novel with a specialist crew, a layered target, reversals, and a payoff that recontextualises the plan. |
| [historical-romance-period-accuracy](skills/historical-romance-period-accuracy/SKILL.md) | Write historical romance with period-accurate manners, money, clothing, and courtship constraints that create tension. |
| [local-newsletter-community-reporting](skills/local-newsletter-community-reporting/SKILL.md) | Report a local newsletter with neighbourhood sources, public records, and service information readers can act on. |
| [locked-room-mystery-logic](skills/locked-room-mystery-logic/SKILL.md) | Construct a locked-room mystery whose impossible method is fair, physical, and character-driven. |
| [lyric-essay-fragment-structure](skills/lyric-essay-fragment-structure/SKILL.md) | Structure a lyric essay in fragments that accumulate meaning through image, white space, and recurrence. |
| [magical-realism-everyday-wonder](skills/magical-realism-everyday-wonder/SKILL.md) | Write magical realism where one impossible element is treated as ordinary and illuminates a real community. |
| [manga-action-scene-choreography](skills/manga-action-scene-choreography/SKILL.md) | Choreograph manga action scenes with clear geography, impact frames, and speed that readers can follow. |
| [monologue-audition-piece-writing](skills/monologue-audition-piece-writing/SKILL.md) | Write an audition monologue with a clear objective, a turn, and actable beats inside two minutes. |
| [newsletter-archive-evergreen-repurposing](skills/newsletter-archive-evergreen-repurposing/SKILL.md) | Repurpose a newsletter archive into evergreen guides, collections, and onboarding paths without spamming readers. |
| [newsletter-reader-survey-feedback](skills/newsletter-reader-survey-feedback/SKILL.md) | Run a newsletter reader survey that yields decisions about topics, format, and pricing instead of vanity data. |
| [newsletter-sponsorship-rate-card](skills/newsletter-sponsorship-rate-card/SKILL.md) | Build a newsletter sponsorship rate card with audience data, placements, pricing, and editorial boundaries. |
| [newsletter-subject-line-testing](skills/newsletter-subject-line-testing/SKILL.md) | Test newsletter subject lines with controlled variables, adequate samples, and metrics beyond open rate. |
| [newsletter-welcome-sequence-design](skills/newsletter-welcome-sequence-design/SKILL.md) | Design a newsletter welcome sequence that orients new subscribers, delivers best work, and invites a first reply. |
| [newspaper-strip-daily-gag-writing](skills/newspaper-strip-daily-gag-writing/SKILL.md) | Write daily newspaper-style comic strips with a setup, escalation, and final-panel punch that works at small size. |
| [niche-b2b-newsletter-briefing-format](skills/niche-b2b-newsletter-briefing-format/SKILL.md) | Format a niche B2B newsletter briefing that busy professionals can scan, trust, and forward to colleagues. |
| [noir-detective-voice-writing](skills/noir-detective-voice-writing/SKILL.md) | Write a hard-boiled detective narrator whose metaphors, moral code, and blind spots drive the investigation. |
| [nonfiction-book-proposal-package](skills/nonfiction-book-proposal-package/SKILL.md) | Build a nonfiction book proposal with overview, audience, comparable titles, chapter outline, and sample chapters. |
| [paid-newsletter-value-proposition](skills/paid-newsletter-value-proposition/SKILL.md) | Define a paid newsletter value proposition with a clear reader, promise, cadence, and reason to pay now. |
| [podcast-fiction-episode-scripting](skills/podcast-fiction-episode-scripting/SKILL.md) | Script a fiction podcast episode with audio-first scenes, distinct voices, and sound cues that carry the story. |
| [print-on-demand-paperback-proofing](skills/print-on-demand-paperback-proofing/SKILL.md) | Proof a print-on-demand paperback for trim, margins, image resolution, and binding before readers order copies. |
| [romantasy-power-romance-balance](skills/romantasy-power-romance-balance/SKILL.md) | Balance romantasy so the love story and the power struggle change each other in every act. |
| [series-bible-continuity-tracking](skills/series-bible-continuity-tracking/SKILL.md) | Maintain a series bible tracking characters, timelines, world rules, and promises across books or seasons. |
| [sestina-endword-rotation](skills/sestina-endword-rotation/SKILL.md) | Write a sestina by choosing six end-words that can rotate through thirty-nine lines without exhausting their meanings. |
| [short-film-ten-minute-script](skills/short-film-ten-minute-script/SKILL.md) | Write a ten-minute short film script with one location, a visual turning point, and an ending that reframes the opening. |
| [silent-comic-visual-narration](skills/silent-comic-visual-narration/SKILL.md) | Tell a silent comic story through gesture, staging, and panel rhythm without dialogue or captions. |
| [sitcom-pilot-ensemble-setup](skills/sitcom-pilot-ensemble-setup/SKILL.md) | Write a sitcom pilot that establishes an ensemble, a comic premise engine, and relationships worth returning to. |
| [slipstream-fiction-genre-blending](skills/slipstream-fiction-genre-blending/SKILL.md) | Blend slipstream fiction genres so the strangeness unsettles reality without collapsing into incoherence. |
| [solarpunk-optimistic-futures](skills/solarpunk-optimistic-futures/SKILL.md) | Write solarpunk futures where hopeful technology, repair culture, and community governance create real conflict. |
| [space-opera-fleet-politics](skills/space-opera-fleet-politics/SKILL.md) | Design space-opera fleet politics where logistics, ranks, and rival houses shape battles and betrayals. |
| [stage-play-two-hander-structure](skills/stage-play-two-hander-structure/SKILL.md) | Structure a two-hander stage play where two actors, one space, and shifting power sustain a full evening. |
| [tv-episode-cold-open-teaser](skills/tv-episode-cold-open-teaser/SKILL.md) | Write a television cold open that hooks viewers, states the episode's problem, and earns the title sequence. |
| [villanelle-refrain-engineering](skills/villanelle-refrain-engineering/SKILL.md) | Engineer a villanelle whose two refrains change meaning across nineteen lines instead of merely repeating. |
| [webcomic-update-schedule-sustainability](skills/webcomic-update-schedule-sustainability/SKILL.md) | Build a sustainable webcomic update schedule that protects quality, health, and reader trust over years. |

### Indonesian UMKM & local service business specialties (50)

| Skill | What it does |
|---|---|
| [agen-gas-lpg-resmi-layanan](skills/agen-gas-lpg-resmi-layanan/SKILL.md) | Run an authorized LPG agent or sub-agent service with correct subsidized-gas allocation, cylinder safety checks, and clear queues. |
| [agen-perbankan-laku-pandai-layanan](skills/agen-perbankan-laku-pandai-layanan/SKILL.md) | Serve as a branchless banking agent with customer privacy, PIN safety, cash limits, and daily settlement. |
| [agen-ppob-pulsa-token-listrik](skills/agen-ppob-pulsa-token-listrik/SKILL.md) | Operate a PPOB counter for pulsa, electricity tokens, and bill payments with balance control and proof-of-payment discipline. |
| [antar-jemput-sekolah-berlangganan](skills/antar-jemput-sekolah-berlangganan/SKILL.md) | Run a school shuttle subscription with fixed routes, child handover rules, and parent communication. |
| [anyaman-bambu-kerajinan-jual](skills/anyaman-bambu-kerajinan-jual/SKILL.md) | Sell woven bamboo crafts with material treatment, consistent sizing, and buyer-specific designs. |
| [ayam-petelur-skala-rumahan](skills/ayam-petelur-skala-rumahan/SKILL.md) | Raise a small laying-hen flock for egg sales with feed conversion tracking and flock health routines. |
| [beras-kemasan-merek-sendiri-umkm](skills/beras-kemasan-merek-sendiri-umkm/SKILL.md) | Pack rice under your own small brand with consistent quality, accurate net weight, and shop-ready labels. |
| [bibit-buah-pekarangan-jual](skills/bibit-buah-pekarangan-jual/SKILL.md) | Propagate and sell fruit seedlings with true-to-type grafting, hardening, and planting guidance. |
| [bimbel-rumahan-sd-smp](skills/bimbel-rumahan-sd-smp/SKILL.md) | Run a home tutoring center for elementary and junior-high students with diagnostics, parent reports, and class limits. |
| [bordir-logo-seragam-komputer](skills/bordir-logo-seragam-komputer/SKILL.md) | Offer computerized logo embroidery with digitizing approval, stitch-count pricing, and garment handling care. |
| [buku-kasbon-piutang-warung](skills/buku-kasbon-piutang-warung/SKILL.md) | Manage warung customer credit with a clear kasbon book, limits, and kind but firm collection. |
| [distributor-snack-titip-warung](skills/distributor-snack-titip-warung/SKILL.md) | Place packaged snacks in small shops on consignment with visit cycles, stale-stock rotation, and honest settlement. |
| [foto-wisuda-keluarga-layanan](skills/foto-wisuda-keluarga-layanan/SKILL.md) | Offer graduation family photo sessions with shot lists, delivery timelines, and print or file packages. |
| [grosir-sembako-rute-kunjungan-warung](skills/grosir-sembako-rute-kunjungan-warung/SKILL.md) | Supply small shops on a fixed sembako route with order books, credit limits, and expiry control. |
| [grosir-telur-ayam-sortir-kemasan](skills/grosir-telur-ayam-sortir-kemasan/SKILL.md) | Sort, grade, and pack eggs for wholesale buyers with breakage control and daily price updates. |
| [henna-pengantin-jasa-lokal](skills/henna-pengantin-jasa-lokal/SKILL.md) | Provide bridal henna services with design references, natural paste safety, and drying-time instructions. |
| [hidroponik-sayur-jual-lokal](skills/hidroponik-sayur-jual-lokal/SKILL.md) | Sell hydroponic greens locally with nutrient discipline, harvest scheduling, and restaurant or household buyers. |
| [internet-rt-rw-kemitraan-legal](skills/internet-rt-rw-kemitraan-legal/SKILL.md) | Build neighborhood internet service through a legal ISP partnership with fair-use pricing and support SOPs. |
| [jamur-tiram-rumahan-pemasaran](skills/jamur-tiram-rumahan-pemasaran/SKILL.md) | Grow oyster mushrooms at home with sterile baglog handling, humidity control, and same-day buyers. |
| [jasa-giling-padi-keliling](skills/jasa-giling-padi-keliling/SKILL.md) | Offer mobile rice milling to farmers with transparent rendemen, queue scheduling, and machine maintenance. |
| [jasa-pindahan-pickup-lokal](skills/jasa-pindahan-pickup-lokal/SKILL.md) | Move household goods locally with inventory lists, packing options, and damage responsibility agreed upfront. |
| [kasir-shift-serah-terima-kas](skills/kasir-shift-serah-terima-kas/SKILL.md) | Hand over cashier shifts with counted cash, payment-method reconciliation, and signed variance notes. |
| [katering-harian-anak-kos-karyawan](skills/katering-harian-anak-kos-karyawan/SKILL.md) | Run a daily meal subscription for boarding-house residents and workers with rotating menus, prepaid balances, and low waste. |
| [katering-nasi-box-kantor](skills/katering-nasi-box-kantor/SKILL.md) | Plan, cost, and deliver office rice-box catering orders with consistent portions, food safety, and on-time handover. |
| [kios-tani-pupuk-obat-tanaman](skills/kios-tani-pupuk-obat-tanaman/SKILL.md) | Run a farm-input kiosk selling fertilizer and crop protection with label guidance and safe storage. |
| [kompos-kotoran-ternak-kemasan](skills/kompos-kotoran-ternak-kemasan/SKILL.md) | Turn livestock manure into packaged compost with maturity testing, odor control, and honest nutrient claims. |
| [konsinyasi-titip-jual-toko-lokal](skills/konsinyasi-titip-jual-toko-lokal/SKILL.md) | Place products on consignment in local shops with written terms, stock cards, and settlement discipline. |
| [konveksi-seragam-sekolah-kantor](skills/konveksi-seragam-sekolah-kantor/SKILL.md) | Produce school and office uniforms in batches with size charts, fabric approval, and deadline control. |
| [kurir-motor-antar-paket-sekota](skills/kurir-motor-antar-paket-sekota/SKILL.md) | Run a same-city motorcycle courier service with zone pricing, package proof, and fragile-item rules. |
| [label-pangan-rumahan-pirt](skills/label-pangan-rumahan-pirt/SKILL.md) | Prepare home-food labels and PIRT or related permits with ingredient honesty and batch traceability. |
| [lapak-buah-musiman-pinggir-jalan](skills/lapak-buah-musiman-pinggir-jalan/SKILL.md) | Sell seasonal fruit from a roadside stall with ripeness grading, honest scales, and fast markdowns. |
| [lapak-sayur-pasar-pagi](skills/lapak-sayur-pasar-pagi/SKILL.md) | Run a morning vegetable stall with subuh buying, trimming loss control, and same-day sell-through pricing. |
| [lele-kolam-terpal-panen-jual](skills/lele-kolam-terpal-panen-jual/SKILL.md) | Grow catfish in tarpaulin ponds with stocking density control, feed records, and harvest buyers lined up early. |
| [les-musik-rumahan-anak](skills/les-musik-rumahan-anak/SKILL.md) | Teach home music lessons for children with practice plans, instrument readiness, and parent progress updates. |
| [mua-pengantin-paket-lokal](skills/mua-pengantin-paket-lokal/SKILL.md) | Offer bridal makeup packages with trial sessions, hygiene, timeline, and touch-up kit clarity. |
| [negosiasi-sewa-kios-ruko](skills/negosiasi-sewa-kios-ruko/SKILL.md) | Negotiate shop and kiosk rent with location value checks, contract clauses, and total occupancy cost. |
| [pasang-cctv-rumah-toko](skills/pasang-cctv-rumah-toko/SKILL.md) | Install CCTV for homes and shops with camera placement, storage sizing, and privacy-respecting angles. |
| [photobooth-sewa-acara-lokal](skills/photobooth-sewa-acara-lokal/SKILL.md) | Rent a photobooth for local events with template design, print supplies, attendant, and queue flow. |
| [produksi-hijab-rumahan-jahit](skills/produksi-hijab-rumahan-jahit/SKILL.md) | Produce hijabs at home with fabric consistency, neat hemming, size variants, and reseller-ready packing. |
| [qris-warung-rekonsiliasi-harian](skills/qris-warung-rekonsiliasi-harian/SKILL.md) | Accept QRIS at a warung with correct merchant setup, daily settlement checks, and scam-proof confirmation. |
| [rental-mobil-lokal-driver-lepas-kunci](skills/rental-mobil-lokal-driver-lepas-kunci/SKILL.md) | Rent cars locally with or without driver using identity checks, condition photos, fuel rules, and clear damage terms. |
| [rental-playstation-game-center](skills/rental-playstation-game-center/SKILL.md) | Operate a PlayStation rental or game center with hourly pricing, controller care, and age-appropriate game rules. |
| [rental-sound-system-acara-kecil](skills/rental-sound-system-acara-kecil/SKILL.md) | Rent small-event sound systems with venue power checks, operator options, and backup cables and microphones. |
| [servis-tv-audio-elektronik-rumahan](skills/servis-tv-audio-elektronik-rumahan/SKILL.md) | Repair TVs and home audio with diagnostic fees, spare-part approval, and warranty terms in writing. |
| [sewa-kostum-adat-sanggar](skills/sewa-kostum-adat-sanggar/SKILL.md) | Rent traditional costumes from a sanggar with sizing, cleaning, deposit, and cultural accuracy notes. |
| [sewa-traktor-jasa-olah-lahan](skills/sewa-traktor-jasa-olah-lahan/SKILL.md) | Rent tractor services for land preparation with per-hectare pricing, operator skill, and fuel accounting. |
| [souvenir-pernikahan-produksi-lokal](skills/souvenir-pernikahan-produksi-lokal/SKILL.md) | Make wedding souvenirs locally with sample approval, name-date accuracy, and bulk packing deadlines. |
| [stok-opname-bulanan-toko-kecil](skills/stok-opname-bulanan-toko-kecil/SKILL.md) | Run monthly stock counts in a small shop with blind counts, variance investigation, and expiry checks. |
| [usaha-es-batu-kristal-distribusi](skills/usaha-es-batu-kristal-distribusi/SKILL.md) | Operate a crystal ice cube distribution route with hygienic handling, melt-loss control, and reseller pricing tiers. |
| [warnet-komputer-sewa-jam](skills/warnet-komputer-sewa-jam/SKILL.md) | Run an internet cafe with hourly billing, PC maintenance, and safe browsing rules for students and workers. |
