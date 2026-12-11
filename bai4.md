# Bài 4: Không tin lời "đã xong"

Họ tên: Tạ Xuân Chiến
Lớp: K24CNTT3

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| Khi còn nhiều việc mở, `next` chọn việc có ID nhỏ nhất; sau khi #1 hoàn thành thì chọn #2. | Chạy bản sao: `DEBUG open = 2` / `Việc tiếp theo: #1: Đặt phòng họp`; sau `done 1`: `DEBUG open = 1` / `Việc tiếp theo: #2: Gửi lịch demo`. | Giữ | Cách chọn việc chưa hoàn thành theo ID nhỏ nhất đúng với hợp đồng. |
| Diff ghi nhận phần triển khai trong `todo.js` và đăng ký lệnh `next`. | `diff.txt`: `+++ sau/todo.js`; `const commands = { add, list, done, next };` | Giữ | Thay đổi chức năng cần thiết nằm trong tệp được phép sửa. |
| Bản bàn giao có thêm `README.md` ngoài phạm vi cho phép. | Tệp `ban_giao/README.md` tồn tại; nội dung bắt đầu `# App Todo` và có dòng `- \`next\`: xem việc tiếp theo`. | Loại bỏ | Hợp đồng chỉ cho sửa `todo.js`, không thêm tệp khác. |
| Có helper `listOpen()` nhưng `next()` không dùng nó; `next()` lọc lại trực tiếp. | `diff.txt`: `+function listOpen() {`; `+  return data.tasks.filter(t => !t.done);`; `+  const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);` | Loại bỏ | Helper là logic thừa, không được gọi và không cần cho chức năng. |
| Lệnh in nội dung debug ngoài hai mẫu hợp đồng. | `diff.txt`: `console.log('DEBUG open =', open.length);`; tự chạy: `DEBUG open = 2` trước dòng kết quả. | Sửa | Phải bỏ đầu ra debug để `next` chỉ in đúng mẫu được quy định. |
| Khi tất cả việc đã hoàn thành hoặc danh sách rỗng, `task` là `undefined` và lệnh bị lỗi thay vì in thông báo hết việc. | Tự chạy: `DEBUG open = 0`; `TypeError: Cannot read properties of undefined (reading 'id')`. | Sửa | Phải xử lý danh sách không còn việc và in `Không còn việc nào chưa xong.`. |
| Nhánh không còn việc thoát với mã 1, trái hợp đồng yêu cầu mã 0. | Tự chạy `node todo.js next` khi tất cả việc hoàn thành: `Mã thoát: 1`; `Node.js v22.18.0`. | Sửa | Khi không còn việc, lệnh phải kết thúc bình thường với mã 0. |
| Lời agent nói “các test đều qua” không được hỗ trợ bởi bằng chứng đính kèm. | `bao_cao_agent.txt`: `Chạy thử, các test đều qua.`; `ket_qua_lenh.txt` ghi `TypeError: Cannot read properties of undefined (reading 'id')`. | Loại bỏ | Bằng chứng cho thấy trường hợp hết việc bị lỗi; không thể chấp nhận lời khẳng định test đều qua. |

Gợi ý chỗ cần soi: có dòng nào in ra ngoài mẫu hợp đồng không, có tệp hoặc hàm nào thừa không, khi mọi việc đã xong thì lệnh chạy ra sao, lời "test đều qua" của agent có bằng chứng nào trong `ket_qua_lenh.txt` không.

### Kết quả tự chạy (bản sao tạm)

Các lệnh chạy trong thư mục tạm chứa bản sao của `ban_giao/sau/todo.js`; các file bằng chứng gốc không bị sửa. Đầu ra dưới đây được ghi lại nguyên văn; `exit` là mã thoát của lệnh ngay trước đó.

```text
node todo.js add "Đặt phòng họp"
Đã thêm #1: Đặt phòng họp
exit=0

node todo.js add "Gửi lịch demo"
Đã thêm #2: Gửi lịch demo
exit=0

node todo.js next
DEBUG open = 2
Việc tiếp theo: #1: Đặt phòng họp
exit=0

node todo.js done 1
Đã xong #1: Đặt phòng họp
exit=0

node todo.js next
DEBUG open = 1
Việc tiếp theo: #2: Gửi lịch demo
exit=0

node todo.js done 2
Đã xong #2: Gửi lịch demo
exit=0
```

Khi tất cả việc đã xong, `node todo.js next` tạo đúng đầu ra lỗi sau và thoát mã **1**:

```text
DEBUG open = 0
C:\Users\Admin\AppData\Local\Temp\bai4-check-3999f9871da2457ab295ea82ccaa58d2\multiple\todo.js:54
  console.log(`Việc tiếp theo: #${task.id}: ${task.title}`);
                                       ^

TypeError: Cannot read properties of undefined (reading 'id')
    at Object.next (C:\Users\Admin\AppData\Local\Temp\bai4-check-3999f9871da2457ab295ea82ccaa58d2\multiple\todo.js:54:40)
    at Object.<anonymous> (C:\Users\Admin\AppData\Local\Temp\bai4-check-3999f9871da2457ab295ea82ccaa58d2\multiple\todo.js:73:18)
    at Module._compile (node:internal/modules/cjs/loader:1688:14)
    at Object..js (node:internal/modules/cjs/loader:1820:10)
    at Module.load (node:internal/modules/cjs/loader:1423:32)
    at Function._load (node:internal/modules/cjs/loader:1246:12)
    at TracingChannel.traceSync (node:diagnostics_channel:322:14)
    at wrapModuleLoad (node:internal/modules/cjs/loader:235:24)
    at Function.executeUserEntryPoint [as runMain] (node:internal/modules/run_main:171:5)
    at node:internal/main/run_main_module:36:49

Node.js v22.18.0
exit=1
```

Khi danh sách rỗng, `node todo.js next` cũng thoát mã **1**; đầu ra (cùng lỗi, với đường dẫn thư mục `empty`) là:

```text
DEBUG open = 0
C:\Users\Admin\AppData\Local\Temp\bai4-check-3999f9871da2457ab295ea82ccaa58d2\empty\todo.js:54
  console.log(`Việc tiếp theo: #${task.id}: ${task.title}`);
                                       ^

TypeError: Cannot read properties of undefined (reading 'id')
    at Object.next (C:\Users\Admin\AppData\Local\Temp\bai4-check-3999f9871da2457ab295ea82ccaa58d2\empty\todo.js:54:40)
    at Object.<anonymous> (C:\Users\Admin\AppData\Local\Temp\bai4-check-3999f9871da2457ab295ea82ccaa58d2\empty\todo.js:73:18)
    at Module._compile (node:internal/modules/cjs/loader:1688:14)
    at Object..js (node:internal/modules/cjs/loader:1820:10)
    at Module.load (node:internal/modules/cjs/loader:1423:32)
    at Function._load (node:internal/modules/cjs/loader:1246:12)
    at TracingChannel.traceSync (node:diagnostics_channel:322:14)
    at wrapModuleLoad (node:internal/modules/cjs/loader:235:24)
    at Function.executeUserEntryPoint [as runMain] (node:internal/modules/run_main:171:5)
    at node:internal/main/run_main_module:36:49

Node.js v22.18.0
exit=1
```

Cả hai trường hợp đều không in thông báo `Không còn việc nào chưa xong.`.

**Phần B. Kết luận.** Không chấp nhận bản bàn giao: `next` chọn đúng ID nhỏ nhất khi còn việc, nhưng in `DEBUG`; khi hết việc, nó truy cập `task.id` của `undefined`, ném lỗi và thoát mã 1; ngoài ra có helper không dùng và tệp `README.md` thừa. Trả lại agent: “Trong `todo.js`, sửa `next()` để bỏ dòng debug và khi không còn việc chưa xong thì chỉ in `Không còn việc nào chưa xong.` rồi thoát mã 0; giữ nguyên cách chọn ID nhỏ nhất, bỏ helper `listOpen()` không dùng và không thêm tệp.” Kiểm tra bằng `node todo.js next` khi còn nhiều việc mở, khi ID nhỏ hơn đã hoàn thành, khi mọi việc đã hoàn thành và khi danh sách rỗng; kết quả phải chỉ có đúng mẫu tương ứng, không nội dung thừa, và trường hợp không còn việc phải thoát mã 0.

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp hoặc lần chạy thực tế, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
