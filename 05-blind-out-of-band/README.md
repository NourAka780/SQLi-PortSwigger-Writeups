# Lab: Blind SQL Injection with Out-of-Band Interaction

## 1. تجهيز البايلود عن طريق Burp Collaborator

بتروح تشغل الـ Collaborator وبعدها تاخد الـ subdomain وتحطه في الـ payload، وبعدها تنفذ الاستعلام وترجع تعمل **poll now**.

![payload request](./images/01-payload-request.png)

بعد تنفيذ الطلب، نروح لعميل Burp Collaborator ونعمل **Poll now** عشان نشوف هل وصل أي تفاعل (DNS lookup) من السيرفر.

![collaborator poll](./images/02-collaborator-poll.png)

---

# Lab: Blind SQL Injection with Out-of-Band Data Exfiltration

## 2. سحب البيانات فعلياً عبر DNS

الفرق هنا: إنك هتروح تجيب البايلود وتشوف الجدول اللي انت عايزه، وتعمل الـ query جوه الـ payload نفسه، وتطلّع الاستعلام ده يترفق كجزء من الـ subdomain اللي هيتبعت للـ Collaborator.

![exfiltration request](./images/03-exfiltration-request.png)

وبعدها تروح تفتح الـ DNS query، وأول جزء في الوصف هو اللي طلع نتيجة الـ query فعلياً (يعني بيانات حقيقية سحبناها من الداتا بيز وطلعت جوه الـ subdomain اللي وصل للـ Collaborator).

![collaborator dns data](./images/04-collaborator-dns-data.png)
