# Individual reflection — Đỗ Đình Hoàn-2A202600036

## 1. Role

Agent engineer + full-stack AI integration. Phụ trách thiết kế luồng agent voice trong xe, tích hợp Gemini Live với backend tools, quản lý state của xe và đồng bộ trạng thái giữa backend và frontend.

## 2. Đóng góp cụ thể

* Thiết kế lại kiến trúc agent theo luồng thống nhất: **voice input -> Gemini Live -> tool call -> backend API -> state update -> frontend sync -> Gemini Live -> voice output**.
* Loại bỏ phần phụ thuộc vào OpenAI trong luồng xử lý chính, chuyển sang dùng **Gemini Live cho toàn bộ tác vụ** gồm nhận voice, xử lý hội thoại, gọi tool và trả lời bằng voice.
* Chỉnh sửa backend để các tool không chỉ trả kết quả văn bản mà còn có thể **gọi POST API để cập nhật trạng thái xe thực tế**.
* Xây dựng / hoàn thiện class **Vehicle** để quản lý trạng thái trung tâm của xe như điều hòa, đèn, khóa xe và các thông số liên quan.
* Đồng bộ state từ backend sang frontend để khi agent gọi tool, giao diện cũng thay đổi theo thay vì chỉ phản hồi bằng lời.
* Thêm các tool mới gồm:

  * **weather tool**: trả lời thông tin thời tiết bằng voice, không cần render lên UI
  * **lock vehicle tool**: giả lập khóa xe
  * **light control tool**: giả lập bật / tắt đèn
  * **open external app tool**: giả lập mở ứng dụng ngoài như YouTube
* Tổ chức lại code theo hướng sạch và gọn hơn, tách rõ luồng **agent -> tool -> API -> state -> frontend** để dễ bảo trì.
* Thêm file **user_preferences.md** chứa các thông tin cố định về sở thích và thói quen người dùng để agent có thể cá nhân hóa hành vi. Ví dụ: khi người dùng yêu cầu bật điều hòa, hệ thống sẽ tự chọn mức nhiệt độ đúng theo preference đã lưu.

## 3. SPEC mạnh/yếu

* **Mạnh nhất:** kiến trúc agent có tính end-to-end rõ ràng. Hệ thống không dừng ở mức “model gọi được tool” mà đi tiếp đến bước cập nhật state và phản ánh thay đổi đó lên frontend. Điều này làm prototype giống sản phẩm thực tế hơn.
* **Mạnh nhất (2):** phần cá nhân hóa bằng `user_preferences.md` giúp agent không chỉ phản hồi lệnh mà còn thể hiện hành vi thông minh hơn theo ngữ cảnh người dùng.
* **Yếu nhất:** một số tool mới hiện vẫn ở mức giả lập như khóa xe, bật đèn, mở YouTube. Điều này phù hợp với MVP nhưng chưa phản ánh đầy đủ độ phức tạp khi tích hợp với hệ thống xe thật hoặc thiết bị thật.
* **Yếu nhất (2):** state synchronization đã có nhưng chưa bao phủ hết các tình huống lỗi như API timeout, frontend mất đồng bộ hoặc tool trả kết quả thành công nhưng UI chưa refresh đúng lúc.

## 4. Đóng góp khác

* Rà soát lại cấu trúc backend và frontend để giảm coupling giữa phần hội thoại AI và phần quản lý trạng thái xe.
* Hỗ trợ chuẩn hóa tên tool, format request/response và luồng cập nhật state để code dễ đọc hơn.
* Đề xuất cách tổ chức preference cố định theo file markdown thay vì hard-code trực tiếp trong logic agent, giúp dễ chỉnh sửa và mở rộng sau này.
* Kiểm tra các tình huống demo chính để đảm bảo khi agent thực hiện lệnh thì giao diện có phản hồi tương ứng.

## 5. Điều học được

Qua phần này, mình hiểu rõ hơn rằng một AI agent hữu ích không chỉ là model trả lời đúng, mà phải **gắn được với state thật của hệ thống**. Nếu model gọi tool thành công nhưng UI không đổi, trải nghiệm người dùng vẫn bị gãy. Vì vậy, phần quan trọng không chỉ là prompt hay model, mà còn là thiết kế kiến trúc kết nối giữa agent, backend, state và frontend.

Mình cũng học được rằng với các sản phẩm voice agent, việc dùng một luồng thống nhất như Gemini Live cho cả input voice, reasoning, tool orchestration và output voice giúp hệ thống nhất quán hơn, giảm độ phức tạp khi tích hợp nhiều nền tảng AI khác nhau.

## 6. Nếu làm lại

Nếu làm lại, mình sẽ thiết kế state model và API contract sớm hơn ngay từ đầu, trước khi tích hợp model. Ở giai đoạn đầu, việc tập trung vào chuyện “gọi được tool” dễ tạo cảm giác hệ thống đã chạy, nhưng thực tế phần khó hơn là làm sao để thay đổi đó đi xuyên suốt từ backend tới frontend một cách sạch và ổn định.

Ngoài ra, mình sẽ bổ sung test sớm hơn cho các tình huống đồng bộ trạng thái, ví dụ:

* agent nói đã khóa xe nhưng trạng thái frontend chưa đổi
* tool bật điều hòa thành công nhưng nhiệt độ không lấy đúng từ preferences
* backend update thành công nhưng response không đủ dữ liệu để frontend render

## 7. AI giúp gì / AI sai gì

* **Giúp:** AI hỗ trợ brainstorming kiến trúc tổng thể cho voice agent, đề xuất tách rõ các lớp như agent layer, tool layer, state layer và presentation layer. AI cũng hữu ích khi gợi ý các edge case cho luồng đồng bộ trạng thái.
* **Giúp:** AI hỗ trợ viết nhanh một số skeleton code cho backend API, class quản lý trạng thái xe và format tool definitions.
* **Sai / mislead:** AI đôi khi gợi ý giải pháp quá rộng hoặc quá “platform-generic”, ví dụ đề xuất thêm nhiều abstraction phức tạp trong khi MVP chỉ cần luồng rõ ràng, dễ debug. Nếu làm theo toàn bộ thì code có thể bị over-engineered.
* **Bài học:** AI rất tốt để tăng tốc và gợi ý hướng đi, nhưng khi xây dựng MVP thì người làm vẫn phải kiểm soát scope và ưu tiên sự đơn giản, đồng bộ và dễ demo.

## 8. Tự đánh giá

Phần mình đóng góp tập trung vào việc biến agent từ mức “chatbot có thể gọi tool” thành một hệ thống gần với sản phẩm hơn, nơi hành động của AI thực sự thay đổi trạng thái xe và phản ánh lên giao diện. Mình nghĩ đây là phần quan trọng để demo trở nên thuyết phục, vì nó cho thấy agent không chỉ nói mà còn **thực thi hành động và đồng bộ được với hệ thống**.
