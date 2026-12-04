# dodul design notes

These design notes explain why dodul keeps its invoice total report sorted, small and free of runtime dependencies.

Goal: invoice total for monetary amounts. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- A symbol like $ is shared by many currencies, so this case is handled explicitly.
