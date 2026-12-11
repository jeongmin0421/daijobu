# daijobu

현대 AI Insight Campus의 GitHub 활용 특강에서 만든 팀 프로젝트입니다. 교육생이 수업에 필요한 정보와 캠퍼스 주변 안내를 한곳에서 확인할 수 있도록 웹 페이지를 모았습니다.

## 웹사이트

[daijobu 바로가기](https://jeongmin0421.github.io/daijobu/)

## 페이지 안내

홈 화면에서 다음 안내 페이지로 이동할 수 있습니다.

| 페이지 | 주요 내용 및 기능 |
| --- | --- |
| [강의 꿀팁](sites/honeytips.html) | 교육장 운영 시간과 교시·쉬는 시간·점심시간을 안내합니다. 로비 좌석과 정수기, 강의장 앞자리와 출결 QR 마감, 사물함·에어컨 이용 등 캠퍼스 생활 팁도 정리했습니다. 현재 시간이나 QR 마감까지 남은 시간 등 시간에 따라 달라지는 정보도 페이지에서 확인할 수 있습니다. |
| [강의 도구](sites/hyundai-ai-campus-toolkit.html) | Slack, VS Code, Notion, Obsidian, Goodnotes, FigJam, ChatGPT, Gemini 등 수업 도구와 공식 사이트를 소개합니다. 강사별 필기·실습 방법, 수업 전·중·후 학습 흐름을 안내하고, 준비 항목을 체크하면 진행 상태가 브라우저에 저장되는 체크리스트를 제공합니다. |
| [다과 정보](sites/snack-and-drink.html) | 교육장에서 제공하는 과자와 음료 목록, 새로 추가된 항목 표시, 오전 10시·오후 3시 다과 비치 안내를 제공합니다. 페이지에는 확인 시점의 날짜와 시간이 표시됩니다. |
| [편의 시설](sites/convention.html) | 서울 금천구 가산디지털1로 136 인근의 편의점, 약국, 은행·ATM 정보를 분류해 안내합니다. 각 장소의 주소와 네이버 지도 검색 링크를 제공합니다. |
| [휴식 공간 가이드](sites/spaceguide.html) | 교육장 안팎의 휴식 공간 7곳을 소개합니다. 실내·실외 필터로 공간을 분류하고, 공간 카드를 선택하면 위치·시설·특징·이용 팁을 상세 창에서 확인할 수 있습니다. |

다음 페이지는 저장소에 포함되어 있으며, 홈 화면 카드에는 연결되어 있지 않습니다.

| 페이지 | 주요 내용 및 기능 |
| --- | --- |
| [Neal.fun 소개](sites/neal-fun.html) | 개발자 Neal Agarwal의 인터랙티브 웹 실험 사이트를 소개합니다. 사이트의 특징과 추천 상황을 설명하고, Neal.fun으로 이동하는 링크를 제공합니다. |

## 사용 기술

- HTML: 페이지 콘텐츠와 구조
- CSS: 공통 스타일 및 각 페이지 레이아웃
- JavaScript: 현재 시각 표시, 공간 필터·상세 창, 학습 준비 체크리스트 등 페이지 상호작용

프레임워크나 패키지 설치 없이 동작하는 정적 웹사이트입니다. 공통 스타일은 `style.css`에 있으며, 일부 페이지는 페이지 안에 별도 CSS와 JavaScript를 포함합니다.

## 디렉터리 구조

```text
.
├── index.html                         # 홈 화면과 페이지 링크
├── style.css                          # 공통 스타일
├── sites/
│   ├── honeytips.html                 # 강의 꿀팁
│   ├── hyundai-ai-campus-toolkit.html # 강의 도구 및 준비 체크리스트
│   ├── snack-and-drink.html            # 다과 정보
│   ├── convention.html                # 주변 편의 시설
│   ├── spaceguide.html                # 휴식 공간 가이드
│   └── neal-fun.html                  # Neal.fun 소개
└── .github/
    ├── ISSUE_TEMPLATE/                # 이슈 템플릿
    └── PULL_REQUEST_TEMPLATE.md       # 풀 리퀘스트 템플릿
```

## 실행 방법

### 브라우저에서 바로 열기

저장소를 내려받거나 복제한 뒤 `index.html`을 브라우저에서 엽니다.

```bash
git clone https://github.com/jeongmin0421/daijobu.git
cd daijobu
```

### 로컬 웹 서버로 실행하기

Python이 설치되어 있다면 저장소 루트에서 아래 명령을 실행하고, 브라우저에서 `http://localhost:8000`을 엽니다.

```bash
py -m http.server 8000
```

## 기여자

[저장소 기여자 목록](https://github.com/jeongmin0421/daijobu/graphs/contributors)

- [@iyebin](https://github.com/iyebin)
- [@KangChoi023](https://github.com/KangChoi023)
- [@jeongmin0421](https://github.com/jeongmin0421)
- [@2chae1-1](https://github.com/2chae1-1)
- [@hanarindc2-hash](https://github.com/hanarindc2-hash)
