This repository contains the notes I have taken during the Networking I course, the details of which are provided below. The notes include deeper dives into some topics than what was discussed during the lectures.

In order to give credibility and validity to the notes, I have also mentioned the grade I got at the exam thanks to these notes, however I am a firm believer that good marks come from actually writing the notes, so your mileage may vary if you simply read them.

> ⚠️ **Disclaimer:** they are not perfect, may contain errors, may gloss over some parts and sometimes contain memes and dumb jokes or unrelated notes. The structure often does not exactly match the lectures, I wrote them in a way that made more sense to me. Use them responsibly.

# 📘 Networking I

- **University:** University of Trento
- **Professors:** Michele Segata, Fabrizio Granelli
- **Academic Year:** 2023-2024
- **Credits:** 9 ECTS
- **Grade:** 29/30

## 🗒️ Course Description

This course covers the fundamentals of computer networks.

## 📚 Table of Contents / Topics

- **Net 1 - 1 - TCP IP**
  - ISO/OSI vs. TCP/IP models
  - Physical layer
  - Link layer
  - Network layer
  - Application layer
  - Transport layer
    - Stop & Wait
    - Pipelined protocols
    - Congestion control
      - AIMD: Additive increase, multiplicative decrease
      - TCP Tahoe: Slow start & congestion avoidance
      - TCP New Reno: Fast retransmit & recovery

- **Net 1 - 2 - Network design**
  - Requirements
  - Metrics
  - Flow analysis
  - Network architecture

- **Net 1 - 3.1 - TCP over wireless**
  - Impact of errors on TCP
  - Challenges in wireless links
  - Link layer solutions
    - Snoop protocol
    - Delayed dupacks
    - PAC-IP
  - Transport layer solutions
    - Connection splitting
    - TCP modifications
  - Cross-layer solutions
    - LLE-TCP

- **Net 1 - 3.2 - TCP over large BDP**
  - TCP Vegas
  - TCP Westwood+
  - Scalable TCP
  - High speed TCP
  - Fast TCP
  - Binary increase congestion control
  - Cubic
  - BBR
  - QUIC

- **Net 1 - 3.3 - QUIC**

- **Net 1 - 4 - WiFi**
  - Infrastructure mode
  - Ad-hoc mode
  - 802.11bg PHY
    - DSSS
    - 802.11b PPDU
    - OFDM
    - QPSK
    - QAM
    - Coding rates
    - 802.11g PPDU
  - Distributed coordination function
  - 802.11n channel bonding
  - 802.11n MIMO
  - Rate choice
  - Fragmentation
  - Coordination
  - Point coordination function
  - Synchronization
  - Beamforming
  - Wireless security
    - WEP
    - WPA


- **Net 1 - 7 - WAN Optimization**
  - Measurements
  - Optimization
    - Compression
    - Deduplication
    - Caching
    - Prefetching
  - CDN

- **Net 1 - 8 - Energy efficiency**

# File structure
The files in the root of the repository are the pdf notes and I have also provided the original Notability `.note` files in the `notability/` folder if anyone finds them useful.
