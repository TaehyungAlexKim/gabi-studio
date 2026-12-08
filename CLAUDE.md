# Gabi Studio — 프로젝트 작업 환경 (gabi-studio)

피아노·미술 스튜디오 **모바일 원페이지**. 바이올린(alice-violin)과 같은 "생활코딩" 레시피 — 정적 HTML + 무료 서비스, 최소 유지보수, 비용 민감. (가치관: nas-admin 메모리 `values-appropriate-tech`.)

> **새 세션(Claude)에게**: 이 파일은 워크스페이스 열 때 자동 로드됩니다. 여기가 출처지만, 사이트 내용은 항상 `index.html`이 최종 기준입니다. 업무 세션 지시서: `~/nas-admin/sessions/gabi-studio.md`.
> 최종 현행화: 2026-11-30.

## 무엇 / 누구
- 스튜디오 공식명(구글 등록): **Gabi Studio Music & Art** (Langley, BC). 피아노 + 미술(아트·공예).
- 사용자(나)가 기술 담당. 문구·운영 정보는 선생님이 정리해 전달(예: 2026-11-30 수정사항 PDF).
- ⚠️ `~/piano-invoice`(피아노 인보이스 시스템)와 **같은 스튜디오인지 미확인** — 확인되면 브랜딩/이메일 일원화.

## 라이브 / 배포
| 항목 | 값 |
|---|---|
| 도메인 | **www.gabistudio.ca** (apex → www 301) |
| repo | `TaehyungAlexKim/gabi-studio` (**PUBLIC**) |
| 호스팅 | GitHub Pages (main/root). **배포 = `git push`** → push 전 사용자 확인 |
| DNS | Cloudflare (NS: jerry/jocelyn). `www` CNAME → `taehyungalexkim.github.io` |
| 커밋 트레일러 | `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>` |

⚠️ **PUBLIC repo — 비밀·토큰 커밋 금지. 이메일·연락처 평문 노출은 사용자가 명시적으로 결정한 경우만.** (nas-admin(private)과 별개.)

### HTTPS / Cloudflare — ✅ 정상 (2026-11-28 확인: www 200, apex→www 301)
- GitHub Pages Let's Encrypt 인증서, **Enforce HTTPS on**. 발급이 멈추면 **커스텀 도메인 CNAME 제거→재추가 넛지**로 재트리거(2026-08-09 이 방법으로 해결).
- Cloudflare: `www` CNAME + apex A·AAAA(GitHub IP) **전부 Proxied**, **SSL/TLS = Full**(strict 아님 — GitHub 인증서 갱신 삐끗 대비), **Always Use HTTPS on**. 무료 DDoS 완화 + origin 은닉 + 엣지 캐싱.
- GitHub 인증서는 ~90일마다 자동 갱신 → 가끔 https 정상 여부 확인.
- 변경 수단: Zone(Read)+DNS(Edit)+Zone Settings(Edit) 스코프 CF API 토큰 (비밀, 커밋 금지, 사용 후 폐기).

## 디자인 (2026-11-30 리디자인)
- 색: 아이보리 `#fbfaf7` 배경, 소프트 차콜 `#33322e`, 더스티 블루 `#7f97a6`(장식) / `#557083`(텍스트·활성 상태, 대비 확보용), 워크숍 띠 `#f3f1eb`. 순검정 미사용.
- 폰트: EN 제목 Cormorant Garamond / EN 본문 Nunito Sans(400) / KO Nanum Myeongjo + Noto Sans KR / 손글씨 포인트 Caveat. 언어별 폰트는 `--head`/`--body` 변수로 전환.
- 로고: `assets/logo.png`(흰 배경 → `mix-blend-mode: multiply`로 아이보리에 녹임, `object-fit`으로 여백 크롭). 원본 `assets/logos/`.
- 시그니처: 히어로 아래 **오선지 5줄이 오른쪽으로 갈수록 붓자국처럼 풀리는 SVG**(음악→미술). 페이지 로드 시 한 번 그려짐(reduced-motion이면 정지). 그 외 장식 모션 없음.
- 데스크톱(≥880px) 2단: 좌측 제목 sticky + 우측 본문. 모바일 1단.

## 현재 사이트 구성 (`index.html`, 단일 파일)
- **EN/KO 토글**(우상단, `aria-pressed`, localStorage 기억, **기본 EN**(브라우저 언어 자동 선택 안 함)). 텍스트 `.en`/`.ko` span, placeholder `data-ph-en/ko`, option `data-en/ko`.
- 섹션: 히어로(로고·태그라인·오선지·프로그램 링크) · **About** · **Piano**(+수강료 $37/30분~, 패키지 10%) · **Art**(+수강료 $37/회, 재료비 정책) · **One Day Art Workshops**(요일 스트립 목/토/일, 운영 안내 dl, 디파짓 이메일) · **Visit**(지도+주소) · **Contact**(Instagram·이메일 + 폼) · 푸터(로고·주소·Instagram·이메일).
- 피아노·미술 긴 설명은 `<details>` "Read more"(모바일 접힘, 데스크톱 JS로 펼침).
- **플로팅 하단 메뉴** 6항목(About·Piano·Art·Workshop·Visit·Contact): 히어로 지나면 등장(`inert` 토글), 스크롤스파이 = CSS `scroll-target-group` + `:target-current`(Chrome 140+), 그 외 IntersectionObserver 폴백, `aria-current` 동기화, 활성 항목 자동 가운데 정렬.
- **문의 폼**(Web3Forms `https://api.web3forms.com/submit`, 숨은 `access_key` 필드 — 공개용 키라 소스 노출 OK, 선생님 Gmail로 전송, 무료 월 250건. 2026-12-08 Formsubmit 장애로 교체):
  - 키는 gabistudio.ca 도메인 제한으로 보임 → localhost·헤드리스 브라우저 테스트는 CORS 차단. **실제 브라우저로 라이브 사이트에서 테스트**할 것.
  - 관심 프로그램 라디오 4개: Piano / Art / Piano & Art / One Day Workshop. "문의하기" 링크(`data-interest`)가 해당 항목을 미리 선택.
  - 레슨 fieldset: 학생 이름* · 나이 · 학년 · 경험(라디오 칩) · 레벨·비고.
  - 워크숍 fieldset: 이름* · 관심 프로젝트 · 나이*(min 12) · 인원(1–6, 5·6 Private group) · 희망 날짜·시작 시간(텍스트) · 문의 내용.
  - 공통: 이메일* · 전화번호. 안 쓰는 fieldset은 `hidden`+`disabled`라 전송·검증 제외. 숨은 `subject`(id `f-subject`)가 레슨/워크숍에 따라 바뀜, 스팸 방지 `botcheck` 체크박스(숨김).
  - 검증: `:user-invalid`(입력 후에만 오류 표시) + `aria-invalid`/`aria-describedby` 동기화, EN/KO 오류 문구.
- **이메일 노출 = Cloudflare Email Address Obfuscation**(2026-11-30 사용자 결정 C): 소스(PUBLIC repo)에는 평문 mailto가 있고, CF 프록시가 서빙 시 난독화. CF 대시보드 Scrape Shield에서 켜져 있어야 함 — 라이브 HTML에 `/cdn-cgi/l/email-protection`이 보이면 정상.
- 방문 카운터: GoatCounter — `<head>`에 **주석 처리된 자리표시**만 있음(코드 미정).

## 기타 파일
- `CNAME` (www.gabistudio.ca)
- `poster/` — 6×8" QR 미니 포스터(사이트 톤, CC0 피아노+캔버스 듀오톤 배경). `CREDITS.md`에 출처·재빌드 방법. 빌드 스크립트·완성 PNG는 repo에 없음(배경 이미지 `poster/assets/`만).
- `.DS_Store` 3개가 추적 중(정리 대상, `.gitignore` 없음).

## 선생님 "홈페이지 수정사항" PDF (2026-11-30 수령) — ✅ 반영
원본: Mac `~/Downloads/홈페이지 수정사항.pdf` (repo에 복사하지 않음). 워크숍 섹션·폼 옵션, 피아노/미술 수강료, Instagram·이메일 모두 반영. PDF의 "Preferred date"는 "Preferred Date & Start Time" 한 필드로 합침(사용자 승인). 워크숍 폼엔 PDF에 없던 **이메일(필수)·전화번호**를 공통 연락처로 둠(답장용).

## 미정 / 다음
- 배포 후: CF Email Obfuscation 동작 확인, 폼 레슨/워크숍 각 1회 실제 전송 테스트.
- GoatCounter 코드 발급·활성화 여부.
- 선생님 주간 수업·사진 게시용 CMS — 안 A Sanity Free / 안 B Cloudflare Pages·Workers + D1 + R2 (2026-11-14 추정 월 C$0~10, 구현 전 가격 재확인). 결정 대기.
- `.DS_Store` 추적 해제 + `.gitignore` 추가.
