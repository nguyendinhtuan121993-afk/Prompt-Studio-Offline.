PROMPT STUDIO OFFLINE - HƯỚNG DẪN CÀI TRÊN IPHONE

GÓI NÀY LÀ PWA TĨNH, KHÔNG CÓ API VÀ KHÔNG CẦN BACKEND.

CÀI ĐẶT
1. Giải nén toàn bộ thư mục prompt-studio-pwa.
2. Đưa TOÀN BỘ các file trong thư mục lên một hosting HTTPS tĩnh (khuyến nghị GitHub Pages).
3. Mở URL HTTPS đó bằng Safari trên iPhone khi đang có Internet.
4. Chạm nút Chia sẻ của Safari > Thêm vào màn hình chính > bật “Mở dưới dạng ứng dụng web” nếu tùy chọn xuất hiện > Thêm.
5. Mở Prompt Studio từ biểu tượng trên màn hình chính. Mở online lần đầu để service worker lưu giao diện; sau đó có thể bật chế độ máy bay để thử offline.

CẬP NHẬT
Khi có bản mới, thay các file trên hosting, tăng CACHE version trong sw.js (ví dụ prompt-studio-shell-v2), sau đó mở app online một lần.

DỮ LIỆU
- Lựa chọn, prompt và ảnh tham chiếu được lưu trong IndexedDB trên thiết bị.
- Xuất JSON định kỳ trong mục Dữ liệu & sao lưu.
- Nhập JSON sẽ thay thế dữ liệu hiện có sau khi xác nhận.
- Xóa dữ liệu trang web hoặc gỡ ứng dụng có thể làm mất dữ liệu; hãy sao lưu trước.

LƯU Ý
- PWA cần được phục vụ qua HTTPS (hoặc localhost) để service worker hoạt động. Không chạy ổn định bằng cách mở trực tiếp file HTML từ ứng dụng Tệp.
- Ứng dụng chỉ quản lý prompt và ảnh tham chiếu; không gửi ảnh tới Gemini, Muse hay dịch vụ AI nào.
- Khi tạo ảnh/video bằng dịch vụ AI, người dùng tự tải ảnh tham chiếu và prompt lên dịch vụ đó.
