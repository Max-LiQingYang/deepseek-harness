# Agent Note: Raw prompt sections for generated SDK text

Status: implemented

English | [中文](2026-08-20-tools-sdk-raw-section.zh.md)

## Problem

Code Mode renders every visible tool's schema description into the generated `tools:sdk` prompt section as JSDoc. The section is a normal prompt section, so `renderPrompt`'s strict interpolator scanned that generated text for `{{variable}}` references. Any tool description containing a literal `{{…}}` group — for example a `graph` tool documenting its own `{{dotted.state.path}}` template syntax — then failed the whole run with `malformed prompt variable reference "{{dotted.state.path}}" in section "tools:sdk"` before any model request. Tool descriptions are third-party plugin text, not authored prompt templates, and section text had no escape syntax for literal braces.

## Decision

`PromptSection` gains an optional `raw` flag: a raw section is emitted byte-verbatim at render — `renderPrompt` skips interpolation for it entirely. The Code Mode SDK section (`tools:sdk`) registers `raw: true`; the flag flows through assembly on `AssembledSection.raw`, so a waterfall listener that replaces the assembly still carries it. Authored sections (persona, tool guidance) stay strict: `raw` is opt-in and the strictness contract for templates is unchanged.

## Alternatives considered

**Escape `{{` inside the codegens** (`docLines` and friends). Rejected: it would cover descriptions only — exotic property names and enum/const string values rendered as quoted JSON would still form `{{…}}` groups and break, and a whole-text post-escape would corrupt legitimate generated braces.

**Special-case the section by name in `renderPrompt`.** Rejected: `tools:sdk` is one instance of a general class — any generated section embedding third-party text has the same hazard, and a name list is unmaintainable.

**Inline escape syntax for braces in section text.** Rejected: it solves nothing for generated text (the SDK renderer would have to escape every tool description anyway), and the persona contract explicitly stays strict.

## Consequences

Code Mode survives arbitrary tool descriptions: `{{…}}` in a description is now model-visible literal text instead of a run failure. Existing deployments see byte-identical prompts, because raw emission changes nothing when no `{{…}}` is present. `raw` is a section-registration property, so other generated sections can opt in the same way.

## Testing

Unit tests pin the renderer contract: a raw section emits complete `{{…}}` groups verbatim, a normal section next to a raw one still interpolates, and the flag survives assembly. The code-mode spec registers a tool whose description contains `{{dotted.state.path}}` and asserts `renderPrompt` succeeds with the literal text in the SDK section. Existing keyless snapshots pinning the SDK text stay green — unchanged tool sets produce byte-identical output.
