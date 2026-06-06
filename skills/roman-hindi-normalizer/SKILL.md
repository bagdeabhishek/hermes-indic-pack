# Roman Hindi Normalizer

## Purpose
Provide a blank scaffold for normalizing Romanized Hindi while preserving meaning, entities, and user intent.

## When to Use
Use when Hindi appears in Roman script and needs cleanup, standardization, or preparation for downstream processing.

## Inputs
- Romanized Hindi text.
- Optional target normalization style.
- Optional entity and terminology constraints.

## Outputs
- Normalized Roman Hindi text or notes for downstream conversion.
- Preserved entities and uncertainty notes.

## Procedure
1. Detect Romanized Hindi words and mixed-language segments.
2. Normalize spelling only where meaning is clear.
3. Preserve entities, technical terms, and user-specific spellings.
4. Flag ambiguous words instead of rewriting aggressively.

## Constraints
- Do not change meaning.
- Do not translate unless explicitly requested.
- Do not modify named entities or identifiers.

## Resources
- `resources/.gitkeep`

## Acceptance Criteria
- Normalized text remains faithful to input.
- Entity preservation is explicit.
- Ambiguous cases are marked or left unchanged.
