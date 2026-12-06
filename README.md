<div align="center">

# Griot

**AI-powered portfolio platform for African developers.**
Turns GitHub repositories, app links and profile data into a shareable professional page.

**Status:** 🟡 In development

</div>

## The problem

Many developers have real work scattered across GitHub, app stores and personal links, with no story that ties it together. Recruiters skim; scattered proof gets missed.

## The solution

Griot gathers that proof in one place and uses AI to help write sharper bios, project descriptions and public pages. The AI supports the narrative; the user's real work stays the source of truth.

## Features

- GitHub profile aggregation
- AI bio generation with Claude
- Project description assistant
- Public profile pages optimized for quick recruiter scanning
- Shareable links
- OAuth sign-in

## Architecture

```mermaid
flowchart LR
    U[Developer] -->|OAuth| A[Next.js app]
    A --> G[GitHub API<br/>repos & activity]
    A --> C[Claude API<br/>bio & project copy]
    A <--> S[(Supabase<br/>profiles · projects · RLS)]
    A --> P[Public page<br/>shareable link]
```

## Tech stack

Next.js 14 · TypeScript · Supabase · Claude API

## My role

Product concept, branding, AI workflow design, database design and full-stack development.

## Next steps

- Import apps from the App Store and Google Play
- Templates by career goal
- Profile analytics

---

> Source code is private. Contact me for a technical walkthrough: **nourdevtd@gmail.com** · [Portfolio](https://nourdevtd.chariinfo.com/)
