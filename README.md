# VML Company Trip · Maldives (Netlify + Supabase)

- `index.html`: game (tự nhận biết online/offline)
- `config.js`: Project URL + khoá anon của Supabase, cài đặt game
- `supabase-shim.js`: lớp kết nối game với Supabase
- `admin.html`: trang quản trị có đăng nhập (Tổng quan · Người chơi · Giá cả · Sự kiện quái vật · Hệ thống). Tạo tài khoản: `select public.admin_create('admin','mật-khẩu');` trong Supabase SQL Editor
- `supabase-setup.sql`: chạy một lần trong Supabase SQL Editor
- `HUONG-DAN.html`: hướng dẫn từng bước

Mã cheat trong khung chat (phím C): `VMLSANG`. Mỗi lần dùng mã tốn 50.000₫.

Mã hiệu ứng 10 giây (người khác cũng thấy): `VMLTO`, `VMLTIEN`, `VMLPHAN`, `VMLHAOQUANG`, `VMLXICHLO`, `VMLLUA`, `VMLMUA`, `VMLTANGHINH`, `VMLDISCO`, `VMLPHAOHOA`.


## Phiên bản 08.11-d · Hair Salon Tóc Thề
- **Salon tóc** đặt cạnh Thời Trang Lung Linh. Mặt tiền tím hồng ánh vàng, cửa kính nhìn thấy người đang ngồi bên trong. Bảng hiệu **"Hair Salon Tóc Thề"** là chữ 3D có độ dày, lắc nhẹ rồi xoay một vòng mỗi 7 giây.
- **Tối đa 3 người** mỗi lần (3 ghế). Ai vào sau khi đủ 3 người sẽ được báo "Salon đầy". Số ghế đồng bộ qua trường `pos` (`sa`, `sp`), không cần SQL.
- **Bên trong chi tiết**: 3 gương khung vàng soi hình mình, đèn chùm pha lê, ghế nhung hồng, kệ mỹ phẩm, sàn caro. Mỗi ghế có thợ làm tóc: gội đầu, cắt tạo kiểu, nhuộm (hoặc dưỡng tóc), sấy. Làm xong thợ nhảy mừng, pháo giấy, chữ "CHÚC MỪNG!".
- **12 kiểu tóc** (6 nam, 6 nữ), giá 1,2tr–10tr, bền 1–10 ngày game (1 ngày game = 60 phút thật), mất 1–3 phút để làm. Nhuộm màu +30% giá kiểu (12 màu, có cầu vồng). **6 phụ kiện lấp lánh** dùng chung nam nữ, giá 600k–2,5tr.
- Trong lúc ngồi salon, bộ đếm mắc tiểu / đại tiện tạm dừng.
- Tóc lưu ở `players/<id>/hr` (kiểu, màu, phụ kiện, giờ xong, giờ hết hạn). Thoát game giữa chừng vẫn nhận tóc khi giờ xong đến. Hết hạn thì tóc tự về như cũ.
- Admin: tab CỬA HÀNG có quầy **Salon tóc** (đổi giá kiểu tóc và phụ kiện, xem lượt mua, lượt nhuộm).

## Phiên bản 08.11-c · 20 đồ trang trí cao cấp + Cửa hàng admin
- **20 đồ trang trí cao cấp (★)** cho Villa và Bungalow: giá bungalow 10tr–100tr, **villa gấp đôi** (20tr–200tr). Không đặt được ở phòng khách sạn.
  - Xe & Bay: mô tô nước 20tr, siêu xe 60tr, khinh khí cầu 40tr, trực thăng 100tr.
  - Vườn & Nước: đài phun nước 30tr, hồ bơi vô cực 50tr, hồ cá Koi 15tr, thác đá 35tr.
  - Sang trọng: cặp sư tử vàng 45tr, cổng vòm cẩm thạch 20tr, vương miện vàng 80tr, rương kho báu 12tr.
  - Công nghệ: robot quản gia 18tr, tên lửa 90tr, rồng hologram 70tr, đàn drone đèn 25tr.
  - Tiệc & Lễ hội: sân khấu DJ 40tr, pháo hoa bất tận 30tr, cổng tre hoa giấy 10tr, đèn lồng cung đình 12tr.
- Bảng trang trí trong game có **tab phân loại**: Tất cả, ★ Cao cấp, Vui nhộn, Vườn & Nước, Sang trọng, Công nghệ, Xe & Bay, Tiệc & Lễ hội. 24 món cũ cũng được xếp loại.
- Admin: tab **GIÁ CẢ** đổi thành **CỬA HÀNG**: chọn quầy (Nhà & Lâu đài, Thú cưng, Trang trí, Thời trang, Ăn uống, Dịch vụ, Thuyền, Việc vặt) có biểu tượng, lọc theo loại, tìm tên, sắp xếp theo giá hoặc bán chạy, lọc món đã đổi giá, nút Lưu dính đáy màn hình, hiển thị tốt trên điện thoại. Giá đồ cao cấp trong admin là giá bungalow, villa tự nhân đôi.
- **Thống kê lượt mua**: mỗi món hiện số lượt mua và doanh thu ước tính, kèm Top 5 bán chạy. Game đếm lượt mua của từng người vào `players/<id>/state.bu` (không cần SQL). Số liệu chỉ đếm từ bản này; mỗi người phải vào game bản mới mới đẩy số lên.

## Phiên bản 08.11-b · Tab Kinh tế trong admin
- Admin có tab **KINH TẾ**: tổng tiền lưu hành, ví trung vị/trung bình/top 10%, chỉ số chênh lệch (Gini), phân bố ví, tỉ lệ người đủ tiền mua từng món, nhà/thú/bộ đồ đã bán, top 10 giàu nhất và nhận xét tự động.
- Dùng dữ liệu sẵn có, không cần chạy thêm SQL. Lịch sử tổng tiền chỉ ghi lúc trang admin đang mở.

## Cập nhật 06.11.2026-g
- Trang trí phòng khách sạn (ban công, cửa sổ, bảng tên), 12 món trang trí mới, quầy thuê phao bơi cạnh hồ (100.000₫ / 2 phút, admin chỉnh giá được).
- **Cần chạy `sql-cu/supabase-update-hotel-deco.sql (nay đã gộp vào supabase-setup.sql)` một lần** trong Supabase > SQL Editor để bật trang trí phòng khách sạn khi chơi online.

## Cập nhật 06.11.2026-m · LÂU ĐÀI TÌNH BÁO
- Khu mở rộng phía nam (qua cổng sắt), 5 tháp, mỗi tháp 3 người, 20 → 100 triệu/người. Mua chung 3 người, thành liên minh; 2 phiếu thoát thì cả nhóm rời và mất tiền.
- Chỗ lâu đài tính 1 giường trong giới hạn 6 giường. Thêm nút TRẢ GIƯỜNG (hoàn 50%).
- **Cần chạy `sql-cu/supabase-update-castle.sql (nay đã gộp vào supabase-setup.sql)` một lần** trong Supabase > SQL Editor để bật lâu đài khi chơi online.

## Phiên bản v · Tài khoản người chơi

- **Chạy SQL:** `sql-cu/supabase-update-accounts.sql (nay đã gộp vào supabase-setup.sql)` (1 lần, chạy lại an toàn). Nếu chưa chạy, game vẫn vào bình thường (chưa bắt buộc tài khoản).
- Username (4-16 ký tự `a-z 0-9 _ .`, không phân biệt hoa/thường) khác với tên hiển thị. Mật khẩu 6-64 ký tự, băm có salt phía máy chủ.
- Người chơi mới: chọn nhân vật, bấm VÀO RESORT, tạo tài khoản. Người chơi cũ: lần quay lại đầu tiên hiện "Nâng cấp tài khoản", dữ liệu giữ nguyên.
- Cookie/localStorage `vml_tok` giữ token đăng nhập tự động; nếu phiên ẩn danh của trình duyệt mất, token tự lấy lại nhân vật.
- Nhập sai mật khẩu 6 lần: khoá 5 phút. Tạo nhân vật mới sẽ xoá luôn tài khoản của nhân vật cũ.
- Đổi tên hiển thị: tối đa 5 lần, lần 1 giá 3.000.000₫, mỗi lần sau +20% (3,0 · 3,6 · 4,32 · 5,184 · 6,221 triệu). Đếm ở `players/<uid>/rn`.
- Hằng số `ACC_GRACE_UNTIL` trong `index.html`: đặt mốc thời gian (ms) để người chơi cũ có nút "ĐỂ SAU" trong thời gian chuyển tiếp (mặc định 0 = bắt buộc).

## Phiên bản w · Admin tài khoản, lịch sử tiền, ông Bụt, bản đồ

- **SQL:** chạy `sql-cu/supabase-update-admin-log.sql (nay đã gộp vào supabase-setup.sql)` (sau `supabase-update-accounts.sql`; chạy lại an toàn). Bảng `money_log`, các hàm `rt_mlog`, `admin_accounts_list`, `admin_set_password`, `admin_mlog`.
- **Admin:** cột USERNAME trong tab Người chơi, ô đổi mật khẩu cho từng người (xoá luôn token đăng nhập tự động của họ), tab LỊCH SỬ TIỀN (lọc vào/ra/lý do, tổng vào/ra). Lý do lấy từ thông báo gần nhất trong game; dữ liệu do máy người chơi gửi, giữ 1.500 dòng gần nhất mỗi người.
- **Ông Bụt:** 20% cụ già lú lẫn là ông Bụt. Dẫn về nhà: hiện nguyên hình, ban 1.111.111₫ (chỉnh được ở admin, mục Giá cả), biến mất; người giúp có hào quang "NGƯỜI TỐT" 5 phút, người khác cũng thấy.
- **Bản đồ mini:** nút BẢN ĐỒ ở góc, chấm đỏ cho nhân vật, quái vật (vòng đỏ nhấp nháy) và gián ngoài hành tinh; vòng trắng là bạn.

## Phiên bản x · Vào thẳng game khi đã đăng nhập

- Có tài khoản + cookie/phiên: màn hình đầu hiện "CHÀO MỪNG TRỞ LẠI, <tên> · Đang kết nối máy chủ…" rồi vào thẳng resort, không hiện bảng tạo nhân vật. Cờ `vmlTripAuto` được xoá khi đăng xuất / tạo nhân vật mới.
- Sửa lỗi bản w: hàm `startGame` của nút VÀO RESORT trùng tên với `startGame(z)` của minigame (đã đổi thành `enterResort`).

## Phiên bản y · Mở rộng bản đồ, Team Building
- **+5 bungalow** (B11–B20, tổng 20 tại khu bungalow) và **quầy lễ tân bungalow thứ 2** ở nhánh phải để mua dễ hơn.
- **Shop thời trang** dời sát shop thú cưng. **Đất tím** thu nhỏ, chỉ rải quanh Lâu Đài Tình Báo.
- **+5 bộ trang phục lạ** (tổng 35): Cỗ Xe Ngựa, Chùm Nho Khổng Lồ, Lon Bia "333", Tiền Tài Kéo Dài Lê Thê, Trà Sữa Trân Châu Khổng Lồ.
- **Xoá Sàn Thách Đấu**, thay bằng **Team Building** (cùng vị trí):
  - Cần tối thiểu **5 thành viên** (tối đa 8). Trưởng nhóm tạo phòng, người khác vào từ danh sách phòng đang mở hoặc nhận **lời mời** gửi cho người đang online.
  - Mỗi lượt chọn ngẫu nhiên 1 trong 3 trò nhóm: Nhịp Tay Đồng Đội, Nhớ Dãy Mũi Tên, Canh Vạch Vàng. Mọi người chơi cùng một đề (chung seed), điểm cả đội là tổng điểm.
  - **Level 1–5**: mục tiêu = 50 / 60 / 70 / 78 / 85% tổng điểm tối đa. Thưởng mỗi người khi thắng: 750.000 / 1.000.000 / 1.350.000 / 1.800.000 / 2.400.000₫ (Level 1 = 1,5 lần mức thưởng trung bình của một lượt game cá nhân). Thua không mất tiền. Chờ 120 giây giữa 2 lượt.
  - Chơi offline có thể gọi bot cho đủ 5 người để chơi thử.
- Dữ liệu phòng lưu ở đường dẫn `tb/<uid trưởng nhóm>`. **Cần chạy `supabase-setup.sql`** trong Supabase (thêm luật ghi cho `tb`), nếu không chức năng online của Team Building sẽ không ghi được.

## Phiên bản z · Năng lượng
- Hao năng lượng: đứng yên 0,05%/giây (~33 phút), **di chuyển 0,10%/giây** (~17 phút). Mỗi lượt game trừ 6%.
- **Dưới 30% không chơi được game** (kể cả Team Building). Nhắc liên tục: mỗi 30 giây khi dưới 30%, 20 giây khi dưới 20%, 12 giây khi dưới 10%.
- **Ngủ miễn phí, hồi đầy:** Bungalow 2 phút · Khách sạn 3 phút · Villa 1 phút · Lâu đài 10 giây. Thanh trên màn hình ngủ hiện thời gian còn lại.
- Đồ ăn tính theo kcal, ~400₫/kcal: nước dừa 100 kcal 40.000₫ (+5%), bánh mì 250 kcal 100.000₫ (+12%), cơm gà 500 kcal 200.000₫ (+25%), set hải sản 1000 kcal 400.000₫ (+50%). Ăn tập thể miễn phí vẫn giữ.
- Bot cũng hao nhanh hơn khi đi lại và không đi chơi game khi dưới 30%. "Lều" đổi tên hết thành "Bungalow".
- Hạnh phúc, nhà và Khu Vườn Tuổi Thơ chưa làm (đang thiết kế).

## Phiên bản 07.11-a · Hạnh phúc, Khu Vườn Tuổi Thơ, menu gộp
- **Chỉ số hạnh phúc** (thanh vàng cạnh năng lượng, bấm để xem chi tiết): thang 0–100%, bắt đầu 50%, tụt 1 điểm mỗi 8 phút online.
  - Cộng điểm (giới hạn mỗi 24 giờ): ngủ trọn giấc +7 (1 lần) · vệ sinh đúng lúc +2 (3) · ăn đúng bữa +2 (3) · Team Building +8 thắng / +3 thua (2) · dọn phân, diệt gián, giúp cụ già +3 (5) · ông Bụt +5 · chia tiền từ 100.000₫ +2, từ 1.000.000₫ +3 (3 người khác nhau) · vé số +1 (3), trúng +3.
  - Trừ điểm: tai nạn vệ sinh −6, ngất −8.
  - Trần theo chỗ ở: chưa có nhà 55 · Bungalow 65 · Khách sạn 75 · Villa 85 · Lâu đài 90.
  - Chuỗi ngày đều (≥ 4 loại hoạt động mỗi ngày): 3 ngày +5% điểm, 7 ngày +10%. Có điểm tuần và điểm tổng.
  - **Chưa ảnh hưởng tiền kiếm được.** Lưu cùng trạng thái nhân vật trên server (không cần SQL mới); tính ở máy người chơi.
- **Hàng rào lâu đài nhỏ lại**, chỉ bao quanh Lâu Đài Tình Báo. Bên phải là **KHU VƯỜN TUỔI THƠ**: 12 lô đất trống (LÔ 1–12), cổng có biển "ĐANG XÂY DỰNG", chưa vào được và chưa giao dịch.
- **Menu chính** gom TÀI SẢN, BXH, CHUYỂN, HẠNH PHÚC, LUẬT, NHẠC, NV. Nút BẢN ĐỒ vẫn đứng riêng.
- **Gián và ông già** ưu tiên xuất hiện gần người ít tiền (xếp hạng ví càng thấp càng gần và càng nhanh), người giàu thì xuất hiện ngẫu nhiên khắp resort.

## Phiên bản 08.11-a · Tăng giá nhà
- Villa 5tr lên 25tr mỗi giường, Bungalow 3tr lên 10tr. Khách sạn giữ 2tr (phòng khởi đầu cho người mới). Người đã có nhà không bị ảnh hưởng.
- Nếu admin từng lưu giá riêng trong tab Giá thì giá đó vẫn được ưu tiên, cần bấm khôi phục mặc định.

## Phiên bản 07.11-y · Mỗi tàu một kiểu hoả lực
- Thuyền Điêu: Pháo đôi (2 viên song song, 10 lần). Thiên Nga: Trứng nổ (bay vòng cung, nổ lan, 7 lần). Cá Heo: Tia nước (nhanh, tầm gần, 18 lần).
- Rồng Vàng: Phun lửa (3 luồng hình quạt, 10 lần). Đĩa Bay: Tia laze (rất nhanh, tầm xa, 2 sát thương, 8 lần). Cá Voi: Sóng thần (sóng lớn xuyên thấu, 2 sát thương, 6 lần).
- Bảng chỉnh hoả lực là WPN trong index.html. Thuyền nhỏ vẫn không có súng và không bị bắn.

## Phiên bản 07.11-x · Tàu hải tặc NPC
- Khi bạn lái thuyền vừa/lớn, thỉnh thoảng (30–120 giây) có tàu hải tặc xuất hiện, vòng quanh và bắn đạn chậm vào bạn (mỗi 4–6 giây, né được).
- Thuyền vừa: hải tặc 3 máu, thưởng 250k. Thuyền lớn: 5 máu, thưởng 600k (nhận khi về bến). Thuyền nhỏ được bảo vệ, không gặp hải tặc.
- Hải tặc tự bỏ đi sau 80 giây. Nếu bạn bị bắn chìm: mất nửa số cá và về bến như bị người khác bắn.
- Mỗi người chơi gặp hải tặc riêng, không cần đồng bộ hay sửa SQL.

## Phiên bản 07.11-w · Thuyền sáng tạo, bãi cá động, đại bác
- 9 thuyền mới: Chiếc Lá Xanh, Vịt Vàng Bơi Bơi, Thuyền Tình Ái; Thuyền Điêu (cướp biển), Thiên Nga Đạp Vịt, Cá Heo Nhảy Múa; Rồng Vàng Hoàng Gia, Đĩa Bay Alien, Cá Voi Phun Nước. Mỗi thuyền có hiệu ứng riêng, vệt sóng, lắc lư.
- Bãi cá động: 6 chỗ nước sủi bọt, đổi chỗ mỗi 90 giây (mọi người thấy giống nhau), cá búng lên mặt nước. Câu ở đó cá quý nhiều hơn và cắn nhanh hơn.
- Đứng một chỗ thả câu nhiều lần thì cá sợ, tỉ lệ cá đắt giảm dần, phải đổi chỗ.
- Hai lần thuê cách nhau 1 phút (lưu cả khi tải lại trang).
- Đại bác (phím F hoặc nút BẮN): thuyền vừa 3 máu 8 đạn, thuyền lớn 5 máu 14 đạn. Thuyền nhỏ được bảo vệ, không bị bắn. Bị chìm thì mất nửa số cá và về bến. Không cần sửa SQL (đạn đồng bộ qua vị trí người chơi).
- Giá bán cá giảm 20% (FISH_K=.8).

## Phiên bản 07.11-v · Thuê thuyền câu cá ngoài biển
- Quầy Thuê Thuyền ở bãi biển phía bắc (cạnh cầu tàu), có bến và thuyền đỗ trang trí.
- 3 cấp thuyền, mỗi cấp 3 kiểu (9 mẫu): Nhỏ 80k/3 phút, Vừa 350k/4 phút, Lớn 1,5tr/4 phút. Càng lớn càng nhanh và ra cá quý.
- Chèo tự do ngoài biển gần bờ (không vào màn riêng). E thả câu, chờ dấu ! rồi bấm E để giật. Bơi gần bóng cá thì cá cắn nhanh và hiếm hơn.
- 14 loại cá, giá phụ thuộc cân nặng. Hết giờ hoặc bấm VỀ BẾN thì tự bán cá. Người khác nhìn thấy thuyền và cần câu.
- Hằng số cân bằng nằm ở BTIER, FISHD, FW trong index.html.

## Phiên bản 07.11-u · Thu nhỏ quầy thông tin
- Quầy thông tin ngoài cổng nhỏ hơn khoảng 36%, vùng chắn và nhãn chữ thu theo.

## Phiên bản 07.11-t · Thú cưng chia theo loài, thêm 31 bé mới
- Quầy thú cưng có tab: Côn trùng (10), Động vật có vú (10), Chim (11), Cá & thủy sinh (10), Tâm linh (9). Tổng 50 bé, bé mới giá 2tr–50tr.
- Bán lại thú cưng chỉ nhận 70% giá (lỗ 30%).
- Thú mới được thêm vào cuối danh sách nên không ảnh hưởng thú đã mua. Admin chỉnh giá theo thứ tự mới.

## Phiên bản 07.11-s · Thời trang: tầm trung, đồ thể thao, giá rẻ, Cosplay hài

- Shop có **79 bộ**. Thêm 14 bộ tầm trung (1 đến 4 triệu, chia đều 7 nhóm cũ), nhóm mới **Đồ thể thao** (bóng đá, pickleball, đồ bơi, bóng rổ, tennis, yoga, chạy bộ, golf, lặn), 10 bộ giá rẻ (100 nghìn đến 800 nghìn), nhóm mới **Cosplay hài** (2 đến 6 triệu): Con Gián Bất Tử, Cục Phân Đôi Tình Bạn, Khố Rách Áo Ôm, Bậc Thầy Đa Cấp, 4 Shipper (xanh lá, cam, xanh dương, vàng).
- Thêm kiểu áo (`swim`, `roach`, `poo`, `rags`, `mlm`, `shipper`) và mũ (cap, headband, visor, goggles, sunhat, chef, roach, flies, rathat, slick, shiphelm). Chỉ là dữ liệu client, không cần SQL.

## Phiên bản 07.11-q · Nhật ký lỗi game cho admin

- Lỗi JavaScript trên máy người chơi (lỗi thường, promise bị từ chối, lỗi vòng lặp game) tự gửi về `errlog/<mã>` (tối đa 8 lỗi khác nhau mỗi phiên, chế độ thử nghiệm không gửi). Mỗi bản ghi: giờ, nhân vật, loại, nội dung, stack, vị trí, chế độ, kích thước màn hình, bản game, thiết bị.
- Admin: tab **LỖI GAME** xem danh sách, mở stack, nút XOÁ TẤT CẢ.
- **Cần chạy lại `supabase-setup.sql`** (thêm quyền ghi `errlog`, và chỉ admin mới nhận được dữ liệu này khi đồng bộ).

## Phiên bản 07.11-m · Tăng giá đất, nhân vật thử nghiệm (sandbox)

- Đất Vườn Liên Minh tăng ×1,5: Thường 45 triệu, Vàng 90 triệu (đã mua giá cũ không đổi).
- Admin: tab **THỬ NGHIỆM** chọn 1 nhân vật (lưu `config/tester`, không cần SQL mới).
- Nhân vật đó có nút THỬ NGHIỆM trong menu: game tải lại và chạy **tách biệt hoàn toàn** (ngắt mọi listener, database giả không ghi gì lên server). Có 5 tỷ, sở hữu cả 5 tháp, bảng test: dịch chuyển, vào phòng bất kỳ (Villa/Bungalow/KS), reset 10 phút xe ngựa, thêm bot để trồng cây liên minh. Thoát bằng nút THOÁT (tải lại về game thật).
- Thông báo khai trương/xe ngựa không còn là cửa sổ chặn game, chỉ là thẻ nhỏ góc phải (bản 07.11-l).

## Phiên bản 07.11-k · Dời ngân hàng, cửa xe ngựa, pháo hoa

- Techcombank dời ra giữa quầy Câu Cá và Pha Chế (650,1150).
- Hàng rào trái lâu đài có **cửa ra bãi xe ngựa** (y 1666 đến 1714), có cột đèn và nhãn.
- Xe ngựa lâu đài khi chạy có **pháo hoa và confetti** (số quả pháo tăng theo cấp tháp). Chỉ là hiệu ứng vẽ, không cần SQL.

## Phiên bản 07.11-i/j · Quầy Thông Tin, khai trương Vườn Liên Minh

- **Quầy Thông Tin** cạnh cổng chào (bên trái đường vào): 3 tab PHÒNG TRỐNG (giường/phòng trống theo Villa, Bungalow, Khách Sạn kèm giá), BẮT ĐẦU, CHỈ ĐƯỜNG; nút mở luật đầy đủ.
- **Bảng Vườn Liên Minh** trước cổng vườn: kể chuyện và hướng dẫn chi tiết; biển KHAI TRƯƠNG trên cổng.
- **Thông báo một lần** (lưu trong `state.an`, không cần SQL): khai trương Vườn Liên Minh cho toàn server; xe ngựa chỉ cho chủ Lâu Đài. Có nút tự đi tới vị trí.

## Phiên bản 07.11-h · Xe ngựa Lâu đài

- Bãi xe ngựa nằm ngoài lâu đài (cát bên trái hàng rào), 5 xe theo 5 cấp tháp: Quạ Đen (2 ngựa, +3%), Trăng Máu (3, +5%), Pha Lê Đen (4, +7%), Rồng Ngủ (5, +8,5%), Tối Thượng (6 ngựa kỳ lân cầu vồng, +10%). Độ đẹp ngựa và xe tăng theo cấp.
- Chỉ thành viên lâu đài (đã sở hữu suất ở tháp) mới lên xe; bấm E ở bãi để lên, E để xuống.
- Mỗi người dùng tối đa 10 phút/ngày (đổi ngày theo UTC+7), hết giờ xe tự chạy về bãi.
- Tăng tốc nhân cùng buff Vườn Liên Minh (Tốc độ).
- Người chơi khác thấy bạn ngồi trên xe (trường `cr` trong vị trí). Không cần cập nhật SQL.

## Phiên bản 07.11-g · Vườn Liên Minh (luật hiện hành)
Khu Vườn Tuổi Thơ đã thành **VƯỜN LIÊN MINH**: cổng mở, đi bộ vào được, 12 lô đất, mỗi lô trồng 1 **Cây Liên Minh**. Nút **LIÊN MINH** trong menu chính; đứng gần cổng hoặc từng lô bấm E cũng mở. Bấm vào một cây sẽ thấy bảng thông tin: tên liên minh, Gốc Chủ, tổng quỹ, thành viên, thuế, 5 thông số cây và danh sách thành viên xếp theo đóng góp. Thành viên liên minh có **biểu tượng cây** trên đầu nhân vật.
- **Đất** (mua một lần, **không có thuế đất**): 6 lô ngoài là Đất Thường 45 triệu (cây tối đa 30 điểm), 6 lô giữa là Đất Vàng 60 triệu (tối đa 40 điểm).
- **Hạt giống** (hình dáng + điểm gốc): Dừa Vàng 8tr (Tiền) · Anh Đào 5tr (May mắn) · Thông Gió 5tr (Tốc độ) · Sồi Chiến 5tr (Khổng Lồ) · Bồ Đề 5tr (Năng lượng) · Thế Giới Thụ 20tr (đều 5 kênh). Mỗi hạt có 2 kênh "ưa" (giá nâng cấp −20%) và 1 kênh "kỵ" (+30%).
- **Gốc Chủ đặt tên liên minh**, đổi tên được, mở hoặc đóng đăng ký (đóng thì chỉ người được mời mới vào), mời người online (lời mời lưu 24 giờ), mời ra, nhường chức, trả lại đất.
- **Thành viên:** tối thiểu 3 người mới được TRỒNG, tối đa 10. Level tối đa = 5 × số thành viên, tính đến 8 người (3 người: 15, 8 người: 40), và không vượt giới hạn của lô. Thiếu 3 người thì buff còn 50%. Mỗi người chỉ ở 1 liên minh; rời xong chờ 12 giờ. Vào sau khi cây đã trồng phải trả phí 250.000₫ × số điểm cây (vào quỹ).
- **Thuế thành viên = % tiền thưởng** kiếm được từ ván game và Team Building (trừ ngay khi nhận thưởng, Gốc Chủ cũng đóng): 3% (mặc định), 6% mở từ Lv15, 10% mở từ Lv30. Gốc Chủ chọn mức. Mọi người có thể góp thêm vào quỹ.
- **Quỹ cây chỉ dùng để mua dinh dưỡng nâng cấp** (Gốc Chủ không rút được). Muốn nhanh thì Gốc Chủ tự góp tiền vào quỹ.
- **Nâng cấp dinh dưỡng:** điểm thứ k giá 490.000₫ × 1,11^k (nhân 0,8 nếu kênh hạt ưa, 1,3 nếu kỵ), tối đa 10 điểm mỗi kênh. Lv30 ≈ 95 triệu, **Lv40 ≈ 283 triệu** (hạt thường, kênh thường). **Mỗi lần nâng cấp mất thời gian** và chỉ làm được từng lần một: lần đầu 30 phút, mỗi điểm sau nhân 1,12 (Lv15 khoảng 10 giờ cộng dồn, Lv30 khoảng 3 ngày, Lv40 khoảng 10 ngày). Tiền trừ ngay khi bắt đầu, điểm cộng khi xong.
- **5 kênh, hiệu ứng ở 10 điểm:** Tiền +8% thưởng ván game và Team Building · May mắn +30% thưởng nhặt (gián, ông già, Bụt) và tỉ lệ trúng vé số · Tốc độ +15% · Năng lượng −30% hao khi đứng/đi và hồi khi ngủ nhanh hơn 25% (không giảm phí 6% mỗi ván) · Khổng Lồ nhân vật ×1,25, +30% sát thương quái, đổi lại hao năng lượng +10%.
- Cây hiển thị trên lô theo 4 giai đoạn (Mầm, Cây con, Trưởng thành, Cổ thụ), màu quả theo kênh nổi trội. Hạnh phúc có nguồn "Cây Liên Minh" (tối đa +4/ngày).
- **Hoãn:** kỹ năng đặc biệt, trang admin cho Vườn Liên Minh, bảng xếp hạng cây.

### SQL
- **Chỉ cần chạy `supabase-setup.sql`** trong Supabase SQL Editor (đã gồm mọi cập nhật, chạy lại an toàn, không xoá dữ liệu). Các file cập nhật lẻ cũ được dời vào thư mục `sql-cu/`, không cần chạy nữa.

## 08.11-e
- Dời Hair Salon Tóc Thề xuống thấp hơn (y 1140 → 1225) để không che hàng Bungalow phía trên.

## 08.11-f
- Salon tóc dời xuống ngay dưới Quầy Thú Cưng (x 1500, y 1310), không đè quầy.
- Thiết kế lại 3 kiểu tóc to và lạ hơn: Pompadour Sóng Thần (m1), Sóng Biển Cuộn Trào (m5), Bob Pha Lê Bất Đối (f3).
- Thêm 2 kiểu mới: Xù Bông Mây Bão (m7, nam, 5tr) và Dài Lê Thê Quét Đất (f7, nữ, 9tr, tóc dài chạm đất). Mỗi giới giờ có 7 kiểu; admin tab Cửa hàng đã có sẵn 2 kiểu mới.

## 08.11-g
- **Team Building thưởng x3** (2,25tr → 7,2tr tuỳ level), booth có biển "X3 TIỀN THƯỞNG".
- **Tiệm thời trang đổi tên "Ếch&Em"** (logo ếch xanh vẽ riêng).
- **Kinh tế bến tàu**: thuê 2 phút cho cả 3 hạng. Thuyền nhỏ 100k, vừa 300k, lớn 600k. Mô phỏng 4.000 chuyến: nhỏ ≈ 2,6tr, vừa ≈ 3,7tr (+40%), lớn ≈ 4,4tr (+65%, dùng lưới kéo 2–3 con/mẻ). Có mức tối thiểu bến bù cho chuyến đủ 60 giây trở lên và không bị chìm (2tr / 2,7tr / 3,1tr), và cơ chế cá đắt dễ cắn hơn khi chuyến đi đang chậm.
- Mọi tàu đều có xác suất nhỏ dính cá quý trên 1 triệu (nhỏ ~0,4%, vừa ~1%, lớn ~0,3% mỗi con; bãi cá động tăng lên).
- **Hải tặc 3 cấp, dùng chung cho mọi người**: cấp 1 (3 máu, thưởng 1,2tr), cấp 2 (5 máu, 2,8tr), cấp 3 (8 máu, 6tr, bắn 2 sát thương). Nhiều người cùng bắn thì thưởng chia theo số phát trúng.

## 08.11-h
- **Mọi minigame có 3 độ khó**: Cấp 1 (ban ngày, thưởng ×1, miễn phí), Cấp 2 (hoàng hôn, ×2, phí 100.000₫, nhanh hơn 20%, nhiều bẫy hơn), Cấp 3 (đêm neon, ×3, phí 250.000₫, nhanh hơn 40%, nhiều bẫy, vật phẩm phát sáng viền neon). Hình nền và vật phẩm đổi màu theo cấp. Đứng ở khu game bấm E để chọn cấp.
- **Mục THÁCH ĐẤU** ở mọi game: chọn một người đang online, chọn cấp độ và tiền cược 1–10 triệu. Hai bên chơi cùng một màn (cùng hạt giống ngẫu nhiên), điểm cao hơn thắng toàn bộ cược, hoà thì hoàn tiền, bỏ cuộc quá 2 phút thì xử thua. Cược bị trừ khi cả hai vào trận. Dùng đường dẫn `duels/` đã có sẵn trong `supabase-setup.sql`, không cần chạy SQL mới.
- **Bến Thuyền Bãi Trái** (bên trái khu villa): thuê thuyền như bến chính, xuất phát và về lại đúng bến đã thuê.
- **2 game bãi biển mới** cạnh bến đó: **Săn Kho Báu** (đào ô cát có máy dò kim loại, mỗi bãi sắp xếp rương, kim cương, chai thư, bom, cua ngẫu nhiên, màu cát và bầu trời đổi mỗi lần) và **Lâu Đài Cát** (xếp tầng khối cát, có gió bất chợt, màu khối và kiểu cửa sổ khác nhau mỗi lâu đài).

## 08.11-i
- Thời gian chờ giữa 2 lượt chơi thường theo cấp: cấp 1 = 1 phút, cấp 2 = 2 phút, cấp 3 = 3 phút (chung cho mỗi khu game).
- Thách Đấu: mỗi người gửi lời thách cách nhau 3 phút (tính từ lúc gửi và từ lúc nộp điểm trận trước). Bị từ chối thì cũng phải chờ 3 phút mới mời tiếp.

## 08.11.2026-j · 3 game VIP của Lâu Đài

Ba quầy nhỏ lấp lánh nằm ở sân phía đông Lâu Đài Tình Báo (cạnh đường lát đá, ai cũng chơi được):

| Game | Cách chơi | Điểm chính |
|---|---|---|
| **Tình Báo** | Chộp hồ sơ trong 5 két sắt, tránh 2–3 đèn pha quét ngang | Hồ sơ +110k, cặp vàng +330k, bị đèn rọi −150k và khoá tay 1 giây |
| **Pháp Thuật Hắc Ám** | Bắn phép Lửa/Băng/Độc đúng màu con quái thấp nhất (phím 1 2 3, Z X C hoặc bấm nút) | Quái +60k, combo tăng tới ×2, sai màu −120k, quái chạm đất mất 1 tim, về sau có quái 2 màu |
| **Đua Chổi** | Bay 3 làn (← →, hoặc chạm trái/giữa/phải), qua vòng thần và sao, né mây giông và dơi | Vòng +55k, sao +160k, liên tiếp tăng thưởng, va chạm −150k, tốc độ tăng dần |

- **Vé vào 600.000₫**, chờ 2 phút mới chơi lại cùng quầy. Điểm số thực tế của bot thử: người chơi khá khoảng 4–4,5 triệu, trung bình khoảng 2,4–3,4 triệu, người chơi tệ lỗ vé. Cao hơn cấp 3 bên ngoài khoảng 50%.
- **Ban đêm (19h–5h) thưởng +10%.**
- **Thuế chủ Lâu Đài**: trừ vào tiền thưởng của người chơi, chia cho các thành viên của tháp đã đủ 3 chủ (mỗi tháp chia đều 3 người): Quạ Đen 1%, Trăng Máu 1,5%, Pha Lê Đen 2%, Rồng Ngủ 2,5%, Tối Thượng 3%. Tối đa 10% khi cả 5 tháp có chủ. Chủ nhận tiền qua `gifts/` (không cần sửa SQL), chủ đang online sẽ thấy thông báo "Thu nhập chủ Lâu Đài".
- Các hằng số nằm ở đầu khối `GAME VIP CỦA LÂU ĐÀI` trong `index.html`: `CZ_FEE`, `CZ_CD`, `CZ_NIGHT`, `CZ_SH`.

## 08.11.2026-k · Đêm sáng hơn, admin tạo username, 4 kiểu tóc cao, dời quầy VIP

- **Ban đêm bớt tối:** lớp phủ ban đêm nhẹ hơn nhiều (còn khoảng 60% độ sáng thay vì 25%), vẫn có màu xanh đêm và đèn phát sáng nhưng nhìn rõ vật phẩm.
- **Admin tạo username:** chọn người chơi chưa có tài khoản trong tab Người chơi, admin sẽ thấy sẵn username gợi ý (từ tên hiển thị) và mật khẩu ngẫu nhiên, sửa tuỳ ý rồi bấm TẠO USERNAME. Nút TẠO USERNAME CHO TẤT CẢ NGƯỜI CHƯA CÓ tạo hàng loạt và hiện bảng Tên / Username / Mật khẩu để sao chép gửi riêng. **Cần chạy 1 lần** `sql-cu/supabase-update-admin-create-account.sql` trong Supabase SQL Editor (đã gộp sẵn vào `supabase-setup.sql`).
- **4 kiểu tóc mới (2–4 triệu):** Goku Chĩa Chủa 2,5tr, Bờm Ngựa Phi Nước Đại 3,2tr, Thủy Thủ Mặt Trăng 3,8tr, Tháp Eiffel Chọc Trời 4tr (đã thêm vào bảng giá admin). Kiểu tóc cao dùng `ex` (số dòng thêm phía trên đầu): khung nhân vật tự cao thêm, mọi chỗ vẽ nhân vật vẫn giữ chân đúng vị trí.
- **3 quầy VIP Lâu Đài** dời ra ngay cạnh cổng trước của sân Lâu Đài, xếp ngang để dễ thấy.

## 08.11.2026-l · Game VIP Lâu Đài: vé 300k, 3 cấp độ

- **Vé vào 300.000₫** cho mọi cấp (hằng số `CZ_FEE`).
- **3 cấp như minigame**, thưởng ước tính: Cấp 1 DỄ 0,8–1,5 triệu · Cấp 2 KHÓ 2–4 triệu · Cấp 3 SIÊU KHÓ 4–6 triệu. Cấp thấp chậm hơn, ít bẫy, két mở lâu hơn, chưa có quái 2 màu, đèn pha ít hơn; cấp cao nhanh và nhiều bẫy.
- Hệ số thưởng chỉnh trong `CZMUL` (theo game và cấp), độ khó trong `CZLV`. Đêm vẫn +10%, thuế chủ Lâu Đài vẫn trừ vào tiền thưởng.
- Thời gian chờ chơi lại theo cấp giống minigame: 1 / 2 / 3 phút.
- Số liệu ước tính từ bot mô phỏng (người thật thường thấp hơn bot giỏi một chút).

## 08.11.2026-m · Mã "mattroidem": mặt trời đêm

- Gõ `mattroidem` vào khung chat (không phân biệt hoa thường, dấu cách, dấu) khi **trời tối** (từ 17h30 đến 6h30) và đang đi ngoài resort: tốn **300.000₫** (`SUN_FEE`), tạo một mặt trời nhỏ lơ lửng trên đầu và vầng sáng ấm bán kính khoảng 230px quanh người dùng mã trong **3 phút**, mờ dần ở những giây cuối.
- Ban ngày gõ mã sẽ bị từ chối và **không bị trừ tiền**. Gõ lại khi đang hiệu lực thì tính 300.000₫ nữa và đếm lại 3 phút.
- Hiệu ứng chỉ hiện trên máy người dùng mã (không đồng bộ sang người chơi khác).

## 08.11.2026-n · Thực đơn 10 món có hình, thực phẩm chức năng, thời gian ăn

- **10 món, mỗi món có hình pixel-art** (vẽ bằng code): Nước dừa 40k, Kem dừa 60k, Bánh mì 100k, Phở bò 150k, Cơm gà 200k, Hải sản 400k, cộng 4 thực phẩm chức năng (viền vàng).
- **Thực phẩm chức năng** (không mua lại khi đang còn hiệu lực, lưu cả khi tải lại trang):
  - **Redbull** 2tr: chạy nhanh hơn 10% trong 5 phút.
  - **Trà Xanh Tiêu Hoá** 3tr: khi buồn vệ sinh được chờ 60 giây thay vì 30, hiệu lực 1 ngày game (`CFG.DAY` giây).
  - **Xôi No Lâu** 2tr: năng lượng tụt chậm một nửa trong 1 ngày game (+15% năng lượng).
  - **Collagen** 3tr: phát sáng nhẹ vừa đủ thấy đường vào ban đêm, 1 ngày game.
- **Thời gian ăn 15–30 giây** tuỳ món (dừa 15s … hải sản 30s). Trong lúc ăn nhân vật đứng yên nhai nhóp nhép, cầm món ăn nhấp nhô, có hiệu ứng riêng từng món (giọt nước, hơi nóng, vụn bánh, tia chớp, lá trà, lấp lánh…), tim bay lên, câu khen "Ngon quá trời!" và thanh tiến độ. Năng lượng và hiệu ứng nhận khi ăn xong. Đồng hồ buồn vệ sinh tạm dừng khi đang ăn để không bị tai nạn.
- Bot không mua thực phẩm chức năng. Admin thống kê lượt mua đủ 10 món.

## 08.11.2026-o · Cấp 3 minigame khó hơn

Cấp SIÊU KHÓ của các minigame thường (không áp dụng cho game Lâu Đài): thưởng ×3 → **×2,5**, nhịp nhanh hơn 40% → **55%**, tần suất vật phẩm dày hơn, bẫy 14% → **22%**. Chỉnh trong `LVS` (`mul`, `sp`, `v`, `bad`) ở `index.html`. Thách đấu không tính thưởng nhân nên không đổi tiền, chỉ màn chơi cấp 3 khó hơn.

## 08.11.2026-p · Bản đồ desktop bớt phóng to

Trên màn hình rộng (từ 900px) khung nhìn trước đây luôn ép về khoảng 420×260 điểm ảnh thế giới nên bị phóng to 3–4 lần. Nay mục tiêu là khoảng 700×390: màn 1440×800 thấy 720×400, màn 1920×1080 thấy 960×540 (mỗi điểm ảnh phóng gấp 2). Điện thoại/màn hẹp giữ nguyên. Công thức ở hàm `resize()`.

## 08.11.2026-p · Bản đồ desktop bớt phóng to

Khung nhìn desktop (cửa sổ rộng từ 900px) trước đây dùng hệ số phóng to nguyên (2×, 3×), nên màn hình lớn thấy bản đồ rất gần (1440×780 chỉ thấy khoảng 720×390 điểm ảnh bản đồ, màn 2560 bị 3×). Nay hệ số tính theo mục tiêu thấy khoảng 805×448 điểm ảnh (bản 08.11-q zoom thêm ~15% so với 08.11-p), làm tròn xuống bước 0,05, tối thiểu 1,4. Điện thoại và cửa sổ hẹp giữ nguyên. Chỉnh trong hàm `resize()`: đổi 900 và 500 để phóng to hoặc thu nhỏ thêm.

**08.11.2026-q:** zoom gần thêm khoảng 15%: mục tiêu khung nhìn 805×448 điểm ảnh (1440×780 thấy khoảng 830×450, 1920×950 thấy khoảng 920×460), bước làm tròn 0,05. Chỉnh hai số 805 và 448 trong `resize()`.

## 08.11-r · Bảng thông số nhân vật
- Bảng xếp hạng (BXH): bấm vào tên một người chơi để xem **thông số** (tiền, tốc độ, thu nhập minigame, may mắn, hồi/tiết kiệm năng lượng, Khổng Lồ).
- Chỉ số cộng từ **Liên Minh** (dài hạn) hiện **màu xanh lá, có dấu +** (vd. `100% +6%`, tốc độ `84 +5.2`). Ngựa/thú cưỡi của bản thân cũng hiện `+` xanh ở tốc độ.
- Admin: bấm một người chơi trong danh sách → khung bên phải có mục **Thông số** cùng định dạng (đọc dữ liệu `lm` realtime).

## 08.11-s · BXH: bấm cả dòng để xem thông số (có dòng gợi ý), dùng event delegation

## 08.11-t · Lâu đài 70% + lính hoàng gia + sửa bảng thông số
- Bảng thông số mở ra thì BXH tự đóng; bỏ gạch chân dưới tên.
- Lâu đài (hình, tháp, cửa, vùng bấm, ánh sáng, nhãn tháp, hiệu ứng) thu nhỏ còn **70%**.
- **8 lính hoàng gia** đi tuần quanh lâu đài (vị trí theo giờ server nên mọi người thấy giống nhau). Thành viên đang giữ tháp lâu đài đi gần sẽ được lính **cúi chào** + "Kính chào!".

## 08.11-u · Vật phẩm Limited · Túi Thần Kỳ · Thương Xá Tắc
- **20 món Limited** (10 trang phục + 10 thú huyền bí), 4 hạng: Thường (không công năng) / Hiếm (1) / Rất hiếm (2) / Huyền thoại (3 công năng). Công năng: tốc độ, may mắn, tiền minigame, phát sáng trong đêm, bơi lội. Mỗi chỉ số chỉ lấy món cao nhất; trần tốc độ +7%, tiền/may mắn +1,5%.
- **Rơi ngoài bản đồ** (mọi người cùng thấy, mỗi người nhặt 1 phần): trang phục là **Đống Phân** (Bạc / Vàng / Kim Cương / Ánh Tím Huyền Thoại), thú là **Trứng** (Trắng / Bạc / Vàng / Ánh Tím). Tự rơi theo giờ server (10 phút/lượt, tồn tại 5 phút). **Khuyến mãi +5% trọng số mỗi món** đến 15/11/2026 (admin chỉnh được), sau đó về tiêu chuẩn.
- **Túi Thần Kỳ** (nút TÚI): giữ trang phục/thú Limited, mặc/cất, bán lại shop theo giá mặc định, **ghi số lượng đã nhận từng loại + lịch sử nhận** (nhặt / admin tặng / mua / bán).
- **Thương Xá Tắc** (cạnh Techcombank): mỗi người một quầy (tối đa 8 món), tự đặt giá; mua qua hàm `rt_lim_buy`.
- Ếch&Em và Quầy Thú Cưng có tab **LIMITED** (xem được, không mua được).
- **Admin → tab LIMITED**: nút thả Phân/Trứng từng hạng hoặc ngẫu nhiên, thu hồi, chỉnh hạn khuyến mãi, danh mục + số đã nhận/đang giữ; panel người chơi hiện Túi Thần Kỳ + lịch sử + nút tặng vật phẩm.
- **Cần chạy 1 lần trong SQL Editor:** `sql-cu/supabase-update-limited.sql` (đã gộp vào `supabase-setup.sql`). Chưa chạy thì mua ở Thương Xá báo lỗi, các phần khác vẫn chạy.

## 08.11-v · Dời Thương Xá Tắc và Techcombank
- Thương Xá Tắc và Techcombank dời xuống phía dưới bên trái (khu riêng, dưới hàng bungalow), không còn che bungalow B06–B10. Đường đi tới hai nơi đã kiểm tra thông.

## 08.11-w/x · Giao diện Thương Xá Tắc + sửa lỗi loá sáng
- **Sửa lỗi nghiêm trọng:** màn hình bị loá trắng vào buổi chiều/tối (hàm vẽ ánh sáng của vật phẩm Limited gọi hàm không tồn tại làm hỏng chế độ trộn màu). Đã sửa và bọc `try/catch`.
- Thương Xá Tắc đổi giao diện: mái hiên sọc nhiều màu, đèn nhấp nháy, mỗi người bán một quầy màu riêng, thẻ hàng viền/phát sáng theo hạng (Huyền thoại nhấp nháy), nhãn hạng, giá dạng đồng xu vàng. Thẻ trong Túi Thần Kỳ cũng viền màu theo hạng.

## 08.11-y · Chống mất vật phẩm, ghi tên người mua/bán, danh mục Limited có viền theo hạng
- Lưu Túi Thần Kỳ lên máy chủ nay có **báo lỗi + tự thử lại 3 lần**; nếu lần lưu gần nhất lỗi thì client **không nhận bản cũ từ máy chủ** mà đẩy lại (tránh món vừa nhặt biến mất do ghi hỏng/đồng bộ trễ).
- Lịch sử túi ghi thêm **tên người mua** (khi bán) và **tên người bán** (khi mua). Cần chạy lại `sql-cu/supabase-update-limited.sql` (idempotent) để có tên.
- Admin → tab LIMITED: danh mục hiện dạng thẻ **viền màu theo hạng** (Thường/Hiếm/Rất hiếm/Huyền thoại), nhóm theo Trang phục/Thú; túi người chơi hiển thị chip viền màu theo hạng.

## 08.11.2026-z — Admin: theo dõi vật phẩm Limited
- Tab LIMITED (admin) có thêm thẻ **Theo dõi vật phẩm Limited**:
  - Tổng quan: số món đang giữ / số người giữ, nhặt ngoài map, admin tặng, giao dịch Thương Xá, tổng tiền giao dịch, bán lại shop.
  - Bảng **Ai đang giữ**: mỗi món có số đang giữ, tên người giữ và tổng đã nhận.
  - Bảng **Đang rao ở Thương Xá**: món, người bán, giá, giờ đăng.
  - **Dòng thời gian** toàn server (200 bản ghi mới nhất): người chơi, món, nguồn, giá, đối tác mua/bán.
  - Bộ lọc theo món, nguồn và tên người chơi. Tự cập nhật khi dữ liệu người chơi hoặc chợ thay đổi.
- Không cần chạy SQL mới.

## 09.11.2026-a — Giới hạn vật phẩm Limited rơi mỗi ngày
- Chống lạm phát: mỗi ngày (24h, tính theo ngày giờ Việt Nam, 00:00–24:00) chỉ tối đa **X** vật phẩm Limited rơi ngoài map. Mặc định **X = 12**.
- Admin → tab LIMITED → ô "Tối đa vật phẩm rơi / ngày" → LƯU (lưu vào `config/lim/dayMax`). Đặt 0 để tắt hẳn rơi tự nhiên.
- Cách chọn: mỗi ngày có 144 ô 10 phút, chọn X ô bằng hash cố định nên rải đều cả ngày; mọi máy tính ra cùng kết quả, không cần SQL.
- Món admin thả bằng nút thả và món admin tặng không bị tính vào giới hạn này.
- Giữ nguyên quy tắc cũ: mỗi người nhặt được 1 bản mỗi lần rơi.

## 09.11.2026-b — Chuyển 13 món shop sang Limited, nút tắt rơi, báo cáo rơi/ngày
- **13 món chuyển sang Limited** (hết bán trong shop, vẫn hiện trong shop với nhãn Limited, chỉ nhặt hoặc mua ở Thương Xá):
  - Trang phục (id mới `lo11`–`lo18`): Thiên Sứ Cầu Vồng, Tiền Tài Kéo Dài Lê Thê (Huyền thoại); Hiệp Sĩ Cưỡi Rồng, Hoàng Bào Long Phụng (Rất hiếm); Vua Mặt Trời, Công Chúa Thiên Nga, Lọ Lem Xe Bí Ngô (Hiếm); Cánh Xe Ngựa Hoàng Gia (Thường).
  - Thú (id `lp11`–`lp15`): Rồng 3 Đầu (Huyền thoại); Phượng Hoàng Witty, Kỳ Lân (Rất hiếm); Con Ong Cháu Cha (Hiếm); Gấu Trúc (Thường).
  - Công năng nhẹ theo hạng, vẫn dưới trần: tốc độ ≤7%, tiền ≤1,5%, may mắn ≤1,5%.
  - Giá bán lại cho shop: trang phục 50% giá gốc, thú 70% giá gốc (như refund cũ), tránh nhặt rồi bán lấy lãi.
  - Dùng id `lo*`/`lp*` nên **không cần chạy lại SQL** (`rt_lim_buy` kiểm theo mẫu id này).
- **Người đã mua trước**: khi vào game, đồ đang sở hữu tự chuyển vào Túi Thần Kỳ (lịch sử ghi "Chuyển từ shop sang Túi"). Đang mặc/nuôi thì giữ nguyên. Từ đó bán được ở Thương Xá.
- **Sửa cách tính giới hạn/ngày**: trước đó 12 ô còn bị lọc thêm 80% nên thực tế ~9,6 món; nay chọn đúng X ô trong số ô đủ điều kiện, mỗi ngày đúng X món (X mặc định 12).
- **Admin → LIMITED**:
  - Nút **TẮT/BẬT RƠI TỰ NHIÊN** (`config/lim/dropOff`). Nút thả của admin vẫn dùng khi đang tắt.
  - **Báo cáo hôm nay**: rơi tự nhiên đã rơi / tối đa, trạng thái, số admin thả, lượt đã nhặt, giờ rơi tiếp theo, lịch rơi cả ngày (ngày VN).
  - Danh mục có thêm 13 món mới.

## 09.11.2026-c — Admin: popup chi tiết người chơi
- Bấm vào một người chơi trong tab NGƯỜI CHƠI sẽ mở **popup** (đóng bằng nút ĐÓNG, phím Esc hoặc bấm ra ngoài). Popup tự cập nhật theo dữ liệu mới.
- Đầu popup: **hình nhân vật hiện tại** (đúng ngoại hình, tóc, trang phục đang mặc), các thú đang nuôi, username, trạng thái, năng lượng.
- 6 tab:
  1. **Tổng quan**: tiền mặt, tiền gửi ngân hàng, **tổng tài sản theo giá cơ bản** (villa, bungalow, phòng, chỗ lâu đài, vật trang trí, trang phục, thú, Túi Limited, liên minh) và **thẻ chỉ số cá nhân**: dấu **+ xanh lá** là chỉ số từ liên minh, dấu **+ tím** là chỉ số từ trang phục và thú Limited đang trang bị (tốc độ, minigame, may mắn, hồi năng lượng, khổng lồ, phát sáng đêm, bơi).
  2. **Túi & tủ đồ**: icon vật phẩm trong Túi Thần Kỳ (viền theo hạng, kèm số lượng), trang phục thường đang sở hữu, thú đang nuôi.
  3. **Item đặc biệt**: bộ sưu tập đủ 33 món Limited (món chưa có thì mờ), số giữ/số đã nhận, lịch sử item có icon.
  4. **Tài sản**: giường và bất động sản (kèm người ở cùng), chỗ lâu đài, vật trang trí đã đặt (icon), liên minh đang tham gia và thành viên, số lượt mua theo bộ đếm.
  5. **Lịch sử tiền**: tiền vào/ra, lọc và tìm theo lý do (cần SQL `supabase-update-admin-log.sql` như tab Lịch sử tiền cũ).
  6. **Quản trị**: tặng tiền, tặng vật phẩm Limited, tài khoản, đổi mật khẩu.
- Hình ảnh được vẽ bằng trang phụ **`avatar.html`**, sinh tự động từ `index.html` bằng `python3 tools/make-avatar.py`. Trang này không nạp Supabase, không đăng nhập, nên không đụng phiên admin. **Sau mỗi lần sửa `index.html` phải chạy lại lệnh này** để hình và bảng giá khớp game.
- Fix nhỏ: món đã chuyển sang Limited giữ lại id cũ (`oid`) để admin nhận ra đồ cũ trong tủ.

## 09.11.2026-e — Pha chế khó hơn, cá biển lạ, trần ngân hàng
- **Pha chế**: khó hơn và tiền giảm 30%.
  - Đơn dài hơn 1 nguyên liệu mỗi giai đoạn (5/6/7, cấp 3 thêm 1), khách kiên nhẫn ít hơn (3,3–6,2s xuống 2,5–4,9s cộng 0,38s mỗi nguyên liệu).
  - Cho nhầm nguyên liệu: mất tiền như cũ, đổ ly làm lại từ đầu và **trừ thêm 0,9 giây kiên nhẫn** của khách.
  - Tiền mỗi ly: 17.500₫ xuống 12.250₫ mỗi nguyên liệu (−30%), thưởng nhanh tối đa 31.500₫ xuống 22.000₫. Tiền phạt giữ nguyên.
- **Câu cá biển, thuyền cấp 2 và 3**: thêm nhóm **cá biển lạ** giá cao, cực hiếm (không có ở thuyền cấp 1): Cá Lồng Đèn Vực Sâu, Cá Rồng Biển Bạch Kim, Cá Mặt Trăng Phát Quang, Bạch Tuộc Ngọc Trai, Cá Kỳ Lân Sừng Xoắn, Rùa Cổ Thần Rong Vàng (3tr đến khoảng 9tr mỗi con). Tỉ lệ khoảng 0,25% mỗi con ở thuyền cấp 2 và 0,45% ở cấp 3, tăng khi câu ở bãi cá động. Có thông báo riêng khi câu được.
- **Techcombank**: tổng số dư gửi tối đa **100 triệu** (cộng mọi sổ đang gửi). Lãi 6% nay cần **15 ngày game** (trước là 10 ngày). Sổ đã gửi trước đó giữ nguyên kỳ hạn và lãi cũ. Nút "TẤT CẢ" đổi thành "TỐI ĐA" (theo hạn mức còn lại).

## 09.11.2026-f — Lịch sử tiền ghi rõ lý do thưởng ván game
- Trước đây dòng "+X ₫" của một ván game hiện lý do là "Thuế liên minh −Y ₫" (vì toast thuế hiện sau cùng). Nay lý do ghi "Thưởng ván <tên game> cấp N (đã trừ thuế liên minh Y)". Số tiền X là tiền thực nhận sau thuế.

## 09.11.2026-g — Cân bằng kinh tế lần 2
- **Techcombank**: tổng số dư các sổ tối đa **120 triệu**. Kỳ hạn dài nhất là 15 ngày game, lãi **5%** (trước là 6%, trần 100tr). Các mức 1 ngày 1%, 3 ngày 2%, 5 ngày 3% giữ nguyên. Sổ đã gửi giữ nguyên lãi và kỳ hạn cũ.
- **Giá ×1,5**:
  - Villa: 25tr xuống 37,5tr mỗi giường.
  - Lâu đài: 20/40/60/80/100tr xuống 30/60/90/120/150tr mỗi người.
  - Đất liên minh: Thường 45tr xuống 67,5tr, Vàng 90tr xuống 135tr.
  - Hạt giống: 8tr xuống 12tr (Dừa Vàng), 5tr xuống 7,5tr (Anh Đào, Thông Gió, Sồi Chiến, Bồ Đề), 20tr xuống 30tr (Thế Giới Thụ).
  - Giá nâng điểm cây liên minh: gốc 490.000₫ xuống 735.000₫ (vẫn nhân 1,11 mỗi điểm, kênh ưa ×0,8, kênh kỵ ×1,3).
- Đã cập nhật chữ hướng dẫn trong game và giá mặc định trong tab Cửa hàng của admin.
- **Lưu ý**: nếu admin từng bấm LƯU GIÁ trong tab Cửa hàng, giá lưu trên server sẽ ghi đè giá mặc định trong code. Khi đó cần bấm MẶC ĐỊNH rồi LƯU GIÁ lại.
- Đồ người chơi đã mua không bị ảnh hưởng.

## 09.11.2026-h — Luật lâu đài mới + giảm giá Limited
- **Bán chỗ lâu đài**: bấm "MUA CHỖ CỦA <tên>" ở tháp, chọn giá, gửi đề nghị (giống mua giường villa, 30 giây). Người bán đồng ý thì máy chủ chuyển chỗ, người bán nhận tiền, người mua nhận chỗ (giá đã trả được ghi lại để tính hoàn tiền).
- **Trả chỗ**: bấm 2 lần "TRẢ CHỖ". Tháp đã hoạt động thì hoàn **70%** giá đã trả (mất 30%), chưa đủ người thì hoàn đủ. Có người trả chỗ thì liên minh tạm dừng, chờ đủ 3 người.
- Bỏ luật bỏ phiếu thoát và mất toàn bộ tiền.
- **Giảm giá Limited**: Thiên Sứ Cầu Vồng 30tr, Tiền Tài Kéo Dài Lê Thê 42tr, Hiệp Sĩ Cưỡi Rồng 12tr, Hoàng Bào Long Phụng 15tr, Công Chúa Thiên Nga 8tr, Lọ Lem Xe Bí Ngô 5tr, Cánh Xe Ngựa Hoàng Gia 4tr (cập nhật cả giá cơ bản trong admin).
- **SQL cần chạy**: `sql-cu/supabase-update-castle-trade.sql` (cần đã chạy `supabase-update-castle.sql`).
- Lưu ý: nếu admin từng lưu giá riêng cho các món này trong tab Cửa hàng thì giá lưu trên server sẽ ghi đè, cần bấm MẶC ĐỊNH rồi LƯU GIÁ.

## Sửa lỗi mất liên minh khi sang máy khác (SQL)
- Nguyên nhân: `rt_move_player` (dùng cho Mã đồng bộ và Đăng nhập tài khoản) chuyển nhân vật, giường, đấu, lâu đài nhưng không chuyển **liên minh** (`lm/*`). Người chơi sang máy mới thành uid mới, trong liên minh vẫn còn uid cũ làm "thành viên ma".
- Sửa: chạy `sql-cu/supabase-update-move-lm.sql` (hàm đã thêm `lm/%`). Từ đó các lần chuyển máy sau giữ nguyên liên minh. Các uid ma đã sinh ra từ trước cần sửa tay (xem `sql-cu/check-user-lm.sql` để dò).

## 09.11.2026-i — Chặn mở 2 tab cùng lúc
- Các tab cùng trình duyệt dùng chung phiên đăng nhập (cùng uid), nên mở 2 tab là 2 màn hình chơi cùng 1 nhân vật. Tab cũ vẫn lưu đè dữ liệu, tab mới đăng nhập nhân vật khác sẽ chuyển dữ liệu về uid đó, gây lẫn tiền, liên minh, v.v.
- Giờ chỉ 1 tab được chơi: mở tab thứ hai sẽ thấy màn chặn, có nút DÙNG TAB NÀY (tab kia tự dừng, không còn ghi dữ liệu). Khoá tự hết hạn sau 75 giây nếu tab đóng đột ngột.
- Không cần chạy SQL mới.

## 09.11.2026-j — Xe ngựa lâu đài nhanh hơn
- Tốc độ di chuyển khi đi xe ngựa tăng thêm 5 điểm %: tháp 1 đến 5 từ 3 / 5 / 7 / 8,5 / 10% lên **8 / 10 / 12 / 13,5 / 15%**. Không cần chạy SQL.

## 09.11.2026-k — Bộ đua F1 "Tay Đua Công Thức Một"
- Cửa hàng thời trang, mục Đồ thể thao, giá **100 triệu**. Áo đua đỏ viền trắng, huy hiệu tự vẽ (không dùng logo thật), **nón bảo hiểm vàng gold** kính đen.
- Khi đi có **vệt tốc độ** phía sau (dài và sáng hơn khi đang tăng tốc).
- **Tăng tốc x3 trong 2 giây**, sau đó hồi 5 giây. Bấm nút TĂNG TỐC (góc phải dưới) hoặc phím **B** (hoặc Shift). Chỉ hiện khi đang mặc bộ này.
- Không cần chạy SQL.
- Ghi chú: các bản -i và -j trước đó bị lỗi không tăng số phiên bản trong game; từ bản này số phiên bản hiển thị đúng 09.11.2026-k.

## Kế hoạch (chưa thực hiện): bản tiếng Anh `/en/`
- Dịch lúc build, không dịch runtime: `tools/make-en.py` quét `index.html`, xuất `en.json` (khoá = chuỗi Việt), thay chuỗi và sinh `en/index.html`. Chuỗi chưa dịch giữ tiếng Việt và được báo cáo.
- Cùng domain nên dùng chung đăng nhập và nhân vật; không mở hai trang cùng lúc (chốt một tab).
- Cần xử lý: chuỗi nối bằng `+` hoặc có `${}`, đơn vị tiền (₫, tr/triệu), nội dung do người chơi/admin tạo không dịch. Admin giữ tiếng Việt.
- Bước đầu đề xuất: chạy script quét để đếm số chuỗi cần dịch rồi ước lượng khối lượng.

## 09.11.2026-l — Quái vật tự động mỗi 20 phút
- Mỗi chu kỳ (mặc định **20 phút**, theo giờ máy chủ) game tự thả 1 quái: loại ngẫu nhiên, **thưởng ngẫu nhiên 3 đến 10 triệu**, **máu 200 đòn**, tồn tại 4 phút. Mọi máy tự tính cùng một con từ số thứ tự chu kỳ nên không cần máy chủ hay SQL.
- Admin, tab Sự kiện, mục "QUÁI VẬT TỰ ĐỘNG": bật/tắt, chu kỳ, thưởng thấp nhất và cao nhất, máu, thời gian tồn tại. Lưu ở `config/mon`, áp dụng từ chu kỳ kế tiếp. Hiện giờ quái kế tiếp.
- Quái thả tay từ admin vẫn có ưu tiên khi đang hoạt động.
- Không cần chạy SQL.

## 10.11.2026-m — Popup, vệ sinh, bảo vệ, bản đồ, bảng tên, ngân hàng, lâu đài
- **Popup mã chat** (MẸO HAY) thưa hơn: mỗi 15 đến 25 phút (trước đây 2,5 đến 4 phút).
- **Popup gợi ý minigame mới**: cùng khung popup, ưu tiên khi còn game chưa chơi (7 khu game), không dồn dập (cùng nhịp 15 đến 25 phút, mỗi game tối đa 2 lần, bấm ĐÓNG tính đã xem). Bấm CHỈ ĐƯỜNG thì hiện mũi tên xanh dẫn tới quầy. Không hiện khi đang làm hướng dẫn người mới, đang mở bảng khác hoặc đang chơi.
- **Vệ sinh**: thời gian chạy tới WC (đếm ngược trước khi tai nạn) 30 giây tăng lên 60 giây (có Trà thì 90 giây).
- **Bảo vệ**: ai bị tai nạn vệ sinh sẽ bị bảo vệ áo đen đuổi theo (tốc độ hơi chậm hơn người chạy thẳng). Bị bắt thì phạt **500.000₫** (một lần mỗi tai nạn). Chạy kịp vào phòng tắm thì thoát. Chỉ máy của người đó thấy bảo vệ.
- **Vé số**: giảm từ 3 người bán xuống 1.
- **Minigame Lâu Đài** (Tình Báo, Hắc Ám, Đua Chổi): tiền thưởng ×1,5 (hệ số CZMUL), giảm độ khó (tốc độ, tỷ lệ vật xấu, tăng mạng), lần đầu chơi mỗi game có màn hướng dẫn 3 dòng, chờ người chơi chạm hoặc bấm E mới bắt đầu.
- **Quầy thông tin**: mở ra mặc định ở tab TRÒ CHƠI: bản đồ mini có vòng sáng các khu game, danh sách kèm nút CHỈ ĐƯỜNG. **Bản đồ tổng** cũng có vòng sáng nhấp nháy ở các khu game.
- **Bảng tên Bungalow và Villa**: đặt giữa mái nhà, chữ to hơn, dễ đọc (hiện tên tuỳ chỉnh nếu chủ nhà đã mua bảng tên, không thì hiện số B01, V1).
- **Ngân hàng**: trần tổng số dư gửi 300 triệu.
- Admin: danh sách mua hàng ở thẻ người chơi ẩn các khoá đếm nội bộ (play_, mgp_, czg_).
- Không cần chạy SQL.

## 10.11.2026-n — Popup gợi ý minigame chỉnh lại
- Gợi ý minigame mới cách nhau **5 phút**; chỉ giới thiệu game **chưa từng chơi** và người chơi **chưa bấm ĐÓNG 2 lần** cho game đó (không bấm gì, popup tự tắt sau 14 giây, không tính). Chơi game đó rồi thì không gợi ý nữa.
- Mẹo mã chat vẫn 15 đến 25 phút một lần, tách riêng; không hiện chồng với gợi ý minigame.

## 10.11.2026-o — VINH PHÁT Automobile (xe điện trong resort)
- **Cửa hàng** VINH PHÁT Automobile (xám đỏ futuristic, biển neon) ở phía đông, gần Thương Xá Tắc, có trên BẢN ĐỒ. Đứng gần bấm E mở: CỬA HÀNG, GARAGE & Ổ SẠC, BẰNG LÁI.
- **10 mẫu xe, mua đứt, sở hữu vĩnh viễn**: V1 (2 đến 5 triệu: Củ Chuối, Thùng Carton, Vịt Vàng, Bồn Tắm), V2 (10 đến 20 triệu: Pod Tương Lai, Chuột Chũi có súng, Tên Lửa R2 có súng), V3 (50 đến 100 triệu: Bò Tót Hyper, Tia Chớp GT, F1 RS-1, đều có súng, hiệu ứng đèn, vệt neon, lửa phun).
- **Tốc độ**: ×1,5 (xe rẻ nhất) đến ×3 (F1) so với đi bộ; F1 bằng đúng tốc độ mã VMLTIEN (×3). Khi lái xe, hệ số xe thay thế tăng tốc F1/mã tốc độ (không nhân chồng). Hết pin chỉ còn ×0,6.
- **Pin**: mỗi xe có dung lượng riêng (120 đến 360 giây chạy). Chỉ tiêu hao khi di chuyển. Hết pin phải dắt về cửa hàng.
- **Sạc**: 5 ổ sạc dùng chung toàn server, sạc đầy từ 0 trong 2 phút, phí theo tỉ lệ pin cần sạc và theo cấp xe (V1 3%, V2 4%, V3 5% giá xe cho một lần sạc đầy). Hết ổ phải CẤT xe vào kho. Xe sạc đầy mà chủ không lấy sau 3 phút thì ổ nhường cho người khác, xe tự về kho với pin đầy.
- **Bằng lái 3 cấp**, thi bằng minigame "Thực Tập Lái" (3 làn, tránh nón, V2 thêm người đi bộ tính 2 lỗi, V3 4 làn và vệt dầu trơn). Phí thi 0,5 triệu, 2 triệu, 5 triệu, rớt mất phí thi lại phải đóng lại. Bằng cấp nào lái xe cấp đó trở xuống.
- **An toàn giao thông**: lần lái đầu hiện cảnh báo. Tông trúng người chơi khác: phạt 5 đến 20 triệu (theo cấp xe), tiền chuyển cho người bị tông. Không đủ tiền thì có 2 phút để kiếm, quá hạn xe bị thu hồi (mất xe). Có tiền lại là tự đóng.
- **Súng**: xe có súng đánh quái mạnh hơn (sát thương ×2 đến ×5) và từ xa (tầm 200 đến 380, chuẩn đi bộ là 54).
- Vẫn dọn phân, bắt gián, đưa ông cụ như bình thường. Người chơi khác thấy xe của bạn (gói vị trí có trường `vh`).
- **Chạy SQL**: `sql-cu/supabase-update-auto.sql` (đã gộp vào `supabase-setup.sql`) để bật 5 ổ sạc dùng chung. Chưa chạy thì mua, lái, thi bằng vẫn dùng được, chỉ phần ĐỖ SẠC báo lỗi.
- Giá, pin, phí sạc nằm trong hằng số `VEHS` trong code (chưa chỉnh được ở admin).

## 10.11.2026-p — Thuê xe + vẽ lại xe V2/V3
- **Thuê xe**: mỗi xe có thêm nút "THUÊ 1 NGÀY" bằng **10% giá mua** (V1 0,2 đến 0,5 triệu, V2 1 đến 2 triệu, V3 5 đến 10 triệu). 1 ngày game = `CFG.DAY` = 3600 giây (1 giờ thật). Thuê **vẫn cần bằng lái** cùng cấp, vẫn tốn pin và phí sạc như xe mua. Hết hạn xe tự trả (kể cả đang lái hay đang sạc: ổ sạc được giải phóng). Đang thuê vẫn bấm MUA ĐỨT được (giữ nguyên mức pin). Thời gian thuê còn lại hiện ở cửa hàng và garage.
- **Vẽ lại V2 và V3** chi tiết hơn: vỏ có đổ bóng, mâm xe quay, kính, đèn pha và đèn LED, khe gió, cánh gió, ống xả; Pod bong bóng kính, Chuột Chũi có tháp súng và mũi khoan xoay, Tên Lửa có vây đuôi và lửa phản lực, Bò Tót và Tia Chớp là siêu xe thấp có cánh gió, F1 mở bánh có halo, cánh trước và sau. Có đủ góc nhìn ngang, trước, sau.
- Không cần chạy SQL mới.

## 10.11.2026-q — Thiết kế lại cửa hàng VINH PHÁT Automobile
- Kiến trúc futuristic nhiều tầng mái vát (không vuông vức), vỏ bạc vân đá, kính đen, **viền neon tím hồng** quanh mái, tầng giữa và gara, gara trưng 2 siêu xe, nền sàn phát sáng tím.
- **Hộp đèn "VINH PHÁT"** trên nóc: xoay, nhún lên xuống (popup), đèn viền chớp.
- **Biểu tượng vô lăng oval** neon trên mặt tiền, có đốm sáng chạy quanh vòng.
- **2 PG nữ** đứng trước cửa hàng (váy hồng bạc, váy đen hồng), đung đưa và vẫy tay.
- Bục xoay F1 bên phải. Không cần chạy SQL mới.

## 10.11.2026-r — Hướng dẫn lấy xe sau khi mua
- Mua hoặc thuê xe xong tự chuyển sang tab tiếp theo: chưa có bằng thì sang BẰNG LÁI, có bằng rồi thì sang GARAGE.
- Tab GARAGE có khung "CÁCH LÁI XE" 4 bước; thêm nút CHỈ ĐƯỜNG VỀ CỬA HÀNG (mũi tên xanh) khi đang đứng xa.
- Không cần chạy SQL.

## 10.11.2026-s — Chặn F5 né tiểu/ị, xe tông có mức chấn thương
- **Fix cheat F5**: trạng thái "mắc tiểu/đau bụng" (đồng hồ đếm), "bốc mùi" (chưa tắm) và việc bảo vệ đã phạt hay chưa nay **lưu lên server** (`state.nd`, `state.ac`). F5 hoặc thoát vào lại vẫn còn nguyên: đang mắc thì đồng hồ trừ cả thời gian offline, hết giờ khi offline thì tính là đã đi bậy; đang bốc mùi thì bảo vệ lại xuất hiện (không phạt lần 2 nếu đã phạt) và phải vào phòng tắm mới hết. Lưu ngay lúc phát sinh, lúc tắm xong và khi đóng tab.
- **Xe tông có 4 mức chấn động**: Va chạm nhẹ (nằm 5s, đền 5 triệu), Chấn thương (7s, 10 triệu), Gãy xương (8,5s, 15 triệu), Chấn động não nguy kịch (10s, 20 triệu). Xe V1 hay gây mức 1 đến 2, V2 mức 2 đến 3, V3 mức 3 đến 4.
- Người bị tông bất động đúng thời gian đó (ngã nằm ngang, sao quay trên đầu, nhãn mức thương tật cho mọi người thấy), không bị tông tiếp. Cả hai bên đều có banner lớn nháy đỏ báo mức chấn động; tiền đền chuyển cho nạn nhân như cũ (không đủ tiền thì có 2 phút, quá hạn xe bị thu hồi).
- Không cần chạy SQL.

## 10.11.2026-t — Giảm độ khó thi bằng lái V2 và V3
- Va chạm tính theo **hộp va chạm thật** (nón, người, vệt dầu so với thân xe) thay cho vùng rộng cũ, hết cảnh chưa chạm mà bị tính lỗi.
- Người đi bộ tính **1 lỗi** (trước là 2). Số lỗi cho phép: V1 3, V2 3 (trước 2), V3 2 (trước 1).
- Xe chạy chậm hơn một chút (V2 ×0,8, V3 ×0,9 so với trước ×0,85 và ×1,0), vật cản thưa hơn, ít khi hai vật cản cùng xuất hiện, vệt dầu ít và trượt ngắn hơn.
- Không cần chạy SQL.

## 10.11.2026-u — Thi bằng lái V2 khó hơn 50%, V3 khó hơn 30%
- **V2** (khó hơn khoảng 50%): xe nhanh hơn (×0,95), vật cản dày hơn (khoảng cách giữa các vật cản giảm từ 0,96s xuống 0,62s), thêm **xe máy và người chạy lạng lách** (đổi làn liên tục theo đường lượn sóng), vật cản đôi 25%. Giữ 3 lỗi cho phép.
- **V3** (khó hơn khoảng 30%): **đường cong** uốn lượn, xe **tăng tốc dần** từ ×0,95 lên ×1,2 trong 30 giây, thêm **rào chắn chỉ chừa một khe hở** (phải tìm khe chui qua), vệt dầu, xe lạng lách, người đi bộ. 4 làn, cho phép 2 lỗi.
- Không cần chạy SQL.

## 10.11.2026-v — Admin huỷ/hạ bằng lái
- Trong bảng chi tiết người chơi (admin), thêm mục **BẰNG LÁI XE**: hiện bằng hiện tại (V1/V2/V3 hay chưa có), chọn **Huỷ toàn bộ**, **Hạ xuống V1** hoặc **Hạ xuống V2**, bấm 2 lần để xác nhận. Lệnh gửi qua `gifts/{uid}/R…` (`rl` = mức mới, `from:'admin'`), người chơi nhận ngay khi online hoặc lần vào game kế tiếp, có thông báo; đang lái xe cấp cao hơn thì bị dừng xe. Xe đã mua giữ nguyên, muốn lái lại phải thi lại bằng ở VINH PHÁT (mất phí thi).
- Không cần chạy SQL.

## 10.11.2026-w — Nội thất phòng, bàn thờ + bùa chống ma, gói bán nhà, đồ ngoài nhà mới
- **Nội thất phòng** (villa, bungalow, phòng khách sạn): trong khung TRANG TRÍ có thêm tab **NỘI THẤT PHÒNG** với 8 hạng mục: giấy dán tường ×8, vật treo tường ×12 (3 vị trí: tường trái, tường phải, giữa trên cửa sổ), đèn ngủ ×10 (mỗi loại một màu sáng và hiệu ứng riêng: nhấp nháy sấm chớp, đổi màu cầu vồng, nhịp neon...), TV LED ×5 (5 cảnh động: hoàng hôn, vũ trụ, mưa rừng, bể cá, pháo hoa thành phố), **màu nệm ×8** và **loại gối ×8** (riêng từng giường), **bàn thờ ×3**, **bùa ×3**.
- **Bàn thờ + bùa chống ma**: ma hù trong phòng giảm theo bảng: bàn thờ gỗ 35%, sơn son 55%, thếp vàng 75%; bùa giấy 50%, gỗ đào 80%, Bát Quái ngọc 100%. Bàn thờ và bùa **cộng dồn** (có cả hai gần như hết ma).
- **Giá nội thất**: bộ full rẻ nhất (2 giường, 12 món) đúng **20 triệu**, bộ full đắt nhất đúng **200 triệu**. Mua món mới cùng hạng mục là thay món cũ (không hoàn tiền); vật treo không trùng món.
- **Gói bán**: giá trị toàn bộ đồ trang trí (ngoài + trong nhà) được **cộng vào giá rao bán nhà/giường** (giá gợi ý = (giá nhà + trang trí) × hệ số). Bán 1 giường: đồ chung tính theo nửa, nệm và gối tính theo giường bán. Chợ nhà hiện "nhà X + N món trang trí Y" và danh sách món kèm theo. Tab TÀI SẢN hiện tổng giá trị trang trí từng căn.
- **Đồ ngoài nhà**: thêm 14 món mới (lâu đài cát, võng dừa, BBQ, dù ghế, tượng Tiki, giá ván lướt, bồn sục ★, diều rồng, dây cờ, chong chóng, dây đèn sao, chuông gió vỏ sò, giàn hoa giấy, rèm hạt ngọc). **Đặt lại giá toàn bộ** để full 4 chỗ (2 sân + mái + cửa): rẻ nhất **10 triệu**; đắt nhất **200 triệu** ở villa (đồ ★ villa ×2) và 100 triệu ở bungalow. Phòng khách sạn (ban công + cửa sổ, chỉ đồ thường) 4,5 đến 12 triệu.
- **Layout ngoài nhà**: đồ sân của villa dời sát hiên nhà hơn (từ đường đi y=236 lên y=216, vào gần 8px mỗi bên), bungalow vào gần thêm 2 đến 4px.
- Villa: thêm 2 mảng tường hai bên cửa sổ biển để treo đồ và dán giấy (khung nhìn biển hẹp lại còn 200px như bungalow).
- Admin: bảng giá "Trang trí nhà" liệt kê thêm 57 món nội thất và 14 món ngoài nhà (dùng chung khoá giá `deco.<id>`), lượt mua tính vào bộ đếm `deco.<id>`.
- **Cần chạy SQL**: `sql-cu/supabase-update-interior.sql` (đã gộp vào `supabase-setup.sql`) để server cho lưu nội thất. Chưa chạy thì mua nội thất báo "Máy chủ chưa bật trang trí", đồ ngoài nhà vẫn mua bình thường.

## 10.11.2026-x — Chợ BĐS
- Menu có thêm mục **CHỢ BĐS** mở thẳng danh sách mọi nhà/giường đang rao bán (kèm số tin).
- Khung mua giường ở các quầy **Villa, Bungalow, Khách sạn** có thêm nút **CHỢ BĐS** (và nút TÀI SẢN CỦA TÔI).
- Không cần chạy SQL.

## 10.11.2026-y — Lưới toạ độ debug
- Thêm `#grid` vào cuối link (vd `.../index.html#grid`) để bật lưới: ô 160px, cột A-P, hàng 1-13, chia 3x3 kiểu bàn phím số (ô con 7 8 9 / 4 5 6 / 1 2 3). Rê chuột hiện ô + toạ độ pixel, góc phải hiện vị trí nhân vật. Người chơi thường không thấy.
- Không cần chạy SQL.

## 10.11.2026-z — Đi lại trong phòng + trang trí nội thất ngay trong phòng
- Trong phòng (villa, bungalow, khách sạn) nhân vật **đi lại tự do**: phím mũi tên / WASD, hoặc **chạm / bấm vào chỗ muốn tới**. Không đi xuyên giường, bàn TV, tủ đèn ngủ, hồ cá villa. Ngủ (E) vẫn dùng được mọi chỗ.
- Thanh dưới phòng có nút **TRANG TRÍ NỘI THẤT** mở thẳng tab nội thất của phòng đang đứng (cần có giường ở đó).
- Không cần chạy SQL.

## 10.11.2026-z2 — Thông báo tính năng trang trí phòng ngủ
- Thêm popup thông báo "PHÒNG NGỦ ĐÃ CÓ TRANG TRÍ TUYỆT ĐẸP" dùng hệ thống thông báo sẵn có (`ANN`): chỉ hiện khi đang ở ngoài map, không có cửa sổ nào mở, sau 15 giây chơi; đã xem là ghi `P.an` (lưu lên server) nên **không hiện lại**. Nút ĐI TỚI ĐÓ dẫn về cửa nhà của bạn (nếu chưa có nhà thì không làm gì).
- Nút ĐI TỚI ĐÓ bọc try/catch để lỗi không ảnh hưởng game.
- Không cần chạy SQL.

## 10.11.2026-z3 — Giảm 50% giá làm tóc
- Giá mặc định mọi kiểu tóc và mọi phụ kiện tóc giảm **50%** (ví dụ Pompadour Sóng Thần 1,2tr → 600k). Nhuộm màu tính +30% giá kiểu nên cũng giảm theo. Bảng giá admin hiển thị mặc định mới.
- Lưu ý: giá nào admin đã tự chỉnh riêng trong bảng giá thì vẫn giữ giá admin đặt, không bị giảm thêm.
- Không cần chạy SQL.

## 10.11.2026-z4 — Dãy bungalow mới + dãy villa biển VIP
- Bungalow: thêm hàng thứ 3 bên phải (B21–B25); đồng thời mở bán hàng B16–B20 vốn đã vẽ sẵn nhưng chưa có chỗ → tổng 25 bungalow.
- Villa biển VIP V11–V20: mọc ra phía nam cầu tàu, có cầu dẫn riêng, lối đi trước nhà, hồ bơi vô cực, mái lá 2 tầng. Giá = villa thường × 1.5 (hàm `uprice(type,i)`), hoàn 50% / giá bán / chợ BĐS đều theo giá từng căn.
- Thuyền chỉ đi được trong các khe giữa các villa VIP (`inVipBox`).
- Không cần chạy SQL.

## 10.11.2026-z5 — Trung tâm ĐUA RÙA
- Toà nhà "TRUNG TÂM ĐUA RÙA" ở bờ đông (cạnh VINH PHÁT Automobile), đứng trước cửa bấm E.
- Vòng đua chung cho mọi người chơi, 150 giây: 40 s mở cược → đua 2 vòng hồ tròn (mỗi vòng ~45 s, tổng ~90–97 s) → nghỉ, rồi vòng mới.
- 10 rùa, mỗi rùa một tỉ lệ (có lợi thế nhà ~10%). Cược **1 con** (thắng nếu về nhất) hoặc **2 trên 10 con** (thắng nếu cả hai về nhất–nhì).
- Giới hạn do **máy chủ** kiểm: mỗi lượt cược 100.000₫ – 20.000.000₫; tối đa 5 lượt / 24 giờ / người; hai lượt cách nhau ≥ 3 phút.
- Kết quả do máy chủ bốc ngẫu nhiên ngay khi hết giờ cược; thưởng chốt qua `rt_turtle_settle` (mỗi cược chỉ trả 1 lần, tự chốt cả khi người chơi thoát game rồi quay lại).
- Admin: tab **ĐUA RÙA** — lịch sử mọi lượt cược (thời gian, người chơi, vòng, rùa chọn, tiền cược, tỉ lệ, top 3, tiền thắng, lời/lỗ nhà cái), lọc theo tên / thắng / thua / chưa chốt / cược lớn.
- **Cần chạy SQL**: `sql-cu/supabase-update-turtle.sql` (đã gộp vào `supabase-setup.sql`).

## 10.11.2026-z6 — Sửa Thách Đấu bị kẹt sau khi trừ tiền
- Khi cả hai bên đã trả cược mà một máy chưa vào được trận (đang trong phòng, đang ăn/bận, đang ở tiệm tóc, còn mở cửa sổ…), game giờ tự thoát các trạng thái đó sau 1,5 s rồi vào trận, thay vì chờ 45 s rồi xử thua.
- Nếu khởi động trận bị lỗi, tự thử lại và ghi lỗi vào errlog (k='duel') để admin xem ở tab LỖI GAME.

## 10.11.2026-z7 — Admin chỉnh tỉ lệ thắng / tỉ lệ thưởng Đua Rùa
- Admin → tab ĐUA RÙA → CÀI ĐẶT TỈ LỆ: trọng số thắng của 10 rùa (tự quy ra %), hệ số trả thưởng (% tiền cược trả lại người chơi, mặc định 90), thưởng tối đa cược đơn / đôi. Có xem trước % thắng và ×thưởng.
- Lưu ở `config/turtle`; máy chủ dùng đúng cấu hình này để bốc kết quả và tính tỉ lệ khi đặt cược. Chỉ áp dụng cho cược đặt sau khi lưu.
- **Cần chạy lại** `sql-cu/supabase-update-turtle.sql` (an toàn chạy lại nhiều lần, đã gộp vào `supabase-setup.sql`).

## 10.11.2026-z8 — Dãy villa VIP chuyển ra ngoài biển (phía bắc)
- Thế giới mở rộng thêm 240px phía bắc (`OY`; toạ độ y âm là biển ngoài). Bản vẽ nền, camera, lưới tìm đường đều đã bù offset.
- Cầu tàu thứ 2 (`PIER2`, y 26–70) nằm ngoài dãy villa cũ, nối với cầu tàu chính bằng cầu giữa (JETTY kéo dài lên bắc). Villa VIP V11–V20 xây phía ngoài cầu này.
- Vùng biển phía nam cầu tàu chính trả lại nguyên vẹn cho thuyền / bơi.

## 10.11.2026-z9 — Sửa lệch nền biển/bãi cát sau khi mở rộng phía bắc
- Lớp địa hình (biển, cát, cỏ) bị đặt lệch 240px so với các vật thể; đã dán đúng vị trí.

## 10.11.2026-z11 — Đua Rùa 2.0, quầy theo dõi, gợi ý phím E
- Cảnh đua thiết kế lại kiểu truyền hình: camera bám đoàn rùa, rùa lớn có cờ + số, bãi biển/đảo cuộn nhiều lớp, cổng xuất phát / vạch vòng 2 / cổng về đích, đếm ngược 5-4-3-2-1, màn vô địch + pháo giấy, thanh tiến độ 10 rùa.
- Vòng đua: mỗi vòng hồ 30 s (cả cuộc ~65 s), chu kỳ 120 s (40 s cược + đua + nghỉ). **Cần chạy lại** `sql-cu/supabase-update-turtle.sql`.
- Âm thanh: bíp đếm ngược, nhạc dồn dập tăng tốc ở vòng 2 và nước rút, tiếng khán giả cổ vũ, fanfare về đích, nhạc thắng/thua; nhạc nền tự hạ nhỏ khi đang đua.
- Quầy theo dõi (cạnh toà nhà): màn hình LIVE ngoài trời + tên người đang cược; bấm E để xem bảng "đang tham gia" (RPC `rt_turtle_board`). Thoát ra mở lại giữa cuộc đua vẫn thấy đúng vòng đang chạy.
- Gợi ý phím E: khung lớn hơn, phím nhấp nháy nảy, chữ 2 dòng; trên điện thoại hiện phím A và chạm vào khung để thao tác.

## 10.11.2026-z12 — Sửa lỗi game câu cá
- **Nguyên nhân chính**: ở màn câu cá cấp 3, cá "Rồng Biển" (`dragon`) tìm sprite `fdragon` nhưng sprite đặt tên `fdrag` → vẽ lỗi, game bị đơ/ngắt giữa chừng. Đã thêm alias + chặn khi thiếu sprite.
- Câu trên thuyền: cửa sổ "cá cắn" 1,3 s → 2,2 s (mạng/điện thoại trễ hay bị "cá thoát"); `boatAct` bọc try/catch tự hủy lần câu lỗi; `rollFish` chống tier sai; lỗi `boatTick` giờ được ghi vào admin → LỖI GAME (k=`boat.tick`, `boat.act`, `fish.sprite`).
- Đàn cá trang trí không còn quay đầu ở x=1700 (map đã rộng 2560).

## 10.11.2026-z13 — Team Building nhẹ hơn
- Số thành viên tối thiểu 5 → **3** (tối đa vẫn 8). Mục tiêu điểm vẫn tính theo số người nên không đổi độ khó mỗi người.
- Thưởng giảm 20%: Level 1–5 = 1,8 / 2,4 / 3,24 / 4,32 / 5,76 triệu mỗi người. Biển booth và hướng dẫn đã cập nhật chữ. Không cần chạy SQL.

## 10.11.2026-z14 — 6 xe mới, súng xe V2 khác nhau, sửa lỗi Team Building
- Xe mới (thêm vào cuối danh sách VEHS để không lệch chỉ số đồng bộ vị trí): V1 **Xe Bánh Kem Dâu** (nữ, 4,5tr), **Tàu Hơi Nước Mini** (nam, 3,5tr); V2 **Hồ Điệp Pha Lê** (nữ, 12tr), **Kẹo Bông Kỳ Lân** (nữ, 13tr), **Cá Mập Chiến Hạm** (nam, 16tr), **Xe Tăng Tím Phantom** (18tr). Vẽ pixel đủ 4 hướng, animation bánh/cánh/khói/bánh xích.
- Súng V2 (mỗi xe một bộ tầm / sát thương / hồi đạn): Pod 190·×2·0,20s, Chuột Chũi 200·×3·0,36s, Tên Lửa 240·×3·0,30s, Hồ Điệp 210·×2·0,18s, Kỳ Lân 220·×2·0,22s, Cá Mập 230·×4·0,40s, Xe Tăng 260·×5·0,55s. Pod điện nay cũng có súng. V3 giữ nguyên (hồi 0,22s).
- Fix Team Building (trò nhớ dãy mũi tên): sau dãy 2 có 0,7s render đọc dãy thứ 3 không tồn tại → "Cannot read properties of undefined (reading 'length')". Đã chặn.

## 10.11.2026-z15 — Hệ thống Sức khoẻ, Phòng Gym, BXH & Thẻ Thành Viên
- 4 chỉ số: Sức mạnh (+50% sát thương), Tốc độ (+20% tốc độ chạy), Sức bền (−40% tiêu hao năng lượng), Tập trung (−25% tốc độ game câu cá/đập cua/phá chế) — mức 20%→100%.
- Phòng Gym (bên cạnh Techcombank, phía trên Lâu Đài Tình Báo): 4 minigame miễn phí (đẩy tạ, chạy nước rút, đạp xe bền, phản xạ). Mỗi bài tối đa 3 lần/ngày game, tính lần tốt nhất.
- Mô hình: F ← F + α(Q − F) mỗi ngày game (α=0.0256 ≈ 6 tháng game để gần 100%); offline tụt chậm (AOFF=0.009/ngày). Hạnh phúc ≥60% nhân liều tập ×1.1. Hiệu ứng tắt trong đấu tay đôi.
- BXH có 3 tab: Thể lực / Hạnh phúc / Tiền. Bấm tên → Thẻ Thành Viên (tiền, nhà, chỉ số, chỉ số cộng thêm từ sức khoẻ màu vàng, cộng dồn với trang phục/cây xanh).
- Dữ liệu lưu trong players/{uid}/state.fit — KHÔNG cần chạy SQL. (Client-trusted; có thể thêm RPC chống gian lận sau.)
- Booth Team Building đổi chữ thành "THƯỞNG CAO".

## 10.11.2026-z16 — BXH Tổng tài sản
- Tab "TIỀN" đổi thành "TÀI SẢN": tổng tài sản = tiền + giá giường đang sở hữu (villa/phòng/lều) + chỗ lâu đài đã trả + đất & hạt giống Vườn Liên Minh (chủ đất). Thẻ Thành Viên hiển thị tổng tài sản kèm chi tiết. Không cần SQL.

## 10.11.2026-z17 — Gym hiện đại, máy tập bấm chọn, game tập dễ hơn
- Vẽ lại Phòng Gym: mặt kính, mái phẳng, bảng neon, cửa kính đôi.
- 4 máy tập ngoài sân (đẩy tạ, chạy bộ, xe đạp, trụ phản xạ): bấm vào máy (hoặc đứng gần + E) để vào thẳng bài đó; cửa chính mở menu cả 4 bài.
- Giảm độ khó: vùng xanh rộng hơn/thu hẹp chậm (đẩy tạ), chạy 95 bước & vấp nhẹ (nước rút), vùng nhịp tim rộng, kim phản hồi mượt hơn (đạp xe), mục tiêu hiện lâu hơn, ít bẫy, chấm điểm dễ hơn (phản xạ). Không cần SQL.

## 10.11.2026-z18 — Tổng tài sản đầy đủ
Tổng tài sản = tiền mặt + gốc tiết kiệm ngân hàng + giường/villa/phòng/lều + chỗ lâu đài (giá đã trả) + đất & hạt Liên Minh (chủ đất) + quần áo shop (giá gốc) + đồ Limited trong Túi (giá niêm yết) + xe sở hữu (bỏ xe thuê có hạn) + thú nuôi thường. Không tính: đồ thuê/có thời hạn (tóc, xe thuê, phao...), lãi chưa nhận, đồ trang trí nhà. Thẻ Thành Viên liệt kê từng khoản. Không cần SQL.

## 10.11.2026-z19 — Phòng Gym có nội thất bên trong
Bấm cửa Phòng Gym để vào trong: căn phòng 4 máy (đẩy tạ, chạy bộ, xe đạp, trụ phản xạ) với nhân vật đi lại (bấm sàn / mũi tên / WASD). Bấm vào máy hoặc đứng gần + E để chọn bài, rồi bấm TẬP. Máy ngoài sân đã bỏ. Không cần SQL.

## 10.11.2026-z20 — Bộ nội thất riêng cho từng giường
Đèn ngủ, bàn thờ, bùa chống ma, vật treo tường (G1/G2; "Giữa phòng" dùng chung), cùng nệm & gối là đồ riêng của từng người: mỗi phòng có tối đa 2 đèn ngủ… đặt cạnh giường người mua (đèn 2 ở x=292, bàn thờ/bùa phía phải). Giấy dán tường và TV vẫn chung. Dữ liệu cũ (lamp/alt/chm chung) vẫn hiển thị như phía giường 1; mua mới ở giường 1 sẽ thay thế. Chống ma = cộng dồn mọi bàn thờ/bùa trong phòng. Giá trị đồ riêng đi theo giường khi bán. Lưu trong deco/{type}/{i}/in (khoá mới l0,l1,a0,a1,c0,c1) — KHÔNG cần SQL.

## 10.11.2026-z21 — Nội thất tăng tốc hồi năng lượng
Khi ngủ trong bungalow/villa/phòng, tốc độ hồi năng lượng ×(1+B). B tối đa 50% khi đủ bộ 8 món (giấy dán tường, TV, đèn ngủ, bàn thờ, bùa, vật treo, nệm, gối ở phía giường mình). Mỗi món góp 1/8, món rẻ nhất 40% – xịn nhất 100% (bộ rẻ nhất ≈ +20%). Hiển thị trong tab Nội thất. Không cần SQL.

## 10.11.2026-z22 — Sửa game Chạy nước rút
Đủ 95 bước là kết thúc ngay (trước đây vẫn chạy tiếp đến hết giờ, hiện 112/95). Sửa thêm lỗi `GY.endAt` không được reset giữa các lần tập (có thể làm bài sau kết thúc sớm). Không cần SQL.

## 10.11.2026-z23 — Sửa bài phản xạ
Bấm sớm khi chưa có chấm không còn làm chấm xanh không bao giờ hiện (trước đây mỗi lần bấm sớm reset thời gian chờ, bấm liên tục thì không có chấm); phạt tối đa 1 lần/0,6 s. Bấm bằng chuột/chạm phải trúng chấm (phím E vẫn bấm ở bất kỳ đâu). Thêm đồng hồ đếm giờ. Không cần SQL.

## 10.11.2026-z24 — Bài Đạp xe không còn quá dài
Trước đây phải chờ đủ 90 giây mới kết thúc. Giờ tối đa 40 giây và về đích sớm khi đủ 30 giây trong vùng xanh (điểm = giây đúng vùng / 30). Hiển thị "x/30 giây đúng vùng". Không cần SQL.

## Bản tiếng Anh /en (giai đoạn 1)
- `/en/` là bản sao của `index.html` được SINH TỰ ĐỘNG bằng `python3 tools/make-en.py` (CHẠY LẠI sau mỗi lần phát hành index.html; đã sửa đường dẫn `../config.js`, `../supabase-shim.js`, `../techcombank.png`). **Không sửa tay file trong `en/`.**
- Logic game giữ nguyên 100%. Chỉ thêm lớp dịch hiển thị `tools/en-runtime.js` (→ `en/en.js`) chạy trước game: bọc `fillText/strokeText/measureText` của canvas và một `MutationObserver` cho DOM (text, placeholder, title). Dùng chung server/tài khoản với bản Việt (cùng origin nên cùng localStorage).
- Từ điển: `tools/en-dict.json` `{ "cụm tiếng Việt": "English" }` (hiện ~990 mục: nhãn nút, HUD, nhiều thông báo thường gặp, tên một số vật phẩm). Tên riêng không dịch được (cửa hàng…) ghi dạng `Tên gốc (English)`.
- Quy tắc khớp: khớp nguyên cụm → tách theo " · " → thay các cụm dài (≥8 ký tự, có dấu cách). Nếu sau khi thay vẫn còn nhiều tiếng Việt thì giữ nguyên câu gốc (tránh câu nửa Anh nửa Việt). Chuỗi động có số/tên ghép (`'Bạn có '+n+' giường'`) chưa khớp được, cần thêm quy tắc mẫu ở giai đoạn sau.
- `python3 tools/make-en.py --missing` liệt kê cụm chưa dịch → `tools/en-missing.txt`.
- Hạn chế: chat của người chơi không bị dịch trong khung chat (DOM) nhưng bóng chat trên canvas có thể bị thay cụm trùng từ điển; admin.html, avatar.html, HUONG-DAN.html chưa có bản EN.

## EN: dịch câu ghép / thông báo
- `tools/en-rules.json`: 236 mẫu thông báo có chỗ trống `{n}` (tên, số tiền...) → bản tiếng Anh; runtime khớp bằng regex rồi dịch từng phần chèn vào.
- Thêm 85 đoạn ghép trong bảng/hộp thoại vào `en-dict.json` (1225 mục); cụm thay thế nhận từ 6 ký tự.
- Không đổi index.html nên không cần chạy SQL. Sau mỗi bản phát hành chạy `python3 tools/make-en.py`.

### EN: tên vật phẩm / thú / trang phục (từ điển 2320 mục)
- Thêm ~1100 mục: tên thú, cá, trang phục, đồ trang trí, xe, mô tả, chỉ dẫn minigame và các đoạn ghép còn lại.
- Tên riêng không đổi được có chú thích gốc, ví dụ "Tóc Thề Hair Salon (Hair Salon Tóc Thề)", "Tắc Mall".
- Không đổi index.html, không cần SQL.

### EN: quét toàn bộ tiếng Việt (từ điển 2900+ mục)
- Sửa lỗi gốc: bộ dịch bỏ qua nhầm các thẻ `p/i/b` (so khớp chuỗi tên thẻ) → popup, bảng hướng dẫn không dịch.
- Sửa bộ nhận diện chữ Việt (thiếu ắ, ế, ự…) nên nhiều từ như "Ngắn", "Thể thao" bị bỏ sót; cho phép dịch cả chuỗi không dấu như "Trong resort:".
- Thêm lớp "luật HTML" `tools/en-hrules.json`: dịch nguyên cả khối có thẻ `<b>`/`<strong>` (hướng dẫn người mới, Luật nhanh, nhà đất, hạnh phúc, liên minh…) để đúng trật tự câu tiếng Anh.
- Placeholder/aria-label của ô nhập cũng được dịch; ô giới tính "Nam" → "Male" chỉ ở màn tạo nhân vật (tránh đổi nhầm tên người chơi tên Nam).
- Kiểm tra độ phủ: trích toàn bộ chuỗi trong mã bằng acorn rồi chạy qua bộ dịch; còn lại chủ yếu là tên riêng (VINH PHÁT, Tóc Thề, tên nhân viên giả lập).
- Không đổi index.html, không cần SQL.

## z25: Luật gym mới + tối ưu popup mobile
- Gym: tối đa 2 set/ngày game (1 giờ thật), bấm thẳng vào máy để tập (không đi lại trong phòng), chỉ số tăng ngay sau mỗi set, hiện thẻ kết quả + toast.
- Chỉ số sức khoẻ chỉ giảm sau 7 ngày thật (FIT.GRACE=168 ngày game) không tập; save cũ được tính lại thời hạn ân hạn.
- Mobile dọc: popup dùng dvh, nút ✕ sticky và hàng ĐÓNG cố định đáy; layout gym riêng cho mobile.
- EN: thêm bản dịch các chuỗi gym mới. Không cần chạy SQL.

## z26: Cây Liên Minh đẹp hơn + giới hạn 3 kênh max
- Mỗi cây chỉ có tối đa 3 kênh đạt 10/10; kênh thứ 4-5 dừng ở 9. Cây cũ trên server giữ nguyên điểm, hiệu ứng tính theo 3 kênh cao nhất (không cần migrate/SQL).
- Hình cây: trái khác nhau theo kênh (xu vàng, cỏ 4 lá, kim cương xanh, quả cam, chùm nho tím), số trái tỉ lệ điểm kênh; cây càng lớn tán càng rậm.
- Hiệu ứng lung linh theo cấp: lấp lánh, hào quang, hạt sáng bay lên, đom đóm quay quanh (Cổ thụ).

## z27: Menu gom nhóm + Bước đi
- Menu còn 6 mục: NHÂN VẬT (tab: Nhân vật · Túi đồ · Bất động sản · Cài đặt), BẢNG XẾP HẠNG, THÔNG TIN & LUẬT, CHỢ (tab: Chợ BĐS · Thương Xá Tắc), CHUYỂN TIỀN, LIÊN MINH. Các popup cũ được tái dùng, thêm thanh tab chuyển nhanh.
- Tab Nhân vật: ví, năng lượng, thể lực, 4 chỉ số gym, Bước đi, hạnh phúc, tủ đồ.
- Bước đi: lưu `state.fit.W`; 1 bước = 28px đi bộ thật; mỗi 10.000 bước +0,2% Sức bền, tối đa +20% (1.000.000 bước), cộng chung với gym. Không tính khi đi xe, thuyền, thú cưỡi, tăng tốc, hiệu ứng mã (cheat), nổi, dịch chuyển, chế độ thử nghiệm. Chỉnh trong `FIT` (SP, WSTEP, WB, WMAX).
- Popup Liên Minh: thêm nút ✕ cố định và hàng ĐÓNG cố định trên mobile.
- Không cần chạy SQL.

## z28: Túi đồ gom trang phục + thú cưng
- Menu NHÂN VẬT › TÚI ĐỒ: tab TRANG PHỤC (đồ đã mua ở ẾCH&EM + đồ Limited nhặt/mua), tab THÚ CƯNG (thú mua ở quầy + thú Limited), tab LỊCH SỬ. Mặc/cởi, bán lại, trả quầy ngay trong túi. Tủ đồ riêng không còn lối vào từ menu (ẾCH&EM vẫn dùng để mua).
- Sửa lỗi cũ: dấu phẩy thừa trong SKINS_LIST tạo ô trống, đôi khi làm lỗi khi bot ngẫu nhiên chọn trúng lúc bắt đầu game.
- Không cần chạy SQL.

## z30: Bồi thường khi Gốc Chủ mời thành viên ra
- Hoàn = 80% × đóng góp × tỉ lệ quỹ chưa tiêu (làm tròn 1.000đ, tối đa bằng quỹ hiện có); trừ vào quỹ cây (`sp` điều chỉnh, `c/uid` xoá), trả cho người bị kick qua `gifts/{uid}` (cờ `lmk:1`), cộng ví khi họ online.
- Thành viên mới vào dưới 24 giờ (`jt/uid`, ghi lúc gia nhập) không bị kick. Thành viên cũ chưa có `jt` coi như đã qua thời hạn bảo vệ.
- Nhật ký liên minh `lg/*` (tối đa 20 mục, hiện 6 mới nhất). Bị kick không phải chờ 12 giờ khi vào liên minh khác.
- Chỉnh `LM_REFUND`, `LM_KICK_PROT`. Không cần chạy SQL.

## z31: Trồng Cây Liên Minh một mình
- `LM_MIN` 3 → 1: Gốc Chủ mua đất + hạt xong bấm TRỒNG ngay, không cần thành viên; không còn bị giảm 50% buff vì thiếu người.
- Giới hạn level vẫn tăng theo số thành viên (mỗi người +5 level; chơi một mình tối đa Lv 5), nên rủ thêm người vẫn có lợi. Cây cũ đang ở trạng thái "ngủ" (dưới 3 người) tự hết bị phạt. Không cần chạy SQL.

## z32: Kiểm tra lưu điểm gym + bước đi
- Luồng lưu: `state.fit` (F, W, L, d, t) nằm trong `players/{uid}/state`, ghi mỗi 10 giây (netTick), ngay khi xong 1 set gym, khi `pagehide`, và (mới) khi tab bị ẩn (`visibilitychange`) để không mất bước khi chuyển app trên điện thoại.
- Đã kiểm tra khứ hồi pack → JSON → load giữ nguyên W/F/L/d/t; sau thời gian offline dài chỉ giảm khi quá hạn 7 ngày thật. Không cần chạy SQL.
- Lưu ý: server chưa kiểm tra giá trị (client tin cậy). Muốn chống gian lận cần RPC giới hạn tăng W/F theo thời gian.

## z33: Cây Liên Minh: trồng một mình, buff chỉ chạy khi có từ 3 thành viên
- `LM_MIN=1` (được trồng một mình), `LM_ACT=3` (đủ thành viên mới kích hoạt buff). Dưới 3 người: `lmDorm` → hệ số buff = 0 (trước đây 50%); cây vẫn lớn, đóng thuế, nâng cấp và giữ hiệu ứng hình ảnh. Từ 3 người buff chạy đầy đủ như cũ.
- Popup hiện cảnh báo "Mới có N thành viên…". Không cần chạy SQL.

## z34: Sửa mất điểm bước đi/gym sau F5 + sửa vào/rời liên minh
- Nguyên nhân: `supabase-shim.js` (`fixLocal`) biến mọi mảng thành object khi nạp dữ liệu từ server, nên `fitLoad` thấy `F` không phải mảng và tạo `fit` mới (mất W, chỉ số gym, số set trong ngày). `fitLoad`, `fitF`, bảng xếp hạng (`rkInfo`) nay chấp nhận cả mảng lẫn object; `hpLoad` chuẩn hoá `hpd.to`.
- Sửa lỗi z30: thành viên không có quyền ghi `lm/{n}/jt/{uid}` (rt_can chỉ cho `m`, `c`, `iv`) làm vào/rời liên minh bị server từ chối. Nay Gốc Chủ tự ghi `jt` cho thành viên khi thấy họ (và dọn jt thừa); thành viên cũ cũng được bảo vệ 24 giờ kể từ lúc Gốc Chủ thấy lần đầu. Không cần chạy SQL.

## z35: NPC sinh động: nhân viên resort + khách nghỉ dưỡng
- Khối `AMB` (gần `drawBut`): NPC chạy cục bộ trên máy từng người, không đồng bộ, không tính xếp hạng/minimap, nên không tốn băng thông online (`CFG.BOTS` vẫn 0 online).
- 4 nhân viên áo trắng (2 mời nước, 2 mời finger food): đi tuần quanh Quầy Ăn Uống/lễ tân; khi bạn dưới 92% năng lượng sẽ tự tới mời. Chạm hoặc bấm A để nhận: +2…+5 năng lượng. Giới hạn: chờ 120 giây giữa 2 lần, tối đa 8 lần mỗi ngày game (`AMB_CAP`, `AMB_CD`).
- 9 khách với 8 vai: hay kể chuyện (tip game), nhiếp ảnh (flash), cặp đôi (2 người đi cùng), mua sắm (ghé lễ tân, xách túi), thực khách (Quầy Ăn Uống), game thủ (khu minigame), bơi lội (hồ), tập gym. Chạm vào để nói chuyện. Từ 22:30 đến 6:00 khách "đi ngủ" (ẩn). Offline (đã có 16 bot) chỉ spawn 4 khách.
- Đã thêm chuỗi EN vào en-dict/en-rules. Không cần chạy SQL.

## z36: Đại gia đố toán, khách lừa đảo, quản lý NPC trong admin
- **Đại gia** (mặc định 2): chạm/bấm A, có xác suất `richChance` (55%) chịu đố; câu toán 4 mức khó (trọng số 48/30/16/6) thưởng 100k / 300k / 1tr / 3tr (nhân `richMul`). Chỉ được trả lời 1 lần; đúng/sai/bỏ qua đều chờ `richCd` (600s), tối đa `richDay` (3) lần thưởng mỗi ngày game. Mỗi đại gia có thêm cooldown riêng. Modal `mathOv`.
- **Lừa đảo** (mặc định 2): trông như khách thường (vai ngẫu nhiên). Khi lại gần (120-420px) sẽ lao tới (tốc độ 70, người chơi 84) kèm dấu `!` cam và toast cảnh báo. Chạm trúng (hoặc lỡ bấm vào) mất 100k đến 1tr (làm tròn 50k, không quá số dư), tối đa `scamDay` (3) lần/ngày; sau đó chạy ra cổng, ẩn 60-120s rồi quay lại với vai khác. Chạy thoát >300px hoặc quá 10s thì hắn bỏ cuộc.
- **Admin**: thẻ "QUẢN LÝ NPC / BOT RESORT" ghi `config/npc` (bật/tắt, số lượng từng loại, hệ số năng lượng, giới hạn/cooldown, khoảng tiền lừa, hệ số thưởng đại gia). Game đọc live, đổi số lượng thì dựng lại NPC trong vài giây. "VỀ MẶC ĐỊNH" xoá `config/npc`.
- Tiền vẫn do client tự cộng/trừ (giống phần còn lại). Không cần chạy SQL.

## z37: SKY BAR (khu đặc biệt giữa resort)
- Quán bar tròn lộ thiên tại (1260, 800) gần trung tâm, ngay trên khách sạn: sàn tối + viền neon đổi màu, sân khấu xoay, cột, quả cầu disco. Ban ngày có confetti rơi, ban đêm đèn disco quét, quầng sáng neon và đèn rọi từng vũ công (`skyGlow`, chạy trong pass cộng sáng ban đêm). Chặn đường đi bằng `addBlock`.
- Vào bằng nút A tại cửa (hoặc chạm vào bar): modal `skyOv`, bấm "VÀO SÂN KHẤU" thì nhân vật lên sân khấu và tự múa quanh cột. Tối đa 3 người (slot 0-2), nhảy `dur` giây (mặc định 180) để nhận thưởng 1/2/3/4/5tr (trọng số 40/30/18/8/4, nhân `mul`). Cần ≥30% năng lượng, tốn thêm năng lượng khi nhảy, rời sớm không có thưởng, tối đa `cap` (3) lần thưởng mỗi ngày game.
- Đồng bộ: `pos.dn` = slot+1; người khác nhìn thấy dancer (vị trí vẽ tính từ `S.time`, không cần gửi vị trí liên tục). Khi ít hơn 2 người thật đang nhảy, 2 vũ công NPC (Kiki, Rina) lấp chỗ cho bar luôn sống động.
- Tip: người đứng ngoài mở modal, bấm Tip 50k/100k/200k/500k cho vũ công thật; dùng lại `gifts/{uid}` với cờ `tip:1` (không cần SQL), người nhận có toast riêng, cộng vào HUD.
- Admin: thẻ "SKY BAR" ghi `config/sky` (mở/đóng, số lần/ngày, thời gian nhảy, hệ số thưởng).

## z38: Sky Bar thành game nhịp điệu kiểu Audition
- Khi lên sân khấu, HUD đáy màn hình trở thành bảng chơi: mỗi vòng hiện một hàng 4-9 mũi tên (nhấn đúng thứ tự, sai thì làm lại từ đầu), sau đó canh thanh nhịp, bấm NHẢY! (Space) khi con trỏ ở giữa để được HOÀN HẢO/TUYỆT/TỐT/TẠM/HỤT. Combo nhân điểm tới x3. Vòng càng về sau càng dài và nhanh.
- Điều khiển: phím mũi tên hoặc WASD + Space/Enter, hoặc nút trên màn hình (pointerdown). Khi đang nhảy các phím này bị bắt riêng, không đi chung với di chuyển.
- Hạng cuối trận (S/A/B/C/D, theo trung bình chất lượng các vòng, cần ≥4 vòng) quyết định bảng trọng số thưởng 1-5tr (`RH_W`): S dễ trúng 4-5tr, D gần như chỉ 1tr. Vẫn áp dụng giới hạn/ngày, hệ số `mul`, admin `config/sky`.
- Nhạc: chiptune 126 BPM tạo bằng WebAudio (`rhMusStart`: kick, hi-hat, bass vuông, lead tam giác), tự dừng khi rời sân khấu.
- Không cần chạy SQL.

## z39 (12.11.2026) – Sky Bar Dance (popup minigame) + nút nhạc

- Sky Bar chuyển thành popup minigame riêng (`#sgOv`) kiểu Audition: tối ưu PC (ưu tiên) và mobile dọc (safe-area, 4 nút mũi tên + NHẢY!). Có hướng dẫn 3 bước khi vào, thanh nhịp Perfect, nhạc WebAudio theo BPM (tôn trọng nút tắt nhạc).
- 10 level, mỗi lượt 30 giây. Mục tiêu điểm [1800,1900,1900,1800,1750,1700,1650,1600,1600,1600]; thưởng 1 / 1.5 / 2 / 3 / 4 / 6 / 8 / 11 / 15 / 20 triệu (xuất sắc +25%). Mở khóa dần (`st.skc`), tốn năng lượng 5+L%, cần ≥30%.
- Chống lạm phát: tối đa 4 lượt thưởng/ngày game và 40tr/ngày (admin `config/sky`: on, cap, dayMax, mul).
- Hạng Miss/Cool/Wow/Perfect → điệu nhảy kết thúc khác nhau; đồng bộ `dm` qua sendPos để người chơi bên ngoài thấy nhân vật nhảy tương ứng.
- Bot/NPC không còn lên sàn nhảy (chỉ người chơi thật).
- Thêm lại nút ♪ tắt/bật nhạc cạnh MENU (`#bMus2`).
- Không cần chạy SQL.

## z40 (12.11.2026) – Sky Bar đổi style neon retro
- Tường nền sau sân khấu theo ảnh tham khảo: giàn đèn spotlight có chùm sáng, 5 poster (đĩa than, tai nghe, DJ, nốt nhạc), loa chồng, bàn DJ có equalizer nhấp nháy.
- Sàn sân khấu lát ô hồng/cam/tím nhấp nháy theo nhịp.
- 4 người ngoài hành tinh nhún nhảy quanh bar, 2 mèo dancer múa phụ họa hai bên sân khấu, đĩa bay lượn phía trên (đêm có chùm sáng).
- Đồ lót (quần, áo) hoạt hình bay lơ lửng quanh sân khấu.
- Khối chắn mở rộng theo tường nền. Không cần chạy SQL.

## z41 (12.11.2026) – Dời Sky Bar
- Sky Bar dời từ (1260,800) sang (1054,752): nằm ngay bên phải Cổng Chào, bên trái quầy Đập Cua (rồi tới Team Building), không còn chắn lối đi/boardwalk.
- Thu hẹp tường nền (4 poster, 2 loa mỗi bên) và vùng chắn để vừa khoảng trống giữa cổng và quầy đập cua. Không cần chạy SQL.

## z42 (12.11.2026) – Popup Sky Bar Dance chạy liên tục + dàn lại layout khu cổng
- Popup: nền sân khấu theo ảnh tham khảo (giàn spotlight, poster, loa chồng, bàn DJ, sân khấu xanh, sàn nhảy ô hồng/cam phối cảnh). Dải tối sau hàng mũi tên để dễ nhìn.
- Thanh canh nhịp có quả cầu sáng chạy qua lại liên tục (kể cả lúc nhấn mũi tên, giữa các lượt, qua level) nên game không bị ngắt; nhấn NHẢY! khi quả cầu qua vùng xanh.
- Bỏ chọn level: vào là chơi LV1, đạt mục tiêu tự động sang level kế đến LV10, không đạt thì kết thúc. Thưởng nhận ngay mỗi level (SG_RW), `cap` tính theo lượt chơi/ngày, `dayMax` vẫn giới hạn tổng tiền. Năng lượng trừ mỗi level (3–7%), cần ≥30% để vào.
- Layout ngoài map: Sky Bar (1150,700) cách xa Cổng Chào và không đè boardwalk; Đập Cua dời sang bx=1360 (bãi cua theo), Team Building dời sang bx=1600 (RING, đuốc, cây, dù dời theo).
- Không cần chạy SQL.

## z43 (12.11.2026)
- Bỏ panel tường nền (poster/loa/spotlight) của Sky Bar ngoài map cho gọn; giữ sân khấu, mèo, alien, đĩa bay, đồ lót bay. Panel kiểu đó chỉ còn trong popup game. Không cần SQL.

## z44 (12.11.2026)
- Giảm độ khó Sky Bar Dance ~20%: bóng chạy chậm hơn 20%, thời gian nhấn hàng mũi tên +20%, vùng Perfect/Wow/Cool rộng hơn 20%, điểm mục tiêu mỗi level giảm ~17% (1500…1350). Thưởng giữ nguyên, vẫn giới hạn cap/dayMax. Không cần SQL.

## z45 — Lịch sử hoạt động toàn diện
- Dữ liệu: `P.stat[cat.key]=[lượt, tổng nhận, tổng chi, kỷ lục]` + `P.acts` (80 sự kiện gần nhất `[ts,key,nhận,chi,giá trị,ghi chú]`), lưu trong `players/{uid}/state` dưới `sx`/`ax` (không cần SQL).
- Ghi bằng `alog(cat,key,{w,l,v,n,x})`; nhóm: minigame (Sky Bar, gym, cua, đua rùa, lotto…), ngân hàng, xe & phao, biển & tàu (kể cả chìm tàu), rủi ro (tai nạn, phạt, lừa đảo, ngất), kinh tế & xã hội, hệ thống (lượt vào game, thời gian chơi).
- Game: menu "LỊCH SỬ HOẠT ĐỘNG" (tổng quan / theo nhóm / nhật ký).
- Admin: tab HOẠT ĐỘNG (KPI, gợi ý tối ưu tự động, bảng theo hoạt động, top người chơi) + tab "Hoạt động" trong hồ sơ người chơi.

## z46 — Trình sắp xếp layout (`layout.html`)
- Mở từ admin (nút "SẮP XẾP MAP") hoặc `/layout.html`. Nền là ảnh chụp toàn map (`layout-bg.jpg`, tạo bằng `__vml.mapShot()` ở `index.html#debug`).
- Kéo-thả từng khu (bungalow, khách sạn, khu trò chơi, dịch vụ, lâu đài, vườn…), snap lưới, phím mũi tên, hoàn tác, cảnh báo chồng lấn, tự lưu localStorage.
- "Copy JSON" xuất `{items:{id:{x,y,dx,dy}}}`; bước sau: game đọc layout này để đặt vị trí (chưa áp dụng vào game).

## z47 — Áp dụng layout map mới
- Toạ độ các khối giờ đọc từ bảng `LY` (id → [dx,dy] so với toạ độ gốc) ở đầu `index.html` (trước `ZONES`); `LYI` = hình chữ nhật dùng để lọc cây/ô/đuốc trang trí bị đè. Dời khối: sửa `LY` (hoặc dán JSON xuất từ `layout.html`).
- Lâu đài dời `-324` (hằng `CDX`); bãi xe ngựa chuyển sang phía đông tường lâu đài (cửa xe ngựa nằm ở tường đông).
- Showroom xe, trung tâm đua rùa + màn hình, lưới 12 lô vườn liên minh thu nhỏ 30% quanh tâm (`LS=.7`): sprite scale bằng `addPropS`/`ctx.scale`; cây trong lô giữ nguyên kích thước.
- `layout.html` giờ lấy layout đang dùng làm nền, xuất `dx,dy` so với toạ độ gốc (khối thu nhỏ: so với tâm).

## z48
- Showroom xe và trung tâm đua rùa trả về kích thước gốc (giữ vị trí mới); chỉ lưới 12 lô vườn còn thu nhỏ 30% (`LS`).

## z49
- Dời quầy Pha chế và Dừa rơi sang phải 200px để tránh cổng lâu đài (LY.bar, LY.coco).

## z50 · Mùa giải Sky Bar · 2 game mới · chat 10 tin · /lato
- **Sky Bar Dance có mùa giải**: admin (tab Cài đặt, thẻ MÙA GIẢI SKY BAR) đặt tên mùa, giờ bắt đầu/kết thúc và thưởng Top 1-5. Trong mùa, điểm tốt nhất của mỗi người (tổng điểm các level trong một lượt chơi liên tục) được ghi vào `skylb/<mùa>/<uid>`. Bảng xếp hạng hiện ngay khi vào game và trên màn kết thúc lượt. Khi hết giờ, bấm TRAO THƯỞNG để chuyển tiền cho top (quà `season`). Có nút MÙA MỚI và KẾT THÚC NGAY.
- **Cần chạy lại SQL**: hàm `rt_can` trong `supabase-setup.sql` có thêm nhánh `skylb` (mỗi người chỉ ghi dòng của mình, điểm chỉ tăng). Chưa chạy thì bảng xếp hạng chưa ghi được điểm.
- **Hải Âu Vượt Cột** và **Cá Nuốt Cá** (2 booth cạnh Đập cua, có hoạt ảnh nhỏ trên quầy), có trong trang sắp xếp map và bảng hoạt động.
- Khung chat giữ 10 tin trong 3 phút.
- `/lato nội dung`: thông báo to cho cả resort, 1.000.000₫/lần, tối đa 3 lần/ngày game.

## z51 · Sky Bar Dance: thưởng giảm còn 30%, tối đa 12 level
- Tiền thưởng cơ bản mỗi level giảm còn 30% (LV 1 = 300k, LV 10 = 6tr, LV 12 = 10,5tr); hệ số trong admin vẫn nhân thêm bên trên.
- Thêm LV 11 và LV 12 (mục tiêu 1350 và 1400 điểm). Không cần SQL.

## z52 · Dời booth Cá Nuốt Cá sang phải 30px
- Booth Cá Nuốt Cá cách booth Hải Âu thêm 30px (bx 1890). Không cần SQL.

## z53 · Dời booth Hải Âu (và Cá Nuốt Cá) sang phải 30px
- Hải Âu bx 1780, Cá Nuốt Cá bx 1920, tách khỏi Đập cua. Không cần SQL.

## z54 · Nút lấy xe nói rõ lý do bị khoá
- Nút LẤY XE RA LÁI khi bị khoá giờ ghi lý do (đang lái xe khác / đang có xe ở ổ sạc / cần đến gần cửa hàng / cần bằng lái). Không cần SQL.

## z55 · Lấy xe khác ra lái khi một xe đang ở ổ sạc
- Xe đang đỗ ổ sạc không còn chặn việc lấy xe khác trong kho ra lái. Muốn đỗ thêm xe vào ổ sạc thì phải lấy xe cũ ra trước (mỗi người một ổ). Không cần SQL.

## z56 · Hệ thống mùa giải toàn game
- Admin (thẻ MÙA GIẢI TOÀN GAME, thay thẻ mùa Sky Bar cũ): tạo nhiều giải cùng lúc, mỗi giải có loại thi, thời hạn, thưởng Top 1–5 (tiền hoặc vật phẩm Limited). Có SỬA, BXH, KẾT THÚC, TRAO THƯỞNG, XOÁ.
- Loại thi: Đua tiền (tổng `w` của nhật ký hoạt động, trừ ngân hàng), Đua bước chân (đi bộ, không tính xe/thuyền), Đua dọn phân, Sky Bar Dance (điểm một lượt), và từng minigame (điểm cao nhất một ván hoặc tổng tiền thưởng nhận).
- Người chơi: MENU › GIẢI ĐẤU, tab ĐANG DIỄN RA / ĐÃ KẾT THÚC, bấm vào giải để xem bảng xếp hạng và thưởng. Mùa loại Sky Bar vẫn hiện bảng khi vào Sky Bar Dance.
- Dữ liệu: cấu hình `config/seasons/<id>`, điểm `skylb/<id>/<uid>` (cùng nhánh đã có từ z50, điểm chỉ tăng). Điểm cộng dồn được gửi mỗi 5 giây. Mùa Sky Bar cũ (`config/skyseason`) vẫn được đọc.
- SQL: không cần thêm, miễn đã chạy `z50-skylb.sql`.

## z57 · Nút tạo nhanh 3 giải 24 giờ
- Admin có nút TẠO NHANH 3 GIẢI 24 GIỜ: Đua tiền (10tr/5tr/2tr), Đua bước chân (5tr/3tr/1tr), Đua dọn phân (3tr/2tr/1tr), bắt đầu ngay, kết thúc sau 24 giờ. Không cần SQL.

## z58 · Sửa giao diện danh sách giải trong admin
- Danh sách giải hiển thị dạng thẻ, nút tự xuống dòng, không còn tràn khỏi khung. Không cần SQL.

## z59 · ĐƯỜNG ĐUA F88 (đua xe bắn súng giả 3D · phase 1)

- **Cổng vào**: cổng "ĐƯỜNG ĐUA F88" đặt ngay bên trái garage Vinh Phát (`RCG` trong index.html), bước tới gần bấm E để vào. Mở một màn chơi toàn màn hình riêng (overlay `#rcOv`, bản đồ tạm nghỉ, thoát ra là quay về resort).
- **Luật**: phí vào 1.000.000₫ + 8% năng lượng. 5 xe (bạn + 4 bot), 3 vòng. Thưởng theo hạng: hạng 1 = 100% mức của đường, hạng 2 = 50%, hạng 3 = 25%, hạng 4 = 10%, hạng 5 = 0.
- **5 đường đua** (LV 1 → 5): thưởng hạng 1 là 1tr / 3tr / 7tr / 15tr / 30tr. Mở khoá LV kế tiếp khi về top 3 ở LV trước (lưu trong `P.buys.rc_u<LV>`, không cần SQL).
- **Xe**: dùng xe đang sở hữu trong garage (16 loại, vẽ lại góc nhìn từ phía sau, chi tiết hơn). Tốc độ đua lấy từ `spd`; xe LV2/LV3 bẻ lái tốt hơn; xe có súng xuất phát cầm sẵn Súng Ba Hoa. Chưa có xe thì dùng xe mượn miễn phí.
- **Vật phẩm** (ăn trứng ? trên đường, hạng càng thấp càng ra đồ mạnh): Thuốc Điên Tăng Tốc, Súng Ba Hoa (3 viên tự ngắm nhẹ), Khiên Bảo Vệ, Sấm Sét Dương Gian, và thêm: Vỏ Chuối Siêu Trơn, Tên Lửa Bám Đuôi, Siêu Sao Bất Tử. Trên đường còn có xu (10 xu = chạy nhanh hơn), vệt mũi tên tăng tốc, vệt dầu, chướng ngại.
- **Bot**: đua theo luật như người chơi (cũng ăn trứng, dùng đồ, né bẫy, bị bắn), có kéo cân độ khó nhẹ theo khoảng cách.
- **Điều khiển**: ← → / A D lái, ↓ phanh, Space dùng vật phẩm, Esc tạm dừng; điện thoại có nút cảm ứng.
- Ghi nhật ký `mini.race` (admin xem được), thêm "Đường Đua F88" vào danh sách game của hệ thống Mùa giải (metric `gbest:race` / `gwin:race`).
- **Không cần chạy SQL.** Bản tiếng Anh (en/) chưa dịch riêng phần này.
- Phase 2 (thách đấu 2–5 người thật, realtime) chưa làm: cần kênh realtime nhanh hơn chu kỳ 1,5 giây hiện tại.

## z60 · Chỉnh Đường Đua F88
- Cổng dời sang trái 20px để không che nhà xe.
- Vật cản, vệt dầu, vệt mũi tên tăng tốc giờ nằm sát mặt đường (vẽ dạng hình thang dán xuống đường, thêm bóng đổ), hết cảm giác lơ lửng.
- Ăn xu / trứng có hiệu ứng: tia sáng bay về ô vật phẩm, chữ "+1 XU" / "NHẬN VẬT PHẨM!", vòng sáng, ô vật phẩm nảy lên.
- Ô vật phẩm chuyển sang bên trái màn hình (dưới thời gian). Không cần SQL.

## z61 · Chọn xe trong Đường Đua F88
- Màn chọn xe hiện đủ 16 xe, chia 3 cấp, kèm giá và 4 thanh chỉ số: Tốc độ, Tăng tốc, Bẻ lái, Vững. Xe chưa sở hữu bị khoá (ghi rõ mua ở Vinh Phát), xe mượn F88 luôn dùng được.
- Chỉ số tính theo giá xe (thang log từ 2tr đến 100tr): tốc độ tối đa ×0,84 → ×1,04 so với mức chuẩn, tăng tốc ×0,8 → ×1,35. Cấp 2 bẻ lái ×1,12, cấp 3 ×1,25; cấp 2/3 bị trúng đòn thì quay vòng ngắn hơn (×0,85 / ×0,7). Không cần SQL.

## z62 · Đường Đua F88 PHASE 2: đua online 2–5 người + giao diện gọn cho người mới
- **Màn vào game đơn giản**: chỉ còn 2 nút to **ĐUA NGAY** (với 4 bot) và **ĐUA ONLINE · 2–5 NGƯỜI**, kèm 3 dòng hướng dẫn. Đổi xe / đổi đường đua / xem vật phẩm nằm trong mục phụ "ĐỔI XE / ĐƯỜNG ĐUA". Mặc định tự chọn đường cao nhất đã mở và xe nhanh nhất đang có.
- **Đua online (độ trễ thấp)**: dùng Supabase **Realtime (WebSocket, Broadcast + Presence)** trên một kết nối riêng, KHÔNG đi qua chu kỳ đồng bộ 1,5 giây. Mỗi máy tự lái xe mình nên bấm là ăn ngay; trạng thái gửi ~14 lần/giây (`RC_NETHZ`), máy khác nội suy + ngoại suy để mượt. Đạn, tên lửa, vỏ chuối, sấm gửi dạng sự kiện, nạn nhân tự phát hiện trúng đòn. Đồng hồ xuất phát đồng bộ theo giờ máy chủ. HUD hiện ping.
- **Phòng**: "Ghép trận nhanh" (vào phòng đang mở cùng đường đua hoặc tự mở phòng), "Tạo phòng riêng", danh sách phòng đang mở. Tự xuất phát sau 14 giây từ lúc có người mới (tối thiểu 2 người) hoặc khi đủ 5; chủ phòng có thể bấm xuất phát ngay. Không có bot trong trận online.
- **Tiền**: phí vào 1.000.000₫/người, gom thành quỹ, F88 giữ 10%. Chia quỹ theo hạng: 2 người 100/0, 3 người 70/30/0, 4 người 60/30/10/0, 5 người 50/30/15/5/0 (%). Không tạo thêm tiền ra ngoài, nên không farm được bằng 2 tài khoản. Trận online không mở khoá đường mới. Thoát giữa trận = mất phí. Log: `mini.race` ("ONLINE n người LVx hạng p").
- **Điều kiện**: Supabase phải bật Realtime (mặc định bật, kênh công khai). Gói miễn phí giới hạn ~100 tin/giây toàn dự án, tức khoảng 1 phòng đủ 5 người cùng lúc; nhiều phòng song song nên nâng gói hoặc hạ `RC_NETHZ`. **Không cần chạy SQL.**

## z63 · TRẠM LẶN NGỤP (màn chơi lặn biển, phase 1)

- **Cổng vào**: Trạm Lặn Ngụp trên bãi cát sát mép biển, giữa hai cây dừa phía đông resort (`DVG` trong index.html). Đứng gần và bấm E. Mở **màn chơi riêng** (overlay toàn màn hình, canvas 8-bit độ phân giải thấp), tắt render thế giới khi đang mở (`if(!RC&&!DV)renderWorld`).
- **Thế giới**: nhìn ngang, dài 12.000px (1m = 4px). Càng bơi ra xa đáy càng sâu: Rạn san hô (<40m) → Biển xanh → Chạng vạng (100m) → Nửa đêm (180m) → Vực thẳm (300m+, rãnh sâu ~750m ở cuối). Càng sâu càng tối (đèn pin hẹp, sinh vật phát sáng).
- **Trang bị** (lưu trong `P.buys`: `dv_t` bình, `dv_s` tàu ngầm, `dv_b` túi, `dv_f` chân vịt, `dv_u` đang dùng): Bình lặn 4 cấp (oxy 60–280s, sâu 40–260m, 200K–20TR), Tàu ngầm 3 cấp (oxy 300–800s, sâu 200–700m, thân tàu 4–9, 60TR–800TR), Túi ba gang 4 cấp (5–30 ô, 100K–15TR), Chân vịt (×1.25 / ×1.5). Phải có bình/tàu và túi mới lặn được. Tốn 6% năng lượng/lần.
- **Sinh vật**: cá cơm, cá hề, cá ngừ, cá đèn lồng, cá mè hố, cá vây tay (bắt bằng lưới, SPACE); cá nóc, sứa, cá mập, lươn điện, cá cần câu, mực khổng lồ (gây sát thương). **Megalodon** (rất hiếm, >160m & xa bờ, báo trước rồi lao thẳng, sát thương 4) và **Draken** (hang cố định ở cuối rãnh ~565m, xúc tu có báo hiệu đỏ, canh rương 15TR). Bấm F chụp ảnh quái vật: thưởng 8TR (Megalodon) / 15TR (Draken), mỗi lần lặn 1 lần.
- **Kho báu**: vàng cục, thỏi vàng, ngọc trai, đá quý, bình cổ, la bàn cổ rải đáy biển (random mỗi lần lặn); 6 xác tàu đắm, mỗi xác ~35% có rương (2 ô túi, tới 15TR); bình oxy dự phòng +25s.
- **Luật thua**: hết oxy hoặc hết mạng → ngất, mất ngẫu nhiên một nửa đồ trong túi. Bỏ cuộc (Esc → Bỏ cuộc) cũng mất một nửa. Lặn quá giới hạn bình: oxy tụt gấp 4 (tàu ngầm thì nứt thân). Bơi lên mặt nước bấm E để lên bờ và tự bán toàn bộ đồ.
- Bộ sưu tập (`dv_c_<id>`), kỷ lục độ sâu `dv_bd`, số lần lặn `dv_n`. Ghi nhật ký `mini.dive` (admin xem được), thêm "Trạm Lặn Ngụp" vào danh sách game hệ thống Mùa Biển.
- **Không cần chạy SQL.** Chưa dịch riêng sang en/.

## z64 · Bản tiếng Anh cho Trạm Lặn Ngụp

- Thêm ~140 mục vào `tools/en-dict.json` và các luật câu `tools/en-rules.json` cho toàn bộ chữ của Trạm Lặn Ngụp (menu, cửa hàng, bộ sưu tập, HUD, thông báo, bảng kết quả). Đã kiểm tra bản `en/` không còn chữ Việt trong màn lặn.
- Bọc ký hiệu ✔/○ trong `<i>` để từ điển dịch được từng dòng hướng dẫn. **Không cần chạy SQL.**

## z65 · Trạm Lặn Ngụp: thiết kế mới "Chuông Lặn Hải Đăng" (có animation)

- Phương án C trong 3 concept (tạo bằng Higgsfield). Trạm vẽ bằng pixel: khung gỗ chữ A, chuông lặn bằng đồng đu đưa, đèn hải đăng ngọc lam nhấp nháy + chùm sáng quét, hố thuỷ triều có sứa phát sáng và xúc tu Draken vẫy, bong bóng nổi, bảng phấn, rương nửa chìm. Nhỏ gọn (~140×110px).
- Vẽ động trong `drawDiveStation` (không còn là prop tĩnh): thêm `{dvs:1}` vào danh sách vẽ như phòng Gym. Chuyển vị trí `DVG` sang x=2252, giữa hai cây dừa. **Không cần chạy SQL.**

## z66 · Trạm Lặn Ngụp: lặn được ngay + giao diện vui hơn

- **Sửa lỗi chưa bơi được**: trước đó phải mua cả bình lặn lẫn túi ba gang mới bấm LẶN được (nút xám "CẦN MUA ĐỒ TRƯỚC"). Giờ ai cũng được **mượn đồ miễn phí**: Bình mượn của trạm (oxy 45s, sâu 30m) và Giỏ lưới nhỏ (3 ô). Mua đồ trong cửa hàng để nâng cấp (`DV_T0`, `DV_B0` trong index.html).
- **Giao diện**: menu có màu (thẻ bình lặn xanh, túi cam, chân vịt xanh lá), nút LẶN NGAY vàng nhấp nháy, nút cửa hàng/bộ sưu tập có màu + icon, tiêu đề nhún nhảy, phông cảnh có nhiều cá hơn, thợ lặn bơi + bong bóng + tàu ngầm chạy ngang. Cửa hàng có viền màu từng mục.
- Cập nhật bản tiếng Anh. **Không cần chạy SQL.**

## z67 — Trạm Lặn Ngụp: đồ hoạ pixel-art tươi sáng + trạm nạp oxy + thú cưng
- **Đồ hoạ viết lại hoàn toàn** (độ phân giải ×2, hậu xử lý posterize + viền đậm → pixel-art tươi sáng như Fatal Fury / Adventure Island): nước dải màu bậc thang, đáy biển có mép cỏ + răng cưa tối, chữ HUD 2 tông có viền, bảng HUD pixel, thanh oxy dạng ô.
- **Nhiều lớp trước/sau**: núi xa, bóng cột/san hô xa, lớp giữa (parallax .7), lớp trước tối (parallax 1.45), tia nắng, đảo xa, dừa, mây, chim.
- **Nhiều trang trí**: san hô, quạt biển, ống biển, rong biển, cỏ biển, cá ngựa, cua, sò, trai ngọc, sao biển, nhím biển, neo, bình cổ, thùng gỗ, túi vàng, cột đá, xương, nấm phát sáng, miệng núi lửa; sinh vật nền: rùa, cá đuối, cá voi xa, đàn cá nhiệt đới.
- **Cá thời trang mới (8 loài)**: Cá Nơ Hồng, Cá Phao Bơi, Cá Bồn Cầu, Cá Cao Bồi, Cá Đầu Bếp, Cá Kính Râm, Cá Quý Ông, Cá Vương Miện.
- Thợ lặn mặc **đúng trang phục trên bờ** (lấy từ `P.fr`), tàu ngầm có đầu nhân vật trong cửa sổ.
- **Thú cưng hệ nước** (tối đa 3) bơi theo người chơi.
- **5 trạm nạp oxy dưới biển**: bấm E gần trạm; giá/giây = 3000×(1+độ sâu/80); hệ thống gợi ý nạp đầy hoặc tối đa theo số tiền có; có tuỳ chọn 1/2; phí hiện trong bảng kết quả.
- Không cần chạy SQL.

## z68 — Trạm Lặn Ngụp: cửa hàng trực quan + tiên cá chào đón
- **Tiên cá Marina & Tiên cá Triton mặc vest** chào khi vừa xuống biển, kèm bài thơ nhảm có tên nhân vật (3 bài ngẫu nhiên); bấm BẮT ĐẦU LẶN / Enter / Space để bơi.
- **Cửa hàng dạng tab** (Bình lặn / Tàu ngầm / Túi / Chân vịt): thẻ có icon lớn vẽ riêng từng cấp, nhãn màu thông số.
- **Nhân vật demo mang đồ ngay cạnh**: bấm một món để thử, mua xong nhân vật/tàu ngầm mang món đó (bình 5 cấp, túi 5 cấp, chân vịt 3 loại, tàu ngầm 3 mẫu khác màu) và có hiệu ứng lấp lánh. Trong lúc lặn, thợ lặn cũng mang đúng trang bị.
- Màn hình chính hiển thị nhân vật đang mang đồ + 4 ô trang bị bấm vào để mở cửa hàng.
- Không cần chạy SQL.

## z69 — Tiên cá to hơn, múa trên popup chào mừng
- Marina & Triton giờ nằm ngay trong popup chào, to cỡ nhân vật người chơi, múa lượn (lắc người, vẫy hai tay, đuôi quẫy, đuôi lấp lánh, bong bóng/sao). Vẫn mặc vest + nơ/cà vạt. Mobile: hai nhân vật nằm hàng trên, thơ ở dưới.
- Không cần chạy SQL.

## 14.11.2026-z70 · Đua xe: sửa lỗi "không điều khiển được", pin xe cá nhân, nạp năng lượng tại đường đua
- Nút cảm ứng (◀ ▶ PHANH DÙNG) giờ hiện trên mọi thiết bị có màn hình cảm ứng (trước chỉ khi `pointer:coarse`, nên iPad/laptop cảm ứng/Android chế độ desktop không lái được).
- Phím theo vị trí (`e.code`): bộ gõ tiếng Việt/kiểu bàn phím khác vẫn lái được bằng A/D/S/W/E/F.
- Online: xe người chơi đã thoát/mất kết nối không còn chặn xe phía sau (bỏ qua va chạm với xe "ma").
- Xe cá nhân tốn 30% pin mỗi trận (trừ khi bắt đầu). Thiếu pin: nút VÀO ĐUA bị khoá, hiện "NẠP ĐẦY PIN TẠI ĐÂY" (≈5× phí sạc VINH PHÁT, tối thiểu 300.000₫) hoặc dùng xe mượn miễn phí. Xe đang cắm sạc: không đua được. Đua online cũng kiểm tra pin.
- Không cần chạy SQL.

## 14.11.2026-z71 · Game lặn: style giống game chính, trạm nghỉ & ăn dưới biển, hết giật
- Giật khi di chuyển: camera trước đây bám theo mỗi khung hình một tỉ lệ cố định nên khi tốc độ khung hình lệch nhịp thì cả cảnh rung. Giờ camera bám theo thời gian thực (đo: độ rung nhân vật trên màn hình 0,54 → 0,04 px/khung). Bỏ rung xoay sprite (lắc đuôi), xoay theo bậc 0,1 rad để pixel không nhấp nháy.
- Art: mọi sinh vật/vật thể được pixel hoá về lưới 1 điểm ảnh logic + viền đen 1px (giống nhân vật, cây, nhà ở game chính). Nước sáng và nhiều màu hơn, ít tối ở vực sâu, đáy cát sáng hơn.
- Trạm mới "NGHỈ & ĂN UỐNG DƯỚI BIỂN": vòm kính quán mì với mái hiên sọc san hô, đèn lồng, thực khách cá, cabin ngủ phát Zzz, cột oxy 3 màu, biển hiệu neon nhấp nháy. Bấm E gần trạm: nạp oxy, ăn mì (+1 mạng +8s oxy), nghỉ cabin (hồi đầy mạng). Giá cao hơn 30% giá chuẩn (oxy 3.000×(1+m/80)×1,3 mỗi giây; mì 60.000×…; cabin 110.000×… mỗi mạng).
- Không cần chạy SQL.

## 14.11.2026-z72 · Resort về đêm lung linh & magical
- Cột đèn gang kiểu cổ (thân sắt, đèn kính, đỉnh vàng) dọc lối đi chính, giữa các dãy bungalow và trên bến gỗ giữa các villa; quầng sáng ấm, tia lấp lánh nhấp nháy, vệt sáng rung nhẹ trên sàn gỗ.
- Đèn lồng treo tường hai bên cửa mọi villa và bungalow (xen kẽ vàng ấm / hồng), sáng và có tia sao nhấp nháy khi trời tối.
- Dây đèn kết hoa nhiều màu giữa các bungalow cùng dãy và giữa các villa (bóng nhấp nháy lệch pha).
- Đom đóm vàng-xanh trên đất liền và lân tinh xanh lơ trên mặt biển, bay chậm và nhấp nháy.
- Chỉ vẽ khi trời tối (theo độ tối ban đêm), ban ngày không đổi; chi phí vẽ ~3ms/khung.
- Không cần chạy SQL.

## 14.11.2026-z73 · Game lặn: túi chứa nhiều cá hơn + thông báo tiền khi lên bờ
- Sức chứa túi (ô): Giỏ lưới mượn 3→8, Túi ba gang 5→14, Ba gang lớn 10→24, Lưới siêu bền 18→40, Không đáy 30→64. Túi mặc định chứa đủ 8 con cá ngừ = 2.000.000₫; túi càng đắt càng nhiều. Thanh túi trên HUD co giãn theo sức chứa (tối đa 30 ô vẽ).
- Lên bờ: hiện thông báo "Lên bờ! Bạn kiếm được X (ròng Y nếu có phí oxy/ăn nghỉ)" và dòng lớn "KIẾM ĐƯỢC +X" ở bảng kết quả.
- Không cần chạy SQL.

## 14.11.2026-z74 · Game lặn: sửa giật thật sự + thêm xác tàu đắm & kho báu
- Nguyên nhân giật chính (đã đo bằng profiler): sprite nhân vật lặn bị vẽ lại từ đầu + `getImageData` (đọc ngược pixel) + tạo canvas MỖI khung hình do cache thiếu khoá `key` (lỗi từ bản z67). Trên GPU/điện thoại việc đọc ngược pixel gây khựng nặng. Đã sửa cache: 0 lần getImageData và ~0 canvas mới mỗi khung.
- Giảm ~1.300 lệnh vẽ ô nhỏ mỗi khung ở nền cát (dùng pattern lặp thay vì từng chấm): fillRect 2.200 → ~950/khung.
- Xác tàu đắm: từ 6 lên ~13 chiếc (thêm vị trí ngẫu nhiên, lật trái/phải và đổi cỡ cho đa dạng). Mỗi xác có rương kho báu 70–90%, thêm 25% rương phụ cạnh xác, và rương chôn lẻ rải dọc đáy biển.
- Giá trị mọi rương ngẫu nhiên 300.000₫ – 2.000.000₫ (Rương của Draken 15 triệu giữ nguyên).
- Không cần chạy SQL.

## 14.11.2026-z75 · Phượng Hoàng Delulu, đạn riêng cho từng xe, cân bằng kinh tế
- **Thú cưng huyền thoại "Phượng Hoàng Delulu"** (shop thú cưng, tab Tâm linh, 15.000.000₫): sprite lớn nhiều màu huyền ảo, bay lơ lửng rải bụi tiên. Sống **30 ngày game** (= 30 × CFG.DAY giây thật, tính từ lúc nhận nuôi, lưu ở `players/uid.pho` hoặc localStorage `vmlTripPho`), hết hạn tự bay đi; hiển thị "còn N ngày", hoàn tiền 70% theo tuổi thọ còn lại.
- **Cưỡi bay**: phím **V** hoặc nút **BAY** (cảm ứng). Bay nhanh ×1.9 đi bộ, xuyên vật cản, bay 10s / hồi 20s. **Ban đêm** chỉ bay 5s, hồi 36s và phát sáng. Không bay vào được **lâu đài** (chặn vùng x∈[CF.x0,CF.x1], y>FENCE_Y). Hết giờ tự hạ cánh, nếu chỗ đáp kẹt thì dời tới ô trống gần nhất. Đang bay không tương tác/vào nhà (bấm V hạ cánh). Người chơi khác thấy trạng thái bay qua cờ `pf` trong `pos/uid`.
- **Tự tấn công quái**: trong 300px có quái là bắn cầu ma thuật (×6 sát thương, 1,4s/quả) cộng vào `P.mh.n`.
- **Đồ hoạ đạn xe**: trước đây đạn không vẽ gì. Giờ mỗi xe có đạn + hiệu ứng nổ riêng: Pod laser, Chuột Chũi mũi khoan + bụi đất, Tên Lửa R2 tên lửa + nổ cầu lửa, Bò Tót cầu lửa đôi + sóng xung kích, Tia Chớp sét + điện giật, F1 đạn vệt sáng + tia lửa, Hồ Điệp bụi sao, Kẹo Bông sao cầu vồng + hoa giấy, Cá Mập thủy lôi + nước bắn, Xe Tăng đạn pháo + nổ lớn khói. Đấm tay không có tia "pow".
- **Cân bằng**: minigame xây lâu đài cấp 3 hệ số thưởng 2,5 → 1,5. Thuyền câu cấp 2: mức kiếm tối thiểu 2,7M → 2,3M, cấp 3: 3,1M → 2,6M; giảm tỉ lệ cá quý/biển lạ.
- Không cần chạy SQL (trường `pho` là JSON tự do trong `players`).

## 14.11.2026-z76 · Sửa giao diện bay Phượng Hoàng
- Bay cao hơn (nâng 54px), nhân vật **ngồi trên lưng** phượng hoàng (cánh vẽ phía sau người, chân ẩn trong thân).
- Tên nhân vật và bong bóng chat nâng lên **trên đầu**, không bị chim che.
- Đang bay thì **không bị xe tông** (xe người khác không đụng được) và quái không húc được.
- Bụi tiên rải dày hơn, kéo dài phía sau, nhiều màu rõ cả ban ngày.
- Không cần chạy SQL.

## 14.11.2026-z77 · Sửa lỗi game "createRadialGradient"
- Hiệu ứng đạn/nổ nhận toạ độ không hợp lệ (NaN) làm canvas báo lỗi. Đã chặn từ gốc: bỏ qua đạn có toạ độ sai, kiểm tra bán kính/toạ độ trước khi vẽ vầng sáng, và bọc phần vẽ đạn bằng try/catch để lỗi không bao giờ lan ra game.
- Không cần chạy SQL.

## 14.11.2026-z78 · Phượng Hoàng bắn quái từ xa hơn
- Tầm tự bắn cầu ma thuật tăng 300 → 480px (rộng hơn cả màn hình), có quái trong tầm là bắn, không cần tới sát.
- Không cần chạy SQL.

## 14.11.2026-z79 · Phượng Hoàng bắn cầu tím vào quái và tàu hải tặc
- Mỗi lượt tấn công: vòng ma thuật tím hiện dưới chim → bắn **từng quả cầu tím** (lõi trắng tím, vệt sao tím lượn, tinh thể xoay quanh) → nổ tím: sóng xung kích 3 lớp, tia sáng, cột sáng, mưa sao.
- Ngoài quái vật, Phượng Hoàng giờ **tự bắn tàu hải tặc** trong tầm (mỗi quả tính 1 phát trúng, chia thưởng như thường). Quái ưu tiên trước, không có quái thì bắn tàu.
- Không bắn khi người chơi đang ở trên thuyền.
- Không cần chạy SQL.

## 14.11.2026-z80 · Noel: cây thông tím-bạc, tuyết rơi 3 ngày, NV mặc đồ ông già Noel
- **Cây thông Noel to** ở sảnh trước khách sạn: tán thông 5 tầng, quả châu tím lấp lánh & bạc, dây đèn nhấp nháy, ngôi sao trên đỉnh, hộp quà quanh gốc; ban đêm toả hào quang tím + hạt sáng bay quanh cây.
- **Tuyết rơi**: hạt tuyết 3 lớp bay trên màn hình. Tuyết **tích dần trong 3 ngày thật** (từ 14/11/2026 12:30): ngày đầu lác đác, hết ngày thứ 3 phủ gần kín khu (~90% mặt đất). Tuyết nhẹ trên mái villa, bungalow, khách sạn, quầy; càng về sau càng dày. Tự tắt sau 10/01/2027 (hoặc admin đặt `config.xmas=0`). Test nhanh: thêm `?snow=0..1` vào URL.
- **Trang trí**: người tuyết (khăn/mũ nhiều màu), cây thông mini tím-bạc ở từng khu (có đèn đêm), gậy kẹo, hộp quà, vòng nguyệt quế ở cửa villa, dây đèn trên khách sạn & quầy.
- **Nhân viên NPC** mặc đồ đỏ + mũ ông già Noel. **Bỏ tên** trên đầu NV và khách NPC (vẫn giữ bong bóng thoại).
- Không cần chạy SQL.

## 14.11.2026-z81 · Thông báo gom vào popup nhỏ ở góc
- Mọi thông báo (toast) giờ hiện trong **một popup nhỏ ở góc phải-trên** (tối đa 3 dòng, chữ nhỏ, trượt vào), không còn chiếm giữa màn hình trên mobile.
- Riêng thông báo **quái vật xuất hiện** vẫn hiện giữa màn hình như cũ.
- Không cần chạy SQL.

## 14.11.2026-z82 · Khu Villa Riêng (6 lô) — XÂY XONG, ĐANG ĐÓNG
- **Mặc định ĐÓNG**: có rào chắn "SẮP KHAI TRƯƠNG" trên đại lộ, cổng sắt đóng, bảo vệ nói người chơi quay lại sau. Admin → thẻ **KHU VILLA RIÊNG** → nút **MỞ CỬA** (ghi `config/vhOpen=1`; đóng lại bằng nút đó). Bảng admin cũng hiện chủ từng lô và nút THU HỒI. Test cục bộ không cần admin: thêm `?vh=1` vào URL (chỉ có tác dụng khi chạy offline).
- **Vị trí**: mở rộng thế giới sang phải (MWX=3560); khu được vẽ trên **canvas riêng 1000×1090** (không phình nền chính, +~4,4MB RAM). Đại lộ lát đá từ khu bungalow phía đông; Vườn Liên Minh giữ nguyên.
- **Khu**: tường đá + cổng riêng, 2 bảo vệ mặc vest, đài phun nước quảng trường, 6 lô (3×2) cách nhau bởi suối nhỏ có cầu gỗ, đèn đường phát sáng ban đêm. **Không có lừa đảo**: NPC lừa đảo không đuổi theo/lừa người chơi khi người chơi ở trong khu.
- **Mua đất**: 150tr/lô, mỗi người 1 lô. Điều kiện: đang sở hữu tối đa **2 giường** (hoặc 1 villa/bungalow/phòng khách sạn) bên ngoài.
- **Nhà**: 10 kiểu (nhà lá nghèo, tiền sử, nhà ống TPHCM, thiên nhiên, Nhật Zen, nhiệt đới, cổ điển, mid-century, hiện đại, futuristic), mỗi kiểu có hình khác nhau cho tầng 1/2/3. Giá: tầng 1 200tr, tầng 2 250tr, tầng 3 300tr + **phí kiểu nhà 50–300tr**. Full 3 tầng + đất ≈ **1,0–1,25 tỷ** (chưa trang trí). Đổi kiểu sau này trả phí kiểu mới.
- **Tuỳ biến**: 9 loại hàng rào, 6 loại cổng, 20 món vườn/trang trí (cây, hồ koi, đài phun, bể bơi mini, BBQ, đèn…) đặt vào **10 vị trí** quanh vườn. Rào/cổng chỉ để trang trí, đi xuyên được. Có sẵn món "Cây ăn quả" để sau này thêm chức năng.
- **Trả đất**: đập nhà, hoàn 50% tổng đã đầu tư.
- Mùa Noel: mái villa tự phủ tuyết như các công trình khác.
- Dữ liệu lưu ở `vh/{1..6}` (cùng cơ chế Vườn Liên Minh, mua lô dùng transaction chống trùng). Chưa làm: mời bạn về nhà ăn/ngủ/vệ sinh (bản sau), nội thất bên trong.
- Không cần chạy SQL (cần kiểm tra khi bật thật: quyền ghi đường dẫn `vh` giống `lm`).

## 14.11.2026-z83 · Nâng giá gốc Khu Villa (chống lạm phát)
- Giá gốc tăng mạnh, phí kiểu nhà vẫn chỉ 50–300tr nên chênh lệch giữa các kiểu chỉ còn ~1–6% tổng: **đất 600tr · tầng 1 1,2 tỷ · tầng 2 1,5 tỷ · tầng 3 1,7 tỷ** (full 3 tầng + đất = **5 tỷ**, cộng phí kiểu nhà 50–300tr → 5,05–5,3 tỷ, chưa trang trí).
- Hoàn khi trả đất vẫn 50% tổng đã đầu tư. Không cần chạy SQL.

## 14.11.2026-z84 · Giảm giá gốc Khu Villa 30%
- Đất 420tr · tầng 1 840tr · tầng 2 1,05 tỷ · tầng 3 1,19 tỷ (full 3 tầng + đất = **3,5 tỷ**, cộng phí kiểu nhà 50–300tr → 3,55–3,8 tỷ). Phí kiểu nhà giữ nguyên. Không cần chạy SQL.

## 14.11.2026-z84b · SQL cho Khu Villa (BẮT BUỘC trước khi mở cửa)
- Máy chủ mặc định từ chối ghi đường dẫn lạ, nên cần chạy **`sql-cu/supabase-update-villa.sql`** 1 lần trong Supabase SQL Editor (thêm quy tắc `vh` vào `rt_can`: chủ lô tạo/ghi/xoá lô của mình). `supabase-setup.sql` đã cập nhật cùng nội dung cho lần cài mới.
- Đính chính: các ghi chú "không cần SQL" của z82–z84 là sai với bản chạy trên Supabase thật.

## 14.11.2026-z85 · Khu Villa giai đoạn 2a: Nội thất bên trong nhà
- Chủ nhà bấm **VÀO NHÀ** (tab Tổng quan) → cảnh bên trong, mỗi tầng một phòng, tường/sàn theo 10 phong cách nhà. Cửa ở tầng 1 (RA NGOÀI), cầu thang lên/xuống (nút hoặc phím **F** khi đứng gần).
- Tab mới **NỘI THẤT** (và nút trong nhà): 20 món (giường đơn/đôi/king 8–40tr, bàn ăn, tủ lạnh, toilet riêng, sofa, TV, bàn làm việc, tủ áo, kệ sách, đèn, cây, thảm, tranh, điều hòa, lò sưởi, bể cá, piano, mini bar), 6 ô mỗi tầng, tổng 18 ô cho nhà 3 tầng. Dữ liệu lưu `vh/{lô}/fu/{tầng}_{ô}`.
- **Ngủ được ở mọi tầng, kể cả tầng 1**: chỉ cần có giường trên tầng đang đứng. Tốc độ hồi tuỳ giường (đơn 1.00/s, đôi 1.33/s, king 1.82/s). Bàn ăn +15 năng lượng (hồi 90 giây), tủ lạnh +6 (45 giây). Toilet riêng dùng khi nhà đã mua toilet.
- Chưa có mời khách (giai đoạn 2b). Không cần chạy thêm SQL (đã nằm trong quy tắc `vh` của z84b).

## 14.11.2026-z86 · Khu Villa: mời khách vào nhà, đi lại chung
- Trong nhà chủ nhà bấm **MỜI KHÁCH** (hoặc tab MỜI KHÁCH) → chọn người đang online. Khách nhận popup "LỜI MỜI VỀ NHÀ" (hiệu lực 20 giây) → bấm ĐẾN NHÀ để vào, chủ nhà và khách thấy nhau và đi lại được, lên/xuống cầu thang. Tối đa 5 khách. **MỜI RA** để đưa khách ra cổng.
- Vị trí trong nhà gửi qua `pos/{uid}` (thêm `vi,vf,vx,vy,vd,vm,vg`); lời mời qua `invites/` (có sẵn). Chủ ra khỏi nhà hơn 8 giây thì khách tự được đưa ra ngoài.
- Khách chưa được ngủ, ăn, dùng toilet, mua đồ (sẽ làm ở bước sau). Không cần SQL mới.

## 14.11.2026-z87 · Bản đồ có Khu Villa Riêng
- Bản đồ lớn (nút BẢN ĐỒ) và bản đồ nhỏ trong mục Thông tin: khi khu villa **đang mở** thì bản đồ mở rộng sang phải, hiện 6 lô, cổng (ô xanh), villa có chủ (vàng), villa của bạn (đỏ), tên khu. Khi khu còn đóng thì bản đồ giữ như cũ. Không cần SQL.

## 14.11.2026-z88 · Admin: xoá toàn bộ tài sản Khu Villa
- Thẻ KHU VILLA trong admin có nút **XOÁ TOÀN BỘ TÀI SẢN KHU VILLA**, phải xác nhận 3 lần (3 hộp thoại) mới xoá cả 6 lô (nhà, rào, cổng, trang trí, nội thất). Không hoàn tiền tự động. Không cần SQL.

## 14.11.2026-z89 · Admin: bỏ xoá toàn bộ, thu hồi từng lô có hoàn tiền +20%
- Gỡ nút "XOÁ TOÀN BỘ" (z88) cho an toàn. Chỉ còn **THU HỒI từng lô**: hộp xác nhận hiện số đã đầu tư và số hoàn. Hoàn = **đã đầu tư × 120%**, gửi cho chủ qua quà admin (`gifts/{uid}`, người chơi nhận khi online/đăng nhập), gửi quà xong mới xoá lô (lỗi thì không xoá). Không cần SQL.

## 14.11.2026-z90 · Sửa vùng xanh trống phía đông map
- Khi Khu Villa còn đóng, camera không còn cuộn ra ngoài mép phải (x>2630) nên không còn thấy vùng xanh trống; khi mở khu thì camera mở rộng như cũ. Không cần SQL.

## 14.11.2026-z91 · Lấp vùng xanh trống phía bắc Khu Villa
- Vùng nền xanh đậm phía đông bãi biển (trên khu villa) nay được nối dài từ dải biển/cát/cỏ ở mép phải của map, cả trong game, bản đồ lớn và bản đồ nhỏ. Khi khu đóng, dải 70px sau mép cũng được lấp. Không cần SQL.

## 14.11.2026-z92 · Sửa không đi/bay vào được Khu Villa
- Khi khu **mở**, vùng đất phía đông bãi biển (trên khu villa) đi bộ được như phần nối dài của map (trước đó bị chặn vô hình khi y<1010, nên đi dọc bãi biển sang phải bị kẹt). Khi đóng vẫn chặn.
- Chim bay / bay 10 giây (`flyOK`) giờ bay được vào khu khi khu mở (trước đó bị giới hạn ở mép phải cũ).
- Kiểm tra tự động: từ bãi biển, từ đường chính, đi tới cổng, cả 6 lô (cửa nhà) đều có đường đi; không lỗi script. Không cần SQL.

## 14.11.2026-z93 · Vẽ lại địa hình phía đông (biển, cát, cỏ) quanh Khu Villa
- Bỏ cách kéo giãn dải ảnh (gây sọc). Vẽ địa hình thật cho vùng x 2560–3560, y phía trên khu villa bằng cùng thuật toán biển/bờ/cát của map chính (liền mạch ở mép x=2560), và cỏ lan dần từ y≈1040 lên y≈760 khi sang phải; phần đất của khu villa dùng cùng ngưỡng cỏ nên không còn đường cắt cát/cỏ. Áp dụng cho game, bản đồ lớn, bản đồ nhỏ. Không cần SQL.

## 14.11.2026-z94 · Layout mới: 6 villa xếp dọc, cắt map thừa, thu nhỏ vườn liên minh
- **Khu villa**: 6 lô xếp dọc theo cột phía đông (x 2656–2986, y 480–2000), từ bãi biển vào trong, cách nhau bằng suối ngang. Tường rào + cổng bảo vệ ở phía tây (đường chính y≈1240 dẫn thẳng vào cổng), lối đi lát đá dọc, kênh nước dọc với **6 cầu gỗ**, mỗi cầu vào 1 lô; rào/cổng riêng của lô giờ mở về phía cầu (tây). 10 vị trí trang trí được bố trí lại cho lô 330×205.
- **Cắt map thừa**: chiều rộng map khi khu mở giảm còn 3010 (trước 3560), bỏ vùng xanh dương bên phải. Địa hình biển/cát/cỏ vẽ liền mạch cho dải 2560–3010 (một canvas duy nhất, nhẹ hơn trước).
- **Vườn liên minh thu nhỏ**: còn **6 lô** (lô 1,2,5,6,9,10 – nửa trái, 2 cột × 3 hàng), rào bao vừa đủ x 1405–2004, y 1512–2054; thêm rào bên trái. Lô 3,4,7,8,11,12 không còn hiển thị (dữ liệu `lm/` của các lô này, nếu có chủ, vẫn nằm trong DB: admin cần kiểm tra/hoàn tiền thủ công). Không cần SQL.

## z95 – Sửa gợi ý "nhấn E để mua đất" ở Khu Villa
- Lỗi: sau khi đổi layout z94, điểm tương tác của mỗi lô chỉ nằm ở biển giữa lô, còn người chơi đi vào bằng cầu gỗ phía tây (cách ~150px) nên không hiện gợi ý E.
- Sửa: mỗi lô có thêm vùng tương tác ở giữa cầu, đầu cầu và lối vào lô (ngoài biển giữa lô). Gợi ý ghi rõ "đất trống · nhấn E để mua".
- Đã test cả 6 lô ở 4 vị trí: đều hiện gợi ý, nhấn E mở bảng, bấm MUA ĐẤT thành công. Không cần chạy SQL.

## z96 – Quản lý BĐS Villa (admin), giá mới ×2, đất giảm dần vào trong, nhà càng đắt càng hoành tráng
- **Admin → "QUẢN LÝ BĐS VILLA RIÊNG"**: thống kê (đã bán/trống, tổng vốn đầu tư, kiểu nhà & vật phẩm phổ biến), **bảng giá** chỉnh được (đất, 3 tầng, 10 kiểu nhà, 20 nội thất, 20 vật phẩm sân vườn, 9 rào, 6 cổng, % chênh lệch giá đất), nút Lưu / Khôi phục mặc định (ghi `config/vhP`; chỉ ảnh hưởng giao dịch sau khi lưu), và **tài sản + lịch sử từng lô** (đọc `vhlog/{lô}`: mua, xây, nâng tầng, đổi kiểu, rào, cổng, trang trí, nội thất, trả đất, admin thu hồi).
- Game ghi nhật ký `vhlog/{lô}/{ts}_{id}` mỗi giao dịch (cần chạy lại `sql-cu/supabase-update-villa.sql`; thiếu SQL thì game vẫn chạy, chỉ không có lịch sử).
- **Giá mới (×2 mọi thứ)**: đất Lô 1 = 840tr, giảm đều tới Lô 6 = −10% (756tr); tầng 1/2/3 = 1,68 / 2,1 / 2,38 tỷ; nội thất, sân vườn, rào, cổng ×2; phí kiểu nhà 100tr → 3 tỷ. Nhà thô 3 tầng: rẻ nhất ≈7,0 tỷ, đắt nhất (Tương lai, Lô 1) = 10 tỷ.
- **Độ hoành tráng theo giá**: 10 kiểu nhà xếp theo giá kèm ★; càng đắt càng nhiều chi tiết cộng dồn (đá cuội → chậu cây → đèn vườn → luống hoa → tượng sư tử → thảm đỏ/trụ vàng/sao → cây tỉa + đèn rọi → cọ + kính → vành neon + hạt sáng).

## z97 – Chi phí xây theo từng kiểu nhà & từng tầng, bỏ đổi kiểu, làm lại bảng giá admin
- **Mỗi kiểu nhà có chi phí xây 3 tầng riêng** (không còn "phí chọn kiểu" + giá tầng chung). Nhà thô 3 tầng (đất + xây): rẻ nhất 5,0 tỷ (Nhà lá, Lô 6) → đắt nhất 10 tỷ (Tương lai, Lô 1); tầng 1/2/3 ≈ 27% / 34% / 39% tổng xây.
- **Không đổi kiểu nhà sau khi đã xây** (đã bỏ nút & hàm `vhStyle`). Chọn kiểu khi xây tầng 1; sau đó chỉ nâng tầng.
- **Bấm vào mảnh đất trống**: chỉ hiện giá đất của lô + 10 kiểu nhà (ảnh full 3 tầng, ★) kèm bảng Tầng 1 / 2 / 3 / Tổng xây / + Đất để tính đầu tư. Tab NHÀ khi chọn kiểu cũng hiện bảng này.
- **Admin → SỰ KIỆN → QUẢN LÝ BĐS VILLA**: bảng giá tách cột/hàng: (1) giá đất 6 lô, (2) chi phí xây từng tầng từng kiểu nhà + tổng xây + tổng cả đất Lô 1/Lô 6 (tự tính khi sửa) + dòng rẻ nhất/đắt nhất, (3) nội thất, (4) sân vườn, (5) rào, (6) cổng. Lưu vào `config/vhP` (`st` giờ là `{kiểu:{tầng:giá}}`). Không cần SQL mới.

## z98 – Nâng giá nội thất & vật phẩm trang trí vườn lên 300%
- 20 món nội thất và 20 vật phẩm sân vườn nhân 3 so với bản z97 (ví dụ giường đơn 16 → 48tr, giường king 80 → 240tr, đàn piano 120 → 360tr, hồ bơi mini 80 → 240tr). Rào, cổng, đất và chi phí xây giữ nguyên. Admin hiển thị giá mặc định mới; giá đã lưu ở `config/vhP` (nếu có) vẫn ưu tiên. Không cần SQL.

## z99 – Thêm 4 kiểu nhà: Kawaii, Avant-garde, Tổng tài Hàn Quốc, Luxury Dubai
- 4 kiểu nhà vẽ procedural đủ 3 tầng (id 10–13), giá tầm trung → cao (tổng xây 3 tầng): Kawaii pastel 6,4 tỷ (nhà bánh kem, mái cupcake, tim, cầu vồng), Avant-garde 7,6 tỷ (hộp lệch tầng, console vươn, thanh chống chéo, mảnh mái đỏ-đen), Tổng tài Hàn Quốc 8,3 tỷ (đen-vàng, kính lớn, sân đáp trực thăng, hoa anh đào, xe sang), Luxury Dubai 9,0 tỷ (cung điện cát-vàng, vòm hành vàng, tháp đôi, lưới mashrabiya). Đắt nhất vẫn là Tương lai (đất Lô 1 + xây = 10 tỷ).
- 14 kiểu nhà xếp theo giá kèm ★ (thang 14 bậc); lớp trang trí ngoài nhà (`VH_FXL`) tách khỏi thứ hạng giá, vành neon chỉ dành cho Tương lai. Có bảng màu nội thất riêng cho 4 kiểu. Admin tự cập nhật danh mục kiểu nhà. Không cần SQL.

## z100 – Bộ trang trí đặc biệt theo kiểu nhà + bộ trang trí chung
- **Bộ chung**: 20 món sân vườn cũ (cây, hồ & nước, tiện ích, đèn, trang trí) — mọi nhà đều mua được.
- **Bộ đặc biệt**: 14 kiểu nhà × 4 món = 56 món vẽ riêng theo theme (vd Nhà lá: lửa trại/giàn phơi cá/chum nước/cối giã gạo; Nhật Zen: torii/vườn cát/shishi-odoshi/thông niwaki; Kawaii: kẹo mút/gấu bông/xích đu tim/cầu trượt cầu vồng; Dubai: lạc đà vàng/lều Bedouin/đèn lồng Ả Rập/đài phun vàng...). Chỉ mua/đặt được khi nhà **đã xây và đúng kiểu** (`VH_IT[].sp`); kiểu nhà không đổi được nên không lẫn bộ. Giá tăng theo hạng kiểu nhà (≈36tr → ≈550tr/món).
- Game: tab "VƯỜN & TRANG TRÍ" có mục "★ BỘ ĐẶC BIỆT · <kiểu nhà>"; bảng kiểu nhà (đất trống & tab NHÀ) liệt kê tên bộ riêng. Admin: bảng giá vật phẩm gồm 76 món, nhóm "★ Đặc biệt · <kiểu nhà>". Không cần SQL.

## z101 — Trình thiết kế bố cục villa (admin)
- Admin › SỰ KIỆN › QUẢN LÝ BĐS VILLA: nút mở `index.html?vhdesign=1`. Chọn kiểu nhà + 1/2/3 tầng, kéo nhà trên đất, vẽ khung slot (chế độ VẼ KHUNG), kéo thả vật phẩm từ bảng vào khung, chỉnh số/phím mũi tên, lưới snap. Bản nháp lưu localStorage; XUẤT JSON gửi lại để hard-code.
- Game đã hỗ trợ `VH_LAY[styleId]={h:[dx,dy],s:[[x,y],...]}` (mặc định rỗng = bố cục cũ). Không cần SQL.

## z102 — Master Layout
- Trình thiết kế có chế độ MASTER LAYOUT (cấu trúc chung mọi kiểu nhà) và RIÊNG KIỂU NÀY (tách riêng, hoặc DÙNG MASTER để bỏ riêng). Game: `VH_LAY.M` là mặc định chung, `VH_LAY[id]` ghi đè. XUẤT TẤT CẢ gồm key M. Không cần SQL.

## z103 — Gắn thử item & chụp ảnh promote
- Trình thiết kế: bấm 1 món rồi bấm khung để gắn nhanh (hoặc kéo thả), GẮN NGẪU NHIÊN / GẮN MÓN ĐANG CẦM VÀO MỌI SLOT TRỐNG, GỠ HẾT MÓN; ẨN KHUNG/LƯỚI, NỀN TRONG SUỐT, TẢI ẢNH PNG ×3–×8. Không cần SQL.

## z104 — Tuyết không che lối đi + 2 cầu mỗi lô
- Tuyết nền (xmWalk/xmKeep) không phủ đại lộ vào cổng, biển chỉ đường, cổng bảo vệ, lối đi chính khu villa, cầu, lối vào và bảng từng lô.
- Mỗi lô villa có 2 cầu gỗ bắc qua kênh (cầu cũ ở hy+22 và cầu mới ở y0+67, có thêm lối lát đá). Không cần SQL.

## z105 — Ngủ ngầm khi tắt tab / thoát app
- Đang ngủ mà chuyển tab: khi quay lại cộng bù năng lượng theo thời gian thực (rate × giây vắng, tối đa 12h) rồi toast.
- Thoát hẳn app: state lưu thêm `sl:{t,r}` (mốc + tốc độ hồi/giây); lần đăng nhập sau cộng bù tới 100
## z106 — Thời gian xây nhà theo tầng
- Mỗi tầng xây mất thời gian: trung bình **3 ngày game/tầng** (1 ngày game = CFG.DAY = 60 phút thật), tầng/kiểu đắt hơn thì lâu hơn: `ngày = TB × (0.6 + 0.4 × giá/giá TB)` nên trung bình toàn bộ đúng 3.
- Dữ liệu `vh/{n}.bq={to,st,end}` (đang xây tầng `to`). `vhDoc()` tự coi tầng là xong khi hết giờ; client của chủ nhà ghi `f=to, bq=null` (tick 5s) + thông báo. Không cần SQL (nằm dưới `vh/{n}`).
- Đang xây: không nâng thêm tầng/đổi kiểu; công trường (giàn giáo, cần cẩu, thanh tiến độ) hiện trên lô; bảng giá hiện cột Thời gian; admin chỉnh `vhP.bd` (TB ngày/tầng) và thấy lô nào đang xây.

## z107 — Master Layout chính thức + khu Vườn
- `VH_LAY.M` hard-code theo thiết kế của admin: nhà dời (+39,−2), **14 slot vật phẩm** (`[x,y,w,h]`), và **khu VƯỜN** `g:[60,68,56,76]` (slot số 10) — nền đất canh tác + biển VƯỜN vẽ sẵn mỗi lô; loại vườn/cây chức năng sẽ bổ sung sau.
- Cửa nhà/lối đi/va chạm/bóng đèn dời theo vị trí nhà master (`vhMo`). Trình thiết kế có nút VƯỜN để đánh dấu khung vườn, nạp sẵn master hiện tại.
- Lưu ý: slot cũ 0–9 đã đổi chỗ, vật phẩm đã gắn vẫn giữ chỉ số nhưng nằm ở vị trí slot mới. Không cần SQL.

## z108 — Xuất file JSON rõ ràng + master khớp JSON admin
- Trình thiết kế: thanh nút cố định trên cùng bên phải: 💾 TẢI FILE JSON (vh-layout.json), 📋 COPY JSON, 📂 NHẬP FILE (nạp lại). `VH_LAY.M` cập nhật đúng theo JSON admin gửi (slot 10 = vườn khớp [60,68,56,76]). Không cần SQL.

## z109 — Bộ Craft & Gen Z (10 vật phẩm vườn mới, id 76–85)
- Nhóm mới `craft` trong bộ trang trí chung: Nấm đèn khổng lồ (mushroomcore, phát sáng ban đêm), Cây chai thủy tinh, Giỏ macramé treo, Vòm đèn dây (fairy lights, phát sáng), Chậu lốp xe pastel (upcycle), Sofa pallet cozy, Bảng phấn vẽ tay, Chuông gió tre & vỏ sò, Chồng chậu gốm vẽ tay, Terrarium vòm kính (phát sáng nhẹ). Giá 24–72 triệu, chỉnh được ở admin (bảng giá vật phẩm). Không cần SQL.

## z110 — Biểu tượng Gen Z Việt (10 vật phẩm, id 86–95)
- Nhóm `viet`: trend Việt (xấu lạ, cây hot, cà phê muối, blind box, Tết, mèo thần tài, bottle flip, máy ảnh 2016) được làm thành tượng/vật trang trí vườn: Tượng gà cao su gào thét, Luống rau củ biết cười, Cổng mặt nạ cá xanh, Kệ cây hot, Ly cà phê muối khổng lồ (sáng đêm), Tháp chai bottle flip, Tủ kính blind box, Cây quất Tết & câu đối, Mèo thần tài đèn lồng (sáng đêm), Máy ảnh 2016 (sáng đêm). Giá 30–120 triệu, admin chỉnh được. Không cần SQL.

## z111 — Chỉnh 3 biểu tượng Gen Z Việt
- id 86: Tháp 3 gà cao su ốm đu nhau (tháp cao 3 con); id 90: Vòi nước cà phê muối (ly có quai, vòi phun cà phê, đá bay, sáng đêm); id 92: Tháp tủ blind box (tủ kiểu tháp chùa 3 tầng, hộp "?" trên đỉnh). Giá giữ nguyên. Không cần SQL.

## z112 — Tượng vàng gà la hét (id 96, 80 triệu)
- Vật phẩm động đầu tiên (`anim:'spin'`): xoay liên tục (co giãn ngang theo cos, mặt sau tối), cứ ~5,2 giây hét một lần: mở miệng + sóng âm + tiếng squeak (to dần khi người chơi lại gần, trong 230px). Không cần SQL.

## z112 — Tượng vàng gà la hét (id 96, 80 triệu)
- Vật phẩm vẽ động: xoay liên tục (lật ngang theo cos, mặt sau tối hơn) và cứ ~5 giây hét: mở miệng + sóng âm, kèm tiếng kêu (beep trượt tần số) nếu người chơi trong ~230px, to nhỏ theo khoảng cách. Cờ `anim:'spin'` + `d2` (khung mở miệng) trong VH_IT. Không cần SQL.

## z113 — Mùa Noel: nhạc, ông già Noel tặng quà, bớt khách/nhân viên
- Nhạc nền đổi sang Noel khi `xmOn()` (đến hết 10/1/2027, tắt bằng `config/xmas=0`): Jingle Bells + Deck the Halls, chuông xe trượt tuyết.
- Ông già Noel cưỡi tuần lộc bay ngang map ngẫu nhiên (80–170s/lượt, thưa hơn nếu đã hết quà), thả quà xuống người chơi gần nhất: tiền 50–300k, +20–45 năng lượng, hoặc item Thương Xá ≤ 3 triệu. Mỗi người tối đa **2 quà/ngày** (ngày lịch theo máy người chơi), lưu `players/{uid}/state/xg`.
- Giảm NPC: nhân viên resort mặc định 2→1, khách nghỉ dưỡng 2→1, bot offline 16→8 (config/npc của admin vẫn ghi đè). Không cần SQL.

## z114 – 3 villa giá thấp (Việt Nam)
- Thêm 3 kiểu villa mới (id 14–16), 1–3 tầng, giá rẻ nhất khu: **Villa bánh mì thịt Việt Nam** (1,15/1,45/1,68 tỷ), **Villa Bitexco** (1,30/1,65/1,77 tỷ), **Villa Cafe Phin** (1,20/1,50/1,72 tỷ).
- Mỗi kiểu có 4 vật phẩm đặc trưng (xe bánh mì, mô hình Bitexco, phin cà phê khổng lồ…), hạng 0–2, hiệu ứng riêng, nội thất riêng.
- Không cần chạy SQL.

## z115 – Sửa bản đồ nhỏ bị crop
- Thẻ bản đồ giới hạn theo chiều cao màn hình (cuộn được), canvas co theo `100dvh`, không còn tràn mất tiêu đề và hàng villa biển phía trên.

## z116 – Cây Liên Minh: kênh Sức khoẻ + hạt Sâm Ngọc Linh
- Thêm kênh buff thứ 6 **Sức khoẻ** (♥, tối đa 30%): giảm số lần buồn đi tiểu/ị (đồng hồ vệ sinh chạy chậm lại) và tăng thời gian chịu (thời gian tìm toilet ×(1+2×buff)).
- Hạt mới **Sâm Ngọc Linh** (18tr): điểm gốc Sức khoẻ 3 + Năng lượng 1, ưa Sức khoẻ/Năng lượng, kỵ Tiền, kênh Sức khoẻ mạnh ×1,5 (tới −45% lần đi, +90% thời gian chịu). Quả đỏ hình trái tim, rễ củ lộ trên đất.
- Thế Giới Thụ nay cân bằng 6 kênh (cây đã trồng giữ nguyên điểm). Không cần SQL.

## z117 – Làm lại toàn bộ hình 7 cây Liên Minh
- Mỗi cây có silhouette riêng, vẽ theo ý tưởng cây gốc + điểm mạnh: Dừa Vàng (cọ cao, thân vòng vàng, xu treo), Anh Đào (cây hoa xoắn, cành rủ, cỏ bốn lá), Thông Gió (tầng thông bị gió thổi, cờ xanh, vệt gió), Sồi Chiến (thân vạm vỡ, khiên, kiếm, cờ chiến), Bồ Đề (tán lá tim, rễ trụ, hào quang, hoa sen), Sâm Ngọc Linh (củ sâm người, tán lá chân vịt, chùm quả đỏ), Thế Giới Thụ (thân đôi xoắn, tán thiên hà, vành quỹ đạo 6 viên ngọc).
- Kích thước theo từng cây (dừa cao ~195, thế giới thụ ~205), 4 giai đoạn theo cùng bộ vẽ. Quả theo kênh vẫn hiện trên tán. Không cần SQL.

## z118 – Mỗi cây 1 kênh sở trường +12%
- Mỗi hạt có 1 kênh vượt mức tối đa của các cây khác 12% (hằng `LM_SIG`/`boost`): Dừa Vàng→Tiền 8,96%, Anh Đào→May mắn 33,6%, Thông Gió→Tốc độ 16,8%, Sồi Chiến→Khổng Lồ ×1,28, Bồ Đề→Năng lượng 33,6%, Sâm Ngọc Linh→Sức khoẻ 33,6% (trước là +50%), Thế Giới Thụ→kênh đang cao điểm nhất.
- Bảng chọn hạt hiển thị dòng "Sở trường". Không cần SQL.

## z119 – Thế Giới Thụ không còn bonus +12%
- Thế Giới Thụ là cây cân bằng nên không có kênh sở trường (chỉ 6 cây còn lại có +12%).

## z120 – Khu villa: tiếp khách, giường 2–4, bảng tên diecut, về nhà
- **Tiếp khách:** mời bạn về nhà (tối đa 3 khách). Khách tham quan, dùng toilet nhà chủ và ngủ ké trên giường còn trống (cùng tầng). Khách trả phí theo lượt thẳng cho chủ qua `gifts/{chủ}` (cờ `vhf` = v/s/w), chủ nhận thông báo và cộng dồn thống kê `vh/{lô}/gs` (số lượt, tổng thu).
- **Phí do chủ đặt** (tab MỜI KHÁCH, trường `vh/{lô}/gf`): vào tham quan tối đa 1tr (mặc định 100k), ngủ ké tối đa 3tr (mặc định 300k), toilet tối đa 1tr (mặc định 100k). Hằng `VH_GFC`/`VH_GFD`.
- **Phòng ngủ tối đa 4 giường** (`VH_MAXBED`, chỉ chặn mua thêm, nhà cũ giữ nguyên). Đồng bộ giường đang nằm qua `pos/{uid}.vs`.
- **10 loại giường**, thời gian hồi đầy 0→100% từ 30s đến 3s, giá tăng theo tốc độ: đơn 30s/48tr, tầng 26s/72tr, đôi 22s/108tr, mây 18s/160tr, king 15s/240tr, nệm nước 12s/340tr, hoàng gia 9s/520tr, từ tính 6s/800tr, vàng 4s/1,2 tỷ, mây thần tiên 3s/2 tỷ (giường đơn/đôi/king cũ được đổi tốc độ cho khớp thang mới).
- **Bảng tên diecut:** tối đa 15 ký tự, 8 kiểu (vàng, inox, neon hồng, neon xanh, gỗ, đen viền vàng, đồng cổ, cầu vồng), 5tr mỗi lần lưu, lưu ở `vh/{lô}/pl`, đặt trước nhà.
- **Nút VỀ NHÀ** trong MENU: dịch chuyển tới cửa villa, cooldown 10 phút (lưu localStorage). Không cần SQL.

## z121 · 8 xe đặc biệt + đẩy xe + giảm phạt
- Xe mới (VINH PHÁT): Tank Top (V2, chậm ×1.05, bắn cực mạnh), Sầu Riêng (V2, rớt sầu riêng, bắn sầu riêng), Ba Gác (V1), Honda Vision (V1), Đám Mây Tinh Hoa (V3, miễn kháng tông, không súng), Nải Chuối Cau (V2, bắn chuối, ×3 vs Khỉ Đột), Bus Phương Trang (V3, bay, pin cháy ×6 khi bay, tông đền ×3), Ghế Massage Di Động (V2, hồi năng lượng, không gây thương).
- Xuống xe đẩy bộ (phím X / nút): tốc độ .6 như hết pin, không tông ai, không bắn; đồng bộ mạng cờ `vp`.
- Phạt tông cao nhất giảm 20tr → 15tr.
- Không cần chạy SQL.

## z122 · CyberSun & CyberShade (V3) + Tự lái
- CyberSun (85tr): xe thép góc cạnh, mặt trời trên nóc. Ban ngày không tốn pin, ban đêm cháy pin ×3, tốc độ 2.2.
- CyberShade (92tr): đom đóm trên nóc, đèn pha. Ban ngày cháy pin ×0.7, ban đêm không tốn pin và sạc ngược +2/s, tốc độ 2.4.
- Nút/phím G "TỰ LÁI": tự đi qua các khu chính rồi về VINH PHÁT, bấm phím di chuyển để dừng, hồi 2 phút.
- Không cần SQL.

## z123 · Ghế Massage Di Động thiết kế lại
- Vỏ đen bóng, da nâu, viền vàng hồng, ngả lưng, con lăn bắp chân, màn hình trên cần. Không súng, không bắn.
- Không cần SQL.

## z124 · Sửa mất xe khi đỗ sạc ở máy khác
- Lỗi: đỗ xe vào ổ sạc (máy chủ ghi nhận) nhưng lưu nhân vật bị bỏ lỡ (tab/máy bị khoá), máy kia vẫn thấy xe "đang lái", không lấy ra được.
- Sửa: `avDockCheck` đồng bộ ngược từ ổ sạc trên máy chủ (mỗi 6 giây và mỗi lần ổ sạc đổi): nếu ổ của mình có xe mà nhân vật chưa ghi nhận thì gắn lại dock, bỏ trạng thái đang lái, nút LẤY XE hoạt động.
- Không cần SQL.

## z125 · Sửa giao diện điện thoại
- Bấm nhiều trên màn hình không còn hiện popup Copy/Writing Tools (chặn chọn chữ, menu giữ, double-tap ngoài ô nhập).
- Ẩn huy hiệu "Powered by Netlify" che nút bấm (nếu còn: tắt trong Netlify > Site configuration).
- Không cần SQL.

## z126 · Ẩn mạnh hơn huy hiệu Netlify
- Ẩn mọi phần tử lạ do bên ngoài chèn vào body (custom element / shadow DOM / fixed sát đáy) và tắt chạm của chúng; quét 0,7s/lần.

## z127 · 12 kiểu tóc mới, tóc giữ lâu ×3, shop xếp theo giá
- Thêm 12 kiểu tóc tạo hình ở Hair Salon Tóc Thề: Nam: Cây Thông Noel, Rồng Thiêng, Cây Chuối, Núi Lửa, Bánh Mì Baguette, Kem Ốc Quế. Nữ: Tai Thỏ Dài, Medusa Rắn, Hoa Sen, Bạch Tuộc, Hoa Hướng Dương, Phượng Hoàng Lửa. Mỗi kiểu có 3 góc nhìn (trước, sau, nghiêng). Tổng 15 kiểu nam, 15 kiểu nữ.
- Thời gian giữ tóc ×3 cho mọi kiểu (tóc đã làm trước đó giữ nguyên hạn cũ).
- Shop thú cưng và thời trang xếp giá thấp đến cao.
- Không cần SQL.

## z128 · Phượng Hoàng chỉ bắn trong tầm gần
- Tầm bắn quái 480 → 260, tàu hải tặc 620 → 300.
- Không cần SQL.

## z129 · Hạn mức gửi tiết kiệm 500tr
- `BANK_CAP` 300tr → 500tr (tổng số dư gửi tối đa). Không cần SQL.

## z130 · Sàn Đầu Tư (chứng khoán Bò & Gấu)
- Toà nhà nhỏ nằm ngay **phía trên Techcombank**: tượng **Bò vàng** và **Gấu vàng** hai bên, **đồng xu vàng xoay** trên nóc, bảng điện chạy mã. Bấm vào để mở sàn.
- **17 mã**: 13 minigame (COCO Dừa Rơi, SURF Lướt Sóng, CRAB Đập Cua, GULL Hải Âu Vượt, BFSH Cá Nuốt Cá, FISH Câu Cá, BAR Pha Chế, DIG Săn Kho Báu, CAST Lâu Đài Cát, SPY Tình Báo, DARK Pháp Thuật Hắc Ám, BROM Đua Chổi, TURT Đua Rùa) + 4 cửa hàng (XE Showroom Xe, PET Thú Cưng, FASH Tiệm Quần Áo, HAIR Tiệm Tóc). Mỗi mã ghi rõ tên mã, loại (MINIGAME / CỬA HÀNG) và tên game/cửa hàng.
- 1 phiên = 1 ngày game (60 phút thật). Cuối ngày hệ thống **chốt lời/lỗ**, cộng dồn vào vốn của từng mã cho tới khi người chơi **bán/rút**. Tối đa **300 triệu** vốn, tối thiểu 1 triệu/lệnh. 10% cuối phiên là **chốt sổ** (ngưng khớp lệnh).
- Luật lên xuống: `r = −0,4% + 3%·tanh((người chơi mã đó − trung vị)/…) + nhiễu(σ theo rủi ro ★) + sự kiện sập/bơm (xác suất 2%·★)`, kẹp ±15%. Hoàn toàn xác định theo (mã, ngày) nên mọi máy ra cùng kết quả; giá chốt được ghi 1 lần vào `stk/<ngày>/px/<mã>`.
- Hoạt động: chơi minigame / mua xe, thuê, sạc / mua thú / mua đồ / làm tóc / cược rùa → ghi `stk/<ngày>/act/<mã>/<uid>` (mức 1-3).
- Danh mục lưu trong `players/<uid>/state.stk`, tính vào Tổng tài sản. Sàn có hiệu ứng tiền/đồng xu rơi, bò-gấu động, biểu đồ nhỏ từng mã.
- **Cần chạy SQL**: `sql-cu/supabase-update-stock.sql` (thêm luật `stk` vào `rt_can`).

## z131 · Sàn Đầu Tư: danh mục, lịch sử, toà nhà thấp hơn
- Toà nhà thu nhỏ (×0,78) cho thấp lại; đồng xu, bảng điện, nhãn dời theo.
- Giá mỗi mã là chỉ số tuyệt đối (gốc 1000 từ ngày `STK_E0`), chuỗi theo lợi suất từng phiên. Mỗi lệnh mua là 1 **lô** `{id,c,t,e,a}` (e = giá mua) nên mỗi lô có giá vốn, lãi/lỗ riêng; giá trị lô = a·giá nay/e.
- Tab **DANH MỤC & LỊCH SỬ**: tổng lời đang giữ, tổng lỗ đang giữ, ròng, đã chốt cộng dồn, tổng tất cả; từng mã có giá vốn TB (bình quân gia quyền theo số đơn vị), giá nay, lãi/lỗ; mở mã để xem từng lô và **bán từng lô**; lịch sử mua/bán/chốt phiên (80 dòng gần nhất).
- Bán theo mã đi theo thứ tự lô cũ trước (FIFO). Dữ liệu cũ (p/b) tự chuyển sang lô. Không cần SQL mới.

## z132 · Sàn Đầu Tư: thị trường tự vận hành
- Công thức giá mỗi phiên: `r = −0,4% + hút khách + xu hướng thị trường chung + xu hướng nhóm (minigame/cửa hàng) + sức mua toàn đảo + nhiễu + sự kiện`, kẹp ±15%.
- Xu hướng chung/nhóm là chuỗi ngẫu nhiên có hạt giống theo ngày (mượt 6 ngày), **không cần ai online**; sức mua toàn đảo = tổng hoạt động hôm nay so với trung bình 7 ngày. Mọi máy tính ra cùng kết quả. Không cần SQL mới.

## z133 · Sửa lỗi chuyển danh mục z130 → z131
- Lô chuyển từ bản z130 trước đây được gán giá mua = giá hôm nay nên mất lãi/lỗ của các ngày đã qua (toast báo lãi nhưng danh mục hiện 0). Nay lô chuyển dùng giá tại ngày chốt cuối (`s.d`), và các lô đã chuyển sai (`id` bắt đầu bằng `m`, chưa có cờ `fx`) tự được tính lại bằng cách dò ngày gốc khớp với khoản lãi đã báo (`s.l.v`). Không cần SQL.

## z134 · Sàn Đầu Tư: gọn giao diện, giấu cơ chế
- Bỏ đoạn giải thích luật; chỉ còn kết quả phiên gần nhất + hạn mức vốn. Bỏ số người chơi/sức hút khỏi danh sách và chi tiết mã (cơ chế giá không lộ cho người chơi).

## z135 · Tuyết: nhẹ nền, dày trên mái
- Tuyết nền giảm còn ~16% độ phủ cũ, **né đường gỗ/cầu** (lấy mẫu màu nền `xmWood`), nhiều lớp shade (lõi sáng/trung/bóng, viền dưới xanh nhạt).
- Tuyết mái nhà (bungalow, khách sạn, villa) dày hơn ×1,35, có 3 lớp shade.

## Admin: tab TÀI CHÍNH
- Tab mới **TÀI CHÍNH** trong `admin.html` (không đụng game, không cần SQL): KPI ngân hàng + sàn; bảng **theo mã** (giá, % phiên trước, số người giữ, vốn, giá trị, lãi/lỗ, số người chơi hôm nay), **thành viên đầu tư** (vốn, giá trị, lãi/lỗ giữ, đã chốt, tổng), lời nhất/lỗ nhất, **ngân hàng theo kỳ hạn** (lãi suất, số sổ, tiền gửi, lãi phải trả), **người gửi nhiều nhất** (số sổ, lãi dự chi, sổ đã đến hạn).
- Giá mã ở admin tính từ giá chốt `stk/<ngày>/px` đã ghi trên máy chủ (ngày chưa có giá chốt tính 0%), nên có thể lệch nhẹ so với game cho tới khi có người mở game chốt ngày đó.

## z136 · Cân bằng Lặn Biển
- Giá thu mua mọi món lặn (cá, vàng, ngọc, rương, ảnh quái vật) và bảng sưu tầm ×0,25 (`DV_VS`).
- Trần thu nhập theo thời gian: tối đa `DV_RATE = 200tr / 3600s` cho mỗi giây lặn (~200tr cho 1 giờ lặn liên tục, cần nạp oxy ở trạm). Lên bờ sớm mà nhặt vượt trần thì phần dư bị cắt, hiển thị "Giới hạn thu mua theo thời gian lặn".

## z137 · Kho báu dưới biển hiếm
- `DV_CHEST=0,05`: rương tàu đắm 5-6% mỗi tàu (trước 70-90%), rương phụ 1,5%, rương rải rác 5% mỗi điểm (trước 100%), rương Draken 10% (trước 100%). Quái vật Draken và ảnh quái vật vẫn còn.

## z138 · Biểu đồ mã 24 phiên
- Giá chốt mỗi phiên lưu ở `stk/<ngày>/px/<mã>` = `{r, w, n, p}` (r = % phiên, p = giá sau chốt; bản cũ chỉ có r). Biểu đồ giá tính chuỗi từ r nên mọi phiên cũ đều vẽ được.
- Game: bấm vào mã (tab Thị trường) hoặc mã đang nắm (tab Danh mục) → biểu đồ đường + cột % của 24 phiên gần nhất. Admin → tab Tài chính: bấm hàng mã để mở biểu đồ. Không cần SQL mới.

## z139 · Lặn biển +30%
- `DV_VS` 0,25 → 0,325 (giá thu mua) và `DV_RATE` 200tr/giờ → 260tr/giờ (trần theo thời gian lặn).

## z140 — Lặn biển: 15 loại cá, giá 500k–5tr, càng xa càng đắt
- 15 loại cá, giá thu mua thật (không nhân hệ số): Cá cơm 500k, Cá hề 600k, Nơ Hồng 750k, Phao Bơi 900k, Cá ngừ 1,1tr, Bồn Cầu 1,3tr, Cao Bồi 1,6tr, Đầu Bếp 1,9tr, Kính Râm 2,2tr, Đèn lồng 2,6tr, Quý Ông 3tr, **Cá Tầm 3,5tr (mới)**, Mè hố 4tr, Vương Miện 4,5tr, Vây tay cổ đại 5tr.
- Cá đắt chỉ xuất hiện khi bơi ra xa (x0: 0 / 1200 / 4000 / 6500 / 9000 px) kèm giới hạn độ sâu; vùng xa có cá đắt xuất hiện nhiều hơn, cá rẻ giảm; cá cơm không còn đi thành đàn lớn.
- Trần thu nhập: tối đa 120tr mỗi lần lặn (≈15 phút, 120tr/900s theo thời gian lặn). Kho báu/ảnh quái vật vẫn ×0,325.
- Không cần SQL.

## z141 — Brochure kiểu nhà + ô đất cây liên minh rộng hơn
- Khu Villa riêng: bấm vào thẻ kiểu nhà trong danh sách mở brochure (phong cách, câu chuyện thiết kế, điểm nhấn, bộ nội thất riêng, dành cho ai, bảng giá xây + đất lô đang xem). Dữ liệu ở `VH_BR`.
- Vườn Cây Liên Minh: ô đất 133×84 → 180×122, giãn hàng/cột, gốc cây hạ thấp để cây không lấn ra ngoài. Không cần SQL.

## z142 — 2 nhà vệ sinh 1 người
- Thêm WC5 (góc phải trên gần biển cạnh Trung tâm đua rùa, ~2440,560) và WC6 (góc trái trên gần biển cạnh khu trò chơi, ~150,620): mỗi nhà 1 buồng, dùng chung hệ thống hàng chờ/WC công cộng (NPC và người chơi tự chọn WC gần/ít người nhất; mũi tên chỉ đường cũng tính 2 WC mới). Không cần SQL.

## z144 — Villa mới: Opal Tower
- Kiểu nhà #18 "Opal Tower" (tháp văn phòng kính xanh mặt dựng chéo + toà phụ xám), tổng xây 3 tầng = 3,5 tỷ (1,05 / 1,18 / 1,27 tỷ), rẻ nhất bảng giá, đứng đầu danh sách.
- Chữ 3D xoay "OPAL TOWER" (nhiều lớp đùn, xoay quanh trục Y) vẽ động trên đỉnh nhà (`vhOpalSign`).
- Bộ phụ kiện agency riêng (4 món): Bảng Brainstorm Post-it, Cúp Sư tử vàng Cannes, Bảng Deadline final_v7, Đèn neon VML (có sáng ban đêm). Có brochure. Không cần SQL.

## z144b — Sửa admin: tab TÀI CHÍNH trống lần mở đầu
- `tab('fin')` gọi `finRender()` trước khi hiện section nên bị thoát sớm (section còn `hidden`) → nội dung trống cho tới khi bấm lần 2. Nay render sau khi hiện section.

## z145 — Admin: trang BẤT ĐỘNG SẢN + thu hồi nhà/giường người vắng quá N ngày
- Tab mới **BẤT ĐỘNG SẢN** (admin): thống kê giường/chỗ, ngưỡng vắng mặt chỉnh được (mặc định **5 ngày thực**, lưu trong trình duyệt admin), cảnh báo đỏ liệt kê từng chủ nhà vắng quá ngưỡng (lần online cuối = `players/<uid>/state.ts`), bảng tất cả nhà & giường (lọc theo loại / chỉ quá hạn) và lịch sử thu hồi (`reclaim/*`).
- Nút **THU HỒI** (từng giường/chỗ) và **THU HỒI TẤT CẢ** (của 1 người) chỉ hiện/chạy khi người đó vắng ≥ ngưỡng. Áp dụng: Bungalow, Villa biển, Khách sạn, Lâu đài.
- Khi thu hồi: xoá `beds/<loại>/<nhà>/<giường>` (hoặc ghế `castle/<tháp>/s/<k>` + tên + tiền đã trả, tháp về trạng thái chưa đủ người), huỷ tin rao bán của chủ ở nhà đó, xoá đồ: nếu nhà không còn ai khác → xoá toàn bộ trang trí/nội thất/bảng tên; nếu còn người ở chung → chỉ xoá đồ của chủ này (nội thất theo giường + đồ `by` trùng tên), đồ chung giữ lại.
- Hoàn tiền = giá giường/chỗ hiện tại (Lâu đài: số tiền đã trả `pp`, mặc định giá tháp) + giá hiện tại của các món đã xoá (admin nhân đôi đồ cao cấp ở villa như trong game). Tiền gửi qua `gifts/<uid>/rv…` `{amount, rev:1, msg}`; người chơi nhận **thông báo trong game** ("Admin đã thu hồi … hoàn …") ngay khi online hoặc lần đăng nhập kế tiếp.
- Không cần SQL mới (admin có toàn quyền ghi). Khu Villa Riêng (lô đất) vẫn dùng nút thu hồi cũ ở tab SỰ KIỆN.

## z146 — Bungalow còn trống nổi bật cho người mới
- Mỗi bungalow còn giường trống có biển xanh nhấp nhô **"TRỐNG 2 GIƯỜNG" / "TRỐNG 1 GIƯỜNG"** phía trên mái + vệt sáng xanh nhịp thở dưới cửa. Bungalow đã đầy hoặc là chỗ của chính mình thì không hiện.
- Bản đồ nhỏ: chấm bungalow còn trống sáng xanh lớn, bungalow đầy xám xanh tối.
- Không cần SQL.

## z147 — Đợt QA toàn diện: sửa lỗi
- **Cược rùa 2 con (chế độ offline/thử nghiệm)**: `b.picks.every(i=o...)` thiếu `=>` làm lỗi khi chốt kết quả → đã sửa. (Chế độ online dùng RPC server nên không bị.)
- Thông báo thu hồi nhà: chỉ chấp nhận khi quà do `from:'admin'` (người chơi không giả mạo được), và toast ≥10s không còn bị cắt còn 3,6s.
- Bảng hướng dẫn: giá Villa/Bungalow/KS hiển thị theo giá thật trong config (trước đó ghi cứng Villa 25tr, thực tế 37,5tr).

## z148 — Chống in tiền: cảnh báo admin + chặn quà vượt số dư
- **Admin › KINH TẾ › "Cảnh báo tiền bất thường"**: so ví hiện tại với lần admin thấy trước (lưu trong trình duyệt admin); cờ đỏ khi ví tăng nhanh hơn ngưỡng (mặc định 1.500 triệu ₫/giờ) hoặc vượt ngưỡng (mặc định 10 tỷ ₫). Cả 2 ngưỡng chỉnh được.
- **SQL mới `sql-cu/supabase-update-gift-guard.sql`** (chạy 1 lần trong Supabase SQL Editor): bọc `rt_can`, người chơi chỉ gửi được quà ≤ 2 × ví đã lưu trên server + 5 triệu ₫. Admin không bị giới hạn. **Chạy lại file này sau mỗi lần chạy file update khác có định nghĩa lại `rt_can`.**
- Hạn chế: ví vẫn do máy người chơi tự báo, nên đây là lớp ngăn + phát hiện, chưa phải chống gian lận tuyệt đối (cần chuyển tiền sang server).

## z149 — Sàn chứng khoán kiểu chuyên nghiệp + sửa lưới lặn + bắn quái đẹp hơn
**Lặn biển:** lưới cá (Space) giờ vẽ sóng đúng cả hướng trái lẫn phải (trước chỉ vẽ hướng phải dù bắt cá vẫn đúng 2 phía).

**Bắn quái (xe + Phượng Hoàng Delulu):**
- Tâm ngắm đỏ xoay quanh quái + đường canh nét đứt khi quái trong tầm (xám nếu xa). Xe tự quay mặt về phía quái khi bắn.
- Đạn canh đầu (lead) theo hướng quái đang đi nên trúng đúng chỗ; mỗi xe vẫn có loại đạn riêng, nay to hơn, có hào quang theo màu và đuôi sáng; có tia lửa nòng.
- Trúng đạn: quái nháy trắng + giật lùi, hào quang, 2 vòng sóng xung kích, 14 tia lửa rơi, vệt sáng; thêm tiếng như cũ.

**Sàn đầu tư:**
- **Giá chạy trong phiên**: dao động quanh giá tham chiếu (TC = giá mở phiên) theo từng mã (mã rủi ro cao dao động mạnh hơn), vào giờ chốt sổ (10% cuối phiên) kéo về giá đóng cửa nên khớp giá mở phiên sau. Biên **trần/sàn ±15%**. Biểu đồ trong phiên có vạch TC/Trần/Sàn và các mức giá lệnh chờ.
- **Loại lệnh**: Thị trường (như cũ) · MUA giới hạn (khi giá ≤ X) · Stop mua (khi giá ≥ X) · BÁN chốt lời (≥ X) · BÁN cắt lỗ (≤ X) · **OCO** (chốt lời + cắt lỗ, chạm cái nào trước thì bán, cái kia hủy). Hiệu lực: trong phiên / 3 phiên / 7 phiên. Tối đa 12 lệnh chờ.
- Lệnh MUA tạm giữ tiền ngay (hoàn khi hủy/hết hạn). Lệnh chỉ khớp khi bạn **đang online**, ngưng khớp ở giờ chốt sổ. Khớp xong có thông báo + ghi vào "Lệnh đã khớp".
- Tab mới **LỆNH CHỜ** (danh sách + nút HỦY + lịch sử lệnh khớp). Lệnh lưu trong `players/<uid>/state.stk.o`, không cần SQL.
- Lưu ý: giá hiện tại của mã giờ là giá trong phiên, nên giá trị danh mục thay đổi liên tục; lãi/lỗ chốt cuối phiên vẫn tính như cũ.

## z150 — Phượng Hoàng Delulu: vung cánh bung loạt cầu lửa
- Khi quái trong tầm (260px), Phượng Hoàng **vung cánh nhanh** (animation cánh gấp đôi tốc độ ~1 giây) kèm 7 vòng cung cầu vồng quét ra hai bên, rồi **bắn loạt 7 quả cầu lửa 7 màu** (đỏ, cam, vàng, lục, lam, tím, hồng) toả quạt về phía quái, mỗi quả có đuôi sao chổi và nổ cánh hoa lửa riêng khi trúng.
- Sát thương **mỗi loạt = 7 × 5 = 35 (nhân sức mạnh liên minh)**, hồi chiêu 2,2s (trước: 6 sát thương mỗi 1,4s) ⇒ gấp ~3,7 lần DPS cũ. Số sát thương từng quả + dòng 🔥 tổng loạt hiện trên đầu quái, quái rung mạnh.
- Cầu lửa dùng chế độ trộn sáng khi ban đêm, ban ngày vẽ đặc để không bị chói trắng. Hải tặc (PIR) vẫn bị bắn đơn như cũ.

## z151 — Lặn biển: hiện rõ trần thu mua, cảnh báo trước khi lên bờ
- Nguyên nhân báo cáo "câu ~50tr chỉ nhận 20tr": trần thu mua theo thời gian lặn (`min(120tr, thời_gian × 133.333₫/giây)`) đang hoạt động đúng, nhưng HUD chỉ hiện giá trị túi nên người chơi không biết. Lặn ~150 giây có trần ≈20tr, phần dư 28tr bị cắt (dòng "Giới hạn thu mua theo thời gian lặn" ở màn kết thúc).
- HUD túi giờ hiện thêm dòng **"trả ≤ X"** (xanh) hoặc **"TRẦN X"** (đỏ khi giá trị túi đã vượt trần).
- Bấm E lên bờ khi túi vượt trần: hiện cảnh báo (giá trị túi, hạn mức hiện tại, phần sẽ mất, số giây cần lặn thêm), **bấm E lần nữa trong 8 giây mới lên bờ**.
- Không đổi công thức trần; không cần SQL.

## z152 — Lặn biển: bỏ trần thu mua
- Xoá hẳn trần thu nhập theo thời gian lặn (`min(120tr, t×133.333₫/giây)`): lên bờ nhận **đủ 100%** giá trị túi (cá, kho báu, ảnh quái vật).
- Bỏ dòng "trả ≤/TRẦN" trên khung túi và cảnh báo khi bấm E lên bờ (z151). Giới hạn còn lại là sức chứa túi và oxy.
- Không cần SQL.

## z153 — Lặn biển: thu nhập mỗi lượt ×2
- Hằng số `DV_X=2`: **giá cá nhân đôi** (1tr → 10tr; cá cơm 1tr, cá ngừ 2,2tr…), **kho báu/vật phẩm và ảnh quái vật nhân đôi** (hệ số `DV_VS` .325 → .65). Cả thu nhập trung bình mỗi lượt lặn ≈ ×2 vì tốc độ xuất hiện cá, sức chứa túi và oxy giữ nguyên.
- Bảng sinh vật/kho báu trong menu tự hiện giá mới. Thông báo "HIẾM!" nâng ngưỡng theo hệ số (≥8tr).
- Chỉ đổi lặn biển; câu cá thuyền, minigame câu cá và các nguồn thu khác không đổi. Không cần SQL.

## z154 — Chứng khoán: pha tăng 24h
- `STK_BULL` (index.html): 24 phiên liên tiếp (mỗi phiên = 1 giờ) từ 16:00 UTC 19/11/2026 (≈23:00 giờ VN). Mỗi phiên lệch dương ≈ +0,7–1,2% (hệ số riêng từng mã), nhiễu ngẫu nhiên giảm còn 40%, sự kiện đột biến giảm một nửa, mỗi phiên bị chặn ±5%. Vẫn có phiên đỏ và mã đỏ.
- Mô phỏng 17 mã: trung bình ≈ +23%, đa số +7..+35%, vài mã nhỉnh hơn 40% hoặc gần đi ngang. Chỉ ảnh hưởng phiên tương lai. Đổi mức tăng: sửa `g`; tắt: `n:0`.
- Đã sửa trùng tên hàm: dùng `stkUpRun` (đã có sẵn `stkBull` vẽ linh vật bò).

## z155 — Sửa: bảng đặt lệnh chứng khoán tự thu lại
- Bấm vào ô nhập giá / chữ / khoảng trống trong khung đặt lệnh (`.stkdet`) bị lan lên dòng cổ phiếu (`data-sc`) nên khung tự đóng. Giờ bấm trong `.stkdet` thì bỏ qua; chỉ bấm vào dòng tiêu đề mới đóng/mở.

## z156 — Danh mục: nút "ĐẶT LỆNH BÁN"
- Tab DANH MỤC & LỊCH SỬ, mở một mã đang giữ → thêm nút `data-go-od` chuyển sang tab THỊ TRƯỜNG, mở sẵn mã đó với phiếu BÁN · Chốt lời · hiệu lực 3 phiên · khối lượng HẾT (đổi sang cắt lỗ / OCO bằng các nút loại lệnh).

## z157 — Chứng khoán: báo rõ giờ chốt sổ
- Khi phiên còn <10% (6 phút cuối) các nút đặt lệnh bị khóa; thêm dòng đỏ trong phiếu lệnh (`.stkhalt`) báo "ĐANG CHỐT SỔ" kèm đồng hồ đếm ngược đến phiên mới.

## z158 — Admin: ẩn nhân vật khỏi bảng xếp hạng
- Admin → tab THỬ NGHIỆM → thẻ "ẨN KHỎI BẢNG XẾP HẠNG": chọn nhân vật, bấm ẨN (ghi `config/rankHide/<uid>=1`), có nút BỎ ẨN. Không cần SQL.
- `rankList()` bỏ các uid trong `rankHide` khỏi bảng của người khác; chính người đó cũng không thấy mình trong bảng (z161). Chỉ ẩn bảng xếp hạng, không đổi tiền hay dữ liệu.

## z159 — Chống mất tiến trình khi máy chủ lỗi
- `supabase-shim.js` `write()`: ghi thất bại thì tự thử lại tới 9 lần (1s→8s), bản ghi cũ không ghi đè bản mới (số phiên bản theo đường dẫn); chỉ bỏ cuộc khi bị từ chối quyền.
- `window.VMLNet.pending()/failed()`: game hiện cảnh báo đỏ mỗi 20s khi chưa lưu được và hỏi lại khi F5/đóng trang nếu còn dữ liệu chưa gửi (`beforeunload`).
- Thưởng giết quái lưu ngay (`NET.saveT=0`) thay vì đợi chu kỳ 10s.

## z160 — Lưu nhanh hơn
- Chu kỳ lưu tự động 10s → **4s**.
- Tiền thay đổi (kiếm hoặc tiêu) thì lưu ngay trong tối đa ~1s (giới hạn 1 lần/giây để không dồn tải khi tiền nhảy liên tục).

## z161 — Ẩn BXH: ẩn luôn trong bảng của chính người đó
- `rankList()`: nhân vật nằm trong `config/rankHide` cũng không tự xuất hiện trong bảng của mình; `poorF()` trả 0,5 khi không có trong bảng.

## z162 — Cổ phiếu 10 ngày tăng + chống lệch ví/biệt thự khi máy chủ lỗi
- `STK_UP10`: 10 phiên liên tiếp từ 17:00 UTC 23/11/2026 (00:00 giờ VN 24/11), mỗi mã tăng 9–11% mỗi phiên, không có phiên đỏ (cộng dồn ≈ ×2,6). Đổi mức: `g`; tắt: `n:0`. Phiên đang chạy không đổi.
- Báo lỗi: nếu việc ghi bị máy chủ từ chối hoặc lỗi mạng, game hiện cả nội dung lỗi và gửi `errlog` (admin xem ở tab Lỗi). `VMLNet.err()`.
- Mua đất/xây/nâng tầng Villa: **trừ tiền → lưu ví (đợi xác nhận) → rồi mới ghi lô đất**. Không lưu được ví thì hủy giao dịch, tránh tình trạng có nhà mà ví không bị trừ.
- Lưu theo thay đổi tiền: giới hạn 1 lần / 2,5s (giảm tải).

## z163 — Sửa: đăng nhập máy khác mất quyền chủ Villa
- Nguyên nhân: `rt_move_player` (đăng nhập tài khoản / nhập mã đồng bộ) chỉ chuyển beds, duels, castle, lm nên `vh/*` (Villa), vhlog, market, offers, invites, tb, deco vẫn giữ uid cũ → trên máy mới game coi chủ nhà là "khách" (không có nút quản lý).
- `sql-cu/supabase-update-move-vh.sql`: (1) thay `rt_move_player` chuyển đủ các mục trên; (2) sửa các Villa "mồ côi" (chủ là uid không còn nhân vật) sang nhân vật cùng tên khi khớp đúng 1 người. Chạy 1 lần; không đụng rt_can.

## z164 — Tiệm tóc: 8 kiểu tóc NOEL (7 ngày thật)
- `XMS` (index.html, sau `HSTY_BY`): x1 Cây Thông Đèn Lung Linh · x2 Tóc Kèm Nón Noel · x3 Sừng Tuần Lộc Chuông Vàng · x4 Món Quà Diệu Kỳ · x5 Cây Thông Cao To · x6 Mây Bồng Bềnh Tuyết Rơi · x7 Xe Santa Chở Quà · x8 Tóc Hát Carol (nốt nhạc bay). `g:'x'` = dùng cho cả nam lẫn nữ.
- Hiện ở khung "🎄 NOEL GIỚI HẠN" **đầu danh sách** tiệm tóc (viền vàng + nhãn NOEL). Hạn dùng `ms = 7 * 86400000` (7 ngày THẬT, không theo ngày game): `P.hair.e = w + st.ms`.
- `drawHairdo` hỗ trợ màu cố định (phần tử thứ 5 là chuỗi màu), `hdTw` vẽ hiệu ứng lấp lánh / đèn nháy / tuyết rơi / nốt nhạc quanh tóc.
- Giá sửa được trong admin (Cửa hàng → Salon tóc → "Kiểu NOEL"). Nhuộm màu và phụ kiện dùng bình thường (nhuộm đổi màu phần tóc/hộp quà/cây, phần trang trí giữ màu cố định).

## z165 — Tóc Noel giảm 50%
- Giá 8 kiểu tóc Noel giảm một nửa (1,5tr–4tr). Sửa trong `XMS` (`p`) và bảng giá admin.

## z166 — Chứng khoán tăng 2% mỗi ngày game
- Dùng lại `STK_UP10`: 24 phiên liên tiếp từ 04:00 UTC 29/11/2026 (11:00 giờ VN), mỗi mã tăng 1,9–2,1% mỗi phiên, không có phiên đỏ (cộng dồn ≈ +60%). Kéo dài: tăng `n`; tắt: `n:0`.

## z167 — Cây liên minh 1 người, sân vườn kéo thả, 10 rào / 10 cổng / 10 món vườn mới
- Cây Liên Minh: `LM_ACT=1` — chỉ cần 1 thành viên (Gốc Chủ) là cây phát buff, không cần đủ 3 người. Đã sửa các dòng hướng dẫn liên quan. Không cần SQL.
- Tab "VƯỜN & TRANG TRÍ" của villa làm lại thành sân vườn trực quan (`vhGardenHtml`, `vhGDraw`, `vhGardenBind`): canvas vẽ đúng nhà, rào, cổng và 14 ô có số. Kéo món từ kho thả vào ô (hiện thanh xác nhận mua), kéo món đã đặt sang ô khác để dời / đổi chỗ (miễn phí, `vhGMove`), kéo vào thùng rác để gỡ. Chạm vẫn dùng được (chọn món rồi chạm ô; nút DỜI / GỠ). Canvas dính (sticky) trên đầu để vừa cuộn kho vừa thấy sân.
- Thêm 10 rào (id 9–18), 10 cổng (id 6–15), 10 món trang trí danh mục `vuon` (id cuối `VH_IT`). Chỉ nối thêm cuối mảng nên id cũ không đổi. Admin `VHCAT` đã thêm đủ để chỉnh giá.

## z168 — Cây liên minh nâng cấp không cần thành viên
- `lmCap` chỉ còn giới hạn theo lô đất (trước đây 5 điểm × số thành viên nên 1 người kẹt ở 5 điểm). Không cần SQL.

## z169 — Vườn cây trong villa + Tiệm Cây Thần Kỳ
- Tiệm Cây Thần Kỳ (`PSHOP`, ngoài cổng khu villa, bấm E): bán 20 hạt giống (`PL_SEEDS`, 5 bậc: Thường/Hiếm/Quý/Sử thi/Huyền thoại), 6 phân bón (`PL_FERT`), 6 nước tưới (`PL_WATER`). Kho vật tư lưu ở `P.gd` trong state người chơi (`gd:{s,f,w}`).
- Mỗi villa có 4 luống (`PL_BEDS`, bên trái nhà), dữ liệu cây ở `vh/<lô>/pl/<0..3>` (chủ lô ghi được theo luật `vh` sẵn có, KHÔNG cần SQL): `{s,t0,a,u,fm,fe,wm,we,sv,se,px,hv}`.
- Level 1–30: `plLv(plEff)`; mốc tuổi `plT(L)=30 ngày·((L−1)/29)^1,4`. Phân + nước cộng tốc độ, tối đa +100% (nhanh nhất ~15 ngày). Chỉ số cây = `mx` kênh liên minh × hệ số cây × `plF(L)` × (1 + chỉ số tạm + tinh hoa), tổng mỗi kênh tối đa 1,25 × `mx`. Cộng thẳng vào `lmB()` (hàm cũ đổi tên `lmB0`) nên áp dụng cho mọi chỗ đang dùng buff liên minh (tiền, may mắn, tốc độ, năng lượng, khổng lồ, sức khoẻ).
- Thu hoạch: tiền = 1,2% giá hạt/ngày × hệ số level, tích tối đa 3 ngày (`plYield`). Mua/dùng đều lưu server trước rồi mới ghi villa; lỗi thì hoàn lại.
- Giao diện: tab "CÂY & HẠT GIỐNG" trong Khu Villa (chủ chọn vật phẩm trong kho rồi bấm luống; khách thăm villa thấy cây và level). Cây hiện trong thế giới, trong sân vườn kéo thả, có lấp lánh khi level ≥ 25.

## z170 — Sửa lỗi nhà biến mất sau khi trồng cây
- Mục vẽ cây trong `vhList` dùng khoá `pt` trùng với khoá thú cưng của vòng vẽ (`if(o.pt)drawPet(...)`), nên ném lỗi `drawPet`, cả khung vẽ dừng giữa chừng và nhà không được vẽ. Đổi thành `pp`/`bi`. Quy ước: mục vẽ trong danh sách không dùng khoá `pt`, `ch`, `cfx`, `am`.
