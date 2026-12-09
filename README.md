# Nutrition For Mothers And Childrens — Quiz

بنك أسئلة تفاعلي (120 سؤال — 12 موديل × 10 أسئلة) لمجموعة **على الله حكايتنا** 😴📚

## الموقع

منشور كصفحة ثابتة عبر GitHub Pages:

```
https://<USERNAME>.github.io/quiz-site/
```

## المميزات

- 12 جزء منفصل (كل موديل جزء مستقل) + امتحان شامل 120 سؤال
- صورة بيانات الموديل أعلى كل سؤال
- أسئلة «املا الفراغات» بمطابقة ذكية: Levenshtein ≥ 80% + قبول القيمة الرقمية بدون وحدة ("68" و"68 kg" صح)
- واجهة عربي/إنجليزي، مؤقت، شريط تقدم، مشاركة النتيجة على واتساب

## إعادة النشر بعد أي تعديل

```bash
cd /home/user/quiz-app
cp next.config.js next.config.local.bak
cp next.config.github.js next.config.js
REPO_NAME=quiz-site GH_PAGES=1 npx next build
mv next.config.local.bak next.config.js
cd /home/user
rm -rf deploy/repo && mkdir deploy/repo
cp -r quiz-app/out/. deploy/repo/
touch deploy/repo/.nojekyll
cd deploy/repo
git add -A && git commit -m "update" && git push
```

## ملاحظات تقنية

- الموقع static export بالكامل (بدون سيرفر) — يعمل على أي استضافة ثابتة
- مسارات الصور مضاف لها `basePath` تلقائياً وقت البناء (env: `NEXT_PUBLIC_BASE_PATH`)
- `.nojekyll` ضروري عشان مجلد `_next` يشتغل على GitHub Pages
