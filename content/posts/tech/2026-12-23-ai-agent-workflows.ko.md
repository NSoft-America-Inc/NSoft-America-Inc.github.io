---
title: "AI 에이전트는 언제 나눠야 할까요?"
date: 2026-12-23T09:00:00-06:00
draft: false
categories: ["Engineering"]
topics: ["AI Engineering"]
tags: ["AI Engineering", "AI Agents"]
description: "한 에이전트로 시작해 언제 작업을 나누고, 무엇을 따로 검토하며, 다음 세션에 어떤 기록을 넘길지 살펴봅니다."
author: "NSoft America"
---

{{< december-23-article-style >}}

월간 보고서에서 내려받은 CSV를 열었더니 날짜가 `12/31/2026`으로 나옵니다. 회계 시스템이 읽을 수 있도록 `2026-12-31`로 바꾸고, 날짜가 없는 행은 빈칸으로 남겨야 합니다. 코드 수정과 파일 확인을 한 AI 에이전트에게 맡기면 한 번의 작업으로 끝낼 수 있습니다. 여기서 에이전트는 파일을 읽고 코드를 고치고 테스트를 실행하는 AI 작업자를 뜻합니다.

같은 요청이 분기 보고서에도 들어오면 두 보고서의 코드를 따로 고치고 시험할 수 있는지부터 확인합니다. 두 작업이 독립적이면 동시에 진행할 수 있습니다. 날짜 오류가 회계에 영향을 준다면, 작업을 나눌 수 있는지와 별개로 실제 CSV를 다른 사람이 확인하게 합니다. 아래는 두 판단이 어디서 달라지는지 보여 주는 예시입니다.

## 월간 보고서부터 고칩니다

에이전트에게 보고서 위치와 기대값을 줍니다. 월말과 연말이 어떻게 표시되어야 하는지, 날짜가 없으면 어느 칸을 비워야 하는지 적어 주세요. 에이전트가 코드를 고치면 샘플 CSV를 만들어 기대값과 대조하게 합니다. 같은 문제를 다음 수정에서도 잡을 수 있도록 날짜와 빈칸을 확인하는 테스트를 남깁니다.

## 분기 보고서가 추가되면 수정 범위를 봅니다

월간과 분기 보고서가 서로 다른 코드를 사용하고 각각 따로 CSV를 만들 수 있다면, 에이전트 두 명이 동시에 작업할 수 있습니다. 각자 맡은 보고서의 수정과 검사까지 담당하게 하고, 변경을 합친 다음 두 파일을 다시 받아 봅니다.

{{< figure src="/images/ai-agent-workflows.ko.svg?v=article-layout" alt="월간 보고서 하나는 수정과 CSV 확인을 한 에이전트가 맡습니다. 보고서별 코드가 분리돼 있으면 월간과 분기를 동시에 수정하고, 변경을 합친 뒤 두 CSV를 확인합니다." caption="보고서별 코드를 따로 고칠 수 있을 때 두 작업을 동시에 시작합니다. 통합한 코드에서는 두 CSV를 모두 다시 확인합니다." >}}

반대로 두 보고서가 같은 날짜 함수를 쓴다면, 한 에이전트가 공통 함수와 테스트부터 고칩니다. 그 뒤에 보고서별로 독립적인 작업이 남았을 때 나눕니다. 남은 일이 짧으면 한 에이전트가 계속 맡는 편이 간단합니다. 두 구성의 시간을 비교할 때는 마지막 작업을 기다리고 변경을 합쳐 다시 검사하는 시간까지 셉니다.

## 회계 파일은 내보내기 화면에서 다시 봅니다

날짜 함수는 빈 입력에 대해 빈 문자열을 반환해도 다운로드한 CSV에는 다른 값이 들어갈 수 있습니다. 보고서 화면에서 내보내는 코드가 빈 날짜를 다른 값으로 바꾸는 경우입니다. 회계에 쓰는 파일이라면 다른 검토자에게 원래 요청과 수정한 코드 버전을 줍니다. 검토자는 기대값을 먼저 적고 작성자가 쓰지 않은 예시로 CSV를 내려받습니다.

{{< figure src="/images/ai-agent-workflows-review.ko.svg?v=article-layout" alt="작성자는 날짜 함수에 12월 31일을 넣어 형식을 확인합니다. 검토자는 날짜 없는 보고서를 화면에서 내려받아 CSV의 빈칸을 확인합니다." caption="함수 테스트는 날짜 변환을 확인합니다. 화면에서 받은 CSV는 내보내기 과정에서 빈칸이 그대로 남는지 보여 줍니다." >}}

기대값과 다르면 검토자가 코드 버전과 입력, 기대값, 실제 값을 남깁니다. 작성자가 수정하면 같은 입력으로 다시 확인합니다. 오류의 영향이 큰 날짜 규칙은 기대값을 정한 테스트로 확인하고, 필요하면 실제로 CSV를 가져오는 회계 담당자와 결과를 대조합니다.

## 남은 시험은 이슈에 이어 적습니다

다운로드한 CSV는 맞지만 회계 시스템에서 가져오기는 아직 시험하지 못했다고 가정해 봅시다. 이슈에 확인한 커밋, 즉 Git에 기록된 코드 버전을 적습니다. 다음 담당자는 그 버전에서 월간 CSV를 내려받고, 회계 시스템에 가져온 뒤 날짜 열을 대조합니다.

{{< figure src="/images/ai-agent-workflows-handoff.ko.svg?v=article-layout" alt="인계 기록 예시입니다. 커밋 X에서 CSV의 2026-12-31과 빈칸을 확인했습니다. 다음 담당자는 회계 시스템에 파일을 가져와 날짜 열을 대조합니다." caption="버전, 확인한 값, 남은 작업을 함께 적으면 다음 담당자가 어디서부터 이어갈지 알 수 있습니다." >}}

코드가 바뀌었다면 이전 검사와 새 검사에 사용한 커밋을 각각 남깁니다. 그래야 회계 시스템에서 본 결과가 어느 CSV에 해당하는지 찾을 수 있습니다.

## 다음 작업에서 비교할 세 가지

Anthropic과 OpenAI의 설계 가이드는 단순한 구성부터 시작하라고 권합니다. Anthropic은 독립 조사 경로가 많은 Research 자체 평가에서 여러 에이전트 구성이 더 높은 점수를 얻었다고 보고했습니다. 그 비교에서는 모델과 토큰 사용량도 달랐습니다. 같은 코드와 결정 사항을 계속 공유해야 하는 개발 작업에 이 결과를 그대로 적용하기는 어렵습니다.

- **작업을 나눌 때**는 한 에이전트가 맡은 경우와 비교해 통합·재검사까지 걸린 시간과 모델 사용량을 기록합니다.
- **검토자를 둘 때**는 작성자의 확인 이후 추가로 발견한 결함과 검토 시간을 기록합니다.
- **다른 세션에 넘길 때**는 다음 담당자가 기록을 읽고 첫 검사를 다시 실행하기까지 걸린 시간을 봅니다.

이 글의 CSV는 재현 예시이며 세 비교는 아직 실행하지 않았습니다. 공개된 실제 작업 기록은 이 글의 [발행 이슈 #8](https://github.com/NSoft-America-Inc/NSoft-America-Inc.github.io/issues/8)과 [Hugo 0.159.0 배포 실행](https://github.com/NSoft-America-Inc/NSoft-America-Inc.github.io/actions/runs/51450118606)에서 확인할 수 있습니다.

## 참고 자료

- [Anthropic · Building effective agents](https://www.anthropic.com/research/building-effective-agents) — 단순한 구성에서 시작하는 원칙, 병렬 분기와 평가자 패턴
- [Anthropic · How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system) — 독립 조사 경로의 분담, 자체 평가와 비용 및 적용 한계
- [Anthropic · Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) — 기능 단위 작업과 세션 간 진행 기록, 실제 화면 검사
- [OpenAI · A practical guide to building agents](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/) — 단일 에이전트의 개선과 역할 분리 조건
- [Lex Fridman Podcast #507 · 인터뷰 공식 전사](https://lexfridman.com/boris-cherny-katelyn-lesse-transcript/) — 에이전트 구성과 작업 분리를 살펴보게 된 계기
