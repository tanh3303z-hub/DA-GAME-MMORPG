# Mini RPG

Game 2D chạy trong trình duyệt. Một file `index.html` duy nhất, không cần build, không cần `npm install`.

**Cách chơi:** `WASD` di chuyển · `Space` tấn công · `E` mở shop (đứng cạnh ô tím) · `R` chơi lại

---

## 1. Chạy thử ngay trên máy

Click đúp vào `index.html`. Xong. Nó mở bằng Chrome và chạy luôn.

## 2. Sửa realtime trong VS Code (cách nên dùng)

1. Mở VS Code → `File` → `Open Folder` → chọn thư mục chứa file này
2. Cài extension **Live Server** (tác giả: Ritwick Dey)
3. Chuột phải vào `index.html` → **Open with Live Server**
4. Chrome mở ở `http://127.0.0.1:5500`

Từ giờ: sửa code → `Ctrl+S` → Chrome **tự reload ngay**. Hai màn hình cạnh nhau, sửa tới đâu thấy tới đó.

## 3. Đưa lên GitHub + bật host

```powershell
cd đường-dẫn-tới-thư-mục
git init
git add .
git commit -m "game chạy được"
git branch -M main
git remote add origin https://github.com/TEN-CUA-BAN/mini-rpg.git
git push -u origin main
```

Rồi trên GitHub:

`Settings` → `Pages` → mục **Source** chọn `Deploy from a branch` → branch `main` → folder `/ (root)` → `Save`

Đợi ~1 phút. Link công khai của bạn:

```
https://TEN-CUA-BAN.github.io/mini-rpg/
```

Từ lần sau, chỉ cần `git push` là host tự cập nhật trong ~30 giây.

---

## Bản đồ file — sửa gì ở đâu

Mở `index.html`, kéo xuống phần `<script>`. Nó chia thành 6 khối đánh số:

| Khối | Nội dung | Sửa để làm gì |
|---|---|---|
| 1. Hằng số | `PLAYER_SPEED`, `ATTACK_RANGE`, màu sắc | Chỉnh cảm giác chơi |
| 2. Trạng thái | `hp`, `gold`, `damage`, `wave` | Thêm chỉ số mới (mana, stamina...) |
| 3. Shop items | Mảng `SHOP_ITEMS` | Thêm món hàng — chỉ cần thêm 1 object |
| 4. GameScene | Toàn bộ gameplay | Quái, combat, wave |
| 5. ShopScene | Giao diện shop | Layout cửa hàng |
| 6. Khởi động | Cấu hình Phaser | Kích thước, physics |

## Thử nghịch ngay (dễ → khó)

1. Đổi `PLAYER_SPEED` thành `400` — chạy nhanh như ma
2. Trong khối 6, đổi `debug: false` → `debug: true` — hiện hết hitbox, cực hữu ích khi debug va chạm
3. Thêm một món vào `SHOP_ITEMS`, ví dụ giày `+50 tốc độ` (gợi ý: cần chuyển `PLAYER_SPEED` từ hằng số vào `state`)
4. Trong `spawnWave()`, cứ wave chia hết cho 5 thì đẻ 1 con boss to gấp đôi, HP gấp 5

## Các bước tiếp theo

- **Lưu tiến trình** → `localStorage.setItem('save', JSON.stringify(state))`. Vẫn không cần server.
- **Ảnh thật thay hình vuông** → tải sprite free ở [kenney.nl](https://kenney.nl), bỏ vào `assets/`, đổi `preload()` sang `this.load.image('player', 'assets/player.png')`
- **Tách file + Vite** → khi vượt ~800 dòng
- **Server + database** → khi cần tài khoản, bảng xếp hạng, chống hack

## Lưu ý

Game hiện chạy **100% ở phía client**. Người chơi mở F12 gõ `state.gold = 99999` là ăn gian được ngay. Đó là bình thường ở giai đoạn này — vá bằng authoritative server ở bước sau, không phải bây giờ.
