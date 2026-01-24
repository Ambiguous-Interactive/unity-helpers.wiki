---
title: Unity Helpers
description: Production-ready Unity utilities - 10-15x faster PRNGs, O(log n) spatial queries, zero-allocation pooling, Odin-level inspector tooling, and data-driven effects.
---

<div class="md-banner" markdown>
![Unity Helpers Banner](images/unity-helpers-banner.svg){ width="800" }
</div>

<div class="md-badges" markdown>
[![GitHub](https://img.shields.io/badge/GitHub-Repository-blue?logo=github)](https://github.com/wallstop/unity-helpers)
[![Wiki](https://img.shields.io/badge/Wiki-Community_Resources-green)](https://github.com/wallstop/unity-helpers/wiki)
[![OpenUPM](https://img.shields.io/npm/v/com.wallstop-studios.unity-helpers?label=openupm&registry_uri=https://package.openupm.com)](https://openupm.com/packages/com.wallstop-studios.unity-helpers/)
</div>

---

**Stop writing boilerplate. Start shipping features.**

Unity Helpers eliminates entire categories of repetitive work with production-ready utilities that are 10-100x faster than writing it yourself. From auto-wiring components to blazing-fast spatial queries, this is the toolkit that pays for itself in the first hour.

---

## Quick Install

=== "OpenUPM (Recommended)"

    ```bash
    openupm add com.wallstop-studios.unity-helpers
    ```

=== "Git URL"

    In Unity Package Manager, click **Add package from git URL** and enter:

    ```text
    https://github.com/wallstop/unity-helpers.git
    ```

=== "NPM Registry"

    Add scoped registry in `manifest.json`:

    ```json
    {
      "scopedRegistries": [
        {
          "name": "npm",
          "url": "https://registry.npmjs.org",
          "scopes": ["com.wallstop-studios"]
        }
      ],
      "dependencies": {
        "com.wallstop-studios.unity-helpers": "3.0.0"
      }
    }
    ```

=== "Source"

    Download the [latest release](https://github.com/wallstop/unity-helpers/releases) `.unitypackage` or clone the repository.

---

## What Makes This Different

<div class="feature-grid" markdown>

<div class="feature-card" markdown>

### Professional Inspector Tooling

Grouping, buttons, conditional display, toggle grids - all the features you love from Odin Inspector, completely free.

[Learn more :material-arrow-right:](Features-Inspector-Inspector-Overview){ .md-button }

</div>

<div class="feature-card" markdown>

### 10-15x Faster Random

`PRNG.Instance` provides blazing-fast random generation with extensive API including weighted selection, Gaussian distribution, and Perlin noise.

[Learn more :material-arrow-right:](Features-Utilities-Random-Generators){ .md-button }

</div>

<div class="feature-card" markdown>

### Zero-Boilerplate Component Wiring

Auto-wire components with attributes like `[SiblingComponent]`, `[ParentComponent]`, and `[ChildComponent]`. Works with DI containers.

[Learn more :material-arrow-right:](Features-Relational-Components-Relational-Components){ .md-button }

</div>

<div class="feature-card" markdown>

### Data-Driven Effects System

Designer-friendly buffs and debuffs as ScriptableObjects. No code changes needed to add new effects.

[Learn more :material-arrow-right:](Features-Effects-Effects-System){ .md-button }

</div>

<div class="feature-card" markdown>

### O(log n) Spatial Queries

QuadTree, KdTree, RTree, OctTree, and SpatialHash for 2D and 3D. Stop iterating through all objects.

[Learn more :material-arrow-right:](Features-Spatial-Spatial-Trees-2d-Guide){ .md-button }

</div>

<div class="feature-card" markdown>

### 20+ Editor Tools

Automate sprite, animation, texture, and prefab workflows. Save hours of manual work.

[Learn more :material-arrow-right:](Features-Editor-Tools-Editor-Tools-Guide){ .md-button }

</div>

</div>

---

## First Time Here?

Pick your starting point based on your biggest pain point:

| Your Problem                      | Your Solution                                                                                                      | Time to Value |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------ | ------------- |
| Writing custom editors            | [**Inspector Tooling**](Features-Inspector-Inspector-Overview) - Odin-level features, FREE                    | 2 minutes     |
| Writing `GetComponent` everywhere | [**Relational Components**](Features-Relational-Components-Relational-Components) - Auto-wire with attributes | 2 minutes     |
| Need buffs/debuffs system         | [**Effects System**](Features-Effects-Effects-System) - Designer-friendly ScriptableObjects                   | 5 minutes     |
| Slow spatial searches             | [**Spatial Trees**](Features-Spatial-Spatial-Trees-2d-Guide) - O(log n) queries                               | 5 minutes     |
| Random is too slow/limited        | [**Random Generators**](Features-Utilities-Random-Generators) - 10-15x faster, extensive API                  | 1 minute      |
| Need save/load system             | [**Serialization**](Features-Serialization-Serialization) - Unity types just work                             | 10 minutes    |
| Manual sprite workflows           | [**Editor Tools**](Features-Editor-Tools-Editor-Tools-Guide) - 20+ automation tools                           | 3 minutes     |

!!! tip "Not sure where to start?"

    The [Getting Started Guide](Overview-Getting-Started) walks through the top 3 features in just 5 minutes.

---

## Quick Examples

### Auto-Wire Components

```csharp title="Player.cs"
using UnityEngine;
using WallstopStudios.UnityHelpers.Core.Attributes;

public class Player : MonoBehaviour
{
    // Auto-finds on same GameObject
    [SiblingComponent] private SpriteRenderer spriteRenderer;

    // Auto-finds in parent hierarchy
    [ParentComponent] private Rigidbody2D rigidbody;

    // Auto-finds all in children
    [ChildComponent] private Collider2D[] childColliders;

    void Awake()
    {
        this.AssignRelationalComponents(); // One call wires everything!
    }
}
```

### Fast Random Generation

```csharp title="LootDrop.cs"
using WallstopStudios.UnityHelpers.Core.Random;
using WallstopStudios.UnityHelpers.Core.Extension;

public class LootDrop : MonoBehaviour
{
    void Start()
    {
        // 10-15x faster than UnityEngine.Random
        IRandom rng = PRNG.Instance;

        // Basic usage
        int damage = rng.Next(10, 20);
        float chance = rng.NextFloat();

        // Weighted random selection
        string[] loot = { "Common", "Rare", "Epic", "Legendary" };
        float[] weights = { 0.6f, 0.25f, 0.10f, 0.05f };
        int index = rng.NextWeightedIndex(weights);
        Debug.Log($"Dropped: {loot[index]}");
    }
}
```

### Inspector Attributes

```csharp title="CharacterStats.cs"
using UnityEngine;
using WallstopStudios.UnityHelpers.Core.Attributes;

public class CharacterStats : MonoBehaviour
{
    [WGroup("combat", "Combat Stats", collapsible: true)]
    public float maxHealth = 100f;
    [WGroupEnd("combat")]
    public float defense = 10f;

    public enum WeaponType { Melee, Ranged, Magic }
    public WeaponType weaponType;

    [WShowIf(nameof(weaponType), WShowIfComparison.Equal, WeaponType.Ranged)]
    public int ammoCapacity = 30;

    [WButton("Heal to Full", groupName: "Debug")]
    private void HealToFull() { maxHealth = 100f; }
}
```

---

## Production Ready

<div class="feature-grid" markdown>

<div class="feature-card" markdown>

### 8,000+ Tests

Extensive test coverage ensures edge cases are handled before you hit them.

</div>

<div class="feature-card" markdown>

### Shipped in Commercial Games

Battle-tested at scale in real-world production environments.

</div>

<div class="feature-card" markdown>

### IL2CPP & WebGL Compatible

Works with aggressive AOT compilers. No "works in editor but not in build" surprises.

</div>

<div class="feature-card" markdown>

### Schema Evolution

Player saves never break from updates. Forward and backward compatible serialization.

</div>

</div>

---

## Documentation

- **[Getting Started](Overview-Getting-Started)** - Quick start guide (5 minutes)
- **[Feature Index](Overview-Index)** - Alphabetical reference of all features
- **[Glossary](Overview-Glossary)** - Term definitions
- **[Roadmap](Overview-Roadmap)** - Upcoming features and priorities

### Features

- [Inspector Tooling](Features-Inspector-Inspector-Overview) - Attributes, buttons, validation
- [Relational Components](Features-Relational-Components-Relational-Components) - Auto-wire with attributes
- [Effects System](Features-Effects-Effects-System) - Data-driven buffs/debuffs
- [Spatial Trees](Features-Spatial-Spatial-Trees-2d-Guide) - Fast spatial queries
- [Serialization](Features-Serialization-Serialization) - JSON and Protobuf with Unity types
- [Data Structures](Features-Utilities-Data-Structures) - Heaps, tries, and more
- [Random Generators](Features-Utilities-Random-Generators) - High-performance PRNGs
- [Editor Tools](Features-Editor-Tools-Editor-Tools-Guide) - Sprite, animation, texture automation

### Performance

- [Random Performance](Performance-Random-Performance)
- [Spatial Tree 2D Performance](Performance-Spatial-Tree-2d-Performance)
- [Spatial Tree 3D Performance](Performance-Spatial-Tree-3d-Performance)
- [Relational Components Performance](Performance-Relational-Components-Performance)

---

## License

Unity Helpers is released under the [MIT License](Project-License). Use it freely in commercial and personal projects.

---

<div class="md-cta" markdown>
**Ready to get started?**

[Getting Started Guide](Overview-Getting-Started){ .md-button .md-button--primary }
[View on GitHub](https://github.com/wallstop/unity-helpers){ .md-button }

</div>
