# hyun

보안관제와 LLM 보안을 함께 다룹니다. 탐지 룰과 게이트웨이를 직접 만들고, 결과는 재현 명령이 있는 숫자로 남깁니다.

## 대표 프로젝트

### [AI Sentinel](https://github.com/highhyunGit/ai-sentinel) — 통합 보안관제 + AI 보안 게이트웨이

- **보안관제**: Nginx·ModSecurity(CRS) WAF → Wazuh 커스텀 룰 → 보안 이벤트 → AI 분석 보고서. Suricata IDS, 웹셸 탐지(정규식 + YARA)
- **취약점 우선순위**: KEV·EPSS·NVD·OSV·KISA 공지를 내 의존성·이미지와 대조해 P1~P4로 정렬
- **LLM 보안**: 프롬프트 인젝션 점수 규칙, 한국어 PII 마스킹(Presidio 확장), 출력 유출 탐지, MCP 도구 권한·승인 큐, JWT·RBAC, 감사 로그, 예산 상한

| 측정 | 결과 |
|---|---|
| WAF | 공격 10/10 차단, 정상 4/4 통과 (알려진 미탐 1건 공개) |
| Wazuh·Suricata 룰 회귀 | 시나리오 40개·18개 전부 통과 (CI) |
| 인젝션 공개 데이터셋 | 탐지 9/60, 오탐 0/56 — 오탐 0을 우선한 규칙의 한계까지 보고서로 공개 |
| 실제 LLM 경유 검증 | 연락처·메일이 모델에 전달되지 않음, 인젝션 차단 시 사용량 증가 없음 (호출 3회 0.20원) |
| 테스트 | 361 passed |

`Python` `FastAPI` `Wazuh` `Suricata` `ModSecurity` `YARA` `Presidio` `LiteLLM` `PostgreSQL` `React` `Docker`

### [AX WorkHub](https://github.com/highhyunGit/ax-workhub) — 승인 기반 업무 자동화 에이전트

- **규칙 우선, LLM은 보조**: 규칙으로 정해지는 라우팅·분류·검증은 LLM을 부르지 않음
- **쓰기는 승인 후 1회**: Notion·파일·Drive 쓰기는 LangGraph interrupt로 멈추고, 다른 승인자가 내용 해시를 확인한 뒤에만 실행. 재사용 시 409
- **이중 승인**: 쓰기 도구는 AI Sentinel 보안 승인까지 받아야 실행. Sentinel이 응답하지 않으면 막음(fail closed)

| 측정 | 결과 |
|---|---|
| Sentinel 연동 E2E | 21/21 |
| 실제 LLM(Claude Haiku 5.5) | 라우팅 5/5, 호출 7회 0.59원, PII 원문이 응답·이력에 없음 |
| 문서 분류 홀드아웃 | 분류 7/10, 필드 9/38 — 규칙 추출이 일반화되지 않는다는 결과도 그대로 공개 |
| 테스트 | 231 passed |

`Python` `LangGraph` `MCP` `FastAPI` `pandera` `React` `Docker`

### [detection-lab](https://github.com/highhyunGit/detection-lab) — 공격 재현 → Sigma 룰 → 탐지·오탐 자동 채점

- 리눅스 공격 기법을 시나리오마다 새로 띄운 네트워크 없는 컨테이너에서 **실제로 실행**하고, strace로 프로세스 실행(Sysmon for Linux 형식)과 파일·연결·권한 변경(auditd 형식)을 기록
- Sigma 룰 26개(프로세스 14, auditd 11, 상관 1, ATT&CK v20.2), 직접 만든 Sigma 평가기(상관 룰 포함)로 채점, pySigma로 Splunk·Elastic 변환
- strace 근사치를 믿지 않고 **실제 auditd**(GitHub Actions 러너)로 전 시나리오를 다시 기록해 같은 룰로 비교: 차이(pkill→pgrep 링크, seccomp가 막은 mount는 auditd에 안 남음)를 찾아 룰에 반영해 판정 일치 358/364 → **1,079/1,079**
- 변환된 쿼리를 **실제 Elasticsearch**(CI가 매번)와 **실제 Splunk**(로컬)에서 실행해 26/26 룰이 평가기와 같은 결과인지 확인. 이 검사로 대소문자 무시 필드에서 정규식 `\S`가 뒤집히는 문제를 찾아 고침
- 같은 실제 auditd 기록을 **Wazuh 기본 룰**에 넣어 비교: 기본 룰은 공격·정상 모두에 level 3 기록성 경보만 냄(level 7 이상 0). Sigma 룰을 Wazuh 필드로 옮기면 디코더가 16진수 명령 인자를 버려 한 줄 코드 탐지를 잃는 것도 측정(대화형 시점 85% 유지)
- 사람이 쓴 공개 세트 **Atomic Red Team** 리눅스 테스트 59개로도 측정(못 잡은 테스트를 정찰·재현 불가·실제 미탐 6개로 분류하고 미탐은 룰에 반영)
- 기법마다 **우회 변형**을 넣어 못 잡는 것도 기록하고, **룰을 보지 않고 쓴 홀드아웃**으로 일반화 수치를 측정. 룰을 바꾼 뒤에는 홀드아웃을 새로 만듦

| 측정 (룰을 고정한 뒤 보지 않고 쓴 10차 홀드아웃) | 결과 |
|---|---|
| 공격 변형 탐지 | **44/48** (프로세스 룰만 40, 실제 auditd 44) |
| 정상 명령 오탐 | **7/40** (6건은 공격과 동작이 같은 경계 사례) |

오탐은 대부분 백업 cron 등록·CI 키 등록처럼 공격과 동작이 같은 정상 작업이고, 놓친 것과 새 룰이 만든 오탐도 그대로 적었다. 룰을 고칠 때마다 홀드아웃을 새로 만들어 10차까지 있다. CI가 푸시마다 1,079개 시나리오를 다시 실행·채점한다.

`Python` `Sigma` `pySigma` `MITRE ATT&CK` `auditd` `strace` `Elasticsearch` `ES|QL` `Splunk` `Wazuh` `Atomic Red Team` `Docker` `GitHub Actions`

## 일하는 방식

- 보안 테스트는 본인 소유 로컬 Docker 환경에서 가상 데이터로만 합니다.
- 수치마다 재현 명령과 측정일을 적고, 자체 데이터와 홀드아웃·공개 데이터 결과를 나눠 씁니다.
- 약한 결과와 알려진 미탐도 숨기지 않습니다.
