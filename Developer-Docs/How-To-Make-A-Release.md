---
aliases:
---

To create a new release:

1. From inside the solution directory, run `dotnet publish`.
1. Navigate to the publish folder noted in the commands output.
1. Run `zip -r Event-Planner.zip .`.
2. In GitHub, start a new release with appropriate version numbers and notes.
3. Attach `Event-Planner.zip` to the release.
4. Make sure "Set as the latest release" is checked.
5. Publish Release
