# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| - | A | 2573683 | Không dùng agent (Claude Code chưa đăng nhập) | src/filters.js (tự sửa) | tests 14, pass 7, fail 7 | Sửa | Claude Code báo `Not logged in`, không đổi tệp. Diff chỉ thay thân filterByStatus; npm test: 7 pass. Thử ` Done ` ra T3, trạng thái sai trả mảng mới và done chuỗi, số đều tính chưa xong. |
| - | B | b952e05 | Không dùng agent (Claude Code chưa đăng nhập) | src/report.js (tự sửa) | tests 14, pass 9, fail 5 | Sửa | Diff chỉ thay thân countOverdueByAssignee; 2 test B qua. Thử 07/12 ra Nam 2, Chưa giao 1; 08/12 thêm Linh 1; done chuỗi và số vẫn đếm, ngày giờ không hợp lệ báo đúng lỗi. |
| - | C | 23d3def | Không dùng agent (Claude Code chưa đăng nhập) | src/tasks.js (tự sửa) | tests 14, pass 12, fail 2 | Sửa | Diff chỉ thay thân renameTask; 3 test C qua. Thử trim tên, giữ nguyên danh sách gốc; null và chuỗi trắng báo lỗi rỗng, 61 ký tự báo lỗi dài, T9 báo không có việc. |
| - | D | 683fd02 | Không dùng agent | src/tabs.js (tự sửa) | tests 14, pass 14, fail 0 | Giữ | Diff chỉ thay thân renderTabs; 2 test D qua và toàn bộ 14 test qua. Thử ACTIVE ra Tất cả (6) · [Đang làm (5)] · Đã xong (1); done chuỗi, số đều tính đang làm. |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

Claude Code được gọi một lần trước phần A ở chế độ `acceptEdits` nhưng dừng với `Not logged in`, chưa thực hiện yêu cầu và chưa sửa tệp. Nội dung đã đưa vào lệnh:

### Lượt 1

Chỉ làm phần A trong src/filters.js: cài đặt filterByStatus(tasks, status). done === true mới là đã xong; mọi giá trị khác là chưa xong. status là chuỗi thì trim và chuyển chữ thường; all trả mọi việc, active trả chưa xong, done trả đã xong. status khác, không truyền, null, số đều lấy mọi việc, không lỗi. Luôn trả mảng mới, giữ thứ tự và không sửa tasks hay phần tử. Chỉ sửa src/filters.js; không sửa test, tệp khác, không commit. Trả lời ngắn về thay đổi.
