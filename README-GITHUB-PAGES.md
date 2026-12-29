# HIEN IOS × Bot Clone LV5 Mini App (GitHub Pages)

## Đưa lên GitHub Pages trong 3 bước
1. Tạo repo public trên GitHub (ví dụ: `hien-ios-miniapp`).
2. **CHỈ upload** toàn bộ file bên trong thư mục `miniapp/`: `index.html`, `bg-desktop.mp4`, `bg-mobile.mp4`, `mio.webp`, `.nojekyll` vào nhánh `main`.
   - **Không upload** `bot_config.env`, `shop.db`, `telegram_shop_bot_checked_final.py`, `stock_basic_49k.txt`, `stock_rank_kc.txt`.
3. Vào **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `/ (root)` → Save**.

Dán link `https://<username>.github.io/<ten-repo>/` vào **@BotFather → /mybots → Bot Settings → Menu Button / Web App**.

## Tính năng tích hợp trong `index.html`
- **Shop Acc (Bot Clone LV5)**: Chọn `ACC LV5` (pack `49`) hoặc `ACC KIM CƯƠNG TỬ CHIẾN` (pack `kc`), chọn nhanh 1/3/5/10 hoặc nhập số lượng tùy ý, cảnh báo quay video trước khi login, che mật khẩu mặc định + copy + xuất file `.txt`.
- **Nạp tiền VietQR**: Tạo mã nội dung `DH########` giống bot, copy STK/số tiền/nội dung, hiển thị QR mô phỏng trong DEMO hoặc VietQR thật khi cấu hình STK trong tab **Admin**.
- **Lịch sử hợp nhất**: Tách 3 mục `Mua Acc (sales_logs)`, `Nạp tiền (orders)`, và `Escrow 24h`.
- **Marketplace Demo đầy đủ**: Chợ tài nguyên số, Mail, Giỏ hàng (mã `HIEN20`), Đăng bán, Ví & Biến động số dư.
- **Liên hệ & Trợ lý tự động**: Chat Admin, Kênh, Nhóm chat, Kênh log + trả lời nhanh giá/kho/VietQR/Escrow.
- **Admin Control Panel**: Chỉnh giá `pack_settings`, nạp/xóa/tìm kho (`/searchacc`), duyệt/hủy đơn nạp, cấu hình VietQR & Live API URL, bảo trì, coupon, tranh chấp, audit log.
- **Giao diện**: Dark Glass, Dynamic Island, video nền + SVG parallax + metaballs, bottom dock cho mobile Telegram WebView.

## Kết nối Backend thật (`?api=`)
Thêm `?api=https://domain-api-cua-ban` vào URL Mini App (hoặc cấu hình trong tab **Admin**) để chuyển sang chế độ **LIVE**. Các endpoint hỗ trợ:
- `GET /api/bootstrap` — trả `{ balance, packs, stockCounts, stats, bank, pendingOrders, salesLogs }`
- `POST /api/buy` — body `{ pack, qty }`, header `X-Telegram-Init-Data`, `Idempotency-Key`
- `POST /api/deposit` — body `{ amount }`
- `POST /api/deposit/check` — body `{ code }`
- `POST /api/deposit/cancel` — body `{ code }`

## Lưu ý bảo mật
- Bản chạy độc lập lưu dữ liệu mẫu bằng `localStorage` (mã `hien_ios_v12_shop`).
- Không bao giờ nhúng `BOT_TOKEN`, `API_BANK`, `DISCORD_TOKEN` hoặc danh sách tài khoản thật vào `index.html`.
