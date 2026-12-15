# ntv-play.github.io

Trang chủ NTV Play (https://ntv-play.github.io): danh sách các app, mỗi app có một trang chi tiết riêng. Phong cách theo DESIGN.md "Clay" trong [awesome-design-md](https://github.com/voltagent/awesome-design-md): nền kem `#fffaf0`, tiêu đề Nunito đậm kéo sát, chữ thường Inter, nút đen bo 12px, khối màu hồng / oải hương / đào / bạc hà / vàng đất. Mỗi thẻ app mặc màu trang chi tiết của nó (Bingo sáng, Don't Trust This Level tối).

## Ai giữ file nào

Repo này nhận file từ nhiều nơi. Chỉ sửa trực tiếp ở đây những file thuộc trang chủ.

| Đường dẫn | Nguồn | Cập nhật bằng |
| --- | --- | --- |
| `index.html`, `img/logo.svg`, `img/og.png`, `img/apps/`, `README.md` | repo này | sửa ở đây, commit, push |
| `app-ads.txt` | repo này (dòng AdMob) | sửa ở đây |
| `bingo/`, `404.html`, `.well-known/`, `config/`, `.nojekyll` | `ntv-bingo/site/` | `npm run pages:deploy` trong ntv-bingo |
| `/dont-trust-this-level-game/` | repo riêng `ntv-play/dont-trust-this-level-game` (nguồn `dont-trust-this-level/site/`) | `npm run site:deploy` trong dont-trust-this-level |

## Thêm app mới vào trang chủ

1. Làm trang chi tiết cho app (giống `bingo/` hoặc `dont-trust-this-level-game/`): đặt trong repo này (`/<tên-app>/`) hoặc repo Pages riêng (`ntv-play/<tên-repo>`, chạy ở `/<tên-repo>/`).
2. Chép icon vuông của app vào `img/apps/<id>.png` (hoặc `.svg`), khoảng 256×256.
3. Trong `index.html`, thêm một mục vào mảng `APPS` (app mới nhất để đầu):

   ```js
   {
     id: 'ten-app',
     href: '/ten-app/',                    // trang chi tiết
     icon: '/img/apps/ten-app.png',
     color: 'blue',                        // green | blue | orange | pink | yellow: màu nhấn + nền khối ảnh
     dark: false,                          // true: thẻ nền đen + gradient tím (app có trang chi tiết tông tối)
     shot: '/ten-app/img/{lang}-home.jpg', // ảnh game bên phải thẻ ({lang} thành en / vi); bỏ trống thì không có
     shotShape: 'portrait',                // portrait (ảnh dọc điện thoại) | landscape (ảnh ngang)
     name: { en: '...', vi: '...' },
     tagline: { en: '...', vi: '...' },
     text: { en: '...', vi: '...' },
     tags: { en: ['...'], vi: ['...'] },
     stores: { play: 'https://play.google.com/store/apps/details?id=...', appstore: 'https://apps.apple.com/app/id...' },
   },
   ```

   Chưa có link cửa hàng nào thì để `''`, nút đó sẽ ẩn.
4. Thêm một dòng `<a href="/ten-app/">Tên app</a>` vào `#app-list` (danh sách dự phòng cho máy tìm kiếm, khi tắt JavaScript).
5. Trên trang chi tiết, nút "NTV Play" ở góc trên nên trỏ về `/` để quay lại trang chủ.

## Ngôn ngữ

Tự chọn tiếng Việt nếu trình duyệt để tiếng Việt, còn lại tiếng Anh. Nút 🌐 đổi ngôn ngữ, nhớ trong `localStorage` khoá `ntv.lang` (dùng chung với các trang chi tiết). `?lang=vi` / `?lang=en` ép ngôn ngữ. Thẻ app mở trang chi tiết kèm `?lang=` hiện tại.

## Xem thử trên máy

```bash
python3 -m http.server 4312
```

Mở http://localhost:4312. Các trang chi tiết nằm ở repo khác (như `/dont-trust-this-level-game/`) sẽ không mở được khi xem thử trên máy.

`img/og.png` (1200×630, ảnh khi chia sẻ link) chụp từ phần đầu trang chủ. Đổi tiêu đề hoặc logo thì chụp lại.
