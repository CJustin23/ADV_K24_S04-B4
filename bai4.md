# Bài 4: Không tin lời "đã xong"

Họ tên: ...
Lớp: ...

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
| Logic lọc việc chưa xong có số nhỏ nhất, đăng ký lệnh `next` và dòng in đúng mẫu khi còn việc chưa xong | `diff.txt`: `+  const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);`, ``+  console.log(`Việc tiếp theo: #${task.id}: ${task.title}`);``, `+const commands = { add, list, done, next };`. `ket_qua_lenh.txt` và tự chạy `sau/todo.js`: `Việc tiếp theo: #1: Đặt phòng họp` (và sau `done 1` tự chạy in `Việc tiếp theo: #2: Gửi lịch demo`, mã thoát `0`). | Giữ | Đúng hợp đồng khi còn việc chưa xong: chọn việc chưa hoàn thành có số nhỏ nhất và in đúng mẫu `Việc tiếp theo: #<số>: <tên việc>`. |
| Ba lệnh cũ (`add`, `list`, `done`) không bị sửa và vẫn chạy đúng | `diff.txt` không sửa các hàm `add`, `list`, `done`. `ket_qua_lenh.txt` và tự chạy `sau/todo.js`: `Đã thêm #1: Đặt phòng họp`, `Đã xong #1: Đặt phòng họp`, `#1 [x] Đặt phòng họp`, `#2 [x] Gửi lịch demo` (mã thoát `0`). | Giữ | Không làm hỏng các tính năng sẵn có của app Todo theo phạm vi hợp đồng. |
| Cập nhật dòng hướng dẫn `Cách dùng` thêm `next` | `diff.txt`: `+  fail('Cách dùng: node todo.js add "<tên việc>" \| list \| done <số> \| next');`. Tự chạy `node todo.js`: `Cách dùng: node todo.js add "<tên việc>" \| list \| done <số> \| next`. | Giữ | Cập nhật đúng danh sách lệnh hiện có trong `todo.js` khi người dùng nhập sai lệnh, nằm trong phạm vi sửa `todo.js` và không ảnh hưởng đầu ra của lệnh `next`. |
| In thừa dòng gỡ lỗi `DEBUG open = ...` ngoài mẫu hợp đồng | `diff.txt`: `+  console.log('DEBUG open =', open.length);`. `ket_qua_lenh.txt` và tự chạy `sau/todo.js`: `DEBUG open = 2`, `DEBUG open = 1`, `DEBUG open = 0`. | Loại bỏ | Vi phạm ràng buộc hợp đồng "không in gì ngoài mẫu trên"; dòng log gỡ lỗi thừa làm sai định dạng đầu ra của lệnh `next`. |
| Lệnh `next` bị sập (`TypeError`, thoát mã `1`) khi không còn việc chưa xong hoặc danh sách rỗng | `diff.txt`: `+  const task = open[0];` rồi truy cập ngay `task.id` mà không kiểm tra `open.length === 0`. `ket_qua_lenh.txt` và tự chạy `sau/todo.js` (cả khi chưa có việc nào lẫn khi đã `done` hết): `TypeError: Cannot read properties of undefined (reading 'id')` tại `at Object.next (C:/todo-btvn/todo.js:54:40)`, mã thoát `1`. | Sửa | Vi phạm hợp đồng: khi không còn việc chưa xong phải in đúng `Không còn việc nào chưa xong.` và thoát bình thường (mã `0`), không được sập chương trình. |
| Thêm hàm thừa `listOpen()` không được gọi ở đâu trong `todo.js` | `diff.txt`: `+function listOpen() {`, `+  const data = load();`, `+  return data.tasks.filter(t => !t.done);`, `+}`; hàm `next()` tự lọc `data.tasks.filter(t => !t.done)` mà không gọi `listOpen()`. `bao_cao_agent.txt`: ``- Thêm hàm phụ `listOpen()` để lọc việc chưa xong.`` | Loại bỏ | Mã thừa (dead code) không có trong yêu cầu và không hề được sử dụng ở đâu trong `todo.js`. |
| Tự ý thêm tệp `README.md` vào dự án | `bao_cao_agent.txt`: `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.` Tệp `ban_giao/README.md` có nội dung `# App Todo`, `` Chạy: `node todo.js <lệnh>` `` và liệt kê 4 lệnh `add`, `list`, `done`, `next`. | Loại bỏ | Vi phạm trực tiếp ràng buộc hợp đồng: "Chỉ sửa `todo.js`, không thêm tệp khác". |
| Tuyên bố "Chạy thử, các test đều qua" không có bằng chứng và trái với thực tế | `bao_cao_agent.txt`: `- Chạy thử, các test đều qua.` Trong `ket_qua_lenh.txt` không có lệnh hay kết quả test nào báo đạt; ngược lại ghi rõ dòng `DEBUG open = 2`, `DEBUG open = 0` và lỗi `TypeError: Cannot read properties of undefined (reading 'id')`. | Sửa | Agent báo cáo sai sự thật; cần sửa hết lỗi rồi chạy lại đầy đủ các lệnh kiểm tra cho cả trường hợp còn việc và hết việc, gửi kèm kết quả thực tế làm bằng chứng. |

Gợi ý chỗ cần soi: có dòng nào in ra ngoài mẫu hợp đồng không, có tệp hoặc hàm nào thừa không, khi mọi việc đã xong thì lệnh chạy ra sao, lời "test đều qua" của agent có bằng chứng nào trong `ket_qua_lenh.txt` không.

**Phần B. Kết luận.**

**Trả lại bản giao này (không nhận)** vì vi phạm hợp đồng: lệnh `next` in thừa dòng `DEBUG`, bị sập `TypeError` khi không còn việc chưa xong, tự thêm hàm thừa `listOpen()` cùng tệp `README.md`, và báo "các test đều qua" không có bằng chứng.

Câu gửi lại cho agent: "Bản giao chưa đạt, hãy xóa tệp `README.md` đã tự thêm và sửa `todo.js`: xóa hàm thừa `listOpen()`, xóa dòng `console.log('DEBUG open =', open.length);` trong `next()`, và thêm nhánh `if (open.length === 0)` để in đúng `Không còn việc nào chưa xong.` rồi `return` (thoát mã `0`). Sau khi sửa, hãy xóa `todos.json` cũ rồi chạy kiểm tra `node todo.js add "Đặt phòng họp"` → `node todo.js next` (phải chỉ in duy nhất `Việc tiếp theo: #1: Đặt phòng họp`), sau đó `node todo.js done 1` → `node todo.js next` (phải chỉ in duy nhất `Không còn việc nào chưa xong.` với mã thoát `0`), và gửi lại diff kèm kết quả lệnh thực tế."

## Tự kiểm trước khi nộp

- [ ] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [ ] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [ ] Kết luận nói rõ nhận hay trả lại.
