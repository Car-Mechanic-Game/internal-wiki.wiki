This covers turning an imported car model into a fully working car with removable/installable parts. Relevant classes: `ACMCarActor`, `ACMPartActor`, `UCMCarPartManagerComponent`, `UCMPartDefinition`, `UCMPartVariant`, `ACMPartPropActor`.

## 1. Prerequisites: register GameplayTags

Part identity (`PartId`, `Category`, `VariantId`) uses `FGameplayTag`, not plain text. Before creating any data assets, register the tags you'll need under **Project Settings → Gameplay Tags** (or a tag table), e.g.:

- `Part.Bumper.Front`, `Part.Bumper.Rear`, `Part.Wheel.FrontLeft`, `Part.Wheel.FrontRight`, ... (used as `PartId` and/or `Category`)
- `PartVariant.Stock`, `PartVariant.Sport`, ... (used as `VariantId`)

New parts/variants need their tags registered as you go — this doesn't happen automatically from typing a name into a field.

## 2. Set up the car Blueprint

1. Import the car model as normal.
2. Create a Blueprint whose parent class is `ACMCarActor` (gives you a `ChassisMesh` root and a `UCMCarPartManagerComponent` automatically). Re-parenting an existing static-mesh car Blueprint works too, but watch for a root-component conflict between your existing root mesh and `ACMCarActor`'s own `ChassisMesh` — you'll likely need to re-assign the car shell mesh onto the inherited `ChassisMesh` component afterward.
   - If reparenting is too fiddly for now, adding a `UCMCarPartManagerComponent` directly onto your existing Blueprint (any parent class) also works — you just lose `Rule_Environment` (jacked-up/engine-off) gating, since it specifically casts to `ACMCarActor`.

## 3. Break the car into parts

For each part that should be independently removable/installable (bumper, wheel, hood, etc.):

1. Add a **Child Actor Component** to the car Blueprint, Child Actor Class = `CMPartActor`, attached under the same parent (usually the chassis) at the part's correct transform.
2. On that Child Actor Component's template, set **Part Definition** and **Initial Variant** (see steps 4-5 for creating these).
3. Delete the original static mesh component for that part, if converting from an already-assembled mesh — the part actor now owns showing it at runtime.

Anything that shouldn't be removable (glass, interior trim, decals) just stays as a plain static mesh component.

You do **not** need to manually populate `ManagedParts` on the manager component — it auto-discovers every `CMPartActor` Child Actor Component on the car at `BeginPlay`.

## 4. Create a Part Definition per slot

One `UCMPartDefinition` data asset per part **slot on this specific car** (bolt layout and dependencies are inherently car-specific, so these aren't shared across cars):

| Field | What to set |
|---|---|
| `PartId` | Unique tag for this exact slot on this car, e.g. `Part.Wheel.FrontLeft` |
| `Category` | Broad kind of part, **shared across every car's equivalent slot** — this is what makes cross-car prop compatibility work |
| `DependencyPartIds` | Other `PartId`s on *this car* that must be installed before this part can be installed (and that block removing this part while they're still installed) |
| `BoltSocketNames` | Socket names on this car's mesh where bolts appear |
| `Variants` | The `UCMPartVariant`s this slot accepts (see step 5) |
| `DefaultVariant` | Which variant is fitted by default |
| `RequiredToolTag` | Leave empty if no tool is needed to remove/install |

## 5. Create Part Variants per style

One `UCMPartVariant` per **visual style** available for that slot (Stock, Sport, etc.):

| Field | What to set |
|---|---|
| `VariantId` | Style tag, **shared across every car that offers this style** (e.g. `PartVariant.Sport`) — this is the identity a carried prop is matched against |
| `Mesh` | This car's specific mesh for this style |
| `Materials` | Material instance collection for this style |
| `ActiveBoltIndices` | Which of the slot's `BoltSocketNames` this variant actually uses |

**Reuse rule of thumb**: if the same physical prop (e.g. a generic aftermarket "Sport Wheel") should look different once installed on different cars, each car needs its **own** `UCMPartVariant` (different mesh) sharing the **same** `VariantId`. If a part is a literal identical mesh across cars, you can point multiple cars' `Variants` lists at the exact same `UCMPartVariant` asset instead of duplicating it.

## 6. Test it

- Play in-editor, confirm all part meshes render correctly at `BeginPlay` and bolts (if any) show up on the right sockets.
- Remove a part in Remove mode, confirm the physical prop spawns with the right mesh and is pickup/throwable.
- Confirm dependency-graph blocking is correct (can't remove a part something else still depends on; can't install a part before its own dependencies are installed).
- If reusing a shared `VariantId` across cars, carry a prop from one car to another car's matching-`Category` slot and confirm it installs, showing *that* car's own model.

## Common pitfalls

- **Typo'd tags silently fail to match** — a `DependencyPartIds` entry that doesn't exactly match another part's `PartId`, or a `VariantId` that doesn't match between cars, just quietly won't work. There's no runtime warning for this yet.
- **New tags need registering** before they'll show up as assignable — an unregistered tag typed into a field won't validate.
- **Child Actor Component template fields**: `Part Definition`/`Initial Variant`/overlay materials are `EditDefaultsOnly` specifically so they show up correctly on a Child Actor Component's template in the Blueprint editor — each Child Actor Component has its own private template instance, so you don't need a separate Blueprint subclass per part.