# islam-audio

ملفات صوت تطبيق «الإسلام» (Mahmoud7Hany/islam).

الأصوات هنا لأن Firebase Storage على الخطة المجانية بقى يرفض تحميل الملفات
(HTTP 402)، فالتطبيق بينزّل الأصوات من ريبو GitHub ده عن طريق jsDelivr:

```
https://cdn.jsdelivr.net/gh/Mahmoud7Hany/islam-audio@main/<path>
```

ولو jsDelivr رجّع خطأ بيرجع على:

```
https://raw.githubusercontent.com/Mahmoud7Hany/islam-audio/main/<path>
```

## الترتيب

| مجلد | المحتوى | عدد الملفات |
| --- | --- | --- |
| `remembrances/` | أذكار الصباح والمساء | 2 |
| `stories/` | قصص الصحابة | 19 |
| `voices/` | أناشيد إسلامية | 23 |
| `roquia/` | الرقية الشرعية | 2 |

كل ملفات mp3 بصوت أحادي ومعدل بتة منخفض عشان الحجم، وكل ملف أقل من 20 ميجا
(حد jsDelivr).

قبل بناء نسخة من التطبيق شغّل:

```
python3 tool/check_audio_links.py
```

في ريبو التطبيق، بيتأكد إن كل الـ46 ملف موجودين وسليمين.
