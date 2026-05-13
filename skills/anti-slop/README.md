# /anti-slop

Strip AI-generated patterns from any content. 22 hard rules with a mandatory self-audit pass.

## What it catches

Contrast framing (all variants), em dashes, dramatic fragments, throat-clearing, corporate filler, -ing verb spam, Rule of Three overload, symbolic vagueness, fabricated examples, crutch phrases, formulaic openers, uniform structure, unsourced stats, generic product references, product-first framing, robotic cadence, pseudo-insight framing ("the gap," "the real X"), lazy generalizations ("most teams"), anaphoric stacking ("No X. No Y. No Z."), engagement-bait closers, theatrical metaphors, and bow-tie closers.

Rules match against **concepts, not word lists**. The examples in each rule are illustrative. If a sentence has the same structural pattern or rhetorical function as the examples, it violates the rule even if the specific words differ.

## Features

- Optional Octave brand voice integration (rules always override brand voice)
- Mandatory second pass self-audit catches slop introduced during rewriting
- Works on any content: LinkedIn posts, emails, blog posts, sales copy, landing pages

## Install

Copy `SKILL.md` into your project:

```
.claude/skills/anti-slop/SKILL.md
```

Or download `anti-slop.skill` and drop it into your workspace.

## Usage

```
/anti-slop <paste content or describe where it is>
```
