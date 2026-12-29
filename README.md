# Shadow Logistics

Shadow Logistics is a Unity strategy prototype about planning deliveries through a network of towns and border crossings. A direct route can save time, but inspections and rising enforcement pressure can make that same crossing a worse choice next time.

**Status:** v0.8.1 prototype, not a finished game. Start with the [v0.8.1 pre-release](https://github.com/Kaden-E/ShadowLogistics_Prototype/releases/tag/v0.8.1-RouteEnforcement) or read the [changelog](CHANGELOG.md).

## What to look for

- **Route planning.** Pick a contract, then build a route from its origin to its destination. Dispatch checks that the route starts at the right town, and reaching the wrong destination fails the delivery.
- **Regional heat.** Inspections and failed deliveries raise enforcement pressure. Heat carries over between jobs and decays over time, so one job can change the risk of a later route.
- **Delivery results.** Success, delays, confiscation and failures feed back into the wallet and delivery history. Vehicle and cargo settings are defined in Unity ScriptableObjects.

## Open in Unity

1. Clone or download this repository and add its root folder in Unity Hub.
2. Use **Unity 2022.3.41f1**, as pinned in [ProjectVersion.txt](ProjectSettings/ProjectVersion.txt).
3. Open [EconomyPrototype](Assets/_Scenes/EconomyPrototype.unity), the first enabled scene in [Build Settings](ProjectSettings/EditorBuildSettings.asset), then enter Play Mode. The project also includes the [MainMap scene](Assets/_Scenes/MainMap.unity).

This repository is a prototype snapshot. The release notes and changelog document what was added at each milestone.
