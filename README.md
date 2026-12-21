# Arabic Social Content Rewriter — مهارة إعادة الصياغة العربية

مهارة وكيل (Agent Skill) تعيد صياغة المنشورات والمقالات والأخبار بأي لغة
إلى محتوى عربي أصيل جاهز للنشر على Facebook وTelegram: فصحى معاصرة،
دارجة جزائرية، أو عربية تقنية مبسطة — مع تدقيق وتحقق من الادعاءات قبل
التحرير، وتكييف حسب المنصة.

An agent skill that rewrites posts, articles and news in any language into
original, publication-ready Arabic for Facebook and Telegram — Modern
Standard Arabic, Algerian Darija, or simplified technical Arabic — with
fact-checking before editing and per-platform adaptation.

## ما تفعله / What it does

- فهم المصدر ثم التدقيق والتحقق، ثم إعادة بناء تحريرية — لا ترجمة حرفية.
- ثلاثة أنماط لغة: فصحى معاصرة / دارجة جزائرية / عربية تقنية مبسطة.
- تكييف Facebook وTelegram، أوامر مختصرة: «اختصر»، «دقق»، «بالدارجة»،
  «اجعله لتلغرام»، «Prompt الصورة»، «رد على المنشور».
- لا تخترع أرقاماً أو مصادر، وتميز الحقائق من الآراء والتوقعات.

## التثبيت / Install

انسخ مجلد المهارة إلى مجلد مهارات وكيلك:

```bash
cp -r skills/arabic-social-content-rewriter <your-agent-skills-dir>/
```

أو اطلب من وكيلك تثبيتها من رابط هذا المستودع. المهارة ملف `SKILL.md`
واحد، بلا كود ولا مفاتيح ولا حسابات.

Copy the skill folder into your agent's skills directory, or ask your agent
to install it from this repository's URL. One `SKILL.md` file — no code, no
keys, no accounts.

## مثال / Example

انظر [`examples/`](examples/) لنموذج مصدر وإعادة صياغته.

## المؤلف والترخيص / Author & licence

من إعداد **Seif (CtrlAltSeiftech)** — صفحة وقناة تقنية عربية في الشبكات
والأمن السيبراني والأدوات مفتوحة المصدر.

MIT — انظر [LICENSE](LICENSE).
