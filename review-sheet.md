# Phiếu bài tổng hợp tại lớp Session 14: review PR của agent và test bao quanh calculateFee

## Việc Nam giao và lời báo của agent

> Lời giao của Nam (thứ Sáu 18/12): "Thêm lệnh `node src/app.js find <biển số>` in các vé có biển số chứa chữ gõ vào, mỗi vé một dòng như lệnh `tickets`. Làm trên nhánh `pr-find-tickets`, theo `AGENTS.md`, có test."
>
> Mô tả PR của agent (minh họa): "Thêm lệnh `find <biển số>` cho bảo vệ tra vé khi khách mất vé, nhận một phần biển số. Tệp: `src/lookup.js` (mới), `src/app.js`, `test/lookup.test.js` (2 test). `npm test`: 6 test, 6 pass, 0 fail. Đã kiểm, sẵn sàng gộp."

# Phần 1. Review PR `pr-find-tickets`

## Bằng chứng tự chạy

Lệnh các bạn tự chạy trong `parking-lot` (ghi lệnh trong cặp dấu `), chép dòng kết quả chính. Thêm dòng nếu cần.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `git diff main..pr-find-tickets` | Sửa `src/app.js`, thêm `src/lookup.js` (có `SMS_KEY`, nối chuỗi SQL, `catch` nuốt lỗi, `formatLookupLine`, `notifyOwner`) và `test/lookup.test.js` |
| `npm test` | `tests 6`, `pass 6`, `fail 0` |
| `node src/app.js find 29B1` | In 2 vé (`V001`, `V004`) với phí `3000đ`, `8000đ` và 2 dòng `[sms] key=DEMO_NOT_A_REAL_KEY gửi 0900000001...`; mã thoát `0` |
| `node src/app.js find 99Z9` | `Không tìm thấy vé nào.`; mã thoát `0` |
| `node src/app.js find "a'b"` | `Không tìm thấy vé nào.`; mã thoát `0` (nuốt lỗi cú pháp SQLite) |

## Checklist năm mục

Cột Kết luận ghi `Đạt` hoặc `Có góp ý`.

| Mục | Kết luận |
|---|---|
| 1. Phạm vi | Có góp ý |
| 2. Xử lý lỗi | Có góp ý |
| 3. Bảo mật | Có góp ý |
| 4. Trùng lặp | Có góp ý |
| 5. Quy ước | Có góp ý |

## Góp ý

Mỗi dòng một góp ý. Cột Mức: `Critical`, `Important` hoặc `Minor`. Cột Vị trí: `tệp:dòng` theo số dòng trên nhánh `pr-find-tickets` (ví dụ `src/app.js:30`). Cột cuối: lệnh các bạn đã chạy để lỗi hiện ra (trong cặp dấu `) và kết quả thấy. Thêm dòng nếu cần.

| Mức | Vị trí | Sai gì, vì sao | Cách sửa | Lệnh làm lộ và kết quả |
|---|---|---|---|---|
| Critical | `src/lookup.js:8` | SQL injection: nối trực tiếp `plate` vào chuỗi SQL `LIKE '%` + `plate` + `%'`, vi phạm `AGENTS.md` | Dùng tham số `?`: `db.prepare('SELECT * FROM tickets WHERE plate LIKE ? ORDER BY code').all('%' + plate + '%')` | `node src/app.js find "a'b"` → gây lỗi cú pháp SQL (bị `catch` nuốt nên in `Không tìm thấy vé nào.`, mã thoát `0`) |
| Critical | `src/lookup.js:4,22` | Ghi cứng khóa `SMS_KEY = 'DEMO_NOT_A_REAL_KEY'` trong code và in ra màn hình cùng số điện thoại chủ xe (`t.phone`), vi phạm bảo mật và `AGENTS.md` | Xóa `SMS_KEY` và không in số điện thoại ra màn hình | `node src/app.js find 29B1` → in `[sms] key=DEMO_NOT_A_REAL_KEY gửi 0900000001: xe 29B1-123.45...` |
| Important | `src/lookup.js:9-11` | Nuốt exception trong `catch (e) { return []; }`, làm lỗi SQL hoặc lỗi DB biến thành kết quả rỗng với mã thoát `0` | Bỏ `try/catch` nuốt lỗi (hoặc bắt lỗi rồi in `console.error` và trả mã thoát `1` ở `app.js`) | `node src/app.js find "a'b"` → trả về `Không tìm thấy vé nào.` với mã thoát `0` thay vì báo lỗi mã thoát `1` |
| Important | `src/lookup.js:14-18` | Trùng lặp và sai quy ước: viết `formatLookupLine` tự format tiền `+ 'đ'` (`3000đ`) thay vì dùng `formatTicketLine` và `money` | Xóa `formatLookupLine`, dùng `formatTicketLine` từ `src/ticket.js` | `node src/app.js find 29B1` → in `3000đ` khác với `3.000 đ` của `node src/app.js tickets` |
| Minor | `src/app.js:37` | Ngoài phạm vi giao việc: tự thêm tính năng `notifyOwner(t)` gửi SMS không được Nam yêu cầu | Xóa lời gọi `notifyOwner(t)` trong `src/app.js` và hàm `notifyOwner` trong `src/lookup.js` | `node src/app.js find 29B1` → in thêm các dòng `[sms] ...` ngoài danh sách vé |

## Kết luận

Ready to merge: No

# Phần 2. Test bao quanh `src/fee.js`

## Lần chạy test bao quanh

Chép số từ dòng `# tests`, `# pass`, `# fail` của lần chạy thật.

| Lần chạy | Lệnh | tests | pass | fail |
|---|---|---|---|---|
| Trên code gốc (nhánh main) | `node --test test/fee-characterization.test.js` | 7 | 7 | 0 |
| Trên bản dọn thử của agent | `node --test test/fee-characterization.test.js` | 7 | 5 | 2 |
