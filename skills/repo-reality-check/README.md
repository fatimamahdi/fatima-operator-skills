# Repo Reality Check

> **Fatima Mahdi System** · © 2026 Fatima Mahdi · Free to use with credit, including in your own business or job; no selling (CC BY-NC 4.0 + own-use permission).
> Credit: "Fatima Mahdi System — by Fatima Mahdi (fatimamahdi.com)".

Checks a GitHub project you saw promoted online against what the code actually shows: every finding sorted into **Proof**, **Promise** or **Gap**, a claim-versus-evidence table, security and maintenance review, a scorecard and an Adopt / Pilot / Watch / Avoid / Not enough evidence verdict. For any team deciding whether to use an open-source tool.

## Set it up for your industry (do this before first use)

This skill is industry-neutral. Before you use it, open `SKILL.md` and replace every placeholder in double curly brackets with your own details, or delete the "Default context" section if you prefer to give context each time. Search for `{{` to find them all.

| Placeholder | What to put there | Example |
|---|---|---|
| `{{COMPANY}}` | Your organisation | Northwind Analytics |
| `{{INDUSTRY}}` | Your industry | B2B SaaS (sales analytics) |
| `{{CONSTRAINTS}}` | Standing rules every tool must meet | macOS and Linux only; customer data stays in the EU; SOC 2 controls; no paid API above USD 200 a month |

The files in `references/` (investigation framework and deliverable template) need no changes.

## How to use
Ask for what you need in plain words. It will ask you a few questions first (your business, industry, audience and where they gather, your goal and any limits), skip what you have already told it, and play back what it understood for you to confirm. It never makes up numbers, customers or results. Then it does the work.

## How to install
- Claude Code / Claude apps: copy this folder into your skills folder (for example `~/.claude/skills/repo-reality-check/`).
- Other assistants: paste `SKILL.md` and the two `references/` files into the assistant's instructions. `agents/openai.yaml` is for OpenAI agent setups.

## Licence and credit
Created by **Fatima Mahdi**, Growth, GTM and Transformation Advisor (https://fatimamahdi.com). Licensed **CC BY-NC 4.0** + own-use permission: free to use and adapt with credit, including in your own business or job; no selling. Keep the notice at the top of `SKILL.md` in any copy or adaptation.

---

## بالعربي

**Repo Reality Check: تأكّد من حقيقة المشروع قبل ما تعتمده** — تقارن ما يُروَّج له عن مشروع مفتوح المصدر بما يثبته الكود فعلًا، وتفرز كل نتيجة إلى: دليل (Proof)، أو وعد (Promise)، أو فجوة (Gap)، وتقيّم الأمان والصيانة والترخيص، ثم تعطي حكمًا: اعتماد، تجربة محدودة، مراقبة، تجنّب، أو أدلة غير كافية.

**جهّزها لمجالك قبل أول استخدام:** افتح ملف `SKILL.md` وابحث عن `{{`، واكتب اسم جهتك (`{{COMPANY}}`) ومجالك (`{{INDUSTRY}}`) وشروطك الثابتة (`{{CONSTRAINTS}}`) مثل مكان حفظ البيانات والميزانية والأنظمة.

**طريقة الاستخدام:** بتسألك المهارة أسئلة قصيرة أول (عن نشاطك وقطاعك وجمهورك ووين يتجمعون وهدفك)، وتعيد لك فهمها عشان تأكده، وما تخترع أرقام ولا نتائج، وبعدها تبدأ الشغل.

**الترخيص:** من إعداد فاطمة مهدي (fatimamahdi.com). مجانية للاستخدام مع ذكر المصدر، حتى داخل شركتك أو وظيفتك، والبيع غير مسموح (CC BY-NC 4.0 + إذن الاستخدام الخاص).

## About the author

Built by **Fatima Mahdi**, a growth and marketing leader with 13+ years in the Saudi market, including work inside a SAR 1.2bn industrial group.

بنتها **فاطمة مهدي**، قائدة نمو وتسويق بخبرة تزيد عن ١٣ سنة في السوق السعودي، منها العمل داخل مجموعة صناعية بإيرادات ١٫٢ مليار ريال.

- Website: https://fatimamahdi.com
- LinkedIn: https://www.linkedin.com/in/fatima-mahdi-/
