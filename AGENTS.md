
<!-- portable-bot:start -->
## Mybot — liên kết bộ nhớ trung tâm

Đọc `../AGENTS.md` và `../mybot/AGENTS.md` trước khi làm việc. Các đường dẫn trong hướng dẫn workspace tính từ thư mục cha của project này.
Project hiện tại là `tracuuphatnguoi`; chỉ nạp shared và memory của project này.
Nếu hook chưa cung cấp danh mục Memory Mybot, chạy một lần đầu phiên từ gốc project: `rtk proxy python3 ../mybot/session-start.py --client codex --project tracuuphatnguoi`. Khi gọi lệnh ghi/tìm memory từ gốc workspace, truyền `--project tracuuphatnguoi`.
Hướng dẫn sửa code riêng của project vẫn được ưu tiên.
<!-- portable-bot:end -->

# AGENTS.md — tracuuphatnguoi

## Mục đích
Tiện ích Chrome MV3 nhắc tra cứu phạt nguội theo lịch: popup, trang quản lý, trang ủng hộ.

## Stack
JS ES module thuần, Node >=22.16. Dev: Playwright 1.65.

## Build/test
```sh
npm ci
npm test              # node --test tests/*.test.js
npm run check         # scripts/check.mjs
npm run test:chrome   # kiểm trong Chrome thật (CDP)
npm run build         # check + package -> zip
```
Chưa có target trong `_docker/build.sh`.

## Test UI/UX
Nạp unpacked bằng Playwright: `chromium.launchPersistentContext(tmp, {headless:false, args:["--headless=new","--disable-extensions-except=<dir>","--load-extension=<dir>"]})`, lấy id từ service worker, mở `chrome-extension://<id>/<trang>` rồi `page.screenshot()`. Trang: `src/popup.html`, `src/app.html` (quản lý), `src/donate.html`. `scripts/chrome-test.mjs` và `cdp.mjs` đã có sẵn luồng này; `store:assets` chụp ảnh cửa hàng.

## Bản đồ
- `manifest.json`; `src/background.js` + `scheduler.js`: nhắc theo lịch.
- `src/domain.js`, `source.js`, `storage.js`, `errors.js`: logic tra cứu/lưu.
- `src/controller.js`, `ui.js`, `theme.js`, `styles.css`, `popup.*`, `app.*`: UI.
- `src/donate-config.js`: danh sách ủng hộ. `scripts/`, `tests/`, `store/`, `docs/`.

## Bỏ qua khi đọc
`node_modules/`, `dist/`, `artifacts/`, `package-lock.json`, `icons/`.

## Lệch chuẩn
Chưa có. Remote chính là `gitea` (nội bộ) và `origin`.
