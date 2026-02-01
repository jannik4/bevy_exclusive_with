# bevy_exclusive_with

[![License](https://img.shields.io/badge/license-MIT%2FApache-blue.svg)](#license)
[![Build Status](https://github.com/jannik4/bevy_exclusive_with/workflows/CI/badge.svg)](https://github.com/jannik4/bevy_exclusive_with/actions)
[![crates.io](https://img.shields.io/crates/v/bevy_exclusive_with.svg)](https://crates.io/crates/bevy_exclusive_with)
[![docs.rs](https://img.shields.io/badge/docs-latest-blue.svg)](https://docs.rs/bevy_exclusive_with)

A Bevy plugin to define exclusive sets of components for ergonomic querying.

This can help you to define a set of components that _should_ be mutually exclusive on entities,
and then query for them in the same system without getting conflicts.\
**Caveat**: This does not actually enforce the exclusivity when inserting/mutating components, but
just helps you to query them without conflicts. A complete solution would require [Archetype Invariants](https://github.com/bevyengine/bevy/issues/1481).

## Usage

```rust
use bevy::prelude::*;
use bevy_exclusive_with::*;

// Some components you want to query exclusively
#[derive(Component)]
struct ArcherTower;

#[derive(Component)]
struct CannonTower;

#[derive(Component)]
struct MagicTower;

// Define the set of exclusive components
struct Towers;

exclusive_set!(Towers: ArcherTower, CannonTower, MagicTower);

// Query for them in the same system
fn system(
    _archer_towers: Query<&mut Transform, ExclusiveWith<Towers, ArcherTower>>,
    _cannon_towers: Query<&mut Transform, ExclusiveWith<Towers, CannonTower>>,
    _magic_towers: Query<&mut Transform, ExclusiveWith<Towers, MagicTower>>,
) {}
```

## License

Licensed under either of

- Apache License, Version 2.0
  ([LICENSE-APACHE-2.0](LICENSE-Apache-2.0) or <http://www.apache.org/licenses/LICENSE-2.0>)
- MIT License
  ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option.
