# Lucid

Một skill giải thích bằng tiếng Việt cho người đang đọc mã, xem thay đổi trong Git hoặc vướng ở một bước giải. Bạn có thể chỉ vào đúng dòng mình chưa hiểu. Khi mới mở cả một dự án, có thể nhờ Lucid vẽ đường đi của một thao tác rồi chỉ chỗ nên đọc đầu tiên.

## Cài đặt

Nếu đang dùng công cụ `skills`, chạy:

```sh
npx skills add https://github.com/tiennam-nguyen/Lucid --skill lucid
```

Hoặc chép **cả thư mục [skills/lucid](skills/lucid)** vào thư mục skills của ứng dụng hỗ trợ `SKILL.md`. Giữ các thư mục con bên trong. Lucid dùng công cụ đọc mã và khả năng hiển thị sơ đồ sẵn có của ứng dụng. Khi nơi đọc chỉ hiển thị văn bản, Lucid có thể vẽ bằng ký tự.

## Thử ngay

- **Mới vào dự án** — “Dùng $lucid. Khi khách bấm đặt hàng, dữ liệu đi qua đâu? Vẽ đường đi, chỉ mình hàm nào quyết định còn hàng và tệp nào có thể lướt.”
- **Đang xem Git diff** — “Giữ nguyên một giỏ hàng, chỉ mình khi nào tiền khách phải trả khác bản cũ. Mình nên đọc dòng nào để tự kiểm?”
- **Đang giải bài** — “Mình biết 5! rồi. Khi xếp A, A, B, C, D, tại sao phải chia cho 2? Chỉ gỡ chỗ đó thôi.”
- **Đang đọc tài liệu** — “Mình chưa hình dung được vì sao vừa lưu mà vẫn có thể thấy dữ liệu cũ. Cho ví dụ đời thường rồi nối từng phần về câu này giúp mình.”

Để hỏi về một dự án cụ thể, mở kho mã trong ứng dụng hoặc đưa đoạn mã, bản thay đổi hay phần tài liệu cần đọc. Bạn có thể chuyển từ “cho mình gợi ý” sang “giải luôn bước này” ngay giữa chừng.

## Tham khảo thiết kế

Lucid phát triển từ *Resonance Teacher v3*, *ARCHON v3*, *KAIROS Navigator v3*, *Precision Teacher*, *Viet Clear Writing*, *Vietnamural* và các ghi chú *Insights*. Các ví dụ trong gói này được viết riêng cho Lucid.

- Cách chọn độ sâu, làm mẫu và để người học tự thử có tham khảo [teach-skill](https://github.com/grandiser/teach-skill), [socratic-tutor](https://github.com/janestreet/agent_skills) và [teach-me](https://github.com/citypaul/.dotfiles/tree/main/claude/.claude/skills/teach-me).
- Cách nối trực giác với lời giải chính xác có tham khảo [feynman-technique](https://github.com/guicortei/feynman-technique) và [explain-simply](https://www.skills.sh/fudesign2008/open-skills/explain-simply).
- Việc chọn giữa văn bản, bảng, sơ đồ và hình tương tác có tham khảo [visual-explainer](https://github.com/nicobailon/visual-explainer) và [explain](https://github.com/asunchu/explain).
