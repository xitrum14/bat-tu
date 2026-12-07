# Tra mục lục thư viện trực tiếp tìm Mệnh Lý Ước Ngôn (命理約言) — Trần Tố Am

- Ngày tìm: 2026-12-07
- Người tìm: subagent (theo nhiệm vụ của main agent)
- Phạm vi: CHỈ tra cứu và xác minh. Không ingest gì vào wiki, không sửa wiki, không tải bản lậu.
- Báo cáo gốc (đã đọc trước khi tìm): `tim-nguon-menh-ly-uoc-ngon.md` (2026-12-07) — cả 5 bản toàn văn trên mạng đều là bản tuyển 1933 của Vi Thiên Lý; quyển 8–10 đã có qua *滴天髓輯要*; việc còn lại duy nhất là tra mục lục thư viện trực tiếp.
- Kết quả chung: **KHÔNG TÌM ĐƯỢC bản hợp lệ nào, và 5/6 catalog được giao cũng KHÔNG TRA ĐƯỢC tới cùng bằng công cụ text-fetch.** Đây không phải kết luận "thư viện không có sách" — mà là "chưa xác minh được bằng cách này". Catalog duy nhất cho đáp án máy đọc được dứt khoát là Internet Archive (0 kết quả), củng cố kết quả âm tính của Đợt 8.
- Ghi chú cập nhật (main agent, 2026-12-07 tối): mục 5 ở "Đường hướng tiếp theo" đã lỗi thời — người dùng đã duyệt và *滴天髓輯要* đã ingest xong thành trang riêng trong wiki cùng ngày (wiki 46 trang); chỉ còn phần quyển 1–4 và câu hỏi thư mục là vẫn mở.

## Phát hiện phụ quan trọng: tên lưu hành của bản chép tay là 子平約言

Đọc lại 袁序 (in trong mọi bản Vi 1933, đã kiểm trên dearmoney.com.tw và tonymiaofa.dpdns.org): Viên Thụ San viết ông được xem **"精抄本子平約言一冊"** — tức bản chép tay lưu hành dưới tên **子平約言**, không phải 命理約言. Ông cũng ghi bản của Trương sư "僅兩卷", bản Kim Tùng Đào "起自卷一下，總綱賦，終於卷三下看小兒法，而卷四至卷十，概付闕如", và bản của Tuyên Trọng Sách có quyển 3–4. **Mọi lần tra mục lục sau này phải tra cả hai tên 命理約言 và 子平約言, kèm tác giả 陳素庵 / 陳之遴.** Lần này đã tra cả hai tên ở những nơi tra được (NDL, tìm kiếm web); không nơi nào cho kết quả dưới tên nào.

## 1. Thư viện Quốc gia Đài Loan (NCL) — CHƯA TRA ĐƯỢC

- Mục lục chính aleweb.ncl.edu.tw (ALEPH): đã mở URL tra cứu thật — **lỗi mạng (DNS/timeout/connection refused)**, không tới được máy chủ từ môi trường này. Không phải lỗi 404/403 mà là không kết nối được.
- 古籍與特藏文獻資源 rbook.ncl.edu.tw — trang tra cứu đã mở thật: https://rbook.ncl.edu.tw/NCLSearch/Search/Index/0 — **chỉ hiện form tìm kiếm** (các trường: 題名, 拼音題名, 撰文者, 版本, 書號, 是否有影像…), form chạy bằng JS/POST nên text-fetch không gửi được truy vấn. Không xác định được tham số GET của hệ thống mới.
- Hệ cũ rbook2.ncl.edu.tw (nơi chứa 中文古籍聯合目錄, Index/2): **host không phân giải được** ("requires a resolvable public HTTP(S) URL") — dường như đã ngừng hoạt động.
- 全國圖書書目資訊網 NBINet (nbinet3.ncl.edu.tw, dạng WebPAC cũ): URL tra cứu trả về **HTTP 410 (gone)** — đường dẫn cũ đã chết.
- Tìm kiếm giới hạn site (`命理約言 site:ncl.edu.tw`, `site:rbook.ncl.edu.tw OR site:nbinet.ncl.edu.tw`): không có bản ghi mục lục nào; kết quả duy nhất trên ncl.edu.tw là một trang hoạt động thuyết giảng "神機妙算" không liên quan.
- Kết luận: **CHƯA TRA ĐƯỢC.** Cần phiên trình duyệt thật (live browser) để mở form rbook.ncl.edu.tw và gửi truy vấn, hoặc người có quyền truy cập NCL. Lưu ý: hệ 古籍影像檢索 của NCL là nơi khả thi nhất cho bản chép tay tiền-1933 (nếu có), vì NCL giữ >10.000 đầu sách cổ đã số hóa.

## 2. Thư viện Quốc gia Trung Quốc (NLC) — CHƯA TRA ĐƯỢC

- OPAC cũ opac.nlc.cn (ALEPH, `F?func=find-b&find_code=WRD&request=命理約言`): đã mở URL thật — **lỗi mạng (DNS/timeout/connection refused)**, không tới được.
- 中華古籍資源庫 read.nlc.cn: đã mở trang chủ thật — **lỗi mạng tương tự**, không tới được.
- 中華古籍智慧化服務平台 guji.nlc.cn: **mở được trang chủ thật** (đã crawl 2026-12-03; nền tảng do NLC chủ trì, 17.501 loại cổ tịch / 184.135 sách, hợp tác với đơn vị sưu tầm cổ tịch toàn quốc). Nhưng tra cứu trong nền tảng là tương tác JS, text-fetch không gửi được truy vấn; tìm kiếm giới hạn site (`命理約言 site:guji.nlc.cn`, `site:read.nlc.cn OR site:guji.nlc.cn OR site:opac.nlc.cn`) **0 kết quả**.
- Kết luận: **CHƯA TRA ĐƯỢC.** OPAC và kho tài nguyên đều không tới được từ đây; nền tảng guji.nlc.cn mở được nhưng cần phiên trình duyệt thật để tra. Đây là nơi đáng tra nhất phía Trung Quốc, vì kho này tập hợp cổ tịch từ các đơn vị toàn quốc chứ không chỉ riêng NLC.

## 3. CADAL (Đại học Chiết Giang) — CHƯA TRA ĐƯỢC

- Đã mở thật endpoint tra cứu: `https://cadal.edu.cn/cadalinfo/search?searchType=sw&leftSearchType=title&leftSearchContent=命理約言` — trang trả về **danh sách mặc định không lọc: 2.835.387 bản ghi** (10 kết quả đầu toàn sách không liên quan: 四書字詁, 地下水力学, 數字式電子計算機…). Tức các tham số GET bị máy chủ bỏ qua — tra cứu thực sự chạy bằng JS/POST.
- Kiểm chứng bằng đối chứng: tra cùng mẫu URL với **三命通會** (sách chắc chắn có trong CADAL — bản in cổ của CADAL đã được dùng làm nguồn cho wiki ở Đợt 1) cũng trả về **đúng 2.835.387 bản ghi không lọc, cùng 10 kết quả đầu**. Chứng tỏ cách tra này hỏng hoàn toàn, không phải "không có sách".
- Tìm kiếm giới hạn site (`命理約言 site:cadal.edu.cn`, `命理約言 CADAL`): 0 kết quả liên quan.
- Kết luận: **CHƯA TRA ĐƯỢC.** Cần phiên trình duyệt thật có đăng nhập CADAL (theo hướng dẫn của thư viện Chiết Giang: CADAL yêu cầu đăng ký, xác thực IP hoặc email .edu của đơn vị thành viên mới đọc được toàn văn). Ngay cả khi tra được bản ghi, toàn văn cổ tịch trong CADAL thường vẫn cần quyền thành viên.

## 4. HathiTrust — CHƯA TRA ĐƯỢC (bị chặn)

- API thư mục `catalog.hathitrust.org/api/volumes/brief/json/title:命理約言`: **HTTP 400** (định dạng URL bị từ chối).
- Trang tra cứu catalog `catalog.hathitrust.org/Search/Home?lookfor=命理約言&type=ti`: **HTTP 403 — access denied**.
- Tìm kiếm giới hạn site (`命理約言 site:catalog.hathitrust.org`): 0 kết quả.
- Kết luận: **CHƯA TRA ĐƯỢC.** Máy chủ HathiTrust chặn truy cập từ công cụ text-fetch ở đây; không thể kết luận có/không có bản ghi. Cần thử lại từ trình duyệt thật hoặc qua API với định dạng đúng.

## 5. WorldCat — CHƯA TRA ĐƯỢC (trang JS, text-fetch không đọc được kết quả)

- Đã mở thật cả hai giao diện tra cứu theo tên sách:
  - `https://search.worldcat.org/search?q=ti%3A命理約言`
  - `https://www.worldcat.org/search?q=命理約言`
  - Cả hai đều chỉ trả về vỏ JS ("Retain Filters", không có nội dung kết quả nào).
- Kiểm chứng bằng đối chứng: tra **三命通會** (sách chắc chắn có hàng chục bản ghi WorldCat) cũng trả về **đúng vỏ rỗng y hệt**. Chứng tỏ text-fetch không đọc được kết quả WorldCat trong mọi trường hợp — kết quả rỗng ở đây không có nghĩa là 0 bản ghi.
- Tìm kiếm web (`"命理約言" worldcat 陳素庵`, `命理約言 site:search.worldcat.org`): không có bản ghi WorldCat nào được lập chỉ mục; chỉ ra các site toàn văn Vi 1933 đã biết.
- Kết luận: **CHƯA TRA ĐƯỢC.** Cần phiên trình duyệt thật để đọc kết quả, hoặc WorldCat Search API (cần key). Không có bằng chứng nào về nơi lưu trữ bản in/sao.

## 6. Đường khác đã thử

### 6a. Thư viện Quốc hội Nhật Bản, NDL Search (OpenSearch API) — GẦN NHƯ ÂM TÍNH cho 命理約言; 子平約言 chưa tra được

- Đã mở thật API: `https://ndlsearch.ndl.go.jp/api/opensearch?title=命理約言` — trả về đúng 1 dòng tóm tắt, nội dung rút gọn thành "…Search results for title=命理約言 ja01200". Cách đọc hợp lý nhất: `ja` (ngôn ngữ) + `0` (totalResults) + `1` (startIndex) + `200` (itemsPerPage) — tức **0 kết quả**. Nhưng text-fetch đã lược bỏ XML nên cách đọc này **không chắc chắn hoàn toàn**; chỉ ghi là "dường như 0 kết quả".
- Tra tiếp tên khác 子平約言 qua cùng API: **HTTP 429 (rate limit)** — theo quy tắc, 429 là điểm dừng cứng cho nhà cung cấp này trong nhiệm vụ này, không thử lại. Vì vậy tên 子平約言 tại NDL vẫn **chưa tra được**.
- Lưu ý: NDL Search còn cho xem thư viện Nhật nào đang giữ sách (giống WorldCat); nếu tra lại được sau khi hết giới hạn tốc độ, nên tra cả hai tên + tác giả 陳素庵.

### 6b. Internet Archive (advancedsearch API) — ÂM TÍNH DỨT KHOÁT

- Đã mở thật: `https://archive.org/advancedsearch.php?q=title:(命理約言)&fl[]=identifier&fl[]=title&fl[]=creator&rows=50&output=json`
- Kết quả máy đọc được: `{"numFound":0,"docs":[]}` — **0 bản ghi có tên sách là 命理約言**. Củng cố kết quả Đợt 8 (đã kiểm archive.org bằng site search, không có).

### 6c. Google Books API — CHƯA TRA ĐƯỢC (rate limit)

- `https://www.googleapis.com/books/v1/volumes?q=intitle:命理約言&maxResults=10`: **HTTP 429** sau 3 lần thử — điểm dừng cứng, không thử lại trong nhiệm vụ này.

### 6d. Wikimedia Commons (kho scan NLC) — không thấy

- Tìm `命理約言 site:commons.wikimedia.org`: 0 kết quả. Lưu ý: NLC có loạt scan "NLC892" đưa lên Commons (ví dụ *子平遺書* quyển 201, bản chép tay đời Minh, 善本書號 A00901 — sách khác, không phải cuốn này), chứng tỏ scan NLC có đường lên Commons; việc không thấy *命理約言* ở đó là chứng cứ phụ yếu, không phải bằng chứng dứt khoát.

### 6e. 孔夫子舊書網 (sách cũ, chỉ để xác nhận thư mục) — không thấy

- Tìm `命理約言 孔夫子舊書網 精選命理約言 1933`: không có tin rao nào; chỉ ra lại site toàn văn Vi 1933 (dadaojiayuan.com). Không xác nhận được bản in 1933 còn lưu hành ở đâu.

## Bảng tổng kết

| Nguồn | Đã mở trang/API thật? | Kết quả | Trạng thái |
|---|---|---|---|
| NCL Đài Loan (aleweb / rbook / NBINet) | Có (3 URL) | Lỗi mạng; form JS không gửi được; host cũ chết; NBINet 410 | **Chưa tra được** |
| NLC Trung Quốc (OPAC / read / guji) | Có (3 URL) | OPAC + read lỗi mạng; guji mở được trang chủ nhưng không tra được tên sách; site-search 0 | **Chưa tra được** |
| CADAL | Có (2 truy vấn + đối chứng) | Tham số GET bị bỏ qua, trả 2.835.387 bản ghi không lọc; đối chứng 三命通會 giống hệt | **Chưa tra được** |
| HathiTrust | Có (API + catalog) | API 400; catalog 403 | **Chưa tra được (bị chặn)** |
| WorldCat | Có (2 giao diện + đối chứng) | Vỏ JS rỗng; đối chứng 三命通會 cũng rỗng → text-fetch không đọc được | **Chưa tra được** |
| NDL (Nhật) | Có (OpenSearch) | 命理約言 dường như 0 kết quả (đọc từ XML đã lược, chưa chắc chắn); 子平約言 dính 429 | Gần như âm tính / chưa tra xong |
| Internet Archive | Có (API) | `numFound: 0` | **Âm tính dứt khoát** |
| Google Books API | Có | HTTP 429 | Chưa tra được |
| Wikimedia Commons | Tìm kiếm | 0 kết quả | Không thấy |
| 孔夫子舊書網 | Tìm kiếm | Không có tin rao | Không thấy |

## Kết luận

1. **Vẫn không tìm được nguồn toàn văn hợp lệ nào cho nguyên thư *Mệnh Lý Ước Ngôn* quyển 1–4 của Trần Tố Am.** Không catalog nào trong số đã tra tới cùng cho ra bản ghi hay scan.
2. **Nhưng đây chưa phải kết luận âm tính cho các thư viện.** 5/6 catalog được giao (NCL, NLC, CADAL, HathiTrust, WorldCat) đều không tra được tới cùng bằng text-fetch: bị chặn (HathiTrust 403), lỗi mạng (NCL/NLC OPAC), form JS không gửi được truy vấn (NCL rbook, NLC guji, WorldCat), hoặc tham số GET bị bỏ qua (CADAL). Chỉ Internet Archive cho đáp án dứt khoát (0), và NDL dường như 0 cho tên 命理約言.
3. **Tên tra đúng cho lần sau là cả hai: 命理約言 và 子平約言** (bản chép tay lưu hành dưới tên 子平約言 theo 袁序), kèm tác giả 陳素庵 / 陳之遴.

## Đường hướng tiếp theo (cần công cụ khác hoặc người khác)

1. **Phiên trình duyệt thật (browser task của main agent)** — việc còn lại gần như toàn bộ: mở form tra cứu rbook.ncl.edu.tw (古籍影像檢索 + 中文古籍聯合目錄) và guji.nlc.cn, gửi truy vấn cả hai tên; mở search.worldcat.org và catalog.hathitrust.org để đọc kết quả JS; đăng nhập CADAL rồi tra (cần tài khoản/email .edu của đơn vị thành viên).
2. **NDL tra lại sau khi hết giới hạn tốc độ** (429): tra cả 命理約言 và 子平約言 qua OpenSearch/SRU, kèm tác giả.
3. **Hỏi tác giả blog tonymiaofa** về tuyên bố "今依影印善本校勘之" (báo cáo gốc, mục 3): nếu thiện bản ảnh ấn đó là bản chép tay tiền-1933 của thư viện nào thì đó chính là nguồn cần tìm. Hiện vẫn chưa ai hỏi.
4. **Sau 2039**: tầng Vi hết bản quyền (Vi mất 1988, Trung Quốc life+50) — khi đó bản tuyển 1933 mới dùng được làm nguồn (vẫn phải ghi rõ đó là bản tuyển, không phải nguyên thư 10 quyển).
5. **Quyết định cần từ người dùng** (từ báo cáo gốc, vẫn còn mở): có ingest *滴天髓輯要* làm trang riêng trong wiki Bát Tự không? Và có muốn ghi chú thư mục về cấu trúc nguyên thư 10 quyển vào trang Mệnh Lý Ước Ngôn hiện có không?

## Bổ sung: tra bằng trình duyệt thật, 2026-12-07 tối (vòng 1 — đã xong)

Ba catalog đã tra được tới cùng, cả hai tên 命理約言 / 子平約言:

- **WorldCat — đã tra, âm tính.** 命理約言: 28 bản ghi, bản sớm nhất là bản tuyển 精選命理約言 Dân Quốc 23 [1934] của Vi Thiên Lý (Thượng Hải); còn lại là tái bản/dịch/luận văn 2014–2023. 子平約言: 0 bản ghi. Không bản tiền-1933, không nguyên thư 10 quyển, không bản chép tay, không scan công khai.
- **HathiTrust — đã tra, âm tính.** Không có bản ghi nào đúng tên sách cho cả hai tên (98/87 kết quả đều là trùng token 約言/命理 ở tên sách khác).
- **NDL Nhật — đã tra, âm tính.** 0 bản ghi thư mục cho cả hai tên; chỉ có nhắc tên trong sách khác. (Không gặp 429 ở vòng này.)
- **NCL rbook, NLC guji, CADAL — CHƯA tra được** (phiên trình duyệt chỉ đọc, không gửi được form JS). NCL rbook là ưu tiên cao nhất vì có thể giữ bản chép tay "精抄本子平約言一冊".

## Bổ sung: tra bằng trình duyệt thật, 2026-12-07 tối (vòng 2 — KHÔNG làm được, phiên chỉ đọc)

Vòng 2 bị chặn: phiên trình duyệt nền là chế độ chỉ đọc (private, read-only preparation) — không gõ chữ, không bấm nút được. Không truy vấn nào được gửi tới NCL, NLC guji hay CADAL. Đã xác minh bằng điều hướng/đọc: form tra cứu của cả ba đều còn nguyên và sẵn sàng nhận truy vấn (NCL rbook: ô 題名/撰文者, checkbox 是否有影像, nút 查詢; guji.nlc.cn: ô tìm kiếm + 高级检索; cadal.edu.cn: ô "请输入搜索内容", 2,83 triệu bản ghi). Muốn tra ba catalog này phải chạy trong phiên trình duyệt tương tác (gõ + bấm nút được), ưu tiên NCL rbook trước. Kết quả vòng 1 (WorldCat/HathiTrust/NDL âm tính) giữ nguyên hiệu lực.

Trạng thái cuối ngày 2026-12-07: đã tra tới cùng 6 nguồn (5 bản toàn văn mạng, Internet Archive, WorldCat, HathiTrust, NDL — đều âm tính hoặc là bản Vi 1933); 3 catalog cổ tịch Trung văn (NCL rbook, NLC guji, CADAL) vẫn chưa tra được vì cần gửi form tương tác.

## Bổ sung: tra 3 catalog cổ tịch bằng trình duyệt tương tác, 2026-12-07 (vòng 3 — đã xong)

Ba catalog còn lại đã tra được tới cùng bằng phiên trình duyệt tương tác (gõ form và bấm nút trực tiếp), cả hai tên 命理約言 / 子平約言 kèm tác giả 陳之遴 / 陳素庵. Kết quả đều âm tính cho nguyên thư:

- **NCL Đài Loan — Cổ tịch mục lục (rbook.ncl.edu.tw: https://rbook.ncl.edu.tw/)**: tên sách 命理約言 chỉ có **1 bản ghi** = 《精選命理約言》 (Trần Chi Lân soạn, Vi Thiên Lý tuyển, bản in chì 4 quyển, 1935, tàng tại Thư viện Quốc gia Trung Quốc, số đăng ký rarecatx0426929) — chính là bản tuyển Vi 1933 đã loại ở đợt 8. 子平約言: 0 bản ghi. Tác giả 陳之遴: 13 bản ghi, không có nguyên thư; 陳素庵: 0 bản ghi.
- **CADAL (cadal.edu.cn: https://cadal.edu.cn/)**: tên sách 命理約言 / 子平約言 đều 0 bản ghi đúng (kết quả mờ toàn sách không liên quan). Tác giả 陳之遴: 4 bản ghi, đều là 《浮雲集》. 陳素庵: 2 bản ghi — 《滴天髓輯要》 (Càn Càn Thư Xã 1936, tàng NLC) và một sách phụ khoa của Trần Tố Am đời Tống (trùng tên, khác người).
- **NLC Trung Quốc (read.nlc.cn: https://read.nlc.cn/ — 中華古籍資源庫 + tìm kiếm nâng cao)**: tra chính xác theo tên 命理約言 / 命理约言 / 子平約言 / 子平约言 đều 0. Tác giả 陳之遴 chính xác chỉ 3 bản ghi (《浮雲集》 ×2, một bia thiếp); 陳素庵: 0. **Hạn chế của cổng tra cứu, phải ghi rõ**: cổng NLC tra mờ theo từng ký tự và tra chính xác đòi khớp toàn bộ tên sách, nên bản ghi 《精選命理約言》 mà NCL nói NLC đang giữ không hiện lên ở cổng này — đây là hạn chế của công cụ tra, **không phải bằng chứng NLC không có sách đó**.

**Kết luận vòng 3**: cả 3 catalog cổ tịch đều không có bản tiền-1933 hay bản chép tay nào của nguyên thư 10 quyển. Cộng với các vòng trước (5 bản toàn văn mạng đều là bản Vi 1933, Internet Archive / WorldCat / HathiTrust / NDL đều âm tính), việc tìm nguồn rõ cho quyển 1–4 (và Q5–Q7 《命理輯要》) coi như **đã tra tới giới hạn các catalog công khai** — trạng thái vẫn là "chưa có nguồn rõ", chờ cơ hội khác (scan thư viện của bản in tiền-Vi xuất hiện công khai, hoặc Wikisource/ctext bổ sung sau này).
