# vuqat design notes

These design notes explain why vuqat keeps its table sort report sorted, small and free of runtime dependencies.

Goal: table sort for HTML pages. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Inline event handlers block a strict content security policy, so this case is handled explicitly.
