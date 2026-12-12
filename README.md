# Smart Session Engine

![Smart Session Engine showcase](smart-session-engine-showcase.svg)

Modular Python session-management engine with per-IP task scheduling.

Smart Session Engine is an engineering project built around reliable session scheduling. It features performance metrics, simulated behavioural timing strategies, adaptive strategy selection using an epsilon-greedy bandit, abstract platform-client interfaces, proxy management, configurable retry mechanisms, and YAML-based configuration, with Docker support.

Strongest result: two sessions sharing one IP caused both to fail. Fixed by enforcing one session per IP with strict proxy mode and cooling down failed proxies, verified by integration tests.

## Features

- Per-IP task scheduling, one session per IP
- Adaptive strategy selection using an epsilon-greedy bandit
- Proxy management with cooldown for failed proxies
- Configurable retry mechanisms and YAML configuration
- Docker support, pytest suite with 26 tests passing

## Portfolio

https://andion-skybrain.space.fast/

Showcase only. Graphics and feature summary. Source code is private.
