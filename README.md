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

## 일하는 방식

- 보안 테스트는 본인 소유 로컬 Docker 환경에서 가상 데이터로만 합니다.
- 수치마다 재현 명령과 측정일을 적고, 자체 데이터와 홀드아웃·공개 데이터 결과를 나눠 씁니다.
- 약한 결과와 알려진 미탐도 숨기지 않습니다.
