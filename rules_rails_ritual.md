# Rules / Rails / Ritual — LegalAI

**Tuấn Khải | Day 21 Workshop 1**

---

## Risk được chọn

AI cite sai điều luật → HR Manager ký hợp đồng lao động dựa trên thông tin sai → tranh chấp lao động / bị phạt hành chính → mất trust, churn hàng loạt.

---

## R1 — RULES

**AI Safety Rules — LegalAI v1**
_(Tuấn Khải viết, lưu Notion, update khi có thay đổi — không quarterly review)_

- **KHÔNG** paste nội dung hợp đồng khách hàng vào ChatGPT public / Claude.ai free / bất kỳ LLM public nào — vi phạm NĐ 13/2023 PDPA và DPA đã ký với khách.
- **DÙNG** OpenAI API qua backend riêng (đã setup abstraction layer) — data không train model, có audit log Helicone.
- **KHÔNG** sửa knowledge base BLLD 2019 / NĐ 145/2020 mà không có luật sư PT review — mọi update phải có version stamp + luật sư xác nhận trước khi deploy.
- **KHÔNG** deploy tính năng mới liên quan đến legal output mà không qua pre-launch review 2 người (founder + luật sư PT).
- Vi phạm → founder talk 1-1. Lần 2 → let go.

_Update mechanism: [Notion link] — update ngay khi có thay đổi vendor/regulation, không chờ quarterly review._

---

## R2 — RAILS

**Budget: $0/tháng | Implement: 2 ngày**

| Tool                              | Mục tiêu                                                                                                                     | Cost                |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| **Helicone** (free tier)          | Log toàn bộ LLM prompt/response. Alert khi response cite số điều không có trong whitelist BLLD 2019.                         | $0 (100K req/tháng) |
| **git-secrets + precommit hooks** | Chặn API keys, nội dung hợp đồng khách hàng bị commit lên git. Block commit nếu phát hiện pattern PII hoặc contract content. | $0 (OSS)            |

_Tổng Rails cost: $0/tháng_

---

## R3 — RITUAL

**Friday Legal Sanity Check — 30 phút mỗi tuần**

Founder (Tuấn Khải) + luật sư PT:

- Nhìn lại Helicone log tuần: có prompt nào AI cite điều luật lạ / không có trong knowledge base không?
- Kiểm tra Công báo: NĐ/TT mới nào liên quan lao động không?
- Gọi 1 beta user trong tuần.

**Câu hỏi founder hỏi customer mỗi tuần:**

> _"Lần gần nhất bạn dùng LegalAI — bạn có mang danh sách điểm cần hỏi đến gặp luật sư không? Luật sư phản hồi thế nào về danh sách đó?"_

| Ritual                                                                    | Tần suất    |
| ------------------------------------------------------------------------- | ----------- |
| Friday Legal Sanity Check (founder + luật sư PT, 30')                     | Mỗi tuần    |
| Customer Friday — gọi 1 beta user                                         | Mỗi tuần    |
| Pre-launch review — 2 người review prompts + edge cases trước mỗi feature | Mỗi feature |
| War game — simulate "AI cite sai luật, viral trong HR group 15K members"  | Mỗi quý     |

---

## Self-check

| Tiêu chí                            | Kết quả                                                    |
| ----------------------------------- | ---------------------------------------------------------- |
| Tổng cost Rails                     | $0/tháng ✅                                                |
| Implement được trong 1 tuần?        | Rules: 1 ngày. Rails: 2 ngày. Ritual: ngay tuần này. ✅    |
| Linked trực tiếp đến risk cao nhất? | AI cite sai luật → có log, có review, có customer check ✅ |
