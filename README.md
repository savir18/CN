# Protocol Lab

Interactive browser labs that follow the Computer Networks syllabus: watch a web request travel through TCP, IP and Ethernet, step through CRC division, compare ARQ protocols on a lossy link, plan VLSM subnets, run Dijkstra and distance vector, and test TCP congestion control and queuing for a voice call.

Plain HTML, CSS and JavaScript. No frameworks, no build step, no server, no internet needed.

![Overview](screenshots/f1_team34_overview.png)

## Run it

Open `f1_team34_index.html` in any modern browser.

## Tests

```
node tests/f1_team34_tests.js
```

Needs Node 16 or newer. The tests check simulated results against textbook formulas and known values (ALOHA and CSMA throughput, CRC-32, IP checksum, routing costs, ARQ delivery and more).

## More

The full guide, with every lab, the file layout, the report and the results, is in [f1_team34_README.md](f1_team34_README.md).

Team 34 project for the Computer Networks course at VIT.
