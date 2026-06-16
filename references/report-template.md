# Final Report + Manual Template

Produce one Markdown file. Fill every section from real artifacts (the spec deltas, the test
results JSON, the server table, the self-heal log). Don't pad — if a section is empty, say so
briefly. Write in the user's language (Korean if they wrote in Korean).

```markdown
# <Feature name> — 구현 및 검증 보고서

생성일: <date> · 변경 ID: <openspec change name>

## 1. 요청 요약
- 사용자가 요청한 기능(원문 의도)과, 스펙으로 확정한 범위.
- 영향받은 프로젝트: <frontend>, <backend-a>, <backend-b> ...

## 2. 스펙 (OpenSpec)
- Root 스펙 변경: <capability> — <한 줄 요약>
- 프로젝트별 스펙 변경:
  - <frontend>: <capability> — <요약>
  - <backend>: <capability> — <요약>
- 핵심 계약(엔드포인트 / 페이로드 형태):
  | 엔드포인트 | 메서드 | 요청 | 응답 | 소유 프로젝트 |
  |---|---|---|---|---|
  | /api/... | POST | {...} | {...} | <backend> |

## 3. 구현 내역
- 프로젝트별 주요 변경 파일과 한 줄 설명 (스펙의 어느 요구사항을 충족하는지 연결).
  - <frontend>: `src/...` — <무엇을>
  - <backend>: `...` — <무엇을>
- 스펙에 없어 직접 판단한 부분과 그 근거(있다면).

## 4. 테스트 (Playwright E2E)
- 시나리오 → 테스트 매핑과 결과:
  | 스펙 시나리오 | 테스트 | 결과 |
  |---|---|---|
  | OTP challenge after correct password | login.spec.ts > otp challenge | ✅ Pass |
- 합계: 통과 N / 전체 M (소요 시간), 리포트: `playwright-report/` · `e2e-results.json`

## 5. 자동 개선 이력 (self-heal)
| 반복 | 실패 내용 | 원인 진단 | 조치 |
|---|---|---|---|
| 1 | login.spec 실패: OTP 화면 안 뜸 | 백엔드가 토큰 직접 반환 (계약 불일치) | 백엔드를 challenge 반환하도록 수정 |
| 2 | 전체 통과 | — | — |

## 6. 사용한 서버
| 서버 | URL | 스킬이 기동함? | 기동 명령 |
|---|---|---|---|
| frontend | http://localhost:5173 | 예 | npm run dev |
| backend-a | http://localhost:8080 | 아니오(기존 실행 중) | — |

## 7. 미해결 사항 / 후속 권장
- (있다면) 통과하지 못한 항목과 사유, 권장 후속 작업. 없으면 "없음".

---

# 사용 매뉴얼

## 사전 준비
- 필요한 런타임/버전: <Node x, JDK y, ...>
- 의존성 설치:
  ```bash
  cd <frontend> && npm install
  cd <backend>  && <install cmd>
  ```
- 환경 변수: <.env에 필요한 키와 예시 값>

## 서버 실행
```bash
# 1) 인프라/백엔드 먼저
<backend start cmd>          # http://localhost:8080
# 2) 프론트엔드
<frontend start cmd>         # http://localhost:5173
```
- 준비 확인: `curl http://localhost:8080/health`, 브라우저로 프론트 접속.

## 기능 사용 방법
- <새 기능을 실제로 써보는 단계별 절차 — 화면/버튼/입력값 기준으로>

## 테스트 실행
```bash
cd <frontend>
npx playwright test            # 전체 E2E
npx playwright show-report     # 결과 HTML 보기
```
```
