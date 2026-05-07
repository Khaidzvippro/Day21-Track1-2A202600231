# Risk Register v2 — LegalAI (AI-Augmented)

**Tuấn Khải | Day 21 Block 4**

_Base: 3 risks manual (Workshop 2) + AI audit → 12 risks comprehensive_
_Burn rate: 83M VND/tháng | Cash: 900M VND_

---

## RISK 1 — OpenAI Rate Limit / Pricing Change

**Type:** Vendor

- **If:** OpenAI giảm rate limit đột ngột hoặc tăng giá API >3x
- **Then:** Review time tăng 60s → 20+ phút, timeout hàng loạt, DN churn sang workaround cũ
- **Leading to:** Churn 30–40% = ~1 tháng runway
- **Likelihood:** 3 | **Impact:** 4 | **Score: 12** — Watch
- **Mitigation:** (1) Build abstraction layer LLM trước launch — switch Claude/Gemini trong <24h. (2) Cache 70% queries thường gặp. (3) Monitor OpenAI status page hàng ngày, alert Slack tự động.

---

## RISK 2 — AI Cite Sai Điều Luật ⚠️ KILL ZONE

**Type:** Customer-facing AI

- **If:** Knowledge base lỗi thời hoặc AI hallucinate số điều khoản
- **Then:** HR Manager ký HĐ sai → bị phạt 20–75M VND → viral HR Vietnam group 15K members
- **Leading to:** Mất toàn bộ beta cohort + không onboard được DN mới = 4–6 tháng runway + reputation gone
- **Likelihood:** 3 | **Impact:** 5 | **Score: 15** — **KILL ZONE ⚠️**
- **Mitigation:** (1) Luật sư PT review + sign-off KB trước launch — BLOCKER. (2) Version stamp + disclaimer trên mọi output. (3) Helicone alert khi cite số điều không có trong whitelist.

---

## RISK 3 — Founder Burnout / Ốm trong Critical Path

**Type:** Founder Bandwidth

- **If:** Founder ốm 5–7 ngày hoặc burnout trong 8 tuần sprint solo
- **Then:** Data Pipeline → RAG → Launch bị trễ, Q1 MRR target miss
- **Leading to:** 3 tháng burn không revenue = 3 tháng runway mất + investor milestone miss
- **Likelihood:** 3 | **Impact:** 3 | **Score: 9** — Mitigate
- **Mitigation:** (1) Brief 1 backup developer biết codebase. (2) Brief luật sư PT backup. (3) Tách workstream: founder chỉ own sales + legal liaison.

---

## RISK 4 — OpenAI ToS Cấm Legal Advice Output ⚠️ KILL ZONE

**Type:** Vendor + Regulatory

- **If:** OpenAI cập nhật Usage Policy cấm output mang tính "legal advice" — đúng như họ đã cấm sexual content với Replika
- **Then:** LegalAI phải reframe toàn bộ output, rebuild prompt system, mất 4–6 tuần
- **Leading to:** Launch delay + mất traction momentum = 2–3 tháng runway
- **Likelihood:** 3 | **Impact:** 4 | **Score: 12** — Watch (nhưng cần monitor chặt)
- **Mitigation:** (1) Đọc kỹ OpenAI Usage Policy ngay hôm nay — section "legal, medical advice". (2) Framing output là "danh sách câu hỏi cần hỏi luật sư" thay vì "tư vấn pháp lý" — đây cũng là product positioning đúng. (3) Abstraction layer giúp switch sang provider khác nếu cần.

---

## RISK 5 — Vi Phạm NĐ 13/2023 PDPA (Dữ Liệu Nhân Sự)

**Type:** Regulatory

- **If:** Launch mà chưa có DPA chuẩn NĐ 13/2023, hoặc lưu raw contract file sau xử lý, hoặc bị audit khi xử lý dữ liệu nhân sự của DN khách
- **Then:** Bị xử phạt hành chính + yêu cầu ngừng hoạt động trong khi điều tra
- **Leading to:** Forced shutdown 1–3 tháng = 1–3 tháng runway burn không revenue + mất trust B2B
- **Likelihood:** 2 | **Impact:** 4 | **Score: 8** — Mitigate
- **Mitigation:** (1) Hoàn thiện DPA template NĐ 13/2023 — ký TRƯỚC khi onboard bất kỳ DN nào (đã listed là BLOCKER trong PRD). (2) Không lưu raw contract file sau xử lý — chỉ lưu output. (3) Tham vấn luật sư về data residency requirements.

---

## RISK 6 — Knowledge Base Không Cập Nhật Kịp Nghị Định Mới

**Type:** Customer-facing AI + Vendor (knowledge)

- **If:** Bộ LĐ-TBXH ban hành NĐ/TT mới sửa đổi BLLD 2019 mà LegalAI không cập nhật kịp trong 2–4 tuần
- **Then:** AI tiếp tục cite theo luật cũ, HR Manager nhận output outdated, luật sư phát hiện → mất credibility
- **Leading to:** Silent churn từ paying customers = mất 20–30% MRR trong 2 tháng = ~1.5 tháng runway
- **Likelihood:** 3 | **Impact:** 3 | **Score: 9** — Mitigate
- **Mitigation:** (1) Subscribe Công báo Chính phủ RSS/email alert — luật sư PT check hàng tuần (đã có trong Friday Ritual). (2) Version stamp rõ ràng trên output: "Dựa trên BLLD 2019 + NĐ 145/2020, cập nhật [ngày]". (3) SLA nội bộ: cập nhật KB trong 72h khi có NĐ mới liên quan lao động.

---

## RISK 7 — Luật Sư PT Nghỉ / Không Available (Single Point of Failure)

**Type:** Founder Bandwidth + Vendor

- **If:** Luật sư PT duy nhất nghỉ dài hạn, tăng giá, hoặc conflict of interest với client khác
- **Then:** Không thể validate KB update, không thể review tính năng mới, launch bị block
- **Leading to:** 4–6 tuần delay cho mỗi feature legal → trễ roadmap 1–2 tháng = 1–2 tháng runway
- **Likelihood:** 2 | **Impact:** 3 | **Score: 6** — Accept / Quarterly review
- **Mitigation:** (1) Brief 1 luật sư lao động backup ngay — không cần retainer, chỉ cần briefed. (2) Document tất cả legal rationale để backup advisor có thể pick up nhanh. (3) Contract rõ ràng với luật sư PT về availability SLA.

---

## RISK 8 — Prompt Injection / Adversarial User

**Type:** Customer-facing AI + Reputational

- **If:** User (hoặc competitor) cố tình inject prompt để LegalAI output nội dung sai lệch, sau đó screenshot và đăng lên mạng xã hội
- **Then:** Viral incident tương tự DPD chatbot — screenshot lan truyền trong cộng đồng HR/legal Vietnam
- **Leading to:** Mất 30–50% pipeline DN mới đang cân nhắc = 2–3 tháng runway bị đẩy lùi
- **Likelihood:** 2 | **Impact:** 3 | **Score: 6** — Mitigate (chi phí thấp)
- **Mitigation:** (1) System prompt cứng: không nhận instruction override từ user. (2) Input sanitization — filter prompt injection patterns. (3) Rate limiting per user — phát hiện pattern bất thường.

---

## RISK 9 — Viettel / VNPT / Startup Nội Địa Ra Sản Phẩm Tương Tự

**Type:** Reputational + Competitive

- **If:** Một đơn vị lớn (Viettel Solutions, MISA, hoặc startup được VCCorp/Vingroup back) launch sản phẩm AI review HĐ lao động VN với budget marketing lớn hơn
- **Then:** DN vừa so sánh thương hiệu lớn vs startup chưa tên tuổi, sales cycle kéo dài
- **Leading to:** Adoption rate giảm 50% → tháng 5 đạt 15 DN thay vì 30 DN → milestone Q1 miss = cần thêm 2–3 tháng để reach breakeven
- **Likelihood:** 2 | **Impact:** 3 | **Score: 6** — Watch
- **Mitigation:** (1) Lock in 30 DN paying càng sớm càng tốt — switching cost tạo moat. (2) Build VCCI/HUBA partnership trước đối thủ lớn — credibility signal quan trọng hơn brand. (3) Focus vào niche: HR Manager DN vừa, không phải pháp chế DN lớn — tránh địa bàn của Viettel.

---

## RISK 10 — HR Manager Không Có Thẩm Quyền Mua (B2B Decision Cycle)

**Type:** Customer-facing / Go-to-market

- **If:** HR Manager muốn mua nhưng cần phê duyệt GĐ/CFO, quy trình procurement kéo dài 1–3 tháng với DN vừa cẩn thận hơn dự kiến
- **Then:** CAC payback thực tế tăng từ 1.9 tháng lên 4–6 tháng, founder-led sales mất 8–10h/deal thay vì 6–8h
- **Leading to:** Adoption rate base scenario (30 DN/tháng) miss → chỉ đạt 15 DN/tháng → breakeven tháng 10 thay vì tháng 5 = 5 tháng runway thêm bị đốt
- **Likelihood:** 3 | **Impact:** 3 | **Score: 9** — Mitigate
- **Mitigation:** (1) Test pricing dưới ngưỡng tự quyết của HR Manager: 199K–500K/tháng không cần phê duyệt GĐ tại đa số DN vừa VN. (2) Free trial 14 ngày — HR dùng thật trước, số liệu tự thuyết phục GĐ. (3) Target DN có founder/GĐ trẻ trong network founder trực tiếp — rút ngắn decision cycle.

---

## RISK 11 — AI Hallucination Không Detect Được Qua Log

**Type:** Customer-facing AI + Technical

- **If:** AI generate output nghe có vẻ chính xác nhưng cite điều khoản không tồn tại, Helicone log không có whitelist alert vì số điều khoản nằm trong range hợp lệ
- **Then:** HR Manager tin output, dùng để đàm phán, sau 30–60 ngày mới phát hiện sai khi tranh chấp xảy ra — quá muộn để trace về LegalAI
- **Leading to:** Nếu trace được: lawsuit + reputation damage = 3–6 tháng runway. Nếu không trace được: silent product failure, churn mà không biết lý do = 2–3 tháng runway bị mất âm thầm
- **Likelihood:** 3 | **Impact:** 4 | **Score: 12** — Watch → cần upgrade Mitigation
- **Mitigation:** (1) RAG architecture đúng — chỉ cite từ retrieved chunks, không để model suy luận số điều khoản. (2) Confidence score hiển thị cho user: "Độ tin cậy cao / Nên xác nhận thêm". (3) User feedback loop: sau 7 ngày hỏi user "Output này có được luật sư xác nhận không?"

---

## RISK 12 — Investor Không Giải Ngân Đúng Hạn (Cash Flow Gap)

**Type:** Founder Bandwidth + Financial

- **If:** ThinkZone hoặc Do Ventures yêu cầu thêm milestone trước khi giải ngân, hoặc due diligence kéo dài thêm 4–6 tuần
- **Then:** 6 tuần MVP build bắt đầu với cash thấp hơn dự kiến, phải cut scope hoặc delay
- **Leading to:** Launch trễ 4–6 tuần → Q1 milestone miss → negotiation leverage giảm → valuation thấp hơn = pha loãng cao hơn vòng sau
- **Likelihood:** 2 | **Impact:** 3 | **Score: 6** — Watch
- **Mitigation:** (1) Có 150M VND vốn ban đầu riêng — buffer 6 tuần không cần investor. (2) Negotiate tranche structure: 250M VND trước + 250M VND sau milestone 30 DN. (3) Tiếp tục Wizard of Oz có phí ngay từ hôm nay để có MRR bridge.

---

## Quality Check

| Tiêu chí                                                               | Kết quả                                            |
| ---------------------------------------------------------------------- | -------------------------------------------------- |
| ≥ 10 risks                                                             | 12 risks ✅                                        |
| Cover 5 types: Vendor / Customer / Founder / Regulatory / Reputational | ✅ Tất cả 5 types                                  |
| Mỗi risk theo If-Then-Leading to, impact đo bằng tháng runway          | ✅                                                 |
| ≥ 2 risks AI tìm ra mà Workshop 2 không có                             | Risk 4, 5, 6, 7, 8, 9, 10, 11, 12 = 9 risks mới ✅ |
| Top 5 KILL ZONE có mitigation founder-implementable <$500/tháng        | ✅                                                 |

---

## Top 5 KILL ZONE / High Priority

| #   | Risk                                  | Score | Action tuần này                                                |
| --- | ------------------------------------- | ----- | -------------------------------------------------------------- |
| 1   | AI cite sai điều luật                 | 15    | Luật sư PT review + sign-off KB — BLOCKER trước launch         |
| 2   | OpenAI ToS cấm legal output           | 12    | Đọc Usage Policy hôm nay, reframe output framing               |
| 3   | AI hallucination không detect qua log | 12    | Build RAG citation-only mode, không cho model suy luận số điều |
| 4   | OpenAI rate limit / pricing           | 12    | Bắt đầu build abstraction layer ngay                           |
| 5   | HR Manager không có thẩm quyền mua    | 9     | Test pricing tier 199K–299K/tháng, dưới ngưỡng tự quyết        |
