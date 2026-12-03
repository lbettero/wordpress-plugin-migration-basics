---
name: wordpress-plugin-migration-basics
description: Plan and verify WordPress plugin upgrades that affect API contracts, runtime requirements or persistent data.
---

# WordPress Plugin Migration Basics

1. Identify supported source versions, target requirements and public contracts to preserve. Read the actual plugin metadata and locate the code that runs when an active installation updates.
2. Trace the data owned by the plugin. Define the expected state after upgrade and the recovery steps before changing persistent data.
3. Apply migrations through the active update path. Make each step safe to repeat and record completion only after checking its effect. Preserve site or network scope.
4. Compare a clean install with each distinct supported upgrade path using synthetic data. Verify contracts, reruns and recovery from interruption where applicable.
5. Report tested paths, missing coverage and recovery instructions. Explain separately how to roll back code and how to restore data.

## Example

For a settings-key rename, populate the old key, update the active plugin and verify the same setting through the UI. Rerun the migration and verify that a newer value remains intact.
