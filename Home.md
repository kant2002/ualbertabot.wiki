Welcome to the ualbertabot wiki!

- Differences from UAlberta bot is that no explicit rules would be hardcoded for Squad management.
Instead of plain decision in the code, I want to split logic to very simple functions which could be rearranged based on priority.
Example: Medics strategy
- Step 1. Find units to heal
- Step 2. Create plan for healing
- Step 3. Execute healing plan

The idea is that on some occasions there possibility for having step 1a which will modify priority for units healings. Or maybe exclude some units from healing.
