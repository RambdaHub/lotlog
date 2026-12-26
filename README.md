# LotLog · 랏로그

비즈·레진 부자재·키링 파츠를 소량·다품종으로 사입하는 온라인 샵의 주문 관리·입고 검수 웹앱입니다. 화면은 `index.html` 하나로 동작하고, 데이터는 Supabase에 저장해 로그인한 사람들이 함께 씁니다.

## 기능

- **주문 내역**: 사진 인식·엑셀 복붙·직접 입력으로 주문 등록, 배송 상태·품목별 배송비 관리, CSV 다운로드, A4 인쇄
- **입고 검수**: 주문을 그대로 불러와 정상·불량 수량 입력, 누락·초과 자동 계산, CS 문구 복사, 검수표 인쇄
- **제품 썸네일**: 주문 스크린샷에서 제품 사진만 잘라 품목 옆에 표시 (교체·삭제 가능, 인쇄 포함)
- 모든 품목의 정상 수량을 입력하면 주문 상태가 `검수완료`로 바뀝니다.

## 사용

GitHub Pages: Settings → Pages → Deploy from a branch → `main` / `(root)`

사진 인식에는 Gemini 또는 OpenAI API 키가 필요합니다. 키는 앱의 설정 화면에서 입력하며 해당 브라우저의 `localStorage`에만 저장됩니다. **키를 이 저장소에 커밋하지 마세요.**

## 로그인과 데이터

- 미리 만든 계정(이메일/비밀번호)으로만 들어갈 수 있고, 앱에 회원가입은 없습니다. 로그인한 모두가 같은 주문·검수 목록을 보고 수정합니다.
- 주문 1건이 `lotlog_orders`의 1행입니다(`data` = 주문 + `inspection` 검수 기록 + `round` 회차명). 주문 없이 추가한 검수 품목은 id가 `item:`으로 시작하는 행입니다.
- 썸네일은 비공개 버킷 `thumbnails`에 올리고 DB에는 경로(`thumbPath`)만 저장합니다. 화면에는 1시간짜리 Signed URL로 띄웁니다.
- 기기에는 `localStorage`(`lotlog:` 접두사)에 사본을 두고 약 20초마다 맞춥니다. 여러 명이 동시에 고치면 바뀐 칸만 합칩니다.

### Supabase 필수 설정

`index.html`의 URL과 publishable 키는 공개되는 값이므로 아래 설정이 실제 보안을 담당합니다. `service_role`(secret) 키는 절대 넣지 마세요.

1. Authentication에서 `Allow new users to sign up`과 익명 로그인을 끕니다. 켜져 있으면 누구나 계정을 만들어 데이터를 볼 수 있습니다.
2. `lotlog_orders`(`id text` PK, `data jsonb`, `updated_at timestamptz`)에 RLS를 켜고 `authenticated`에게만 허용합니다.
3. 버킷 이름은 소문자 `thumbnails`, 비공개로 만들고 `storage.objects` 정책도 `authenticated`에게만 허용합니다.

파일 형식: `{ app: "lotlog", version: 1, type: "single" | "full", orders, items, rounds }` (`items`는 검수 기록). API 키는 포함되지 않지만 발주처·금액이 들어 있으니 공개된 곳에 올리지 마세요.

## 파일

| 파일 | 역할 |
| --- | --- |
| `index.html` | 앱 전체 |
| `manifest.webmanifest` | 홈 화면 추가용 이름·색상 |
| `icons/` | 앱 아이콘 (원본 `icon.svg`와 PNG) |
| `.nojekyll` | GitHub Pages가 파일을 그대로 배포 |

## 재고 관리
- 현재고 = 검수 정상 수량 합계 + 조정. 품명과 옵션이 같은 품목끼리 묶습니다. 주문이나 검수 기록을 삭제하면 그만큼 재고도 줄어듭니다.
- 조정·안전재고·위치·태그·판매가·변경 이력은 같은 `lotlog_orders` 표의 `id = 'stock'` 행 하나에 저장합니다. 이 행은 지우지 마세요.
- 두 기기가 동시에 조정하면 이력 단위로 합쳐, 수량이 사라지거나 두 번 빠지지 않습니다.
- QR 라벨에는 `LOTLOG:품목코드`만 들어갑니다. 코드는 품명·옵션으로 정해지므로 이름을 바꾸면 라벨을 다시 뽑아야 합니다.
- QR 스캔은 브라우저 내장 `BarcodeDetector`를 먼저 쓰고, 없으면 jsQR 1.4.0을 그때만 내려받습니다.
- ABC 등급(최근 90일 출고 기여도 75% / 20% / 나머지)과 장기재고(60일 이상 미출고)는 저장하지 않고 매번 계산합니다. 품목별 일일 출고량은 최근 90일치와 마지막 출고일만 보관합니다.
