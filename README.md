# أوتار الهواء · Air Strings

**by Tekno**

صفحة ويب بتفتح الكاميرا وبتقرأ اليدين لحظياً. تقرص بالإبهام والسبابة في اليدين الاتنين، تمدّ الوتر بيناتهم بالطول الدايرو، وتفكّ عشان يثبت. لما تعدّي إصبعك على الوتر بيعزف ويهتز، وكل ما يقصر الوتر النغمة تعلى.

A web page that opens the camera and tracks both hands live. Pinch thumb and index on both hands, stretch a string between them, and release to fix it. Sweep a fingertip across a string to pluck it: shorter strings play higher notes.

## المميزات · Features

- تتبع اليدين لحظياً (21 نقطة لكل يد) بـ MediaPipe Hand Landmarker. Live hand tracking.
- الوتر يتعمل باليدين الاتنين بس. Strings are made with both hands pinching.
- النغمة حسب طول الوتر، مع اسم النوتة والتردد (A4 · 440 Hz). Pitch follows length, with note name and frequency.
- صوت وتر مقروص (Karplus-Strong) واهتزاز لما الإصبع يعدّي أو يلمس الوتر. Plucked-string sound and vibration.
- لوحة تتبع مباشر: الأيدي، النقاط، الأوتار، fps، وآخر النغمات. Live tracking panel.
- أزرار: مسح آخر وتر، مسح الكل، قلب الكاميرا، ضبط النوتات، وتبديل المعالج CPU/GPU. Controls.
- وضع لمس بدون كاميرا. Touch demo mode without a camera.

## التشغيل على GitHub Pages · Run on GitHub Pages

1. اعمل repository جديد في GitHub، مثلاً `air-strings`.
2. ارفع كل محتويات المجلد دا (index.html ومجلد mp كامل) في جذر الـ repository.
3. من **Settings ← Pages**، اختار **Deploy from a branch**، والـ branch `main` والمجلد `/ (root)`، واضغط **Save**.
4. بعد دقيقة أو اتنين الصفحة بتشتغل على `https://<اسمك>.github.io/air-strings/`. افتحها في Chrome واسمح بالكاميرا.

The camera needs HTTPS, which GitHub Pages provides. Opening `index.html` straight from disk (`file://`) won't load the hand model; use GitHub Pages or a local server such as `npx serve .`.

## الملفات · Files

```
index.html                         the whole app (HTML, CSS, JS)
mp/vision_bundle.js                MediaPipe Tasks Vision 0.10.14
mp/wasm/                           MediaPipe WebAssembly runtime (SIMD and non-SIMD)
mp/hand_landmarker.bin             MediaPipe hand landmark model (float16)
```

## Credits

Hand tracking: [MediaPipe](https://github.com/google-ai-edge/mediapipe) by Google, Apache License 2.0. The files in `mp/` are copies (only the source-map comment removed) from the `@mediapipe/tasks-vision` npm package and the official hand landmarker model.
