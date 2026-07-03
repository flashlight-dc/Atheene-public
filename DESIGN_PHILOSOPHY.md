# Design Philosophy

The principles that guide how Atheene looks, reads, and feels.

## Core Principles

### 1. Accessibility First

Legislation should be readable by everyone. That means:

- **Plain language over legalese.** If a summary requires a dictionary, it fails. Every bill summary is written to be understood on a commute.
- **Readable typography.** Cormorant Garamond for headings brings warmth and authority. Source Sans 3 for body text ensures clarity at small sizes on any screen.
- **High contrast.** Light theme with near-black text on cream/white backgrounds. No low-contrast text, no eye strain.

### 2. Non-Partisan Presentation

We present bills and voting records as they are. No outrage-bait headlines, no ideological framing, no telling you what to think. The judgment is yours.

- No party-based color coding or visual bias
- Neutral language in all summaries and UI copy
- Facts first, analysis optional

### 3. Respect the User's Time

Civic engagement shouldn't require hours of research. Atheene is built to get you from "what's happening?" to "I understand" as quickly as possible.

- Concise summaries, not essays
- Fast search with relevant results
- Clean, uncluttered interface

### 4. Light Theme

Atheene uses a light color palette intentionaly:

| Token | Hex | Usage |
|-------|-----|-------|
| Background | `#F9F5F0` | Page backgrounds |
| Surface | `#FFFFFF` | Cards, dialogs |
| Primary text | `#27292C` | Headings, body |
| Secondary text | `#6B7280` | Captions, metadata |
| Accent | `#C8CFCF` | Subtle highlights |
| Success | `#4ADE80` | Positive indicators |
| Borders | `#D1D5DB` | Dividers, input borders |

Light themes convey openness and transparency — values core to Atheene's mission. Dark themes can feel opaque or entertainment-focused, which works against the goal of neutral, accessible civic information.

### 5. Thoughtful Community, Not Social Media

The Atheene community is built for discourse, not dopamine. No endless scroll, no algorithmic feeds, no outrage optimization. Just bills, summaries, and space to discuss them.

## Visual Identity

- **Typography:** Cormorant Garamond (serif, headings) + Source Sans 3 (sans-serif, body)
- **Surfaces:** Glass-morphism cards with subtle backdrop blur on white backgrounds
- **Motion:** Restrained. Page fade-in, staggered word animations on the hero, subtle float-ups. No flashy transitions.

## Information Architecture

- **Bills** are the core entity. Everything — members, community posts, search — connects back to bills.
- **Members** are presented through their legislative actions, not their biographies.
- **Community** is bill-anchored. Discussion starts from legislation, not personality.
