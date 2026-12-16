# Legal Matter Dashboard

`아이디어 시안 · Idea prototype`

법무 사건을 기한·담당자별로 관리하고, 월간 보고서와 소송비용 요약을 만듭니다.

Track legal matters by deadline and owner, and produce monthly reports and litigation cost summaries.

- **만든 도구 · Built with:** Single HTML file
- **다른 시안 · More prototypes:** [zerosong0613-design](https://github.com/zerosong0613-design)

## 왜 만들었나 · Why

사내 법무팀의 사건과 자문이 메일과 엑셀에 흩어져 있으면 기일을 놓치기 쉽고, 월말 보고와 비용 정리를 매번 손으로 해야 합니다. 사건을 한곳에 등록해 기일·담당자별로 보고, 보고서와 비용 요약을 바로 뽑으려고 만들었습니다.

When an in-house legal team's matters live in email and spreadsheets, deadlines slip and monthly reports and cost summaries are done by hand. This keeps matters in one place by deadline and owner, and produces reports and cost summaries from them.

## 화면 · Screens

- **대시보드:** 활성 사건·이번 달 신규 접수 수, D-7 이내 임박 기일, 분류별·담당자별 현황을 봅니다 · See active and new-this-month counts, deadlines within 7 days, and status by category and owner.
- **사건 목록:** 사건을 목록·칸반·캘린더로 보고, 검색·필터와 CSV 내보내기를 합니다 · View matters as a list, kanban board or calendar, search and filter them, and export CSV.
- **아카이브:** 종결된 사건을 종결 사유와 함께 모아 보고 CSV로 내보냅니다 · Browse closed matters with their closing reason and export CSV.
- **보고서:** 월간 보고와 연간 통계를 차트로 보고, CSV·PPT·인쇄(PDF)로 내보내거나 경영진 보고서와 AI 초안을 만듭니다 · See the monthly report and annual statistics as charts, export to CSV, PPT or print/PDF, or build an executive report and an AI draft.
- **법무 비용:** 월별 루틴 자문비와 사건 연결 비용을 나눠 관리합니다 · Track monthly retainer fees and matter-linked costs separately.
- **사건 상세:** 기본정보 · 요약, 문서 · 비용, 타임라인 탭에서 기일·관계자·메모·파일을 관리하고 종결 처리를 합니다 · Manage deadlines, parties, notes and files across the summary, documents/costs and timeline tabs, and close the matter.
- **사건 등록:** 직접 입력하거나, 이메일 원문·.eml을 붙여 읽어 들이거나, 파일을 AI로 분석해 새 사건을 만듭니다 · Create a matter by hand, from a pasted email or .eml file, or from a file analysed by AI.

## 써 보는 순서 · How it works

1. 처음 열면 이름·4자리 PIN·역할을 넣고 들어갑니다 · On first open, enter a name, a 4-digit PIN and a role.
2. + 사건 등록으로 사건을 만들고, 사건 상세에서 기일·메모·비용을 채웁니다 · Create a matter with + 사건 등록, then fill in deadlines, notes and costs on its detail page.
3. 대시보드에서 임박 기일을 확인하고, 보고서에서 달을 골라 PPT·CSV·PDF로 내보냅니다 · Check upcoming deadlines on the dashboard, then pick a month in 보고서 and export to PPT, CSV or PDF.

## 시안 범위 · Prototype scope

- **되는 것 · Works:** 사건·비용·사용자는 브라우저 localStorage에 저장되고, 목록·칸반·캘린더, 차트 보고서, CSV·PPT·인쇄 내보내기, JSON 백업·복원이 됩니다. AI 요약·자연어 검색·파일 분석·법무 AI 도우미는 Anthropic API 키를, jsonbin.io 동기화와 기일 알림 웹훅은 각자 키나 주소를 넣어야 동작합니다 · Matters, costs and users are saved in browser localStorage, and list, kanban and calendar views, chart reports, CSV, PPT and print export, and JSON backup and restore work. AI summary, natural-language search, file analysis and the AI assistant need an Anthropic API key, and jsonbin.io sync and the deadline webhook need their own key or address.
- **예시·미완성 · Sample or not built:** 예시 사건 없이 빈 상태로 시작합니다. PIN 로그인과 비공개 사건 권한은 브라우저 안에서만 하는 간이 확인이고, SharePoint는 사건별 폴더 주소를 적는 칸만 있으며 공용 서버가 없습니다 · It starts empty with no sample matters. The PIN login and confidential-matter access are a simple check inside the browser only, SharePoint is just a field for each matter's folder address, and there is no shared server.
