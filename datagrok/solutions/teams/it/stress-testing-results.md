---
title: "Performance under load"
sidebar_label: "Performance under load"
description: How Datagrok behaves under load and with large data, measured every night - users supported, operation latency, leaks, regressions, scaling with data and plugins, and the data volumes the platform handles.
keywords:
  - stress testing
  - load testing
  - performance benchmarks
  - concurrent users
  - capacity planning
  - instance sizing
  - scalability testing
  - large datasets
---

This page answers the questions IT teams and evaluators ask before a rollout: how many users a server supports,
how fast common operations are, whether the server stays stable for hours, how it scales with data and plugins,
and what data volumes the platform handles. Each answer says what we measured, how, and what it means for you.

We measure the server with the same tool our engineers use to make it faster. Every night, a dedicated machine
builds the latest version, recreates a test database, benchmarks every operation, and plays simulated users at
increasing levels. Each night is compared with the previous ones, and a change that makes the server slower
past the noise is flagged. This page shows the latest numbers and says when they were measured.

## At a glance

| Question | Answer | Status |
|---|---|---|
| Does every operation work? | All 57 operations of the nightly benchmark pass | Measured nightly |
| Does it stay correct with many users at once? | 100 simulated users: 100% of steps succeeded, no server errors | Measured nightly |
| Does it leak memory, files, or connections? | No leak in 36 minutes at 20 users | Measured, not yet nightly |
| How many users does one server support? | At least 100 active users on the test server, the most the test data has. Latency didn't grow with users | Measured nightly. The limit is higher |
| Are slowdowns caught? | Every night is compared with the previous nights | Nightly from January 2027 |
| Does the work make it faster? | Seven fixes from this testing, up to 82% faster on the operations they touch | See [what we found and fixed](#what-we-found-and-fixed) |
| What server do I need for N users? | Not measured yet. See [sizing](#sizing) for what we know | Planned |
| How does it scale with data and plugins? | A new tab starts in 172 ms without plugins, 886 ms with 300 | Measured for plugins. Users and tables planned |
| What happens past the limit? | Under maximum pressure, the server slows down without failing calls | Measured in part. Recovery planned |
| How much data does it handle? | A 13.8 GB CSV of 124 million molecules opens in the browser in under three minutes. A million-row query reaches the browser in 1.8 s | Measured. Fast CSV is in Beta |

## How we test

### The server

The nightly runs use one dedicated Linux machine with 32 CPUs. Each part of the stack gets CPUs of its own, so
the parts don't compete and the numbers repeat from night to night:

| Part | CPUs |
|---|---|
| Datagrok server, 12 worker threads | 12 |
| Postgres (metadata database) | 10 |
| Database connector (grok_connect) | 4 |
| Load generator (the simulated users) | 6 |

Memory isn't capped. The server runs the latest source, on a database recreated for every run.

### The data

The test database holds what a mid-size team has after some use: 100 users in eight groups, about 200 tables
of up to 10,000 rows, 50 projects, shares between users and groups, and 40 installed plugins with up to 60
functions each. Larger datasets (200 users and 5,000 tables, 1,000 users and 25,000 tables) are ready for the
scaling runs.

### The users

A simulated user follows a journey: the steps a kind of user takes in a session, with a pause between steps as a
person thinks. The mix:

| Journey | What the user does | Share of users | Pause between steps |
|---|---|---|---|
| Browse | Opens the platform, browses tables and projects, sometimes opens a project | 27% | 8 s |
| Dashboard | Opens a dynamic dashboard, changes its query parameter, looks at a file or a query | 18% | 10 s |
| Idle | Keeps a tab open and idle | 18% | 60 s |
| Analyst | Opens a project, queries a database, uploads and saves data, shares a table | 14% | 15 s |
| Arrive | Logs in, waits for the tab to start, looks at the home view, and leaves | 14% | 4 s |
| Author | Explores a database and a file share, saves a dynamic dashboard, shares it, changes and saves it again | 5% | 20 s |
| Admin | Looks through users, groups, and connections, checks permissions, moves files | 5% | 10 s |

"100 users" means 100 people working at the same time. Registered users are usually several times more.

The simulated users call the server the way the browser does, through the same API. Much of Datagrok's work
happens in the browser: viewers, calculated columns, and most data processing. These tests measure the server.
The browser's own performance is measured by separate benchmarks.

## Results

Measured 2026-12-31.

### Users supported

| Active users | Steps per second | Median step | 95% of steps under | Steps succeeded |
|---|---|---|---|---|
| 10 | 0.8 | 213 ms | 843 ms | 100% |
| 40 | 3.2 | 169 ms | 817 ms | 100% |
| 70 | 5.4 | 139 ms | 676 ms | 100% |
| 100 | 7.7 | 124 ms | 685 ms | 100% |

A level is "supported" when 95% of every journey's steps take under 3 seconds, 99% succeed, and steps start on time.
All four levels held.

**What it means:** at 100 active users, the server is far from its limit. Steps didn't get slower as users were
added: the slowest 5% took 843 ms at 10 users and 685 ms at 100. They're the steps that cost the same at any load,
such as a password login, which is slow on purpose to resist password guessing. The next runs will use more users
to find the limit.

### Single operations

Each operation alone, as one user, after a warm-up. Times are medians, as the user sees them:

| Operation | Median |
|---|---|
| Start a new browser tab (40 plugins installed) | 246 ms |
| Start a returning tab | 147 ms |
| Log in with a password | 532 ms |
| List tables | 26 ms |
| Search everything | 20 ms |
| Upload a table of 100,000 rows and five columns | 541 ms |
| Save a project with one table of 100,000 rows | 613 ms |
| Open that project | 176 ms |
| Query a database: 71,000 rows and 10 columns | 620 ms |
| Open a dynamic dashboard (runs its query, reads its file, joins) | 220 ms |
| Share a table for the first time | 169 ms |
| Create a database connection, change its credentials twice, share it, and delete it | 467 ms |
| Publish a plugin of 50 functions | 1,902 ms |

### Stability over time

Twenty users played all journeys for 36 minutes: 12 cycles of two minutes of work and one minute of idle. The
server's memory after garbage collection grew 18 MiB in the first cycle and 2-4 MiB a cycle by the end. Its
resident memory stayed at 6.9-7.0 GB. Database connections settled at 164-177, and none were held after idle.

**What it means:** caches and connection pools fill up and then stop growing. A leak keeps growing at the same rate.

### Scaling with plugins

Every browser tab loads what the installed plugins register, so startup grows with them:

| Installed plugins | New tab starts | Returning tab starts |
|---|---|---|
| 0 | 172 ms | 130 ms |
| 40 | 312 ms | 156 ms |
| 120 | 525 ms | 144 ms |
| 300 | 886 ms | 197 ms |

**What it means:** a new tab with 300 plugins starts in under a second. A returning tab barely notices plugins,
because the browser caches their code.

### Under maximum pressure

Here each simulated user runs a mix of database queries and API calls, and starts the next step as soon as the last
one ends, with no pause. That's far more load
than the same number of people produce. From 40 users on, throughput stayed near 50 steps per second, and
response times grew instead: at 100 users, 95% of steps took about 10 seconds or less. No call failed. The limit was the
database connector's four CPUs.

**What it means:** past its limit the server queues work and slows down. It doesn't drop requests. The database
connector reached its limit first, so a deployment that runs many large queries benefits most from giving it more
CPUs.

These numbers come from a development machine with the same CPU split, not from the nightly machine.

## Data volumes

Measured December 2026 on a server with an AMD EPYC 7742 CPU. The browser numbers are from Chrome on that server.

### Files

The **Fast CSV** engine reads CSV files in parallel and keeps string columns compressed in memory. It's in Beta and
off by default: each user turns it on for their browser, and an administrator turns it on for the server.

| File | Without Fast CSV | With Fast CSV |
|---|---|---|
| 50 MB | 6.7-11.6 s | 0.36-1.07 s |
| 500 MB, numbers | 42.4 s | 1.68 s |
| 500 MB, text | 142.9 s | 6.18 s |
| 2 GB, with day-first dates | 66 s | 6.1 s |
| 13.8 GB: 124 million molecules (SMILES) from PubChem | Fails from 1 GB | 165 s, 10.8 GB of browser memory for the open table (16.2 GB at the peak) |

These are times to open the file in the browser. The server reads 500 MB files 15-74 times faster with Fast CSV than
without: a file of numbers takes 0.82 s instead of 40.7 s.

Compressed strings make molecules cheap to keep. One million PubChem SMILES take 6 MB in memory instead of 44 MB,
and the table of one million rows saves to the server as 48.9 MB instead of 217 MB.

**What it means:** with Fast CSV, a browser opens CSV files of 10 GB and more. Memory is the limit: the open table
of the 13.8 GB file took 10.8 GB, and more while it loaded. Plan the users' machines for the files they open.

### Database queries

A query returning one million rows from Postgres (eight columns, including a SMILES column) reaches the browser in
1.8 s over a 1 Gbit network, and in 5.0 s over 50 Mbit.

**What it means:** the network matters more than the server. Results stream to the browser in compressed parts, so
a user sees the first rows before the last ones arrive.

## Sizing

We haven't measured server sizes against user counts yet. What we know:

* **The test server above supports at least 100 active users:** 12 CPUs for the Datagrok server, 10 for Postgres, and
  four for the database connector. That's more than 100 users need.
* **The minimum for a deployment** is 4 CPUs and 8 GB of RAM. See
  [deploy on a regular machine](../../../../deploy/bare-metal/deploy-regular.md).
* **The database connector is the first part to reach its limit** under heavy query load. Give it more CPUs if your
  users run many large queries.
* **Computations scale separately.** Scripts and models run on [compute](../../../../compute/compute.md) machines,
  which scale out on their own.

Runs that measure the users each server size supports are planned. This section will have the numbers.

## What we found and fixed

The same tests are how we make the server faster. Every finding was measured, fixed, and measured again:

| Finding | Fix | Effect |
|---|---|---|
| Postgres compiled one statement for 340 ms on every project save, first share, and plugin publish | Turned off query compilation for that statement | Plugin publish 82% faster, first share 78%, project save 51% |
| A project save recomputed its relation tree once per added relation | One recomputation per save | Fewer database writes per save |
| Concurrent project saves deadlocked in the database under load: 42 times in one run | Saves update only the rows that change | No deadlocks |
| Many users opening files at once got "insufficient resources" errors | Opens wait their turn | No failed opens |
| Saving credentials repeated permission-checked lookups | Fewer lookups | Saving credentials 23% faster |
| The Node.js client decompressed query results with slow code: 80% of its CPU | Uses the platform's native decompression | Big query results three times cheaper for Node.js clients |
| Users sharing one Node.js process could get each other's session | Each user keeps their own | Correct concurrent Node.js clients |

## See also

* [Scaling](../../../../develop/under-the-hood/scaling.md)
* [Performance: the in-memory engine](../../../../develop/under-the-hood/performance.md)
* [Quality assurance](../../../../develop/qa/quality-assurance.md)
* [Enterprise evaluation FAQ](enterprise-evaluation-faq.md)
