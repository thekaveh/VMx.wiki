# 6.2.1. ViewModel Families

## 6.2.1.1. When To Use It

The core VM hierarchy stays intentionally small. Most design choices reduce to
one question: what kind of ownership and navigation relationship does this VM
have with its children, if any?

Use this page when you have decided the problem is fundamentally about VM shape
and need to choose the right family before dropping to a specific primitive
page.

<img src="/thekaveh/VMx/wiki/assets/diagrams/viewmodel-families.svg" alt="ViewModel Families Map" class="vmx-diagram" />

<p>
  <a href="/thekaveh/VMx/wiki/assets/diagrams/viewmodel-families.svg">SVG</a>
  &middot;
  <a href="/thekaveh/VMx/wiki/assets/diagrams/viewmodel-families.png">PNG</a>
</p>

## 6.2.1.2. Shape And Ownership

The family map is the quickest ownership comparison:

| Family                                               | Best fit                              | Owns children                      | Owns selection                     | Child shape                |
| ---------------------------------------------------- | ------------------------------------- | ---------------------------------- | ---------------------------------- | -------------------------- |
| [Component](Component-Family)                     | Addressable leaf                      | No                                 | Through parent only                | None                       |
| [Composite](Composite-Family)                     | Ordered selectable collection         | Yes                                | Yes (`Current`)                    | Homogeneous                |
| [Group](Group-Family)                             | Ordered peer collection               | Yes                                | No                                 | Homogeneous                |
| [Aggregate](Aggregate-Family)                     | Fixed dashboard/workspace shell       | Yes                                | No                                 | Heterogeneous, fixed arity |
| [Hierarchical](Hierarchical-Family)               | Recursive tree                        | No (consumer owns child lifetimes) | Consumer-defined (`TreeSelection`) | Recursive homogeneous      |
| [Forwarding & Wrapper](Forwarding-Wrapper-Family) | Instrumentation or selective override | Wraps inner VM                     | Inherited                          | Same as wrapped VM         |

`ReadonlyComponentVM` belongs to the Component family, and
`FilteredCompositeVM` is a view over a composite. `AsyncResourceVM` is a
component VM documented with the
[[State & Reactive Helpers|State-Reactive-Helpers]]. `FormVM`,
`DiscriminatorVM`, `ModalVM`, `NotificationVM` and `ConfirmationVM` are not tree
nodes. They are documented with the
[[Specialized ViewModels & Coordinators|Specialized-ViewModels-Coordinators]].

## 6.2.1.3. Lifecycle And Messaging

- Use the smallest primitive that matches the ownership model.
- Compose the shipped VM types where they fit. To add domain state or
  properties to a leaf, derive from the component base, not from a sealed
  concrete leaf such as C# `ComponentVM`.
- `Type` only describes a VM's kind. The C# and Swift component bases report
  `Component`, and so do Python `ComponentVM` and `ComponentVMOf`, so a leaf
  needs no `Type` member. A TypeScript `ComponentVMBase` subclass declares the
  `type` getter until TypeScript 4.0.
- Reach for specialized helpers only when the workflow itself is the primitive,
  not just a property on a leaf or container.

At the family-selection level, the key lifecycle question is which VM owns
children directly and therefore owns their construction, destruction, and
property-change propagation. A hierarchical node does not own its children
(see [[Hierarchical|Hierarchical-Family]]). The linked family pages cover
those rules in detail.

Every family that exposes disposal follows one shared at-most-once rule; parent
cascades remain depth-first. See the [[Disposal Contract|Disposal-Contract]].

In Rust, a container with background children stays Constructing until those
children settle. This applies to composites, groups, and aggregates. Thus
`construct()` can return `Ok` while the container is still transient. A
background child failure rolls the container back and arrives on its
`background_errors()` stream (spec/11 §2).

## 6.2.1.4. Cross-Language Surface

The conceptual family map is shared across all five source flavors. The main
cross-language differences are the usual casing rules and the modeled-type
spellings called out on each concrete page.

## 6.2.1.5. Example

A practical decision path for common cases:

- choose [[Component|Component-Family]] for a leaf that owns one model or one
  view concern
- choose [[Composite|Composite-Family]] when you need an ordered collection
  with a current child
- choose [[Aggregate|Aggregate-Family]] when the parent owns a fixed set of
  heterogeneous child roles
- choose [[Hierarchical|Hierarchical-Family]] when the VM tree is recursive

[[Choosing A Type|Choosing-A-Type]] extends this path to every shipped
view-model, helper and collection type.

The flagship Notes Workspace portfolio exercises most of the family map:

- `CompositeVM` for the notes list and tab-like current selection
- `AggregateVM6` for the workspace shell
- `ComponentVM` leaves for notes, status, and capability actions
- `FormVM`, `DiscriminatorVM`, and `NotificationVM` in the editor and
  notifications flows

The notebooks tree differs by flavor.
[[Hierarchical Family|Hierarchical-Family#6278-example]] describes which
showcases use `HierarchicalVM` nodes and which use flat adapters.

## 6.2.1.6. Common Pitfalls

- Choosing a larger container primitive before checking whether a leaf or
  simpler list shape already fits.
- Treating wrapper or specialized primitives as replacements for the core
  ownership families.
- Reading the Notes Workspace examples as the only allowed shape rather than one
  worked example portfolio.

## 6.2.1.7. Related Primitives

- [[Specialized ViewModels & Coordinators|Specialized-ViewModels-Coordinators]]
- [[Command Families|Command-Families]]
- [[Builders, Collections & Tree Utilities|Builders-Collections-Tree-Utilities]]
- [[VM Collection Contract|VM-Collection-Contract]]
