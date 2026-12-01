# TimeBase-CE - Semi-Annual Report 2026 H2

**Project Maintainers:**       
 Andy Malakov (EPAM), Alex Karpovich (EPAM), Raman Kisel (EPAM)

Source: https://github.com/finos/timebase-ce     
Documentation: https://kb.timebase.info     


# Project Overview
Deltix TimeBase is an institutional-grade financial time-series database designed to serve as the core market data infrastructure (or ticker-plant) for latency-sensitive trading and analytics systems.
 
Engineered specifically for capital markets workloads, TimeBase supports both real-time data streaming and historical tick data storage, enabling seamless capture, replay, and analysis of high-frequency event data within a single platform.
 
Its schema-driven data model natively represents complex financial structures - such as trades, quotes, and order book updates - while delivering deterministic timestamping with microsecond-level precision.

Optimized for ultra-low latency or high-throughput deployments, TimeBase underpins quantitative research, backtesting, live strategy execution, and real-time analytics, integrating cleanly into modern, event-driven trading architectures through a rich set of APIs.


# Current Status
 - Build TimeBase [MCP](https://github.com/epam/TimeBase-MCP) - a Python MCP server exposing the TimeBase internals to the Claude, VS Code, Cursor and other MCP clients: 
    streams, schemas and symbols, preview messages, run QQL queries, and inspect server status and activity.
 - TimeBase UI - TimeBase Web Admin (https://github.com/epam/TimebaseWS) added new functions accessing several TimeBase instances
 - Migrating to Java 25 to mitigate old-time vulnerabilities like Tomcat, Spring 3, etc.


# Community & Contribution Metrics

| Metric               |      Value | Scope                                               |
| -------------------- | ---------: | --------------------------------------------------- |
| Stars                |        132 | Current snapshot                                    |
| Forks                |         25 | Current snapshot                                    |
| Pull requests opened |         16 | Trailing 12 months                                  |
| Pull requests merged |         14 | Trailing 12 months                                  |
| Releases             |         50 | cumulative since Aug 2021                           |
| Open pull requests   |          7 | 2 of them opened in window (#342, #349)             |
| Docker pulls         |     10,813 | finos/timebase-ce-server, cumulative since Aug 2021 |
| Latest image update  | 1 Dec 2026 | Matches release 6.2.35                              |
| Active branch        |   main-6.2 | Last push 1 Dec 2026                                |


# Challenges & Blockers
 - Contributor concentration: major contributors from the same organization - need to extend community
 - Community or adoption barriers: The main barrier is reaching new users and organizations.
 - Exposure: expand product reach 

# Roadmap & Goals for Next 6 Months
 - Short term:
    - Major Performance improvements migration from Enterprise version
    - Support RUST API
    - Reduce the dependency-vulnerability backlog and ETA for vulnerabilities mitigation
- Long term:    
    - New TimeBase storage: increased throughput and linear scalability for read/write
    - Stability

# TOC Support Needed
  - Contributor growth: help promoting the project (FINOS blog, events, Open Source in Finance Forum) to bring in contributors from other organizations in financial domain.

# Additional Information
About TimeBase: https://www.deltixlab.com/timebase     
TimeBase-MCP: https://github.com/epam/TimeBase-MCP     
TimeBase Admin:  https://github.com/epam/TimebaseWS     
TimeBase Crypto Connectors: https://github.com/epam/TimebaseCryptoConnectors       
