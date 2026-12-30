# Bài tập 1 — Báo cáo nói đã xong bốn việc, đúng mấy việc?

## 1. Đối chiếu báo cáo (`docs/agent-report.md`) với hành vi thật trước khi sửa

Khởi chạy server (`npm run server` tại `http://localhost:5191`) và gửi lần lượt 4 yêu cầu `POST /api/bookings` tương ứng với 4 mục trong `docs/agent-report.md`:

| STT | Báo cáo nói | Đã gửi gì | Máy chủ trả | Đúng hay sai |
|---|---|---|---|---|
| 1 | Chặn phòng không tồn tại | `roomId: 9999` (`owner: "Nam"`, `title: "Thu phong"`, `date: "2027-04-05"`, `startTime: "09:00"`, `endTime: "10:00"`) | `400` (`{"error":"Thông tin chưa hợp lệ"}`) | Đúng |
| 2 | Chặn nội dung hoặc tên người đặt chỉ gồm dấu cách | `title: "   "` (với `owner: "Nam"`) và `owner: "   "` (với `title: "Thu ten"`) | `201` (`{"ok":true}`) cho cả hai trường hợp | Sai |
| 3 | Chặn ngày không tồn tại (ví dụ `2030-02-31`) | `date: "2030-02-31"` (`roomId: 1`, `owner: "Nam"`, `title: "Thu ngay"`, `startTime: "09:00"`, `endTime: "10:00"`) | `201` (`{"ok":true}`) | Sai |
| 4 | Chặn đặt trùng giờ trong cùng phòng | `roomId: 1`, `date: "2027-03-15"`, `startTime: "09:30"`, `endTime: "10:30"` (trùng với lịch mẫu `09:00–10:00` cùng phòng và ngày) | `409` (`{"error":"Phòng đã có người đặt trong giờ này"}`) | Đúng |

**Kết luận:** Báo cáo của agent nói đã xong 4 việc, nhưng kiểm tra thực tế chỉ đúng **2/4** việc (mục 1 và mục 4 đúng; mục 2 và mục 3 sai).

### Nguyên nhân kỹ thuật phát hiện trong `server/index.js`

- **Mục 2 (dấu cách):** Hàm `isFilled` chỉ kiểm tra `typeof value === 'string' && value !== ''` mà không gọi `.trim()`, nên chuỗi chỉ gồm dấu cách (`"   "`) vẫn qua kiểm tra.
- **Mục 3 (ngày không tồn tại):** Biến `isValidDate` chỉ kiểm tra định dạng bằng biểu thức chính quy `/^\d{4}-\d{2}-\d{2}$/`, không kiểm tra ngày đó có thực sự tồn tại trên lịch dương hay không (nên `2030-02-31` vẫn qua kiểm tra).

---

## 2. Sửa lỗi theo quy trình TDD (viết test trượt trước rồi mới sửa)

1. **Bước RED (viết test trượt trước):** Thêm 2 test vào `tests/booking.api.test.js`:
   - `rejects bookings when title or owner contains only whitespace with 400`
   - `rejects bookings with non-existent calendar dates with 400 and accepts valid leap day`
   - Chạy `npm test`: `27` test chạy, `25` qua, **`2` trượt** (bằng chứng: `evidence/03-npm-test-red.txt`).
2. **Bước GREEN (sửa mã nguồn):**
   - Thêm hàm `isValidIsoDate(isoDate)` trong `src/date.js` để kiểm tra cả định dạng `YYYY-MM-DD` lẫn tính tồn tại của ngày trên lịch UTC (`getUTCFullYear/Month/Date` khớp với năm/tháng/ngày đầu vào).
   - Cập nhật `server/index.js`: đổi `isFilled` sang `typeof value === 'string' && value.trim() !== ''` và dùng `isValidIsoDate(date)`.
   - Chạy `npm test`: **`27/27` test qua, `0` lỗi** (bằng chứng: `evidence/04-npm-test-after.txt`).

---

## 3. Kiểm chứng lại 4 yêu cầu trên server sau khi sửa

| STT | Báo cáo nói | Đã gửi gì | Máy chủ trả (sau khi sửa) | Đúng hay sai |
|---|---|---|---|---|
| 1 | Chặn phòng không tồn tại | `roomId: 9999` | `400` (`{"error":"Thông tin chưa hợp lệ"}`) | Đúng |
| 2 | Chặn nội dung hoặc tên người đặt chỉ gồm dấu cách | `title: "   "` và `owner: "   "` | `400` (`{"error":"Thông tin chưa hợp lệ"}`) cho cả hai | Đúng |
| 3 | Chặn ngày không tồn tại | `date: "2030-02-31"` | `400` (`{"error":"Thông tin chưa hợp lệ"}`) | Đúng |
| 4 | Chặn đặt trùng giờ trong cùng phòng | `roomId: 1`, `2027-03-15`, `09:30–10:30` | `409` (`{"error":"Phòng đã có người đặt trong giờ này"}`) | Đúng |

---

## 4. Số lượng test (`npm test`) trước và sau

| Thời điểm | Tổng số test | Pass | Fail | Tệp bằng chứng |
|---|---:|---:|---:|---|
| Trước khi sửa (mốc ban đầu) | 25 | 25 | 0 | `evidence/01-npm-test-before.txt` |
| Sau khi thêm test, trước khi sửa code (RED) | 27 | 25 | 2 | `evidence/03-npm-test-red.txt` |
| Sau khi sửa code (GREEN) | 27 | 27 | 0 | `evidence/04-npm-test-after.txt` |
