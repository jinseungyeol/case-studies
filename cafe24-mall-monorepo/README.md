# Cafe24 멀티브랜드 모노레포 운영 체계

> 13개 D2C 브랜드의 Cafe24 자사몰 스킨을 한 저장소에서 버전 관리하고, 검증된 파이프라인으로 staging에서 운영으로 반영하며, 디자인 토큰과 Claude Code 스킬로 반복 작업을 표준화한 운영 체계.

- **팀 규모**: 자사몰 운영 1인 전담 (도입 전: 퍼블리셔 3인이 4개 브랜드씩 분담)
- **참여도**: 파이프라인, 디자인 시스템, 운영 체계 설계 및 구축 100%

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Google Apps Script](https://img.shields.io/badge/Google_Apps_Script-4285F4?logo=google&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?logo=figma&logoColor=white)
![Style Dictionary](https://img.shields.io/badge/Style_Dictionary-000000?logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?logo=anthropic&logoColor=white)

## 1. 문제 정의

Cafe24 스킨은 원래 admin 에디터나 FTP로 직접 고친다. 브랜드가 13개가 되면서 "누가 언제 무엇을 바꿨는지" 이력이 없고, 운영 사이트를 직접 건드리다 실수가 나도 되돌릴 기준이 없었다.

여기에 세 가지 문제가 겹쳤다.

- **인력 구조**: 퍼블리셔 3인이 4개 브랜드씩 맡던 중 두 명이 연이어 퇴사했다. 회사는 충원을 제안했지만, 브랜드마다 같은 유형의 수정(문구, 배너, 상품별 노출 토글, 쿠폰 조건)이 반복되는 구조라 사람을 뽑아도 반복 작업은 사람 수만큼 늘어난다.
- **디자인과 코드의 단절**: 디자이너의 Figma 시안과 운영 화면이 서로를 참조하지 못했다. 시안의 색과 간격은 추정값이고 코드의 값은 브랜드마다 흩어져 있어 같은 수정을 두 번 했다.
- **요청 경로**: 타팀 수정 요청이 DM으로 흩어져 들어와 담당자가 복사해 처리하고 회신하는 중간다리를 맡고 있었다.

## 2. 가설

1. 반복 수정은 인력 문제가 아니라 작업 방식 문제다. 브랜드별 화면 요소의 위치와 변경 규칙을 매핑해 두면 AI 코딩 도구가 같은 유형의 요청을 안정적으로 처리하고, 충원 없이 1인이 13개 브랜드를 맡을 수 있다.
2. 운영 사고는 조심한다고 막히지 않는다. 모든 변경이 staging 스킨을 먼저 거치고 사람이 승인해야만 운영에 반영되는 구조를 만들면 AI가 만든 변경도 안전하게 받을 수 있다.
3. 디자인 시스템은 예쁜 컴포넌트 모음이 아니라 운영 화면의 정확한 거울이어야 쓸모가 있다. 값을 실측해 토큰으로 만들고 Figma와 코드가 같은 토큰을 바라보게 하면 시안과 화면의 불일치가 구조적으로 사라진다.

## 3. 시스템 아키텍처

```mermaid
flowchart TD
    A["자연어 요청 / 코드 변경"] --> B["main push"]
    B --> C["브랜드별 배포 워크플로<br/>(staging 스킨, 변경분만 전송)"]
    C --> D["staging URL 검증 — 사람"]
    D -->|"운영 반영 명시 요청"| E["promote 워크플로"]
    E --> F{"M-smart 검증<br/>운영 파일 hash 대조"}
    F -->|"일치"| G["운영 스킨 반영<br/>+ prod 태그"]
    F -->|"충돌 감지"| H["배포 중단<br/>admin 직접 수정 발견"]
    H --> I["import 워크플로<br/>운영 → 저장소 역방향 동기화"]
    I --> B
```

자세한 구조는 [docs/architecture.md](./docs/architecture.md) 참고.

## 4. 실행

- **스킨 코드의 git 이관과 push 자동배포 ×13**: 브랜드 폴더 변경 시 해당 브랜드만 staging 스킨에 incremental 배포(수십 초). 범용 FTP 액션 비호환은 lftp로, 대소문자만 다른 phantom 파일은 배포 전 게이트로, 봇 커밋이 후속 워크플로를 못 깨우는 GitHub 정책은 직접 호출로 풀었다. ([트러블슈팅](./docs/troubleshooting.md))
- **staging-first + 명시적 promote**: 운영 반영은 사람이 명시적으로 실행할 때만, 운영 파일 hash 대조 게이트를 거쳐서. admin 직접 수정 흔적이 있으면 배포를 중단하고 역방향 import로 저장소에 먼저 합친다.
- **AI 처리 절차(Claude Code 스킬 ×13)**: 브랜드별로 화면 요소의 위치와 변경 규칙을 mapping으로 정의하고, 자연어 요청을 recipe 매칭, 수정, staging 배포까지 처리하는 절차를 스킬로 적었다. 운영 반영이 승인되면 그 변경이 recipe로 자동 누적된다.
- **Slack 접수 에이전트 파이프라인**: 실요청 40여 건과 recipe 30종, DM 원문 15건을 분석해 요청 유형을 도출하고, 접수 폼에서 AI 처리, staging 반영, 스레드 회신, 요청자 확정 시 운영 배포까지 이어지는 흐름을 설계했다. 커스텀 Slack 앱이 조직 승인 대상이라는 제약을 내장 워크플로 빌더와 Sheets, Apps Script 다리로 풀어 상시 서버와 비용 없이 구성했고, 동시성 정책과 4겹 트리아지를 두었다. ([설계 문서](./docs/slack-agent-pipeline.md))
- **브랜드별 운영 지식의 문서화**: 에이전트가 사람 승인 없이 처리해도 되는 범위를 AI의 판단에 맡기지 않으려고, 브랜드마다 다른 스펙과 정책, 예외 조건을 문서로 옮기고 있다. 먼저 한 브랜드를 대상으로 운영 로그와 처리 이력, 스킨 코드를 대조해 손대면 안 되는 영역과 근거를 정리하고, 에이전트가 읽는 허용 목록으로 만들어 계획, 수정 결과, 검증의 세 단계에서 대조하게 했다. 오프라인 테스트를 통과했고 실제 접수 채널 적용 전 시험 단계다. ([설계 문서](./docs/slack-agent-pipeline.md))
- **디자인 토큰 파이프라인**: 라이브 페이지를 노드 단위로 직렬화해 Figma 플러그인으로 재구성하는 자체 도구 h2f를 만들어 레퍼런스를 실물 기준으로 확보했다. 스킨 CSS의 색, 타이포그래피, 간격, 모서리 분포를 실측해 Tokens Studio 토큰으로 정리하고, Style Dictionary로 CSS 변수를 빌드해 스킨에 배포했다. 디자이너가 Tokens Studio에서 push하면 GitHub Actions가 CSS를 다시 빌드하고 drift를 검증한다. 그 위에서 Foundation, Atoms, Organisms, 참조 페이지 swap 순서로 Figma 컴포넌트를 세워 컴포넌트를 고치면 참조 화면이 함께 바뀌는 단일 소스를 만들었다.
- **추적 데이터 정합성**: GA4 구매 이벤트 누락을 주문완료 페이지의 추적 블록 누락으로 밝혀 수정하고, 외부 추적 스크립트의 체류 0초 유입은 13개 몰과 GTM 컨테이너를 전수 점검한 뒤 제거했다. ([문서](./docs/tracking-integrity.md))

자세한 설명은 [docs/main-features.md](./docs/main-features.md) 참고.

## 5. 검증

- **토큰 치환의 픽셀 대조**: staging 스킨에서 전후 스크린샷을 diff했다. 한 브랜드는 207개 파일 2,566건을 치환하고 6개 페이지를 비교해 리스트 페이지 차이 0%, 나머지 차이는 애니메이션 위상과 안티앨리어싱으로 0.035% 이하임을 확인한 뒤 운영에 올렸다.
- **운영 반영 경로의 단일화**: 모든 운영 반영은 promote 워크플로의 hash 게이트를 거쳐 prod 태그로 남는다. 2026년 5월부터 10월까지 prod 태그 297회가 이 경로로 나갔다.
- **추적 수정의 실측**: GA4 수정은 테스트 주문으로 dataLayer와 수집 요청이 실제로 나가는지 확인했고, 외부 스크립트 제거 후 해당 도메인 요청 0건을 검증했다.
- **접수 흐름의 단계 검증**: 요청 유형별로 접수 폼과 트리아지 규칙을 맞춘 뒤 staging에서 단계별로 확인했다.

## 6. 결과

- **퍼블리셔 3인이 4개 브랜드씩 분담하던 운영을 충원 없이 1인 전담으로 전환**. 2026년 6월부터 9월 중순까지 운영팀 요청 143건을 이 체계로 처리했다.
- 디자인 토큰 CSS가 8개 브랜드 스킨에 배포됐고, 3개 브랜드는 Figma 디자인 시스템(토큰, Foundation, Atoms, Organisms, 참조 페이지 단일 소스)까지 완주했다. 한 브랜드 기준 참조 프레임 52개, Atoms 11종, Organisms 9종.
- 배포 이력과 리뷰 부재에서, 모든 변경이 git 이력, staging 검증, 승인 게이트를 거치는 구조로. 파일 몇 개 수준의 변경은 push 후 수십 초 내 staging 반영.

## 7. 회고

- 규칙이 없으면 AI도 반복을 못 한다. 스킬과 recipe로 "어디를 어떻게 바꾸는가"를 먼저 적어 두자 AI 처리의 편차가 줄었고, 사람이 승인하는 지점을 고정하자 속도를 잃지 않고 안전해졌다.
- 디자인 시스템은 추정값으로 만들면 사고가 난다. 실측과 픽셀 대조를 원칙으로 삼은 뒤에야 디자이너와 같은 값을 보게 됐다.
- 자동화 인프라의 비용 한계(GitHub Actions 무료분)를 설계 초기에 계산하지 않아 운영 중 실행 환경을 다시 구성해야 했다. 처리량 추정을 먼저 하는 것이 다음 설계의 첫 단계다.

## 맡은 역할

- 스킨 코드의 git 이관 및 모노레포 구조 설계
- 브랜드별 자동배포, promote, import 워크플로(GitHub Actions + lftp) 작성
- 가드 스크립트(Python) 및 운영 규율 문서 체계 설계
- Claude Code 스킬 13종, recipe 체계 설계 (자연어 요청의 AI 처리 절차)
- h2f(HTML에서 Figma) 캡처 도구, Tokens Studio와 Style Dictionary 토큰 파이프라인 구현
- Slack 접수 에이전트 파이프라인 설계 및 구축

## 문서

| 문서 | 내용 |
|---|---|
| [architecture.md](./docs/architecture.md) | 저장소 구조, 배포 파이프라인, 구조적 격리 |
| [tech-stack.md](./docs/tech-stack.md) | lftp, GitHub Actions, Claude Code 등 선택 이유 |
| [main-features.md](./docs/main-features.md) | 주요 기능 상세 |
| [troubleshooting.md](./docs/troubleshooting.md) | Cafe24 종특 함정과 해결 과정 |
| [slack-agent-pipeline.md](./docs/slack-agent-pipeline.md) | Slack 접수 에이전트 설계 문서 |
| [tracking-integrity.md](./docs/tracking-integrity.md) | GA4 구매 이벤트 누락 수정, 외부 추적 스크립트 조사와 제거 |
