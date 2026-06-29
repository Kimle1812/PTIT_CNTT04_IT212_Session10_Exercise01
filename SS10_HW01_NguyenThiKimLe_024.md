## **Phương án được chọn: Phương án B (Antigravity workspace \+ index toàn bộ thư mục)**

### **Lý do chọn:**

* Toàn diện về ngữ cảnh: Antigravity có khả năng index toàn bộ thư mục mã nguồn, giúp AI đọc xuyên suốt các Controller, Service, Repository và Filter mà không bị mất mối liên kết logic. Điều này đặc biệt quan trọng khi luồng Checkout trải dài nhiều lớp.  
* Tự động hóa phân tích nghiệp vụ: Prompt trong phương án B yêu cầu AI đóng vai trò *System Analyst*, từ đó sinh ra tài liệu SRS với cấu trúc chuẩn (Pre-conditions, Main flow, Exceptions). Đây chính là kỹ năng trọng tâm của Session 10: khai thác AI để tạo tài liệu hệ thống.  
* Giảm thiểu thất thoát ngữ cảnh (context loss): Vì toàn bộ dự án đã được index, AI không bị giới hạn bởi dung lượng prompt thủ công. Điều này đảm bảo logic nghiệp vụ không bị bỏ sót.  
* Phù hợp với mục tiêu học tập: Session 10 nhấn mạnh việc dùng công cụ AI chuyên biệt (Antigravity) để rèn luyện tư duy hệ thống, thay vì chỉ dùng Copilot như trợ lý code.

## **Phân tích rủi ro của các phương án còn lại**

### **Phương án A (VSCode \+ Copilot Chat, bôi đen từng đoạn code):**

* Lỗ hổng logic: Copilot chỉ giải thích từng đoạn code riêng lẻ, không có khả năng tổng hợp toàn bộ luồng nghiệp vụ. Người dùng phải tự ráp nối → dễ sai lệch hoặc bỏ sót.  
* Rủi ro thất thoát ngữ cảnh: Vì luồng Checkout nằm ở nhiều file, việc phân tích rời rạc khiến AI không thấy được mối quan hệ giữa Controller, Service, Repository và Filter.  
* Tốn thời gian: Người dùng phải thao tác thủ công nhiều lần, không phù hợp với yêu cầu tạo tài liệu SRS có hệ thống.

### **Phương án C (Copy thủ công 5 file vào ChatGPT/Gemini):**

* Giới hạn dung lượng prompt: Với dự án lớn, việc copy thủ công dễ vượt quá giới hạn ký tự, dẫn đến mất dữ liệu hoặc phải chia nhỏ → gây mất mạch logic.  
* Thiếu khả năng index: ChatGPT/Gemini không có cơ chế đọc toàn bộ project như Antigravity, nên chỉ phân tích được những gì được dán vào. Điều này làm giảm tính toàn diện.  
* Nguy cơ sai lệch nghiệp vụ: Nếu bỏ sót một file hoặc một đoạn quan trọng, tài liệu SRS sẽ không phản ánh đúng logic thực tế.

## **Kết luận**

* Đáp án chọn: Phương án B – Antigravity workspace \+ index toàn bộ thư mục Guai-api  
* Lý do loại trừ A và C:  
  * A: Phân tích rời rạc, dễ mất logic tổng thể.  
  * C: Giới hạn dung lượng prompt, nguy cơ bỏ sót và sai lệch nghiệp vụ.

