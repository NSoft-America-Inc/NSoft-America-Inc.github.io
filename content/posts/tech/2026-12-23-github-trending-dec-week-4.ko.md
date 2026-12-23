---
title: "GitHub 트렌딩 Top 10 +2 (12월 4주)"
date: 2026-12-23T15:00:00-06:00
draft: false
translationKey: github-trending-2026-dec-week-4
tags: ["GitHub", "AI-Agents", "Gemini", "Rust"]
categories: ["GitHub Trends", "Tech"]
topics: ["Trends"]
series: ["GitHub Trends"]
description: "12월 4주 GitHub 트렌딩 영상이 소개한 12개 위치를 정리하고, Gemini API 코드를 작성할 때 스킬을 활용하는 흐름을 살펴봅니다."
author: "NSoft America"
---

{{< december-23-article-style >}}

코딩 에이전트에 회의 메모에서 할 일을 뽑는 기능을 맡겼다고 해 봅시다. 설치된 SDK에서 동작하지 않는 함수로 초안을 만들었다면, 프로젝트의 버전과 그 버전에 맞는 API 예제를 먼저 알려 주세요. 이번 GitHub 트렌딩 8위의 Gemini Skills는 에이전트가 API 문서와 예제를 찾을 때 참고할 자료입니다. 초안이 나오면 사람이 호출 방식과 응답 내용을 확인합니다.

## 12월 4주 GitHub 트렌딩 12개 항목

Solostack의 영상 설명란을 바탕으로 정리한 집계 시각은 **2026년 12월 23일 오전 6시(KST)**입니다. 1~10위와 추가 1은 당시 GitHub 주간 트렌딩의 표시 순서를 따랐습니다. 추가 2는 영상에서 12월 22일 밤의 일간 1위로 소개했습니다. 표시 순서와 주간 스타 증가량은 별개입니다. 저장소를 식별한 항목은 공식 설명을 대조했습니다. 당시 트렌딩 페이지의 스냅샷은 확보하지 못했습니다.

| 순위 | 저장소 | 용도 |
| --- | --- | --- |
| 1위 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | 코딩 에이전트로 제품 소개 영상과 모션 그래픽을 코드로 만듭니다. |
| 2위 | [openai/plugins](https://github.com/openai/plugins) | OpenAI 플러그인 모음입니다. |
| 3위 | [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | Claude Code의 설정과 작업 요령을 정리한 커뮤니티 자료입니다. |
| 4위 | | 보안 테스트 자동화 |
| 5위 | [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | AI 학습·추론 워크로드를 위한 분산 파일 시스템입니다. |
| 6위 | [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) | Rust로 만든 비공식 Teams 채팅 앱입니다. |
| 7위 | [Ray-lea/Argus](https://github.com/Ray-lea/Argus) | 프로세스와 자원 사용량을 볼 수 있는 Rust 기반 Windows 작업 관리자입니다. |
| 8위 | [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | Gemini API와 SDK를 연동할 때 에이전트가 읽는 문서와 예제 모음입니다. |
| 9위 | 원본에서 저장소 미확인 | 콘텐츠 열람 앱 |
| 10위 | [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | 회의를 기록하고 전사·요약하는 로컬 우선 앱입니다. |
| 추가 1 (주간 12위) | [commaai/openpilot](https://github.com/commaai/openpilot) | 지원 차량에 운전자 보조 기능을 제공하는 오픈소스 프로젝트입니다. |
| 추가 2 (일간 1위) | [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | 격리 환경에서 컴퓨터 사용 작업을 실험하는 에이전트입니다. |

## Gemini API 예제는 설치된 SDK에 맞춰 봅니다

가상의 회의 메모에서 요약과 할 일 목록을 JSON으로 받는다고 가정합니다. 에이전트에게 설치된 SDK 버전, 사용할 모델, 가상 메모, 필요한 JSON 필드를 줍니다. 담당자가 언급되지 않은 할 일은 담당자 값을 비워 두도록 요청합니다. 에이전트는 Gemini Skills에서 구조화 출력에 관한 문서와 예제를 찾아 호출 코드의 초안을 만듭니다.

{{< figure src="/images/gemini-skills-workflow.ko.svg?v=article-layout" alt="팀이 SDK 버전과 원하는 JSON 구조를 줍니다. 에이전트는 Gemini Skills의 API 예제를 찾아 호출 코드를 작성합니다. 검토자는 SDK 호환성과 예시 응답을 확인합니다." caption="SDK 버전과 기대하는 JSON 구조를 먼저 정해 두면, 초안을 받아 무엇을 확인할지 알 수 있습니다." >}}

검토자는 예제의 호출 방식이 프로젝트의 SDK에 맞는지 먼저 봅니다. 그다음 가상 메모를 넣고 필요한 필드가 들어 있는지, 담당자가 메모에 없을 때 응답에서도 비어 있는지 확인합니다. JSON 구조가 맞아도 모델이 원문과 다른 값을 넣을 수 있기 때문입니다. 스킬의 효과를 비교하려면 같은 에이전트, SDK, 모델, 입력을 쓰고 스킬 사용 여부만 바꿔 첫 실행과 응답을 기록합니다. 이 비교는 아직 실행하지 않았습니다.

## 도구를 써 보기 전에 확인할 한 가지

영상 제작을 반복한다면 Cinetic으로 짧은 장면을 만들고 문구를 바꿔 다시 렌더링하는 데 걸리는 시간을 재 볼 수 있습니다. 데스크톱 앱을 바꿀 때는 지금 자주 쓰는 작업으로 시험합니다. 예를 들어 Argus는 자원 사용량을 확인할 때 열어 보고, 비공식 Teams 클라이언트인 rusty-teams는 필요한 채팅 기능과 조직 계정 정책을 먼저 확인합니다.

영상 설명란에 따르면 Argus의 주간 스타는 **11,237개** 늘었습니다. 영상에 소개된 시작 시간은 부하가 걸린 노트북 한 대에서 Argus 약 1초, Windows 작업 관리자 약 6초였습니다. 이 글에서는 스타 증가량을 다시 집계하거나 시작 시간을 측정하지 않았습니다.

## 참고 자료

- [Solostack 원본 영상과 설명란](https://www.youtube.com/watch?v=Cg_972Y3Kp4) · [GitHub 주간 트렌딩](https://github.com/trending?since=weekly)
- 항목별 영상 구간 ([1위](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=640s) · [2위](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=448s) · [3위](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=397s) · [5위](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=289s) · [6위](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=232s) · [7위](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=177s) · [8위](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=133s) · [9위](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=102s) · [10위](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=43s) · [추가 1 (주간 12위)](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=503s) · [추가 2 (일간 1위)](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=574s))
- Argus 측정 조건은 [영상 속 Argus 비교](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=190s)에서 확인할 수 있습니다.
- [Gemini Skills 저장소](https://github.com/google-gemini/gemini-skills) · [Gemini API 구조화 출력 문서](https://ai.google.dev/gemini-api/docs/structured-output)
