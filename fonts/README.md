# خطوط جوكر موشن

الخطوط دي مدمجة جوه `index.html` نفسه (data URI جوه `<style id="jm-embed-fonts">`)،
عشان تشتغل من غير نت وقت الرندر. الملفات هنا هي نفسها اللي اتولدت منها، وملفات
الترخيص جنبها في `fonts/OFL/`.

| الاسم في الكود | الوزن | المصدر (Google Fonts) | الترخيص |
|---|---|---|---|
| Lalezar | 400 | ofl/lalezar | SIL OFL 1.1 |
| Cairo | 400 / 600 / 700 / 900 / 1000 | ofl/cairo | SIL OFL 1.1 |
| Tajawal | 400 / 500 / 700 / 900 | ofl/tajawal | SIL OFL 1.1 |
| Beiruti | 900 | ofl/beiruti | SIL OFL 1.1 |
| Alexandria | 900 | ofl/alexandria | SIL OFL 1.1 |
| Rubik | 900 | ofl/rubik | SIL OFL 1.1 |
| Alan Sans | 900 | ofl/alansans | SIL OFL 1.1 |
| Estedad | 900 | ofl/estedad | SIL OFL 1.1 |
| Playpen Sans Arabic | 800 | ofl/playpensansarabic | SIL OFL 1.1 |
| Handjet | 900 | ofl/handjet | SIL OFL 1.1 |

- الملفات المدمجة هي نسخ Google Fonts نفسها من غير أي تعديل، مقتصّة من عندهم على
  العربي + اللاتيني + الأرقام (كل ملف فيه `unicode-range` بتاعه).
- لسه Lalezar و Cairo و Tajawal بيتحمّلوا كمان من Google Fonts CDN زي الأول (ده سلوك
  الأداة القديم)؛ الأوزان الجديدة منهم (Cairo 1000 و Tajawal 900) مدمجة هنا.
- لو حبيت تغيّر أو تشيل خط: شيل `<style id="jm-embed-fonts">` من `index.html`
  وعدّل قايمة `FONTS` في نفس الملف.
