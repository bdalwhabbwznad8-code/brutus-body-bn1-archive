# توقيع أرشيف Brutus Body

يستخدم هذا المجلد مفتاح GPG مخصصاً لتوقيع ملفات أرشيف Brutus Body. المفتاح العام موجود في `brutus-body-archive-signing-key.asc`، وبصمته هي:

```text
7F16 EF6B 057B 8F74 AEDC C3EF 2592 9C65 8EEE 6F7E
```

التوقيع المنفصل لسجل SHA-256 موجود في Release Assets باسم `SHA256SUMS-2026-12-14.txt.asc`.

## التحقق

```bash
gpg --import brutus-body-archive-signing-key.asc
gpg --fingerprint 7F16EF6B057B8F74AEDCC3EF25929C658EEE6F7E
gpg --verify SHA256SUMS-2026-12-14.txt.asc SHA256SUMS-2026-12-14.txt
```

المفتاح الخاص غير موجود في المستودع أو في GitHub. هذه البصمة تثبت أن التوقيع صدر من حائز هذا المفتاح. ربط المفتاح بهوية المالك يتطلب أن يحتفظ المالك بالمفتاح الخاص وأن يضيف المفتاح العام إلى حسابه أو ينشره عبر قناة موثوقة.
