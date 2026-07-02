# Mobile Project Profile

Ask only when not inferable:
1. Native or cross-platform, and which framework?
2. Android, iOS or both?
3. Minimum OS/device support?
4. Existing state, navigation and networking conventions?
5. Are offline mode, push, deep links or secure storage critical?

Inspect the target screen/component, direct state/store, navigation and API layer first. Do not open both native platform folders unless the issue is platform-specific or shared code affects both.

Preserve navigation, lifecycle, state, offline sync, permissions, secure storage, push and platform build behavior. Validate the affected platform first.
