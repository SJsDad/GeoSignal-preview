---
layout: default
title: 릴리즈 노트
description: GeoSignal의 형상 분석·광학 모델·계측 기법과 버전별 검증 결과
permalink: /ko/release-notes/
lang: ko
---

# 릴리즈 노트

광학 엔진의 발전은 세 버전에서 확인할 수 있습니다. v0.4에서 Abbe 영상 계산을 구현했고, v0.9에서 같은 광원 조건에서 모든 모드를 포함한 Hopkins/SOCS가 Abbe를 재현하는지 검증했습니다. v0.14.1에서는 모드 수를 줄였을 때의 속도와 측정 오차를 평가해 SOCS를 로컬 연구용 엔진으로 채택했습니다.

## 버전

| 버전 | 주요 기술과 변경 사항 |
| --- | --- |
| [v0.1]({{ '/ko/release-notes/v0.1/' | relative_url }}) | 선폭·간격 규칙의 로컬 검토 |
| [v0.2]({{ '/ko/release-notes/v0.2/' | relative_url }}) | Flask 기반 레이아웃 미리보기 |
| [v0.3]({{ '/ko/release-notes/v0.3/' | relative_url }}) | 에지 기반 규칙과 레이아웃 밀도 |
| [v0.4]({{ '/ko/release-notes/v0.4/' | relative_url }}) | 레이아웃 관심 영역의 Abbe 광학 영상 |
| [v0.5]({{ '/ko/release-notes/v0.5/' | relative_url }}) | 레이아웃 판독기 비교와 Render 데모 |
| [v0.6]({{ '/ko/release-notes/v0.6/' | relative_url }}) | KLayout 네이티브 형상 검사 |
| [v0.7]({{ '/ko/release-notes/v0.7/' | relative_url }}) | Abbe 영상 계산의 메모리 절감 |
| [v0.8]({{ '/ko/release-notes/v0.8/' | relative_url }}) | 초점 변화에 따른 영상과 공정창 |
| [v0.8.1]({{ '/ko/release-notes/v0.8.1/' | relative_url }}) | 초점·도즈 반복 계산의 효율 개선 |
| [v0.9]({{ '/ko/release-notes/v0.9/' | relative_url }}) | Abbe와 Hopkins/SOCS의 수치 교차 검증 |
| [v0.10]({{ '/ko/release-notes/v0.10/' | relative_url }}) | 설계 게이지와 상대 도즈 보정 |
| [v0.11]({{ '/ko/release-notes/v0.11/' | relative_url }}) | 광학 영상과 윤곽의 샘플링 오차 |
| [v0.12]({{ '/ko/release-notes/v0.12/' | relative_url }}) | 한·영 6f 광선·파동 시뮬레이터 |
| [v0.12.1]({{ '/ko/release-notes/v0.12.1/' | relative_url }}) | 고정 설계 게이지를 이용한 기준 도즈 보정 |
| [v0.12.2]({{ '/ko/release-notes/v0.12.2/' | relative_url }}) | 맨해튼 마스크의 면적 기반 래스터화 |
| [v0.12.3]({{ '/ko/release-notes/v0.12.3/' | relative_url }}) | 원형 광원의 경계 샘플링 비교 |
| [v0.13]({{ '/ko/release-notes/v0.13/' | relative_url }}) | 공간 인덱싱과 보정된 광학 모델의 Render 적용 |
| [v0.14.0]({{ '/ko/release-notes/v0.14.0/' | relative_url }}) | 관심 영역을 고려한 선폭·간격 후보 선정 |
| [v0.14.1]({{ '/ko/release-notes/v0.14.1/' | relative_url }}) | 로컬 연구용 광학 엔진에 Hopkins/SOCS 도입 |

초기 버전은 보존된 개발 기록을 바탕으로 정리했습니다. 성능과 정확도 수치는 각 버전에서 명시한 예제와 모델 조건에 해당합니다.

[레이아웃 예시]({{ '/ko/demo/' | relative_url }}) · [방법론]({{ '/ko/method/' | relative_url }}) · [모델 범위]({{ '/ko/notes/research/geosignal-scope/' | relative_url }})
