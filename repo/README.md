# SQL Injection — PortSwigger Web Security Academy Write-ups

ملف فيه توثيق لحل مجموعة من معامل (Labs) الـ **SQL Injection** من أكاديمية PortSwigger، بالعربي، خطوة بخطوة مع السكرين شوتس من Burp Suite.

## المحتويات

| # | اللاب | الوصف |
|---|-------|-------|
| 1 | [Visible Error-Based SQL Injection](./01-visible-error-based) | استغلال ظهور الـ error في الريسبونس مباشرة عشان نسحب بيانات |
| 2 | [Blind SQL Injection — Conditional Errors](./02-error-based-blind-conditional-errors) | استغلال ظهور/اختفاء الـ error كمؤشر على صحة الشرط |
| 3 | [Blind SQL Injection — Conditional Responses](./03-blind-conditional-responses) | استغلال اختلاف الريسبونس (Welcome back) كمؤشر على صحة الشرط |
| 4 | [Blind SQL Injection — Time Delays](./04-blind-time-delays) | استغلال فرق الوقت في الريسبونس (`pg_sleep`) |
| 5 | [Blind SQL Injection — Out-of-Band (OAST)](./05-blind-out-of-band) | استغلال DNS/HTTP interaction عن طريق Burp Collaborator |
| 6 | [SQL Injection UNION Attacks](./06-union-based-attacks) | سلسلة لابات الـ UNION: تحديد عدد الأعمدة، نوع البيانات، وسحب بيانات من جداول تانية |

## الأدوات المستخدمة
- Burp Suite (Repeater, Intruder, Collaborator)
- PortSwigger Web Security Academy labs

## ملاحظة
الشرح هنا للأغراض التعليمية فقط (Web Security Academy بيئة تدريب مرخصة)، ومتطبقش أي من التقنيات دي على أنظمة مالكهاش ليك.
