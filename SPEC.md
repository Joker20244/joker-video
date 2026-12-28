# مواصفات ملف مشروع جوكر موشن (joker.project)

ده الملف الوحيد اللي الأداة بتقراه: JSON واحد بيوصف الفيلم كله. لو الملف التزم بالحقول اللي تحت، هيرندر من أول مرة.
الصفحة: https://joker20244.github.io/joker-video/

## 1) جذر الملف

```json
{
  "schema": "joker.project",
  "version": 1,
  "name": "اسم الفيلم",
  "size": { "w": 1080, "h": 1920 },
  "fps": 30,
  "duration": 12,
  "background": { "kind": "gradient", "top": "#071033", "bottom": "#1B0A2E" },
  "media": [],
  "audio": { "sfx": [] },
  "scenes": []
}
```

| الحقل | النوع | إلزامي | معناه |
|---|---|---|---|
| `schema` | string | أيوه | لازم تكون `"joker.project"` بالظبط |
| `version` | number | أيوه | `1` |
| `name` | string | لا | اسم المشروع |
| `size.w` / `size.h` | number | أيوه | مقاس الكانفس بالبكسل (1080×1920 ريلز، 1920×1080 يوتيوب) |
| `fps` | number | أيوه | 24 أو 30 أو 60 |
| `duration` | number | أيوه | طول الفيلم بالثواني، أقصى 600 |
| `background.kind` | string | لا | `"color"` أو `"gradient"` |
| `background.top` / `mid` / `bottom` | string | لا | ألوان hex للتدرّج |
| `scenes` | array | أيوه | مشهد واحد على الأقل |
| `media` | array | لا | تعريف ملفات الصور/الڤيديو |
| `audio.sfx` | array | لا | المؤثرات الصوتية |

## 2) المشهد (scene)

```json
{ "at": 0, "dur": 6, "transition": { "kind": "fade", "dur": 0.3 }, "layers": [] }
```

| الحقل | النوع | إلزامي | معناه |
|---|---|---|---|
| `at` | number | أيوه | بداية المشهد بالثواني **من أول الفيلم** (مش نسبي) |
| `dur` | number | أيوه | مدة المشهد بالثواني، أكبر من صفر |
| `transition.kind` | string | لا | `none` أو `fade` أو `slide` أو `wipe` |
| `transition.dur` | number | لا | مدة الانتقال بالثواني |
| `layers` | array | أيوه | طبقات المشهد (ممكن تكون فاضية) |

## 3) الطبقة (layer)

```json
{ "kind": "text", "text": "أهلاً", "font": "title", "x": 0.5, "y": 0.4, "size": 0.1, "color": "#FFFFFF", "from": 0.2, "to": 5.4, "in": "up" }
```

### 3.1 حقول كل الطبقات

| الحقل | النوع | إلزامي | معناه |
|---|---|---|---|
| `kind` | string | أيوه | واحد من: `text` `rect` `circle` `image` `video` `code` `crown` `particles` |
| `x` / `y` | number | لا | مكان المركز كسر من العرض/الطول: 0 = الشمال/فوق، 1 = اليمين/تحت. الافتراضي 0.5 |
| `from` / `to` | number | لا | ظهور الطبقة واختفاؤها بالثواني **نسبي لبداية المشهد** |
| `fade` | number | لا | مدة التلاشي بالثواني، الافتراضي 0.25 |
| `opacity` | number | لا | شفافية 0..1 |
| `rotate` | number | لا | دوران بالراديان |
| `ease` | string أو array | لا | اسم حركة أو `[x1,y1,x2,y2]` (cubic-bezier) |
| `path` | array | لا | مسار حركة: `[[x,y],[x,y],…]` كسور من المقاس |
| `pathEase` | string | لا | حركة السير على المسار |

### 3.2 حقول خاصة بكل نوع

**`text`** — `text` (string، إلزامي) · `font`: `title` أو `body` أو `num` · `size`: كسر من العرض، الافتراضي 0.08 · `color` · `align`: `center` أو `right` أو `left` · `in`: `none` أو `fade` أو `up` أو `down` أو `scale` أو `type` · `inDur` · `maxW`: كسر من العرض · `weight` · `glow` · `glowBlur`

**`rect`** — `w` / `h`: كسر من العرض/الطول · `radius` · `color`

**`circle`** — `r`: كسر من العرض · `color`

**`crown`** — `size`: كسر من العرض · `color`

**`particles`** — `count` · `seed` · `color` · `size` · `speed`

**`image`** — `src` (id من `media`، إلزامي) · `w` / `h` · `fit`: `cover` أو `contain` · `radius` · `rotate`

**`video`** — نفس `image`، وزوّد: `offset`: الثانية اللي يبدأ منها الكليب · `speed`: سرعة التشغيل · `loop`: true/false · `volume`: 0..1، الافتراضي 0.8 · `muted`: true/false
صوت الكليب بيتشغّل من (بداية المشهد + `from`) لـ (بداية المشهد + `to`)، من `offset`، وبسرعة `speed`.

**`code`** — `code`: نص دالة رسم كاملة `function(ctx, t, W, H){ … }`

## 4) الملفات (media)

```json
"media": [
  { "id": "photo", "kind": "image", "name": "photo.jpg" },
  { "id": "clip",  "kind": "video", "name": "clip.mp4" }
]
```

الـ `id` هو اللي الطبقة بتناديه في `src`. لازم يطابق الملف اللي المستخدم بيرفعه؛ لو مش موجود الطبقة مش هتترسم والأداة بتقول «محتاج ملفات لسه مش مضافة».

## 5) المؤثرات الصوتية (audio.sfx)

```json
"audio": { "sfx": [ { "t": 5, "type": "tick", "vol": 0.6 }, { "t": 7, "type": "boom", "vol": 0.5 } ] }
```

| الحقل | النوع | إلزامي | معناه |
|---|---|---|---|
| `t` | number | أيوه | التوقيت بالثواني **من أول الفيلم** |
| `type` | string | أيوه | `tick` `pop` `whoosh` `rise` `boom` `chime` |
| `vol` | number | لا | 0..1 |

المؤثرات بتتخلط **فوق** صوت الكليبات، من غير خفض لحد.

## 6) الأنظمة

**الإحداثيات:** `x` و `y` و `w` و `h` و `size` و `r` كسور من المقاس (0..1)، مش بكسل. `x` نسبة من العرض، `y` نسبة من الطول. النص بيتوسّط على النقطة.

**الوحدات:** كل الأوقات بالثواني. `scene.at` و `sfx.t` **من أول الفيلم**. `layer.from` و `layer.to` و `transition` **نسبي لبداية المشهد**.

**الحركات (`ease`):** `linear` `smooth` `in` `out` `inout` `back` `spring` `elastic`، أو مصفوفة 4 أرقام `[x1,y1,x2,y2]` زي cubic-bezier في CSS.

**المسار (`path`):** قائمة نقاط `[[0.2,0.8],[0.5,0.4],[0.8,0.8]]`؛ الطبقة تمشي عليها من `from` لـ `to`، و`pathEase` بيظبط إيقاع المشي.

## 7) مثال كامل بيترندر زي ما هو

```json
{
  "schema": "joker.project",
  "version": 1,
  "name": "مثال",
  "size": { "w": 1080, "h": 1920 },
  "fps": 30,
  "duration": 8,
  "background": { "kind": "gradient", "top": "#0B1430", "bottom": "#1B0A2E" },
  "media": [],
  "audio": { "sfx": [ { "t": 1, "type": "chime", "vol": 0.4 } ] },
  "scenes": [
    {
      "at": 0, "dur": 8,
      "layers": [
        { "kind": "rect", "x": 0.5, "y": 0.75, "w": 0.84, "h": 0.14, "radius": 0.03, "color": "#132A55" },
        { "kind": "circle", "x": 0.24, "y": 0.3, "r": 0.1, "color": "#F5C453", "from": 0.2, "to": 7.4 },
        { "kind": "text", "text": "جوكر موشن", "font": "title", "x": 0.5, "y": 0.42, "size": 0.12, "color": "#FFFFFF", "from": 0.3, "to": 7.5, "in": "up" },
        { "kind": "text", "text": "كود يطلع فيديو", "font": "body", "x": 0.5, "y": 0.75, "size": 0.045, "color": "#FFB067", "from": 0.8, "to": 7.2 }
      ]
    }
  ]
}
```

## 8) أخطاء بتكسر الرندر

1. `schema` مش `"joker.project"` — الملف بيترفض.
2. `at` أو `sfx.t` محسوبين نسبي للمشهد بدل أول الفيلم — كل حاجة بتزحف.
3. `x`/`y` بالبكسل بدل كسر 0..1 — الطبقة تطلع برة الشاشة.
4. `from` أكبر من `to`، أو الاتنين أكبر من `dur` المشهد — الطبقة مش بتظهر.
5. مشهد `at` بتاعه بعد `duration` الفيلم — مشهد ميت.
6. `src` مش مطابق لأي `id` في `media` — الطبقة مش هتترسم.
7. `font` مش واحد من `title`/`body`/`num` — الملف بيترفض.
8. `in` أو `transition.kind` أو `type` بمسمى مخترع — بيترفض، استخدم الأسماء اللي فوق بالظبط.
9. `size` صغير جدًا (زي 0.01) مع نص طويل — النص بيتقص.
10. مشاهد متداخلة بدون `transition` مفهوم — القطع بيبان فجّة.
11. مدة الفيلم أكبر من 600 ثانية — مرفوض.
12. JSON فيه فاصلة زيادة أو تعليق `//` — مش JSON صالح، والأداة مش هتقراه.
