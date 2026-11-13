# Youngjin Lee

**Product & Embedded Software Engineer | C/C++ · MCU · RS-485/Modbus · Linux/Qt · Verification**

I have worked in product and embedded software development and verification since July 2018: MCU-based control firmware, RS-485/Modbus/UART communication, Linux/Qt applications, and test and release for mass-produced products.

Outside work, I study how to use AI well in engineering. My question is less "what can AI build" and more "how should an engineer work with AI so the result is accurate, efficient, and verifiable."

> **Evidence boundary**
> My AI repositories are personal research built with AI coding assistants. I define the goals, requirements, boundaries, and review and verification criteria; most implementation is done by AI. Most research repositories are private. Nothing here contains employer data or represents employer systems.

## What I research with AI

- **Harness engineering**: choosing the right amount of process for each task by size and risk, and sharing skills, roles, and hooks across repositories.
- **Memory**: keeping source location, hash, and search scope with each piece of context so that stale evidence can be detected.
- **Embeddings**: versioning indexes when the embedding model changes, with switch-over and rollback.
- **Tokens and context**: limiting what the agent reads to the size of the task, so cost and context stay small.

## Main public project

### [mir-yoke](https://github.com/youngjin39/mir-yoke)

My main harness project. A shared capability source for independently owned repositories used with Claude Code and Codex CLI: common operating contracts, permission boundaries, guard hooks, verification records, and session handoffs. Each consuming repository keeps its own goals, data, and policy.

### [agent-cli-starter](https://github.com/youngjin39/agent-cli-starter)

A minimal starter derived from the same ideas: one source of truth for Claude and Codex configuration, with orchestration, execution, and review kept separate.

## Working principles

- Keep one source of truth for each claim.
- Prefer actual changes and verification results over completion reports.
- Separate execution authority from review responsibility.
- Keep private data and employer work outside public artifacts.

## 한국어 소개

2018년 7월부터 제품·임베디드 SW 개발과 검증을 해 온 9년차 엔지니어입니다. MCU 기반 제어 펌웨어, RS-485·Modbus·UART 통신, Linux·Qt 애플리케이션 개발과 양산 제품의 시험·릴리즈를 담당해 왔습니다.

업무 외 개인 시간에는 AI를 엔지니어링에 어떻게 써야 정확하고 효율적인지 연구합니다. 하네스(작업 크기·위험에 맞는 절차), 메모리(근거 위치·hash 기반 추적), 임베딩(모델 변경 시 색인 버전·롤백), 토큰·컨텍스트(작업 크기에 맞춘 읽기 범위)를 주제로 다룹니다. 주요 연구 저장소는 비공개이며, AI 저장소는 AI 코딩 도구로 구현한 개인 연구입니다. 회사 데이터나 회사 시스템을 포함하지 않습니다.

## Links

- [Tech blog](https://maju-tech.blogspot.com/)
- [Notes](https://maju-not.blogspot.com/)
