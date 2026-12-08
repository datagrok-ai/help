---
title: "Folder on your computer"
description: Connect a folder on your computer to Datagrok as a file share with grok connect-folder.
keywords:
  - connect folder
  - local folder
  - grok connect-folder
  - connected folders
---

Makes a folder on your computer available as a [file share](../files.md).

To connect one, run `grok connect-folder` on that computer. It needs Docker
and the [Datagrok tools](../../../develop/dev-process/set-up-environment.md) (`npm i -g datagrok-tools`):

```bash
grok login <server>
grok connect-folder <folder>
```

The folder appears in **Files** like any other file share. It is available while the computer is on and its
agent runs: the agent runs in Docker, survives closing the terminal, and opens no inbound port. Add
`--read-only` so that the people you share it with can only read it.

To see your connected folders and whether each is **Online**, click the **Connect a folder from your
computer...** icon on the **Files** ribbon, or **Connected folders...** in your profile. To disconnect one,
click its **Disconnect** icon. Connecting a folder needs the **Connect Local Folders**
[global permission](../../../govern/access-control/access-control.md#global-permissions).
