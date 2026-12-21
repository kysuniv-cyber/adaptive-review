# adaptive-review

변경 내용에 맞춰 모델을 고르는 Claude Code 코드 리뷰 플러그인입니다. 읽기 전용 `code-reviewer` 에이전트가 검토하고, `adaptive-review` 스킬이 diff 전달, 모델 선택, 재검토를 관리합니다. 보고서는 한국어로 작성됩니다.

## 구성

| 경로 | 역할 |
|---|---|
| `agents/code-reviewer.md` | 리뷰어. `Read`, `Grep`, `Glob`만 사용 |
| `skills/adaptive-review/SKILL.md` | 검토 절차와 모델 라우팅 |
| `hooks/` | 리뷰어의 비밀 파일 접근 차단 |
| `tests/` | Hook 단위 테스트와 T01~T12 시나리오 |

## 요구 사항

- Claude Code (2.1.352, Windows에서 확인)
- Python 3 (`python3`, `python`, `py` 중 하나가 PATH에 있어야 함)
- Git (변경 내용 검토에 사용)
- Windows는 Git Bash 필요 (Hook 명령이 셸 문법을 사용)

macOS와 Linux에서는 아직 시험하지 않았습니다.

## 설치

Claude Code 안에서 실행합니다. `<GitHub-계정>`은 저장소 소유자 이름입니다.

```text
/plugin marketplace add <GitHub-계정>/adaptive-review
/plugin install adaptive-review@adaptive-review
```

설치 없이 내려받은 폴더로 실행할 수도 있습니다.

```bash
claude --plugin-dir ./adaptive-review
```

설치한 뒤에는 Claude Code를 다시 시작하세요.

## 사용 예시

```text
/adaptive-review:adaptive-review
/adaptive-review:adaptive-review quick src/utils.py
/adaptive-review:adaptive-review standard 로그인 처리 변경. 요구사항: 5회 실패 시 잠금
/adaptive-review:adaptive-review deep
/adaptive-review:adaptive-review quick src/utils.py haiku
```

### 검토 모드

| 모드 | 범위 |
|---|---|
| Quick | 변경된 코드와 주변 줄 |
| Standard (기본) | 대상 코드와 직접 관련된 모듈 |
| Deep | 프로젝트 전체 |

### 모델 라우팅

| 상황 | 모델 |
|---|---|
| 파일 1개, 약 50줄 이하의 단순 변경 | Haiku |
| 그 밖의 검토 | Sonnet |
| Haiku가 High 이상을 찾거나 판단이 어려움 | Sonnet으로 자동 재검토 |
| 보안 또는 데이터 손실의 Critical | Opus 자동 호출 (작업당 1회) |
| 그 밖의 심층 분석 | 승인 후 Opus |

### 결과

심각도는 `Critical`, `High`, `Medium`, `Low`, `Suggestion`이고, 상태는 `APPROVED`, `APPROVED_WITH_SUGGESTIONS`, `CHANGES_REQUESTED`, `BLOCKED`입니다. 에이전트 간 인계용 JSON도 요청할 수 있습니다.

## 비밀 파일 보호

- 리뷰어의 `Read`, `Grep`이 `.env`, 키, 인증 정보 파일에 접근하면 Hook이 차단합니다.
- 폴더 단위 `Grep`은 소스 확장자 `glob`(예: `*.py`)을 지정해야 합니다.
- Hook은 `adaptive-review:code-reviewer` 호출에만 적용됩니다. 메인 대화와 다른 에이전트는 제한하지 않습니다.
- 스킬은 `git diff`에서 비밀 파일을 제외합니다.

## 한계

- 정적 검토입니다. 코드를 실행하거나 테스트하지 않습니다.
- 파일 이름 패턴으로 차단하므로, 일반 소스 파일에 적힌 비밀값은 리뷰어가 읽을 수 있습니다(값을 출력하지 않도록 지시).
- 검토 범위, Opus 1회, 재검토 2회 제한은 지시문 수준이며 코드로 강제되지 않습니다.

## 테스트

```bash
python tests/test_secret_guard.py     # 모델 호출 없음
python tests/run_cases.py             # 실제 모델 호출 (사용량 발생)
python tests/digest.py tests/results/*.jsonl
python tests/check_json.py
```

`run_cases.py`의 결과는 `tests/results/`에 저장되며 Git에서 제외됩니다. 실행 로그에는 로컬 경로가 들어가므로 공유하지 마세요.
