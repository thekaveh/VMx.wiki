# 8.6. Global Search & Token Paging

Global all-notes search is the scenario path that demonstrates
`TokenPagedComposition` beyond the simpler fixed-page notes list.

## What It Proves

- forward-only token paging through repository-backed search
- search results that are independent of the currently focused notebook
- source-change refresh with an unchanged search term before token paging reads
  the new filtered projection
- the same conceptual flow across C#, Python, TypeScript, and Swift

## Where It Lives

- C#:
  `ViewModels/GlobalSearchVM.cs` in the Avalonia flagship
- Python:
  `viewmodels/global_search_vm.py` in the Textual flagship
- TypeScript:
  `viewmodels/globalSearchVM.ts` in the React flagship
- Swift:
  `Sources/NotesShowcaseCore/ViewModels/` in the Swift flagship core target

Use the per-flavor READMEs and source tree for the exact repository method names
and host wiring:
C#,
Python,
TypeScript,
Swift.

## Related Reading

- [[Notes Workspace|8-3-Notes-Workspace]]
- [[State & Reactive Helpers|6-5-State-Reactive-Helpers]]
- [[Builders, Collections & Tree Utilities|6-7-Builders-Collections-Tree-Utilities]]
