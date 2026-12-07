# 게임 VOC 분류 및 대응 우선순위 시스템

게임 고객의 문의와 피드백(VOC, Voice of Customer)을 이슈 단위로 묶고, 운영자가 **어떤 문제부터 대응할지와 그 근거**를 확인할 수 있도록 만든 프로젝트입니다. 고객 문의 접수부터 분류, 심각도 평가, 우선순위 산정, 관리자 화면 조회까지 하나의 흐름으로 구현했습니다.

**기술 스택** · Python · FastAPI · SQLAlchemy · SQLite · HTML/CSS/JavaScript · unittest

[최종 발표자료 및 시연 화면(PPT)](deliverables/VOC_멀티에이전트_발표자료_최종제출본.pptx)

## 해결한 문제

같은 게임 오류도 고객마다 다른 말로 문의합니다. 문의를 한 건씩 보면 반복되는 문제를 파악하기 어렵고, 문의 건수만으로 순위를 매기면 접수가 적은 계정 보안 이슈를 놓칠 수 있습니다. 게임명·카테고리·세부 주제로 문의를 묶고, 피해 수준과 최근 문의 추세를 함께 반영해 이슈별 대응 순위를 계산했습니다.

## 핵심 설계와 구현

| 단계 | 구현 내용 |
| --- | --- |
| Agent A · 수집·정제 | 접수 채널을 표준화하고, 이메일 등 정해진 패턴의 민감정보를 마스킹한 본문을 저장합니다. [접수 정제 코드](app/services/voc_service.py) |
| Agent B · 분류·그룹화 | 카테고리·세부 주제와 위험 신호를 추출합니다. 같은 게임·카테고리·세부 주제에 해당하는 문의를 같은 그룹에 연결합니다. [분류 코드](app/services/classification_service.py) |
| Agent C · 심각도 평가 | 기능 영향, 피해 규모, 복구 난이도, 시간 민감도를 기준으로 피해 수준을 평가합니다. 개인정보·계정 보안 등 위험 신호를 점수에 반영합니다. [심각도 계산 코드](app/services/priority_service.py) |
| Agent D · 대응 순위 | 심각도(60%), 누적 문의량(25%), 증가 추세(15%)를 반영해 P0~P3 등급과 근거를 표시합니다. 증가 추세는 최근 7일과 직전 7일의 문의 건수를 비교합니다. [우선순위 계산 코드](app/services/priority_service.py) |

- **긴급 이슈 보호** · 심각도가 ‘긴급’이면 P0, ‘높음’이면 최소 P1로 유지해 문의량이 적어도 대응 우선순위에 반영합니다.
- **접수와 분석 상태 구분** · 웹 문의를 우선 저장하고 분류와 순위 갱신을 이어서 실행합니다. 처리 중 오류가 발생하면 접수번호와 ‘분석 대기’ 상태를 반환합니다. [접수 처리 코드](app/services/intake_service.py)
- **시연 예시** · “로그인 후 게임이 계속 튕겨요”를 `기술 오류 > 강제 종료`로 분류합니다. 같은 게임의 동일한 유형 문의는 같은 그룹에 쌓이며, 운영자는 관리자 화면에서 문의량과 순위 근거를 확인할 수 있습니다.

## 구현 범위

웹 문의 화면을 구현했고, 전화 상담과 SNS는 출처가 다른 VOC를 가정한 API 입력 및 시연 데이터로 다뤘습니다. 기본 FastAPI 실행은 외부 API 키 없이 동작하는 규칙 기반 로컬 프로토타입입니다. Agent A·B 코드에는 선택적 OpenAI API 어댑터를 마련했고, 현재 웹 실행 경로는 규칙 모드를 사용합니다. [Agent별 페르소나와 입력·출력 기준](prompts/README.md)

## 로컬 실행 및 시연

저장소를 내려받은 뒤 프로젝트 루트에서 실행합니다. 아래 명령은 Windows PowerShell 기준입니다.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe main.py
```

서버가 시작되면 기본 위치인 `data/game_voc.db`에 SQLite 테이블이 생성됩니다.

| 화면 | 주소 | 확인할 내용 |
| --- | --- | --- |
| 고객 문의 | [`/voc`](http://127.0.0.1:8000/voc) | 게임과 플랫폼을 선택하고 예시 문의를 제출 |
| 관리자 문의함 | [`/admin/inbox`](http://127.0.0.1:8000/admin/inbox) | 최근 접수 내역, 분류 결과, 연결된 이슈 그룹 확인 |
| 관리자 대시보드 | [`/admin`](http://127.0.0.1:8000/admin) | 이슈별 대응 등급, 문의량과 우선순위 근거 확인 |
| API 문서 | [`/docs`](http://127.0.0.1:8000/docs) | 단건·일괄 접수, 분류, 이슈 및 우선순위 API 확인 |

미리 준비된 여러 유형의 VOC로 시연하려면 별도 PowerShell에서 `.\.venv\Scripts\python.exe -m scripts.seed_demo_data`를 실행합니다. [시연 데이터 스크립트](scripts/seed_demo_data.py)

## 테스트

자동 테스트 21개로 개인정보 마스킹, 문의 분류, 그룹 키 생성, 긴급 이슈의 P0 유지, 문의 증가 추세 계산, 접수 처리와 화면 경로를 검증합니다. [테스트 코드](tests)

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```
