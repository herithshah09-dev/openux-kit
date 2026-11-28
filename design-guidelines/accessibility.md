# Accessibility Guidelines

OpenUX Kit treats accessibility as a design requirement, not a final visual check.

## Colour and contrast
- Use WCAG contrast ratios as a baseline: 4.5:1 for normal text and 3:1 for large text.
- Aim for 3:1 contrast for meaningful UI boundaries and graphical objects.
- Never use colour as the only way to communicate status, errors, or selection.
- Pair colour with text, icons, patterns, or other visual cues.

## Keyboard access
- All interactive controls should be reachable using a keyboard.
- Keep focus order logical and predictable.
- Show a clearly visible focus indicator.
- Do not create keyboard traps.

## Labels and instructions
- Give form controls persistent, programmatically associated labels.
- Do not rely on placeholder text as the only label.
- Explain required formats and errors in plain language.
- Identify errors in text and explain how to correct them.

## Review checklist
- [ ] Text contrast has been checked.
- [ ] Focus is visible.
- [ ] Controls have clear names and labels.
- [ ] Errors are described in text.
- [ ] Status is not communicated by colour alone.
- [ ] Keyboard interaction has been considered.

## References
- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- WAI guidance: https://www.w3.org/WAI/
