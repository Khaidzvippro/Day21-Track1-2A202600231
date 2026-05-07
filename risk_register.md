# Risk Register — LegalAI

**Tuấn Khải | Day 21 Workshop 2**

_Burn rate base: 83M VND/tháng | Cash: 900M VND | Runway: ~10 tháng_
_Công thức: If [cause] → Then [event] → Leading to [tháng runway mất]_

---

## RISK 1 — Vendor: OpenAI thay đổi đột ngột

**Type:** Vendor Risk

**If** OpenAI giảm rate limit đột ngột (500 → 50 req/min) hoặc tăng giá API >3x mà không báo trước,

**Then** review time tăng từ 60 giây lên 20+ phút, 30–50 DN gặp lỗi timeout cùng lúc, support tickets tràn, DN so sánh với "hồi Wizard of Oz còn nhanh hơn",

**Leading to** churn 30–40% trong tháng đó = mất ~40–55 DN paying × 1.2M VND = ~50–66M VND MRR drop = **~1 tháng runway bốc hơi trong 30 ngày.**

- **Likelihood:** 3/5 _(OpenAI đã từng thay ToS bất ngờ — Replika là precedent trực tiếp)_
- **Impact:** 4/5 _(mất >3 tháng runway nếu churn cascade)_
- **Score: 12** — Watch (gần Kill Zone)

**Mitigation có sẵn trong PRD:** Abstraction layer LLM, switch Claude/Gemini trong <24h, caching 70% queries — cần build TRƯỚC launch.

---

## RISK 2 — Customer-facing AI: Cite sai điều luật ⚠️ KILL ZONE

**Type:** Customer-facing AI Risk

**If** knowledge base BLLD 2019 có điều khoản lỗi thời hoặc AI hallucinate số điều khoản (ví dụ: cite Điều 35 thay vì Điều 27 về thử việc),

**Then** HR Manager dùng danh sách đó làm căn cứ đàm phán/ký hợp đồng → bị phạt hành chính 20–75M VND hoặc thua kiện lao động → đăng lên HR Vietnam Facebook group (15K members) → viral trong cộng đồng HR,

**Leading to** mất toàn bộ beta cohort + không thể onboard DN mới = **4–6 tháng runway + reputation gone. Existential.**

- **Likelihood:** 3/5 _(knowledge base "partially built", luật sư PT chỉ 1 người — single point of failure)_
- **Impact:** 5/5 _(trust là core asset duy nhất của LegalAI — mất trust = mất product)_
- **Score: 15** — **KILL ZONE ⚠️ — Mitigate ngay tuần này**

**Mitigation cần làm ngay:**

1. Luật sư PT review và sign-off toàn bộ knowledge base trước launch
2. Thêm version stamp + disclaimer trên mọi output: "Dựa trên BLLD 2019 cập nhật [ngày]. Xác nhận với luật sư trước khi ký."
3. Helicone alert khi AI cite số điều không có trong whitelist

---

## RISK 3 — Founder Bandwidth: Founder ốm/burnout trong critical path

**Type:** Founder Bandwidth Risk

**If** Tuấn Khải (founder duy nhất, đang vừa code vừa sales vừa làm luật sư liaison) bị ốm 5–7 ngày hoặc burnout trong 8 tuần critical path,

**Then** Data Pipeline trễ → RAG + Model trễ theo → Launch trễ → 30 DN paying target Q1 miss → MRR tháng 3 = 0 thay vì 72M VND target,

**Leading to** burn thêm 3 tháng fixed cost (3 × 83M = 249M VND) không có revenue bù = **3 tháng runway mất trắng, investor milestone miss.**

- **Likelihood:** 3/5 _(8 tuần sprint solo với 4–5 workstream song song là cực kỳ rủi ro)_
- **Impact:** 3/5 _(~3 tháng runway)_
- **Score: 9** — Mitigate

**Mitigation:**

1. Brief 1 backup advisor/developer sẵn biết codebase (không cần full-time)
2. Brief luật sư PT backup nếu luật sư chính không available
3. Tách workstream: founder chỉ own sales + legal liaison, thuê intern/freelance cho UI/infra

---

## Ma trận 2×2

```
Impact (tháng runway)
     |
>3mo | [Risk 2 KILL ⚠]  [Risk 1 Watch]
     |
<1mo |                   [Risk 3 Mitigate]
     |________________________
          Thấp              Cao   Likelihood

Score ≥ 15 = KILL ZONE → mitigate ngay tuần này
```

**Priority tuần này:** Risk 2 — luật sư PT review knowledge base trước khi onboard thêm bất kỳ DN nào.
