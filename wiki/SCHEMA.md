# SCHEMA — Hiến pháp của wiki Bát Tự

Wiki này là LLM-wiki kiểu Karpathy: 3 lớp — **nguồn thô** (bất biến, ở `../nguon/`) → **wiki** (markdown do LLM biên soạn, liên kết chéo) → **schema này** (luật bảo trì). Mô hình chép theo wiki Tử Vi (`~/workspace/tu-vi/wiki/SCHEMA.md`), điều chỉnh cho Bát Tự.

## 1. Thứ bậc nguồn (canon)

Thứ bậc 8 tầng đã được user duyệt ngày 2026-12-07 theo báo cáo `../wiki-nghien-cuu/bao-cao-nguon-ly-thuyet.md`. Tầng cao hơn là chuẩn tra cứu khi các nguồn lệch nhau, nhưng **không** xóa lệ của tầng dưới — chỗ lệch ghi vào sổ tranh chấp.

1. **三命通會 (Tam Mệnh Thông Hội)** — Vạn Dân Anh (Minh), bản Tứ Khố Toàn Thư (ctext URN `ctp:wb532360` / Wikisource) — bách khoa tra cứu, canon hạng 1.
2. **渊海子平 (Uyên Hải Tử Bình)** — nền từ vựng và hệ thập thần. Kèm cảnh báo: bản chép Wikisource bị chính Wikisource đánh dấu "nguồn không rõ", ingest bắt buộc đối chiếu 三命通會.
3. **子平真诠 (Tử Bình Chân Thuyên)** — Thẩm Hiếu Triêm (Thanh) — chuẩn phái Cách Cục (nguyệt lệnh).
4. **滴天髓阐微 (Đích Thiên Tủy Xiển Vi)** — Nhâm Thiết Tiều tăng chú — chuẩn phái Vượng Suy / khí thế.
5. **穷通宝鉴 (Cùng Thông Bảo Giám)** — chuẩn phái Điều Hầu.
6. **神峰通考 (Thần Phong Thông Khảo)** — Trương Nam (Minh) — phái Bệnh Dược và tầng phản biện "mậu thuyết".
7. **Nhóm cổ pháp**: 五行精纪 (Ngũ Hành Tinh Kỷ), 李虚中命书 (Lý Hư Trung Mệnh Thư), 珞琭子三命消息赋注 (Lạc Lục Tử Tam Mệnh Tiêu Tức Phú Chú), 玉照定真经 (Ngọc Chiếu Định Chân Kinh) — trục nạp âm / tam trụ.
8. **Dân quốc**: 命理探源 (Mệnh Lý Thám Nguyên, Viên Thọ San) và các bản bình chú của Từ Lạc Ngô — **chỉ tính phần chú của Từ**, không tính tầng biên tập hiện đại của các bản in sau.

Ngoài thứ bậc: engine lập lá số local (`../backendjs/`, gói `huyen_co_bat_tu`) là **luật máy** để kiểm chứng tính toán, không phải nguồn luận giải. Nguồn hiện đại (web, sách còn bản quyền) chỉ tham khảo thư mục, ghi rõ tên + ngày truy cập trong `nguon.md`.

## 2. Luật vàng

- **Mỗi khẳng định có nguồn**: trích dẫn dạng `(Tam Mệnh Thông Hội, Q1.論五行生尅)` = sách, quyển, tên mục theo mục lục thật của sách. Không nguồn = chưa nhập wiki.
- **Không gộp lệ khác phái**: chỗ nào các phái thủ dụng thần / định cách / dùng thần sát khác nhau, ghi cả các phía, gắn nhãn phái và liên kết tới `truong-phai/so-tranh-chap.md`. Không viết một câu chung chung che đi khác biệt. Đặc biệt: **định nghĩa "dụng thần" không bao giờ gộp** — luôn ghi rõ theo phái nào.
- **Không tự chốt canon**: mọi tranh chấp chỉ ghi nhận ở sổ tranh chấp với trạng thái "chờ user phân xử". Chỉ user mới đóng được một mục tranh chấp.
- **Tách "Theo sách" và "Ứng vào đời sống nay"**: xem mục 5.
- **Độ tin cậy**: mỗi trang có frontmatter `kiem-chung`: `trich-sach` (mới trích từ nguyên văn, chưa đối chiếu chéo), `da-test` (đã đối chiếu bằng test/engine hoặc nhiều bản), `tranh-chap` (trang chứa điểm đang tranh chấp).

## 3. Frontmatter mỗi trang

```yaml
---
type: co-so | thap-than | than-sat | tu-tru | tuong-tac | cach-cuc | dung-than | van-han | xem-han | truong-phai | la-so-mau | nghiem-chung | luan-doan
phai: co-phap | tu-binh-cach-cuc | vuong-suy | dieu-hau | benh-duoc | dan-quoc | chung | hien-dai
nguon: [Tam Mệnh Thông Hội Q1.論五行生尅, ...]
kiem-chung: trich-sach | da-test | tranh-chap
hop-thoi: con-dung | can-dich-lai | loi-thoi | chua-xet   # bắt buộc ở trang/khẳng định luận giải
cap-nhat: 2026-12-07
---
```

Giá trị `phai`: `co-phap` = cổ pháp nạp âm/tam trụ; `tu-binh-cach-cuc` = phái nguyệt lệnh–cách cục （子平真诠）; `vuong-suy` = phái vượng suy/khí thế （滴天髓）; `dieu-hau` = phái điều hầu （穷通宝鉴）; `benh-duoc` = bệnh dược （神峰通考）; `dan-quoc` = hệ thống hóa Dân quốc (Từ Lạc Ngô, Viên Thọ San); `chung` = kiến thức nền dùng chung hoặc nguồn bách khoa chưa phân phái; `hien-dai` = lớp ánh xạ đời sống nay (mục 5).

## 4. Ba thao tác

- **Ingest**: đưa 1 nguồn mới → tải toàn văn về `../nguon/` (ghi URL + ngày tải vào file mục lục của thư mục nguồn), đọc, cập nhật đồng loạt các trang liên quan, ghi vào `log.md` (ngày, nguồn, trang đổi, mâu thuẫn phát hiện). Mâu thuẫn với nguồn đã có → thêm vào sổ tranh chấp, không tự xử.
- **Query**: trả lời chỉ từ wiki, trích dẫn trang. Câu trả lời hay → file ngược thành trang mới.
- **Lint** (định kỳ): tìm trang mồ côi (không ai link tới), khẳng định thiếu nguồn, link nội bộ chết, khẳng định `hop-thoi: chua-xet`/`loi-thoi` còn tồn, mâu thuẫn chưa gắn nhãn phái.

## 5. Hiện đại hóa luận giải

Kinh điển viết cho xã hội nông nghiệp phong kiến. Luật xử lý — **thêm lớp, không ghi đè**:

- **Phân tầng khẳng định**: luật lập lá số và cơ chế (can chi, tàng can, ti lệnh, khởi vận) là toán và lệ — không lỗi thời. Chỉ **luận giải** (tính tình, sự kiện, nghề nghiệp, lục thân) mới xét thời đại, và trong luận giải phải tách *lớp cấu trúc* (khuynh hướng, quan hệ, chu kỳ — bền) khỏi *lớp biểu hiện* (nghề nghiệp, vật dụng, tập quán — dễ lỗi thời).
- **Hai mục tách bạch trong mọi trang luận giải** (thập thần, thần sát, cách cục, luận đoán):
  1. **Theo sách** — nguyên ý của sách, trích dẫn đầy đủ. Không sửa, không "dịch" ngầm trong mục này.
  2. **Ứng vào đời sống nay** — lớp ánh xạ hiện đại, gắn nhãn `phai: hien-dai`, ghi rõ nguồn biên soạn.
- **Căn cứ của lớp hiện đại** — chỉ hai loại được chấp nhận: (1) nguồn hiện đại có tên tuổi, ingest như một nguồn riêng có trích dẫn; (2) **nghiệm chứng thực tế**: trang `nghiem-chung/<ca>.md` ghi một lá số người thật + sự kiện đã xảy ra, đối chiếu với luận theo sách.
- **Thẻ `hop-thoi`**: mọi khẳng định luận giải khi ingest gắn một giá trị: `con-dung`, `can-dich-lai`, `loi-thoi`, `chua-xet` (mặc định khi mới ingest). Khi chưa có căn cứ lớp hiện đại, mục "Ứng vào đời sống nay" để trống hoặc ghi `chua-xet` — **không tự bịa lớp hiện đại**.
- **Cấm**: sửa nguyên văn ý sách cho "hợp thời" ngay trong mục Theo sách; đưa diễn giải hiện đại không gắn nhãn; coi một ca nghiệm chứng đơn lẻ là bằng chứng kết luận.

## 6. Tầng xem vận hạn (tầng riêng, trên tầng luận giải)

Xem hạn nằm ở `xem-han/`, tách khỏi `van-han/` (cơ chế tính hạn: khởi vận, chiều đi, chiết toán — thuộc tầng luật).

- **Bản chất là phép chồng lớp**: Mệnh gốc (bản chất) → Đại Vận (khung 10 năm) → Lưu Niên (sự kiện năm) → Lưu Nguyệt / Lưu Nhật (chi tiết). Đọc từ gốc xuống, trọng số giảm dần theo lớp thời gian ngắn; đọc ngược thứ tự là sai phương pháp.
- **Trục luận chính là quan hệ hạn – gốc**: can chi của kỳ hạn hợp/xung/hình/hại/hóa với can chi nào của tứ trụ gốc, kỳ hạn đưa thần nào (thập thần, dụng/hỷ/kỵ theo từng phái — ghi rõ phái) vào mệnh.
- **Phương pháp xem vận khác nhau theo phái** (cách cục: vận giúp cách hay phá cách; vượng suy: khí thế lưu thông hay nghẽn; điều hầu: vận bổ khí hậu hay làm lệch thêm) — trang `xem-han/` phải ghi rõ đang theo phái nào, không trộn.
- Tầng này chịu cơ chế hiện đại hóa ở mục 5 như mọi luận giải và là tầng dễ lỗi thời nhất — ưu tiên gắn thẻ `hop-thoi` khi ingest.

## 7. Quy ước đặt tên và liên kết

- Tên file không dấu, gạch nối: `co-so/ngu-hanh.md`, `thap-than/chinh-quan.md`, `than-sat/thien-at-quy-nhan.md`, `tu-tru/tru-nguyet.md`, `tuong-tac/tam-hop.md`, `cach-cuc/chinh-quan-cach.md`, `dung-than/dieu-hau.md`, `van-han/dai-van.md`, `xem-han/phuong-phap.md`, `luan-doan/tinh-tinh.md`, `truong-phai/vuong-suy.md`, `la-so-mau/<nguon>-<so>.md`, `nghiem-chung/<ten-ca>.md`.
- Link nội bộ dạng Obsidian `[[co-so/ngu-hanh]]` (thư mục/tên trang, không đuôi .md) hoặc đường dẫn tương đối.
- Số tranh chấp: xem `truong-phai/so-tranh-chap.md` — đánh số liên tục, không dùng lại số đã đóng.
- Trích dẫn trong thân trang luôn kèm tên sách + quyển + mục: `(Tam Mệnh Thông Hội, Q2.論人元司事)`. Tên mục chép theo mục lục bản đang dùng (bản Tứ Khố có thể khác bản thông hành ở một vài chữ — ghi đúng bản Tứ Khố và ghi chú khi biết có dị bản).
