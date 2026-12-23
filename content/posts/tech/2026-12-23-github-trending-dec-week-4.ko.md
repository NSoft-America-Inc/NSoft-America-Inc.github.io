---
title: "GitHub 트렌딩 Top 10 +2 (12월 4주)"
date: 2026-12-23T15:00:00-06:00
draft: false
translationKey: github-trending-2026-dec-week-4
tags: ["GitHub", "AI-Agents", "Gemini", "Rust"]
categories: ["Tech"]
description: "12월 4주 GitHub 트렌딩 영상이 소개한 12개 위치를 정리하고, Gemini API 코드를 작성할 때 스킬을 활용하는 흐름을 살펴봅니다."
author: "NSoft America"
---

코딩 에이전트에 Gemini API 응답을 JSON으로 받는 코드를 요청하면, 프로젝트에 설치된 SDK와 맞지 않는 예제가 나올 수 있습니다. 12월 4주 GitHub 트렌딩 8위에 소개된 Gemini Skills는 에이전트가 코드를 쓰기 전에 API 문서와 예제를 찾아보도록 돕습니다. 이번 목록에는 이처럼 에이전트가 참고할 자료와 Rust로 만든 데스크톱 앱이 함께 올랐습니다.

## 12월 4주에 소개된 12개 위치

Solostack의 영상 설명란을 정리한 자료에 따르면, 집계 시각은 **2026년 12월 23일 오전 6시(KST)**입니다. 1~10위는 당시 GitHub 주간 트렌딩 페이지 표시 순서입니다. GitHub가 표시한 순위와 주간 스타 증가량은 별개의 지표입니다. 추가 1은 주간 12위, 추가 2는 영상이 12월 22일 밤 일간 1위로 소개한 항목입니다. 순위와 영상 구간은 영상 노트의 기록을 따랐고, 저장소 용도는 GitHub의 프로젝트 설명과 대조했습니다. 당시 트렌딩 페이지의 스냅샷은 확인하지 못했습니다. [GitHub 주간 트렌딩](https://github.com/trending?since=weekly)

| 순위 | 저장소 | 용도 | 영상 구간 |
| --- | --- | --- | --- |
| 1위 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | 코딩 에이전트로 제품 소개 영상과 모션 그래픽을 코드로 만듭니다. | [10:40](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=640s) |
| 2위 | [openai/plugins](https://github.com/openai/plugins) | OpenAI 플러그인 모음입니다. | [07:28](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=448s) |
| 3위 | [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | Claude Code의 설정과 작업 요령을 정리한 커뮤니티 자료입니다. | [06:37](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=397s) |
| 4위 | | 보안 테스트 자동화 | |
| 5위 | [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | AI 학습·추론 워크로드를 위한 분산 파일 시스템입니다. | [04:49](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=289s) |
| 6위 | [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) | Rust로 만든 비공식 Microsoft Teams 채팅 클라이언트입니다. | [03:52](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=232s) |
| 7위 | [Ray-lea/Argus](https://github.com/Ray-lea/Argus) | 프로세스와 자원 사용량을 볼 수 있는 Rust 기반 Windows 작업 관리자입니다. | [02:57](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=177s) |
| 8위 | [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | Gemini API와 SDK를 연동할 때 에이전트가 읽는 문서와 예제 모음입니다. | [02:13](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=133s) |
| 9위 | 원본에서 저장소 미확인 | 콘텐츠 열람 앱 | [01:42](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=102s) |
| 10위 | [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | 회의를 기록하고 전사·요약하는 로컬 우선 앱입니다. | [00:43](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=43s) |
| 추가 1 (주간 12위) | [commaai/openpilot](https://github.com/commaai/openpilot) | 지원 차량에 운전자 보조 기능을 제공하는 오픈소스 프로젝트입니다. | [08:23](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=503s) |
| 추가 2 (일간 1위) | [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | 격리 환경에서 컴퓨터 사용 작업을 실험하는 에이전트입니다. | [09:34](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=574s) |

영상 설명란에 따르면 Argus는 주간 스타가 **11,237개** 늘었습니다. 영상이 설명한 시작 시간 **Argus 약 1초, Windows 작업 관리자 약 6초**는 개발자가 부하가 걸린 노트북에서 비교한 사례입니다. 이 글에서는 스타 증가량을 다시 집계하거나 실행 시간을 직접 측정하지 않았습니다. [영상 속 Argus 비교](https://www.youtube.com/watch?v=Cg_972Y3Kp4&t=190s)

## Gemini Skills로 API 코드 초안 검토하기

예를 들어 회의 메모에서 요약과 할 일을 JSON으로 받는 기능을 만든다고 가정합니다. 에이전트에 프로젝트 언어, 설치된 SDK 버전, 사용할 모델, 기대하는 JSON 구조를 알려 줍니다. Gemini Skills는 에이전트가 구조화 출력에 관한 문서와 예제를 찾는 데 쓰입니다. 작성한 초안에서 SDK 호출 방식과 모델 지원 여부를 확인하고, 비식별 샘플로 응답이 기대한 구조인지 검증합니다. [Gemini Skills 저장소](https://github.com/google-gemini/gemini-skills) · [Gemini API 구조화 출력 문서](https://ai.google.dev/gemini-api/docs/structured-output)

{{< figure src="/images/gemini-skills-workflow.ko.svg" alt="요청과 SDK 버전 및 JSON 구조를 입력하고, 에이전트가 Gemini Skills를 참조해 코드 초안을 만들면, 사람이 문서와 샘플 응답을 확인하는 네 단계" caption="Gemini Skills를 참조하는 단계와 사람이 SDK 호환성 및 응답 구조를 확인하는 단계를 보여 줍니다." >}}

효과를 확인하려면 같은 에이전트에 같은 요청과 SDK 버전을 주고 스킬을 적용한 경우와 적용하지 않은 경우를 비교해 보세요. 첫 실행 성공 여부와 기대한 JSON 구조를 충족했는지 기록하면 차이를 확인하기 쉽습니다. 이 비교 실험은 아직 실행하지 않았습니다.
