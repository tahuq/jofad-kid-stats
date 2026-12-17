# jofad-kid-stats design notes

These design notes explain why jofad-kid-stats keeps its kid stats report sorted, small and free of runtime dependencies.

Goal: kid stats for JSON Web Tokens. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Clock skew between issuer and verifier needs a small leeway, so this case is handled explicitly.
