# Catalyst Physics

Catalyst Physics gives GT/Bloc developers Smalltalk building blocks for
interactive physics: bodies, forces, joints, collision handling, and visual
tools for inspecting a simulation. The implementation currently ships inside
Catalyst Foundation. This repository is the reserved standalone home, with
no independent source package yet.

## Available through Foundation

- Static, dynamic, and kinematic body models, shapes, materials, and anchors.
- Attraction, repulsion, wind, vortex, and other force models.
- Distance, revolute, prismatic, weld, wheel, mouse, and motor joints.
- Collision and constraint pipeline packages, sleep configuration, and world state.
- Bloc/Mondrian integration, motion integration, examples, and tests.

These packages serve Catalyst's Smalltalk tooling and simulations. Compatibility
with a particular game's physics requirements needs its own evaluation; this
repository is not an Unreal physics plugin.

## Installation

Install Catalyst through [BVC](https://github.com/BenjaVisionPro/bvc#install)
and use [Catalyst Foundation](https://github.com/BenjaVisionPro/CatalystFoundation),
whose Pharo UI group includes the Physics baseline. The source remains in
Foundation's `BVC-Physics-*` packages while standalone packaging is pending.

## License

This repository is licensed under the [Catalyst Developer License](LICENSE).

Each developer using Catalyst for development needs an active
BenjaVision-Catalyst subscription: **$5 per month, billed annually at $60 per
developer**, including access to the BenjaVision-Catalyst repository. New products,
updates, bug fixes, and recompilation require active developer subscriptions.
Automated build machines do not need separate subscriptions.

Products lawfully built during active subscriptions may continue to be used,
hosted, sold, and distributed indefinitely without runtime royalties. Customers
and operators do not need subscriptions solely to use or distribute those builds.
Commercial and proprietary products are permitted; this license does not require
you to publish your own source code.

Existing license grants and separately licensed third-party material remain
unaffected. See [LICENSE](LICENSE) for the complete terms.
