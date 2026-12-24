# myGrammar: bản dùng thử

Trợ lý viết và học tiếng Anh cho **máy Mac** và **trình duyệt Chrome, Edge**: sửa câu, dịch, tra từ, ôn từ vựng mỗi ngày. Trang này chỉ chứa file cài. Giới thiệu sản phẩm: [web5days.com](https://web5days.com/W5D/mygrammar).

| Bạn dùng | Tải về |
| --- | --- |
| Mac, macOS 14 trở lên | [**myGrammar-mac.zip**](https://github.com/hoplb93/mygrammar-releases/releases/latest/download/myGrammar-mac.zip) |
| Chrome hoặc Edge 125 trở lên, trên máy tính | [**mygrammar-chrome.zip**](https://github.com/hoplb93/mygrammar-releases/releases/latest/download/mygrammar-chrome.zip) |

Đây là bản dùng thử nên cần cài bằng tay, mất khoảng 3 phút. Không cài được trên điện thoại.

## Cài trên Mac

1. Tải `myGrammar-mac.zip`, bấm đúp để giải nén.
2. Kéo **myGrammar** vào thư mục **Applications** (Ứng dụng).
3. Mở myGrammar từ thư mục Applications. macOS báo chưa kiểm tra được ứng dụng. Bấm **Done** (Xong). Đừng bấm Move to Trash (Chuyển vào thùng rác).
4. Mở **System Settings → Privacy & Security** (Cài đặt hệ thống → Quyền riêng tư & Bảo mật), kéo xuống phần **Security** (Bảo mật).
5. Cạnh dòng nói về myGrammar, bấm **Open Anyway** (Vẫn mở), rồi nhập mật khẩu máy Mac để xác nhận.

Từ lần sau, bạn mở app như bình thường.

**Vì sao macOS chặn?** Bản dùng thử chưa được đăng ký với Apple, nên macOS chưa biết ai làm ra nó. Hãy chỉ tải từ trang này. Bạn không cần tắt tính năng bảo vệ nào của máy, và không cần dán lệnh nào vào Terminal. Nếu ai đó yêu cầu như vậy, đừng làm theo.

**Cập nhật:** tải bản mới, thoát myGrammar, kéo bản mới vào Applications và chọn **Replace** (Thay thế). Từ vựng và tiến độ học vẫn còn. macOS có thể hỏi lại bước 4 và 5, và hỏi lại quyền dùng micro.

## Cài trên Chrome hoặc Edge

1. Tải `mygrammar-chrome.zip` và giải nén. Đặt thư mục `mygrammar-chrome` ở chỗ bạn sẽ không xóa, ví dụ trong Documents (Tài liệu).
2. Mở trang `chrome://extensions` (Edge: `edge://extensions`): chép địa chỉ này vào thanh địa chỉ rồi nhấn Enter.
3. Bật **Developer mode** (Chế độ dành cho nhà phát triển).
4. Bấm **Load unpacked** (Tải tiện ích đã giải nén) và chọn thư mục `mygrammar-chrome`. Trên Windows, giải nén có thể tạo hai thư mục trùng tên lồng nhau: hãy chọn thư mục có file `manifest.json` nằm ngay bên trong.
5. Bấm hình mảnh ghép cạnh thanh địa chỉ và ghim **myAgent**. Đó là tên của tiện ích myGrammar trong trình duyệt.

Đừng xóa hoặc đổi chỗ thư mục sau khi cài, vì trình duyệt đọc tiện ích từ đó.

**Cập nhật:** bản này không tự cập nhật. Tải bản mới, chép đè lên thư mục cũ, rồi bấm nút tải lại (mũi tên vòng) của myAgent trong trang tiện ích.

## Dùng AI

Đăng nhập bằng tài khoản [web5days.com](https://web5days.com/register) trong phần Cài đặt để dùng AI của W5D (đang thử nghiệm, có thể tạm ngừng). Bạn cũng có thể dùng Ollama trên máy hoặc API key riêng.

## Gặp lỗi

Nhắn cho chúng tôi qua [web5days.com](https://web5days.com), kèm tên máy, phiên bản macOS hoặc trình duyệt, và ảnh chụp thông báo lỗi.

`SHA256SUMS.txt` trong mỗi bản phát hành có mã kiểm tra của các file. Giấy phép của phần mềm bên thứ ba nằm trong từng gói (`THIRD-PARTY-NOTICES.txt`).
