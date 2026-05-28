# Workflow

## Process Flow

```dot
digraph spec_reviewer {
    "Locate spec file" [shape=box];
    "Read spec end-to-end" [shape=box];
    "Read rubric.md" [shape=box];
    "Score each of 7 dimensions\n(quote evidence per deduction)" [shape=box];
    "Sum total + assign grade" [shape=box];
    "Draft per-dimension suggestions\n(quote → problem → rewrite)" [shape=box];
    "Pick Top 3 priorities" [shape=box];
    "Determine output language\n(see language_policy.md)" [shape=box];
    "Emit report using matching template" [shape=doublecircle];

    "Locate spec file" -> "Read spec end-to-end";
    "Read spec end-to-end" -> "Read rubric.md";
    "Read rubric.md" -> "Score each of 7 dimensions\n(quote evidence per deduction)";
    "Score each of 7 dimensions\n(quote evidence per deduction)" -> "Sum total + assign grade";
    "Sum total + assign grade" -> "Draft per-dimension suggestions\n(quote → problem → rewrite)";
    "Draft per-dimension suggestions\n(quote → problem → rewrite)" -> "Pick Top 3 priorities";
    "Pick Top 3 priorities" -> "Determine output language\n(see language_policy.md)";
    "Determine output language\n(see language_policy.md)" -> "Emit report using matching template";
}
```

## Locating the Spec

In priority order:

1. The user pasted a path or content explicitly — use that.
2. A file matching `docs/superpowers/specs/*-design.md` was written or edited earlier in this turn — review the most recent one.
3. The most recently modified file matching that glob in the current repo (use Glob, sort by mtime).
4. If none found, ask the user for the path. Do not guess.
