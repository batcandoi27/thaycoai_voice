# ThaycoAi Voice

Ứng dụng Windows tối giản dùng chức năng nhận dạng giọng nói có sẵn trong Google Chrome
để nhập tiếng Việt, tiếng Anh hoặc nội dung Việt–Anh vào Word, trình duyệt và ứng dụng khác.

## Sử dụng

1. Chạy `ThaycoAi_Voice_V1_13_30072026.exe`.
2. Đặt con trỏ tại nơi cần nhập văn bản.
3. Bấm `Ctrl+Alt+D`.
4. Lần chạy đầu tiên, cho phép microphone một lần. Profile Chrome riêng sẽ ghi nhớ quyền này.
5. Nói. Có thể nghỉ giữa câu; ứng dụng sẽ tự bắt đầu nghe lại.
6. Ở cả chế độ Clipboard và Gõ trực tiếp Unicode, từ đang nhận dạng được truyền
   đồng thời vào khung Voice và ô đích, không chờ cờ `final`. Nếu Google sửa từ
   tạm, app tự xoá phần đuôi cũ rồi nhập lại phần đúng.
7. Bấm `Ctrl+Alt+D` lần nữa hoặc nút **Dừng** để chốt đoạn cuối.
8. `Ctrl+Alt+X` dùng để huỷ phần nhận dạng tiếp theo; chữ đã stream vào ô đích vẫn được giữ.
9. Giữ `Ctrl` khi nói để mỗi từ nói ra xoá một từ cuối do phiên Voice vừa nhập.
   Giữ `Alt` khi nói để nhập nguyên văn `ok`, `chấm`, `phẩy`… mà không chạy lệnh đặc biệt.

Ứng dụng nằm ở khay hệ thống. Nhấp trái vào biểu tượng để bắt đầu/dừng. Nhấp phải để mở
menu gồm Bắt đầu/Dừng, Huỷ, Cài đặt, Đặt lại phím tắt mặc định và Thoát.
Biểu tượng khay là chữ **N trắng trong vòng tròn xanh lá** để không nhầm
với các bản cũ.

Khi khởi động, ứng dụng tự yêu cầu các bản cũ thoát, sau đó quét và tắt những tiến
trình có tên `GoogleVoicePaste*.exe` hoặc `ThaycoAi_Voice*.exe` còn sót. Các cửa sổ
Chrome nhận dạng `GVP-*` cũ hoặc `ThaycoAi Voice` bị bỏ lại cũng được đóng tự động.
Nếu bản cũ đang chạy bằng quyền Administrator, V1.13 tự hiện hộp thoại UAC và tự
khởi động lại với đủ quyền để kết thúc bản cũ.

## Dùng thử và kích hoạt

- Lần chạy đầu tiên bắt đầu **7 ngày dùng thử**; trong thời gian này app hoạt động
  đầy đủ và chưa bắt nhập mã.
- Hết 7 ngày, app bắt buộc nhập mã kích hoạt trước khi mở các chức năng.
- Mã được kiểm tra qua HTTPS với `productId` cố định là `thaycoai_voice` và một
  mã thiết bị đã băm SHA-256; app không gửi tên máy thô lên API.
- Sau khi hợp lệ, mã được Windows DPAPI mã hoá trong Registry của người dùng và
  tự dùng lại. Người dùng chỉ nhập một lần trên máy đó.
- Kết quả hợp lệ được cache 24 giờ để app mở nhanh. Nếu máy chủ tạm thời không
  truy cập được, app cho phép dùng dự phòng ngoại tuyến tối đa 7 ngày kể từ lần
  kiểm tra thành công gần nhất.
- Mốc bắt đầu và lần chạy gần nhất dùng giờ UTC. Nếu đồng hồ bị lùi bất thường,
  thời gian dùng thử không được kéo dài.
- Có thể mở **Bản quyền / Kích hoạt bản quyền** từ menu khay để xem trạng thái,
  kích hoạt sớm hoặc kiểm tra lại mã đã lưu.

Menu khay có thêm **Donate**:

- giới thiệu phiên bản đang chạy;
- hiển thị trực tiếp `thaycoai@gmail.com` ngay trong submenu và mở email góp ý,
  thắc mắc hoặc liên hệ donate khi bấm vào.

Menu khay có nút **Cập nhật từ GitHub** mở trực tiếp:
`https://github.com/batcandoi27/thaycoai_voice/tree/main/release`.

Trong **Cài đặt**, có thể:

- nhập trực tiếp hai tổ hợp phím tắt tùy chỉnh cho Bắt đầu/Dừng và Huỷ;
- chọn giao diện Tiếng Việt hoặc English; mặc định là Tiếng Việt;
- chọn nhận dạng Tiếng Việt, English (US), hoặc Việt + Anh ưu tiên tiếng Việt;
- chọn **Clipboard (nhanh nhất)** hoặc **Gõ trực tiếp Unicode**; mặc định Clipboard;
- chỉnh thời gian nghe lại sau khoảng nghỉ (`50–2000 ms`, mặc định `100 ms`);
- chỉnh thời gian chờ chốt đoạn cuối (`100–3000 ms`, mặc định `300 ms`);
- bật/tắt **Nhận dạng lệnh dấu câu**; mặc định bật;
- lưu toàn bộ lựa chọn cho những lần chạy sau.

## Dấu câu và viết hoa tự động

App thay các lệnh dấu câu được nói bằng Tiếng Việt hoặc English ngay trong đoạn
nhận dạng tạm, đoạn final và văn bản gửi vào ô đích:

| Tiếng Việt | English | Kết quả |
| --- | --- | --- |
| `dấu chấm`, `chấm hết`, `chấm` | `full stop`, `period` | `.` |
| `dấu phẩy`, `phẩy` | `comma` | `,` |
| `dấu chấm hỏi`, `chấm hỏi` | `question mark` | `?` |
| `dấu chấm than`, `chấm than` | `exclamation mark`, `exclamation point` | `!` |
| `dấu hai chấm`, `hai chấm` | `colon` | `:` |
| `dấu chấm phẩy`, `chấm phẩy` | `semicolon`, `semi colon` | `;` |
| `dấu ba chấm`, `ba chấm` | `ellipsis` | `...` |

App tự bỏ khoảng trắng thừa trước dấu câu, viết hoa chữ đầu tiên của phiên đọc
và chữ cái đầu tiên sau dấu `.`, `?`, `!`. Quy tắc này áp dụng cho cả Tiếng Việt,
English và chế độ Việt + Anh.

Khung nhận dạng có kích thước `360 × 190`, không thanh tiêu đề, luôn nổi trên cùng và chỉ
hiện khoảng 3–5 dòng văn bản. Ứng dụng ưu tiên đặt khung **phía trên** ô nhập. Nếu
ô nhập quá gần mép trên và không đủ chỗ, app chuyển sang **bên phải** để tránh che;
phía dưới rồi bên trái chỉ là các vị trí dự phòng khi không còn đủ chỗ.
Kéo vùng thanh công cụ có biểu tượng microphone để di chuyển khung; vị trí mới không bị
ép quay lại trong phiên nghe. Cửa sổ vẫn luôn nổi trên các cửa sổ khác.
Khung chữ luôn tự cuộn xuống đáy và giữ một dòng trống phía dưới đoạn đang nhận dạng,
giúp dòng mới nhất không bị dính sát mép dưới.

Nói riêng từ `OK`, `okay`, `okey`, `ô kê`, `ô-kê` hoặc `ôkê` với bất kỳ kiểu
viết hoa/thường nào để kết thúc bằng giọng nói. App không
chèn từ lệnh này vào văn bản; nếu có chữ đứng trước `OK` trong cùng đoạn nhận dạng,
app gửi phần chữ đó trước. Nếu chữ vẫn đang màu xanh nhạt, app chuyển nó thành đoạn
đã chốt màu xanh rồi mới gọi bước flush đồng bộ để EXE xác nhận thao tác chèn đã chạy,
chờ thêm `350 ms` ở chế độ Clipboard hoặc `120 ms` ở chế độ Unicode cho ô đích nhận
sự kiện rồi mới đóng cửa sổ.

## Yêu cầu

- Windows 10/11 64-bit.
- Google Chrome đã được cài đặt.
- Có kết nối Internet.
- Microphone hoạt động.
