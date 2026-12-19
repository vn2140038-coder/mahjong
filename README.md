# Mạt chược Hồng Kông – gói xuất bản

Thư mục `www/` là cả game (1 file `index.html` + manifest, service worker, icon).

## Cách 1 – Cài như app, không cần APK (nhanh nhất)
1. Đưa thư mục `www/` lên hosting HTTPS miễn phí: Netlify Drop (app.netlify.com/drop, kéo thả thư mục) hoặc GitHub Pages.
2. Mở link bằng Chrome trên Android → menu ⋮ → **Thêm vào màn hình chính / Cài đặt ứng dụng**.
3. App chạy toàn màn hình và chơi được offline.

## Cách 2 – Ra file APK bằng GitHub (không cần Android Studio)
1. Tạo tài khoản github.com, tạo repo mới (Private cũng được).
2. Tải **toàn bộ nội dung** thư mục này lên repo (nhớ cả thư mục ẩn `.github`).
3. Vào tab **Actions** → **Build APK** → **Run workflow** (hoặc tự chạy sau mỗi lần push).
4. Chờ khoảng 5–8 phút, mở lần chạy đó, kéo xuống **Artifacts** → tải `mahjong-apk`, giải nén ra `app-debug.apk`.
5. Gửi file APK vào điện thoại, mở lên cài (bật "Cho phép cài từ nguồn không xác định").

Muốn đổi tên gói app: sửa `appId` trong `capacitor.config.json` (dạng `com.tenban.tenapp`).

## Cách 3 – Build trên máy tính
Cần Node 18+, JDK 17, Android Studio.
```
npm install
npx cap add android
python3 scripts/icons.py   # đổi icon (cần: pip install pillow)
npx cap sync android
cd android && ./gradlew assembleDebug
```
APK nằm ở `android/app/build/outputs/apk/debug/app-debug.apk`. Hoặc `npx cap open android` rồi Build trong Android Studio.

## Cách 4 – PWABuilder
Host `www/` lên HTTPS (Cách 1), vào pwabuilder.com, dán link, chọn Android để tải APK/AAB.

## Đăng Google Play
Cần tài khoản nhà phát triển (25$ một lần), file **AAB đã ký bằng keystore của bạn** (không dùng debug APK), icon 512, ảnh chụp màn hình, chính sách quyền riêng tư. Game này không thu thập dữ liệu và không cần quyền nào.
Giữ keystore cẩn thận, mất là không cập nhật app được nữa.

## Cập nhật game
Sửa `www/index.html`, đổi `VERSION` trong `www/sw.js` (ví dụ `mahjong-v2`) để máy cũ tải bản mới.
