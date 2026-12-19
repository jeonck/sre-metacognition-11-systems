# 11 Systems Worth Studying — SRE Metacognition Guide

공부할 가치가 있는 11개 시스템을 SRE 관점의 메타인지(내가 아는 것과 안다고 착각하는 것의 구분)로 정리한 스터디 가이드.

- **Live:** https://jeonck.github.io/sre-metacognition-11-systems/
- **11-week study plan:** https://jeonck.github.io/sre-metacognition-11-systems/study-plan.html — one system per week (Dec 21, 2026 – Mar 7, 2027), each week ending in a teach-back artifact and a metacognition gate, with progress saved in the browser
- **Repo:** https://github.com/jeonck/sre-metacognition-11-systems
- English default, 한국어/English toggle in the top nav (`?lang=ko` opens Korean directly, `?lang=en` English)

## Source

Reference post: Yoshik Karnawat (SRE @Prophecy), “11 systems worth studying” — https://www.linkedin.com/posts/yoshik-karnawat_if-youre-an-engineer-im-begging-you-to-share-7539550387528323072-w9xr/

Each card links its primary source (Netflix chaos paper, Google SRE books, Stripe API docs, Cloudflare postmortems, Discord/Figma/Shopify engineering blogs, WhatsApp case study, Zerodha tech blog, 37signals cloud exit, Jeff Dean latency numbers).

## Contents

- Four lenses map: Failure & Recovery · Scale & Data · Design Choices · Cost & Ownership
- 11 system cards — core idea, metacognition check questions, common misreading/trap, practice drill, primary source
  1. Netflix chaos engineering
  2. Google SRE books (SLO / error budget / toil)
  3. Stripe API design (idempotency, versioning)
  4. Cloudflare incident postmortems (incl. Nov 18, 2025 config rollout)
  5. Discord database migrations (Cassandra → ScyllaDB)
  6. Figma scaling Postgres (horizontal sharding)
  7. Shopify modular monolith
  8. WhatsApp scale with a tiny team
  9. Zerodha boring tech stack
  10. 37signals leaving the cloud
  11. Jeff Dean latency numbers
- Metacognition ladder: Recognize → Explain → Predict → Operate, with self-test criteria
- Interactive self-check checklist (11 items) with progress counter

Case-study figures are context-bound; 37signals' cloud exit in particular is a specific case, not a universal rule. Verify against primary sources before quoting.
