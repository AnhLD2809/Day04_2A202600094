# ✈️ TravelBuddy - Trợ lý Du lịch Thông minh (AI Agent)

## Giải thích cho những thay đổi trong system_prompt

# [GIẢI THÍCH CHO PHẦN RULES]: 
# Định hình luồng tư duy (Chain of Thought). Ép Agent phải liên kết các tool với nhau theo đúng thứ tự thay vì gọi rời rạc, đồng thời đảm bảo người dùng nhận được một câu trả lời trọn gói duy nhất ở cuối cùng.

# [GIẢI THÍCH CHO PHẦN TOOLS_INSTRUCTION]: 
# Thay vì chỉ liệt kê tên tool như file gốc, việc mô tả chi tiết giúp Agent (LLM) hiểu rõ chức năng. Quan trọng nhất là chỉ định rõ mối liên kết: phải dùng kết quả ngân sách của calculate_budget làm đầu vào (màng lọc giá) cho search_hotels.

# [GIẢI THÍCH CHO PHẦN RESPONSE_FORMAT]: 
# Cụ thể hóa các dấu ba chấm "..." thành các trường thông tin bắt buộc. Việc này khắc phục lỗi Agent trả lời thiếu thông tin (ví dụ: quên báo giá vé) và giúp format đầu ra luôn đồng nhất, chuyên nghiệp.

# [GIẢI THÍCH CHO PHẦN CONSTRAINTS]: 
# Thiết lập 3 hàng rào an toàn: 
# (1) Tránh bị bẻ lái hỏi chuyện ngoài lề (Jailbreak). 
# (2) Bảo vệ ngân sách của khách - yếu tố sống còn của sản phẩm. 
# (3) Chống ảo giác (Anti-hallucination): ép Agent trung thực báo hết vé/hết phòng thay vì tự bịa data nếu tool không tìm ra.
