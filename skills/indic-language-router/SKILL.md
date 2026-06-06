# Indic Language Router

## Purpose
Provide a blank scaffold for routing Indic-language inputs to the right downstream language or register skill.

## When to Use
Use when an input may contain Indic languages, Romanized text, or mixed-language content and needs routing before deeper processing.

## Inputs
- User text or document excerpt.
- Optional locale, script, or task hints.

## Outputs
- Selected language/register route.
- Notes for downstream skills.

## Procedure
1. Inspect script, vocabulary, and user context.
2. Identify likely language, register, and mixed-language segments.
3. Route to the most specific downstream skill.
4. Preserve uncertain cases for review.

## Constraints
- Keep named entities unchanged.
- Do not translate or normalize unless downstream routing requires it.
- Mark ambiguity instead of guessing silently.

## Resources
- `resources/register-examples.md`
- `resources/entity-preservation.md`

## Acceptance Criteria
- Route decision is explicit.
- Ambiguity and confidence notes are present.
- Entity preservation requirements are carried forward.
