# Incident Playbook — LegalAI

**Tuấn Khải | Day 21 Workshop 3**

_Nguyên tắc: Đơn giản đến mức founder mệt mỏi 3h sáng cũng làm theo được._

---

## Tình huống trigger

HR Manager đăng lên Facebook group "HR Vietnam" (15K members): AI của LegalAI cite sai điều luật. Kèm screenshot. 200 reactions trong 30 phút, đang có dấu hiệu viral.

---

## 0–5 phút — VERIFY

**Check log ở đâu:**

1. Helicone dashboard → filter timestamp → tìm session có keyword liên quan
2. Nếu Helicone chưa setup: OpenAI API dashboard → Usage logs → filter thời gian

**Verify thật hay fake:**

- Lấy exact text trong screenshot → search trong Helicone log
- Khớp timestamp + content = **thật** → xử lý tiếp
- Không tìm thấy log = **khả năng fake** → DM hỏi customer trước, không phản ứng public vội

**Verify mức độ sai:**

- Sai số điều nhưng nội dung đúng → lỗi nhỏ, vẫn xử lý
- Sai cả nội dung → nghiêm trọng, gọi luật sư PT ngay

---

## 5–15 phút — STOP THE BLEEDING

**Chọn: Soft kill — switch sang rule-based fallback**

_(Không hard kill vì 5 DN beta đang dùng — hard kill tạo complaint thứ hai chồng lên complaint đầu)_

```
Flip env var: AI_MODE=fallback
```

Chatbot hiển thị:

> _"LegalAI đang tạm thời bảo trì để cập nhật knowledge base. Vui lòng liên hệ trực tiếp founder để được hỗ trợ: [số điện thoại Tuấn Khải]."_

**Nếu chưa có fallback mode:** tighten prompt ngay — thêm instruction:

> _"Chỉ cite điều khoản nếu có trong knowledge base được xác nhận. Nếu không chắc, nói: 'Điểm này cần xác nhận thêm với luật sư — không cite điều khoản cụ thể.'"_

**Đồng thời:**

- Gọi luật sư PT → xác nhận nội dung đúng (không tự sửa KB khi chưa có xác nhận)
- Nhắn Slack #all: _"Đang có incident. Tôi đang xử lý. Không ai reply comment trên Facebook cho đến khi tôi xử lý xong."_

---

## 15–30 phút — COMMUNICATE

**Bước 1: DM cá nhân cho customer bị ảnh hưởng**

> Chị [Tên], em là Tuấn Khải — founder LegalAI.
>
> Em vừa thấy post của chị và đã check log ngay. Xác nhận: AI của em cite số điều sai. Đây là lỗi của em, không phải của chị.
>
> Em đã tạm dừng tính năng này để review lại toàn bộ knowledge base với luật sư. Sẽ update chị kết quả trong 24h.
>
> Để bù đắp: em hoàn toàn miễn phí 3 tháng sử dụng cho chị — không cần làm gì, em tự xử lý phía hệ thống.
>
> Chị có thể gọi thẳng cho em nếu cần xác nhận điều khoản đúng ngay hôm nay: [số điện thoại]. Em bắt máy.
>
> — Tuấn Khải
> Founder, LegalAI

_Gửi từ: email cá nhân founder, KHÔNG phải support@_
_Nếu không reply trong 30 phút: gọi điện trực tiếp_

**Bước 2: Comment public vào post Facebook**

> _"Chào chị [Tên], em là Tuấn Khải — founder LegalAI. Xác nhận: AI của em cite số điều sai trong trường hợp này. Em đã liên hệ riêng với chị và đang fix cùng luật sư. Cảm ơn chị đã phản hồi thẳng thắn — đây chính xác là lý do beta testing tồn tại."_

_(Dưới 280 ký tự. Không xin lỗi dài dòng. Không giải thích kỹ thuật. Founder tự xuất hiện = signal mạnh nhất.)_

---

## 24h — FOLLOW UP

- [ ] Update customer: knowledge base đã fix, luật sư xác nhận — gửi kết quả review đúng
- [ ] Post ngắn trong HR Vietnam group: _"Đã cập nhật knowledge base với xác nhận từ luật sư. Ai trong group muốn re-check hợp đồng — liên hệ em trực tiếp, miễn phí lần này."_
- [ ] Email update investor nếu incident có khả năng ảnh hưởng đến milestone

---

## 48h — POSTMORTEM

- [ ] Root cause: hallucination hay knowledge base sai?
- [ ] Fix cụ thể: update KB + thêm validation layer (Helicone whitelist alert)
- [ ] Ritual update: thêm vào Friday check — _"AI có cite số điều khoản nào tuần này không? Đúng hết chưa?"_
- [ ] Document compensation action (giữ record cho mục đích pháp lý)

---

## Thứ tự comm — ai biết trước

1. Customer bị ảnh hưởng (DM cá nhân, founder voice) — ngay lập tức
2. Team (Slack #all) — trong 15 phút
3. Public (comment Facebook, founder voice) — trong 30 phút
4. Investor (email update) — sau 24h

---

## Lưu ý đặc thù LegalAI

Incident của LegalAI khác DPD ở một điểm: DPD bị viral vì _buồn cười_, LegalAI có thể bị viral vì _gây hại thật_. HR Manager dùng output sai để đàm phán hợp đồng là thiệt hại có thể chứng minh được. Vì vậy:

- Compensation không chỉ là goodwill — là signal pháp lý rằng bạn nhận trách nhiệm và đã khắc phục
- Luôn giữ record của mọi compensation action
- Không tự nhận "AI tư vấn pháp lý" — luôn giữ framing "công cụ giúp biết câu cần hỏi luật sư"
