# مكتبة صوت حصن المسلم

هذه مكتبة أصول صوتية مستقلة لتطبيق حصن المسلم. تحتوي على خريطة مطابقة لـ 302 ذكرًا، إضافة إلى ملفات قائمة «المزيد»: جوامع الدعاء، دعاء ختم القرآن، وأذكار الأذان.

## بنية الملفات

ضع ملفات الأذكار الأساسية داخل `audio/adhkar/` بالأسماء من `000.mp3` إلى `301.mp3`. ملفات قائمة المزيد تبدأ من `000.mp3` داخل مجلدها الخاص. يجب أن يطابق كل ملف النص المحدد في `audio_manifest.json`.

لا توجد ملفات MP3 في هذا القالب بعد. أضف فقط تسجيلات تملك إذن إعادة توزيعها داخل تطبيقك. ضع نص الإذن أو الترخيص في ملف `LICENSE` قبل جعل المستودع عامًا.

## إنشاء المستودع ورفعه

```bash
git init
git branch -M main
git add .
git commit -m "Add Hisn Almuslim audio library"
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```

لملفات MP3 الكبيرة استخدم Git LFS:

```bash
git lfs install
git lfs track "*.mp3"
git add .gitattributes audio
git commit -m "Add licensed audio files"
git push
```

## روابط التشغيل

بعد رفع المستودع، يكون رابط الملف مثل:

`https://raw.githubusercontent.com/USERNAME/REPOSITORY/main/audio/adhkar/000.mp3`
