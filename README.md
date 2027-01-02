# MCP drift feed

Every night, [mcpkeel](https://github.com/mcpkeel/mcpkeel) starts a set of popular public MCP servers the way most configs do, without a pinned version, and compares what they tell an agent with the night before. This branch keeps what it found.

Last checked: **2027-01-02**, 9 servers.

| Date | Changes | Servers |
| --- | --- | --- |
| [2027-01-02](history/2027-01-02.md) | 33 (12 high, 17 medium, 4 low) | `fetch`, `filesystem`, `git`, `memory` |
| [2026-12-31](history/2026-12-31.md) | 5 (4 high, 1 low) | `context7` |
| [2026-12-29](history/2026-12-29.md) | 2 (1 high, 1 low) | `context7` |
| [2026-12-26](history/2026-12-26.md) | 14 (9 high, 5 low) | `everything`, `fetch`, `filesystem`, `git`, `time` |
| [2026-12-25](history/2026-12-25.md) | 2 (1 high, 1 low) | `context7` |
| [2026-12-23](history/2026-12-23.md) | 2 (1 high, 1 low) | `context7` |
| [2026-12-22](history/2026-12-22.md) | 2 (1 high, 1 low) | `context7` |
| [2026-12-19](history/2026-12-19.md) | 56 (51 high, 5 low) | `context7`, `fetch`, `git`, `time` |
| [2026-12-18](history/2026-12-18.md) | 33 (24 high, 1 medium, 8 low) | `everything`, `fetch`, `filesystem`, `git`, `memory`, `playwright`, `sequential-thinking`, `time` |
| [2026-12-17](history/2026-12-17.md) | 2 (1 high, 1 low) | `context7` |
| [2026-12-16](history/2026-12-16.md) | 2 (1 high, 1 low) | `context7` |
| [2026-12-11](history/2026-12-11.md) | 21 (12 high, 5 medium, 4 low) | `fetch`, `filesystem`, `git`, `playwright` |
| [2026-12-10](history/2026-12-10.md) | 2 (1 high, 1 low) | `context7` |
| [2026-12-08](history/2026-12-08.md) | 2 (1 high, 1 low) | `context7` |
| [2026-12-07](history/2026-12-07.md) | 5 (4 high, 1 low) | `context7` |
| [2026-12-06](history/2026-12-06.md) | 2 (1 high, 1 low) | `context7` |
| [2026-12-05](history/2026-12-05.md) | 43 (34 high, 9 low) | `context7`, `everything`, `fetch`, `filesystem`, `git`, `memory`, `sequential-thinking`, `time` |
| [2026-12-04](history/2026-12-04.md) | 2 (1 high, 1 low) | `context7` |
| [2026-12-01](history/2026-12-01.md) | 2 (1 high, 1 low) | `context7` |
| [2026-11-27](history/2026-11-27.md) | 18 (11 high, 7 low) | `context7`, `everything`, `fetch`, `filesystem`, `git`, `memory`, `time` |
| [2026-11-24](history/2026-11-24.md) | 6 (4 high, 1 medium, 1 low) | `context7` |
| [2026-11-19](history/2026-11-19.md) | 3 (2 high, 1 low) | `playwright` |
| [2026-11-18](history/2026-11-18.md) | 15 (8 high, 7 low) | `everything`, `fetch`, `filesystem`, `git`, `memory`, `sequential-thinking`, `time` |
| [2026-11-17](history/2026-11-17.md) | 2 (1 high, 1 low) | `context7` |
| [2026-11-12](history/2026-11-12.md) | 2 (1 high, 1 low) | `context7` |
| [2026-11-11](history/2026-11-11.md) | 43 (36 high, 1 medium, 6 low) | `everything`, `fetch`, `filesystem`, `git`, `memory`, `time` |
| [2026-11-10](history/2026-11-10.md) | 3 (2 high, 1 low) | `playwright` |
| [2026-11-09](history/2026-11-09.md) | 2 (1 high, 1 low) | `context7` |
| [2026-11-06](history/2026-11-06.md) | 2 (1 high, 1 low) | `context7` |
| [2026-11-05](history/2026-11-05.md) | 67 (23 high, 30 medium, 14 low) | `everything`, `fetch`, `filesystem`, `git`, `memory`, `sequential-thinking`, `time` |
| [2026-11-03](history/2026-11-03.md) | 2 (1 high, 1 low) | `context7` |
| [2026-11-01](history/2026-11-01.md) | 7 (3 high, 3 medium, 1 low) | `playwright` |
| [2026-10-29](history/2026-10-29.md) | 17 (11 high, 6 low) | `everything`, `fetch`, `filesystem`, `git`, `memory`, `time` |
| [2026-10-25](history/2026-10-25.md) | 6 (3 high, 3 low) | `everything`, `fetch`, `filesystem` |
| [2026-10-20](history/2026-10-20.md) | 3 (2 high, 1 low) | `context7` |
| [2026-10-19](history/2026-10-19.md) | 79 (21 high, 37 medium, 21 low) | `context7`, `everything`, `fetch`, `filesystem`, `git`, `memory`, `sequential-thinking`, `time` |
| [2026-10-16](history/2026-10-16.md) | 2 (1 high, 1 low) | `context7` |
| [2026-10-14](history/2026-10-14.md) | 3 (2 high, 1 low) | `context7` |

The servers and how they are started are in [`canary/.mcp.json`](https://github.com/mcpkeel/mcpkeel/blob/main/canary/.mcp.json). `mcp.lock` here is the latest baseline.
