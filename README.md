# Text data extractor and organizer

أداة بايثون صغيرة بتقرا مجموعة ملفات `.txt` مرقّمة وترتّبها بالترتيب الطبيعي (1، 2، 10… مش 1، 10، 2)، وتسحب منها الحقول اللي انت محتاجها، وتكتب الناتج في ملف واحد منظّم.

**EN:** A small Python tool that reads a folder of numbered `.txt` files, sorts them naturally, pulls out the fields you care about, and writes one organized output file.

---

## الملفات | Files

| الملف | إيه هو |
|---|---|
| `U+P+L_1.py` | بيسحب حقول محددة من كل ملف (الافتراضي: `Username:` و`Password:` و`Leveled by :`) ويكتبها في `U+P+L.txt` مع رقم لكل مجموعة وفاصل بينهم. |
| `all_data_structured_1.py` | بيسحب كل سطر فيه `:` ويقسمه: العنوان في سطر والقيمة في السطر اللي بعده، والناتج في `_all_.txt`. |

## طريقة الاستخدام | How to use

1. حط الملفات المرقّمة في نفس فولدر السكربت.
2. عدّل قايمة `target_fields` لو انت عايز حقول تانية.
3. شغّل:

```bash
python U+P+L_1.py
```

الناتج بيتكتب في ملف جنب السكربتات، والسكربت بيتجاهل ملف الناتج نفسه عشان ما يقراهوش تاني.

## ملاحظة | Note

الأداة بتشتغل على ملفاتك المحلية. استخدمها على بيانات مسموح لك بمعالجتها.

---

By [I24712I](https://github.com/24712) — Eng. Ahmad Ebrahim A. Gawad
