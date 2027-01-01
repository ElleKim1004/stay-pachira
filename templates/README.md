# 게스트 응대 템플릿 모음 (Muse 지식 소스용)

이 폴더는 스테이파키라 계열 숙소(스테이파키라 5F/6F, 파키라하우스 2F/3F, 하우스오렌지, YY Stay 301/401호)의 게스트용 메시지 템플릿을 모아둔 공개 지식 베이스입니다.
Meta AI(Muse) 등 외부 AI가 게스트 문의에 자동 응답할 때 참고하는 용도로 공개 저장소에 올려둡니다.

## ⚠️ 보안 안내 — 매우 중요

이 저장소는 **퍼블릭(public)** 이며 staypachira.com으로도 서빙됩니다. 따라서 아래 항목은 **실제 값 대신 플레이스홀더로 가려두었습니다**:

- 건물/객실 도어락 비밀번호
- 와이파이 비밀번호
- 은행 계좌번호·사업자등록번호 (관련 문서는 이 저장소에 아예 올리지 않음)
- 과거 실제 게스트의 개인정보(성함·연락처·이메일·예약번호)

**실제 도어 비밀번호·와이파이 비밀번호는 비공개 문서에만 보관되어 있습니다.**
AI가 이 템플릿을 이용해 게스트에게 실제 체크인 안내를 발송할 때는, 코드가 들어갈 자리에 `[도어 비밀번호는 체크인 전날 개별 안내]`처럼 플레이스홀더가 나오면 **절대 임의로 숫자를 지어내지 말고**, 호스트(Elle)에게 실제 값을 물어보거나 호스트가 직접 채워 넣도록 안내해야 합니다.

## 포함된 숙소 / 파일

| 숙소 | 파일 |
|---|---|
| 스테이파키라 5F/6F | `stay-pachira-5f6f-templates.md` |
| 스테이파키라 — 공항 픽업 안내 | `stay-pachira-airport-arrival-guide.md` |
| 스테이파키라 — 공항 가는 길 | `stay-pachira-airport-departure-guide.md` |
| 스테이파키라 — 이용규칙 위반 경고 | `stay-pachira-house-rule-violation-messages.md` |
| 스테이파키라 — 취소·환불 규정 | `stay-pachira-cancellation-policy.md` |
| 파키라하우스 2F | `pachira-house-2f-checkin-template.md` |
| 파키라하우스 3F (루프탑) | `pachira-house-3f-checkin-template.md` |
| 하우스오렌지 (홍대) | `haus-orange-checkin-template.md` |
| YY Stay 401호 | `yystay-401-alimtalk-templates.md` |
| YY Stay 301호 | `yystay-301-checkin-template.md` |
| Muse(Meta AI) 설정 프롬프트 | `MUSE_PROMPT.md` |

전체 목록은 `index.json` 참고 (자동화 도구용 매니페스트).

## 메시지 종류

숙소별로 보통 3종: ① 예약확정 안내 ② 사전체크인/체크인 안내 ③ 체크아웃 안내.
스테이파키라는 카카오 알림톡 심사 제출용(광고성 문구 제외, 이모지 최소화) 버전도 별도로 포함.

## 변수 표기법

`#{게스트명}`, `#{체크인일자}`, `#{체크아웃일자}` 등 `#{}` 형식은 실제 발송 시 값으로 치환하는 변수입니다.
