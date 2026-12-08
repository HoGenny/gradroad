# GradRoad

**선수과목을 위상정렬해 졸업까지의 학기별 수강 로드맵을 짜 주는 웹 프로토타입입니다.**

> 2026.06 · 4인 팀 · 알고리즘 수업 기말 프로젝트 · 최종 로드맵 생성 담당

교육과정표만으로는 선수과목, 개설 학기, 학점 제한, 졸업요건을 한꺼번에 따지기 어렵습니다. GradRoad는 과목 검색, 선수과목 검증, 졸업요건 분석, 이번 학기 추천, 최종 졸업 로드맵 생성을 한 화면에서 제공합니다. 수강신청 전이나 졸업요건을 점검할 때, 복학·편입·전과 후 이수 계획을 다시 짜야 하는 컴퓨터공학과 학생을 위해 만들었습니다.

## 주요 기능

| 기능 | 담당 | 자료구조 | 알고리즘 |
| :--- | :--- | :--- | :--- |
| 과목 검색과 자동완성 | 김유빈 | Trie, Hash Table | Trie 접두사 검색, KMP 문자열 탐색 |
| 선수과목 그래프 검증 | 김도훈 | Directed Graph, Queue/Stack | DFS 사이클 탐지, 위상정렬 |
| 졸업요건 분석과 추천 | 신한서 | DP Table, Priority Queue/Heap | 0/1 Knapsack DP, Greedy 우선순위 선택 |
| 최종 졸업 로드맵 생성 | 신호진 | Stack, Set/Constraint Matrix | 백트래킹, 이분 탐색 |

- 기준 학년·학기와 이수 과목 체크가 바뀌면 모든 결과를 바로 다시 계산합니다.
- 기준 학기를 고르면 그 이전 학기 과목이 자동으로 체크됩니다. 예를 들어 2학년 1학기를 고르면 1학년 과목이 모두 체크됩니다.
- 로드맵은 학점 용량으로 가지치기하고 백트래킹 후보 수를 제한해 경우의 수가 폭발하지 않게 했습니다.
- 추천 결과는 JSON으로, 로드맵은 텍스트나 JSON으로 저장할 수 있습니다.

## 기술 스택

| 구분 | 사용 기술 |
| :--- | :--- |
| 언어 | Python 3.10 이상 (외부 라이브러리 없음) |
| 서버 | Python 표준 라이브러리 `http.server` |
| 프론트엔드 | HTML, CSS, JavaScript |

## 실행 방법

```bash
git clone https://github.com/HoGenny/gradroad.git
cd gradroad
python app.py
```

브라우저에서 `http://127.0.0.1:8000`을 엽니다. Windows는 `run_web.bat`, macOS·Linux는 `./run_web.sh`로도 실행할 수 있습니다.

- **포트 바꾸기:** `python app.py --port 8080`
- **자체 테스트:** `python app.py --test`를 실행하면 API 5개(`summary`, `search`, `prerequisite`, `recommend`, `roadmap`)를 확인하고 `모든 테스트 통과`를 출력합니다.

**사용 순서**

1. 왼쪽에서 기준 학년·학기를 고릅니다.
2. 과목 검색, 선수과목 검증, 추천, 로드맵 탭에서 기능을 실행합니다.
3. 이수 과목 체크를 직접 바꾸면 추천과 로드맵 결과가 달라집니다.

## 폴더 구조

```text
gradroad/
├── app.py                        # 웹 서버와 API
├── run_web.bat / run_web.sh
├── data/                         # 입력 데이터
│   ├── courses.csv
│   ├── prerequisites.csv
│   ├── requirements.csv
│   ├── offerings.csv
│   └── data_source.txt
├── gradroad/                     # 알고리즘 모듈
│   ├── course_search.py
│   ├── prerequisite_graph.py
│   ├── graduation_optimizer.py
│   ├── roadmap_generator.py
│   ├── data_loader.py
│   └── models.py
├── templates/index.html
└── static/                       # style.css, app.js
```

## 참고

- `data/`의 CSV 4개는 제출한 교육과정표를 바탕으로 만든 입력 전용 데이터입니다. 출처는 `data/data_source.txt`에 적었습니다.
