# Brand Intelligence — One-name, full-research skill

**Type a company or brand name. The agent runs the complete research workflow.**

Examples:
- `Vietnam Airlines`
- `ITA Airways`
- `Lufthansa`
- `Apple`

The intended behavior is not to return another prompt. The brand name itself triggers entity resolution, live research, official asset discovery, typography verification, Canva font matching, color extraction, industry-specific reference hunting, asset downloading where accessible, and a designer-ready report pack.

## What it produces

When the active AI client has the required tools, the skill creates:

- `BRAND_INTELLIGENCE_REPORT.pdf` — full, cited brand research and asset guide.
- `BRAND_INTELLIGENCE_REPORT.docx` — editable report.
- `DESIGNER_QUICK_REFERENCE.pdf` — compact Canva/design handoff sheet.
- `SOURCES_AND_VERIFICATION.md` — source ledger and evidence grades.
- `ASSET_MANIFEST.csv` — record of each real file retrieved.
- `BRAND_ASSETS/` — verified public assets organized by logo, color, guideline, photography, campaign, and industry type.

It does not invent missing assets or treat publicly viewable material as automatically free to redistribute. If a tool cannot download/export a file, the skill provides the official source and records the limitation.

## Install

This package follows the portable `SKILL.md` Agent Skills structure. Keep the entire `brand-intelligence` folder together; do not install only the main Markdown file if you want its reference guides.

### OpenCode

Project install:

```text
<project>/.opencode/skills/brand-intelligence/
```

Global install:

```text
~/.config/opencode/skills/brand-intelligence/
```

OpenCode also discovers compatible `.claude/skills` and `.agents/skills` folders. The skill directory name determines the skill ID, so keep it as `brand-intelligence`.

### Claude Code

Project install:

```text
<project>/.claude/skills/brand-intelligence/
```

Personal install:

```text
~/.claude/skills/brand-intelligence/
```

Claude Code discovers skills from these folders and can invoke a matching skill automatically. You can also invoke it directly with:

```text
/brand-intelligence Vietnam Airlines
```

For Claude's web app/Cowork, use the account's Skills interface if enabled. Availability and sync options depend on the current Claude account/workspace. The folder paths above are the documented local Claude Code route.

### ChatGPT

ChatGPT skill availability depends on product surface and account/workspace eligibility. When the Skills interface is available, use **Plugins → Skills → Add → Upload from your computer** and select this ZIP. Workspace administrators may control upload/install permissions.

The current ChatGPT Help Center lists Skills for eligible Business, Enterprise, Healthcare, and Edu users; availability is subject to workspace settings. If your personal account does not expose Skills, use one of these fallbacks:

1. Add the full `brand-intelligence` folder as reference material to a ChatGPT Project and tell ChatGPT to follow `SKILL.md` for every standalone brand-name message in that project; or
2. Attach `SKILL.md` at the beginning of a conversation and say: `Use the attached Brand Intelligence skill. A brand name alone means run the full workflow.`

The fallback is not the same as a native installed skill: it depends on the project/conversation retaining the instructions. In a supported native Skills interface, you can invoke it with `@brand-intelligence` and the brand name.

## Requirements for full automation

The agent needs:
- Live web search and page opening for up-to-date brand research.
- Image search or another visual inspection route for visual references.
- File reading/writing and download access for a local asset library.
- PDF/DOCX generation or an equivalent document export tool.

The skill cannot grant missing browser, file-system, or export capabilities. It tells the agent to use the tools already available and to disclose limitations. For best results, enable web search and local file access in the host application.

## One-line use

After installing, send only:

```text
Vietnam Airlines
```

The agent should start the entire workflow automatically. No additional prompt template is required.

If a client does not implicitly select the skill, explicitly invoke it once using its platform convention or say `Use brand-intelligence to research Vietnam Airlines`. After the skill is loaded in a persistent project/session, the brand name alone should be enough.

## Files

- `SKILL.md` — execution instructions and automatic trigger behavior.
- `references/` — evidence, research, typography, logo, industry, and report procedures.
- `templates/asset-manifest.csv` — reusable asset-tracking structure.

## Important

The accompanying Brand 2 ZIP was used only as a structural reference for the report's sections (overview/voice, logo system/usage rules, semantic color roles/contrast, and typography/hierarchy). Its sample colors, fonts, logo, mission, and claims are not transferable brand facts. CSS, JavaScript, HTML, Tailwind, and implementation files were intentionally excluded.
