# Protocol Lab

**Watch network protocols work, then break them.** Eight hands-on labs for a Computer Networks course. Drop a packet, flip a bit, cut a link, and see what the protocol does about it.

It is one web page in plain JavaScript. There is nothing to install, and it works offline.

![Protocol Lab's front page](screenshots/f1_team34_overview.png)

## The labs

| | |
| --- | --- |
| **Packet journey**<br>Follow one web request through TCP, IP and Ethernet across two routers<br>![Packet journey](screenshots/f1_team34_journey.png) | **Error detection**<br>Hamming code, CRC and the internet checksum, step by step<br>![Error detection](screenshots/f1_team34_errors.png) |
| **Flow control**<br>Stop-and-Wait, Go-Back-N and Selective Repeat on a lossy link<br>![Flow control](screenshots/f1_team34_flow.png) | **Multiple access**<br>ALOHA, CSMA and CSMA/CD, with throughput against load<br>![Multiple access](screenshots/f1_team34_access.png) |
| **Subnetting**<br>Address calculator, VLSM planning and route summaries<br>![Subnetting](screenshots/f1_team34_subnet.png) | **Routing**<br>Dijkstra and distance vector, with links you can break<br>![Routing](screenshots/f1_team34_routing.png) |
| **TCP congestion**<br>Tahoe and Reno, alone and sharing a bottleneck<br>![TCP congestion](screenshots/f1_team34_tcp.png) | **Queuing and QoS**<br>What FIFO, priority and fair queuing do to a voice call<br>![Queuing and QoS](screenshots/f1_team34_qos.png) |

## Run it

Download the repo and open `f1_team34_index.html` in any modern browser.

## Is it right?

78 automated tests check the simulations against textbook formulas and known answers, such as ALOHA throughput, CRC-32, the IP checksum and routing costs. They need Node 16 or newer and no packages:

```
node tests/f1_team34_tests.js
```

## More

- [Full guide](f1_team34_README.md): every lab, the file layout and the results
- [Report](docs/f1_team34_report.pdf) and [slides](docs/f1_team34_presentation.pdf)

Made by Savir Ghai for the Computer Networks lab course at VIT (team 34).
