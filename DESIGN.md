# dodil design notes

These design notes explain why dodil keeps its array mixed report sorted, small and free of runtime dependencies.

Covers array mixed for TOML files. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently, so this case is handled explicitly.
