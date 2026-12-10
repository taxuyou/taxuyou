## 김택수 · Taeksu Kim

AI 에이전트와 생성 결과물의 통과 기준을 코드로 고정하고, 실행 결과로 검증하는 도구를 만듭니다.

### 공개 프로젝트

<table>
  <thead>
    <tr>
      <th align="left" width="24%">프로젝트</th>
      <th align="left" width="58%">설명 · 핵심 검증 포인트</th>
      <th align="left" width="18%">스택</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top"><a href="https://github.com/taxuyou/fnb-ai-pos"><b>fnb-ai-pos</b></a><br /><sub>AI Agent 백엔드</sub></td>
      <td valign="top">F&amp;B 매장 운영 AI Agent 백엔드 · 승인 흐름 · 운영 화면 3개 연동<br /><sub>규칙 25개·대화 맥락 우선 의도 분류, 허용 의도 12개·JSON 스키마 LLM 가드, 읽기·제안 전용 도구 14개, <code>DRAFT → RISK_CHECKED → CONFIRMED</code> 발주 승인 및 30초 중복 확정 방지를 가상 데이터와 점주·본사·모바일 화면, <code>/demo</code> 콘솔·<code>pytest</code> 996건으로 재현합니다.</sub></td>
      <td valign="top"><code>Python</code><br /><code>FastAPI</code><br /><code>PostgreSQL</code><br /><code>Docker</code></td>
    </tr>
    <tr>
      <td valign="top"><a href="https://github.com/taxuyou/agent-trace-audit"><b>agent-trace-audit</b></a><br /><sub>Agent 평가 · 감사</sub></td>
      <td valign="top">Tool-calling Agent 실행 기록 규칙 검사 및 평가기 판정 감사 도구<br /><sub>스키마·도구 호출 누락·인자 근거·테스트 누출을 결정적 규칙으로 먼저 검사하고, 평가기 판정을 원문·정답 팩트와 대조해 <code>evaluator_error</code>·<code>missed_defect</code>를 분류합니다.</sub></td>
      <td valign="top"><code>Python</code><br /><code>stdlib</code></td>
    </tr>
    <tr>
      <td valign="top"><a href="https://github.com/taxuyou/text2sql-exec-eval"><b>text2sql-exec-eval</b></a><br /><sub>SQL 실행 평가</sub></td>
      <td valign="top">SQLite 실행 결과 기반 Text-to-SQL 채점 및 절(clause) 오류 분석기<br /><sub>문자열 비교 대신 읽기 전용(<code>mode=ro</code>) SQLite 실행 결과를 <code>strict</code> 규칙으로 채점하고, <code>sqlglot</code> AST 비교로 <code>join</code>·<code>where</code>·<code>group_by</code> 등 오류 절을 태깅합니다.</sub></td>
      <td valign="top"><code>Python</code><br /><code>SQLite</code><br /><code>sqlglot</code></td>
    </tr>
    <tr>
      <td valign="top"><a href="https://github.com/taxuyou/agent-action-guard"><b>agent-action-guard</b></a><br /><sub>Agent 실행 가드레일</sub></td>
      <td valign="top">상태 변경 Agent 앞단의 라우팅·계약 검증·중복 확정 차단 라이브러리<br /><sub>규칙·컨텍스트 우선 의도 라우팅, JSON 화이트리스트·확정 우회 차단, <code>Draft → Revise → Confirm</code> 상태 머신 및 <code>idempotency_key</code> 중복 실행 차단을 제공합니다.</sub></td>
      <td valign="top"><code>Python</code><br /><code>stdlib</code></td>
    </tr>
    <tr>
      <td valign="top"><a href="https://github.com/taxuyou/claude-ppt-workflow"><b>claude-ppt-workflow</b></a><br /><sub>슬라이드 자동화</sub></td>
      <td valign="top">디자인톤 추출·규칙 검사·<code>.pptx</code> 출력 3단계 슬라이드 워크플로우<br /><sub><code>Design Tone → Deck → PPTX</code> 프롬프트와 재현 스크립트에서 여백·12단 그리드·글자 크기·색·강조 횟수 규칙을 검사한 뒤 <code>.pptx</code>를 생성합니다.</sub></td>
      <td valign="top"><code>Python</code><br /><code>python-pptx</code><br /><code>Claude Code</code></td>
    </tr>
  </tbody>
</table>

### 작업 기준

- **실행 기반 검증** — 문자열 유사도보다 실제 실행 결과(SQL 실행, 상태 전이, 생성 파일 재검사)를 통과 기준으로 둡니다.
- **결정적 규칙 우선** — 스키마·권한·누락·중복처럼 코드로 확인할 수 있는 검사를 LLM 호출이나 평가기 판정 앞에 분리합니다.
- **오프라인 재현** — 각 저장소는 외부 API 키 없이 로컬 가상 데이터와 CLI·`pytest` 명령으로 바로 실행할 수 있습니다.

<sub>기타 공개 도구: <a href="https://github.com/taxuyou/vision-det-audit">vision-det-audit</a> — 다중 원천 COCO 고IoU 라벨 충돌 격리 · Greedy Top-K 오류 분석 · 증강 박스 불변식 검증 (<code>Python</code> · <code>NumPy</code>)</sub>

---

<sub>전체 공개 저장소: <a href="https://github.com/taxuyou?tab=repositories">github.com/taxuyou?tab=repositories</a> · 각 저장소의 예제와 수치는 모두 가상 데이터 기준입니다.</sub>
