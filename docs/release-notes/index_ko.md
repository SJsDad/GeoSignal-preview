---
layout: default
title: 릴리즈 노트
description: 주요 기능 변경과 검토 범위
permalink: /ko/release-notes/
lang: ko
---

# 릴리즈 노트

사용자에게 달라진 기능과 검토 범위를 버전별로 요약합니다. 상세 구현·보정·튜닝·벤치마크 기록은 비공개 기술 문서로 관리합니다.

## 버전

v0.14.0에서는 자동 분석으로 검토하는 레이아웃 영역을 넓혔습니다. v0.14.1에서는 로컬 연구용 광학 분석의 반복 실행 시간을 줄였습니다.

v0.13에서는 분석 코드를 정리하고 반복 계산을 줄인 뒤, 기존에 평가한 광학·보정 방식을 Render 서비스에 통합했습니다. v0.12.3은 Cell Area 광원 샘플링의 동일 밀도 비교를 정리합니다. v0.12.2는 맨해튼 전용 Exact Area 래스터화 실험을 요약합니다. v0.12.1은 라이브 레이아웃 분석 서비스의 보정 기준 선택과 일관성을 개선했습니다. v0.12는 한영 6f 교육용 데모와 학습 노트를 제공합니다.

| 버전 | 주요 내용 |
| --- | --- |
| [v0.1]({{ '/ko/release-notes/v0.1/' | relative_url }}) | 초기 형상 검토 도구 |
| [v0.2]({{ '/ko/release-notes/v0.2/' | relative_url }}) | 웹 프리뷰 |
| [v0.3]({{ '/ko/release-notes/v0.3/' | relative_url }}) | 형상 검토 화면 |
| [v0.4]({{ '/ko/release-notes/v0.4/' | relative_url }}) | 광학 반응 시각화 |
| [v0.5]({{ '/ko/release-notes/v0.5/' | relative_url }}) | 형상 처리 검토 |
| [v0.6]({{ '/ko/release-notes/v0.6/' | relative_url }}) | 후보 분포와 패턴 검토 |
| [v0.7]({{ '/ko/release-notes/v0.7/' | relative_url }}) | 검토 결과 연결 |
| [v0.8]({{ '/ko/release-notes/v0.8/' | relative_url }}) | 초점·상대 도즈 비교 |
| [v0.8.1]({{ '/ko/release-notes/v0.8.1/' | relative_url }}) | 반복 비교 개선 |
| [v0.9]({{ '/ko/release-notes/v0.9/' | relative_url }}) | 광학 계산 일관성 검토 |
| [v0.10]({{ '/ko/release-notes/v0.10/' | relative_url }}) | 레이아웃 검토 화면 개선 |
| [v0.11]({{ '/ko/release-notes/v0.11/' | relative_url }}) | 수치 정확도 연구 요약 |
| [v0.12]({{ '/ko/release-notes/v0.12/' | relative_url }}) | 한영 6f 교육용 데모와 학습 노트 |
| [v0.12.1]({{ '/ko/release-notes/v0.12.1/' | relative_url }}) | 레이아웃 보정 기준 선택과 일관성 개선 |
| [v0.12.2]({{ '/ko/release-notes/v0.12.2/' | relative_url }}) | 맨해튼 마스크 준비 시간과 수치 정확도 |
| [v0.12.3]({{ '/ko/release-notes/v0.12.3/' | relative_url }}) | 원주 투영과 무게중심 광원 샘플링 비교 |
| [v0.13]({{ '/ko/release-notes/v0.13/' | relative_url }}) | 분석 코드 정리, 실행 최적화와 Render 서비스 통합 |
| [v0.14.0]({{ '/ko/release-notes/v0.14.0/' | relative_url }}) | 선폭·간격 자동 분석의 검토 범위 확대 |
| [v0.14.1]({{ '/ko/release-notes/v0.14.1/' | relative_url }}) | 로컬 광학 엔진의 계산 속도, CD 정확도와 공정창 판정 |

## 읽는 순서

[홈]({{ '/ko/' | relative_url }}) → [데모]({{ '/ko/demo/' | relative_url }}) → [방법론]({{ '/ko/method/' | relative_url }})에서 현재 사용 흐름을 먼저 살펴보세요. 초기 버전은 보존된 개발 기록을 바탕으로 요약했으며, 과거 결과가 현재 서비스 성능이나 실제 공정 정확도를 보증하지는 않습니다.
