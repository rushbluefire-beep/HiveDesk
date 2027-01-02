# Scenarios for Revolution Macro

This local build adds an editor for the native Gather queue. Choose **Scenarios**, check the preset name and pick a template or load the current queue. Each field uses a pattern already present in the selected preset. Reorder blocks with the handle or arrows. Save under a new name to keep a second version in your HiveDesk profile.

## Running a cycle

1. Save your draft while farming. Once your current session is over, exit Revolution completely.
2. Select **Refresh** in HiveDesk. Check the preset, fields and repeats. Confirm **Apply to Revolution**.
3. Reopen Revolution, select that preset and check **Gather → Fields**. Start the regular macro. AI Studio test gathers skip background tasks.
4. To revert, exit Revolution and use **Refresh → Restore queue**. Restore is available while the applied queue still matches the backup. Other preset changes are preserved.

Each repeat creates a consecutive field card. Time limits apply per visit. Zero disables the time limit. A full bag, inactivity or priority task can end a visit early. The displayed duration adds the configured limits and excludes travel and conversion. The cycle repeats under Revolution's control. There is no exact wall-clock, honey or resource trigger.

HiveDesk only replaces the selected preset's active Gather list after an explicit confirmation. It checks the source file for changes, verifies the rest of the parsed settings, and keeps one previous queue locally. Opening the editor and saving a scenario do not write to Revolution. The editor supports the Windows RevolutionMacro.exe process and the tested settings.yaml layout. Keep the executable name unchanged. Never start the macro while applying changes.

Auto Planters, collectibles, Beesmas, buffs, conversion, quest and travel settings remain in Revolution. A disabled task stays disabled. Event availability, route selection and task priority are controlled by Revolution. The activity panel reports actual log entries independently of the queue preview.

- [Revolution field cards and order](https://revolutionmacro.com/docs/gathering/choose-fields-and-patterns/)
- [Revolution AI Studio test gathers](https://revolutionmacro.com/docs/ai-studio/link-movement-profile/)
