# 6.1. Framework Primitives

VMx is one language-neutral framework surface in five idiomatic source
flavors. These pages map that surface. Each page tells which primitive to use,
what it owns, and how it takes part in lifecycle and messaging. It also tells
where the Notes Workspace examples use the primitive.

## 6.1.1. Choose A Page

Choose the VM shape that owns the concern first. Then add behavior, helpers,
and services:

- [[ViewModel Families|ViewModel-Families]]: the VM shapes. These are
  the component, aggregate, group, composite, hierarchical, and
  forwarding-wrapper families, and the specialized workflow VMs such as
  `FormVM` and `ModalVM`.
- [[Choosing A Type|Choosing-A-Type]]: one decision tree and
  one comparison table for the shipped view-model, helper and collection types.
- [[Command Families|Command-Families]]: executable, bindable behavior and
  its decorators.
- [[Capability Families|Capability-Families]]: opt-in behavior interfaces
  such as selection, expansion, and paging.
- [[State & Reactive Helpers|State-Reactive-Helpers]]: async resources,
  delayed work, search, derived values, and expansion state.
- [[Services, Messages & Dispatching|Services-Messages-Dispatching]]: the
  message hub, hub transactions, dispatchers, and host wiring.
- [[Builders, Collections & Tree Utilities|Builders-Collections-Tree-Utilities]]:
  construction, observable and serviced collections, paging compositions, and
  tree traversal.
- [[Disposal Contract|Disposal-Contract]]: what disposal releases for each
  type, and the differences between flavors.
- [[VM Collection Contract|VM-Collection-Contract]]: the ordered child
  collection that composites and groups share.
- [[Patterns And Anti-Patterns|Patterns-And-Anti-Patterns]]: misuses with
  their shipped replacements and checked snippets, and the patterns that the
  primitives support.

## 6.1.2. Cross-Language Surface

The concepts have the same meaning in every flavor. Only their spelling follows
the language idiom, as
[[Cross-Language Naming|Cross-Language-Naming]] shows. The
Rust parity ledger (`docs/maintenance/2026-07-16-rust-capability-parity.md`)
lists the open Rust items and the recorded differences.
