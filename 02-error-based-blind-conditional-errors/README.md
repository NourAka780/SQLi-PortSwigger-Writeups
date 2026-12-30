# Lab: Blind SQL Injection with Conditional Errors

## 1. اختبار الحقن بـ single quote

حطيت `quote single '` وطلعلي ايرور، معنى كدا إن الكوكيز بتروح مباشرة يتم الاستعلام عنها في الداتا بيز وبتتأثر بالموضوع ده، فبقدر أستغل بقى من خلالها.

روحت عملت استعلام بـ:
```sql
'||(select '' )||'
```
طلعلي ايرور لإن Oracle مش بتعتمد `select` من غير `from dual` مثلاً.

![single quote error](./images/01-single-quote-error.png)

## 2. إصلاح الاستعلام بـ `from dual`

كدا الاستعلام بقى صح: `select '' || (select '' from dual) || ''`

![dual fix](./images/02-dual-fix.png)

تأكيد إن الاستعلام بقى صحيح `select from dual`.

![dual select confirm](./images/03-dual-select-confirm.png)

## 3. التأكد من وجود جدول حقيقي اسمه users

هنا بستعلم هل الداتا بيز فيها أسامي جداول فعلاً `from not a real table`:
```sql
select '' from users where rownum=1
```

![check real table](./images/04-check-real-table.png)

## 4. بداية الاستغلال الحقيقي (CASE WHEN)

من هنا بقى بداية الجد. هنا طلع ايرور عشان عمل `select from dual`، وبعدين راح شاف شرط الكوكيز وطلع ايرور:
```sql
(SELECT CASE WHEN (1=1) THEN TO_CHAR(1/0) ELSE '' END FROM dual)
```

![case when condition](./images/05-case-when-condition.png)

## 5. التأكد من وجود يوزر administrator

وبكدا اتأكدنا إن الشرط بيشتغل، نروح نشوف هل في أدمن بقى في الجدول اللي اسمه users ولا لأ:
```sql
(SELECT CASE WHEN (1=1) THEN TO_CHAR(1/0) ELSE '' END FROM users where username='administrator')
```
بص هنا لما كان أدمن طلع ايرور، عشان فعلاً راح عمل تشيك للداتا بيز الأول ثم راح نفذ الباقي.

![admin check error](./images/06-admin-check-error.png)

أما هنا لما غيرتها لأي اسم تاني أداني أوكيه كما في الصورة التالية.

![wrong username ok](./images/07-wrong-username-ok.png)

## 6. سحب الباسورد حرف بحرف (SUBSTRING)

هنا روحت عملت إني عايز أجيب الباسورد، وحطيت في البايلود اللي هنشوفه بعد كدا.

![password substring payload](./images/08-password-substring-payload.png)

## 7. إعداد Intruder (Cluster Bomb)

![intruder positions](./images/09-intruder-positions.png)

أول واحدة خليتها أرقام، دي بتاعت ترقيم مكان الحرف في الباسورد.

![intruder numbers payload](./images/10-intruder-numbers-payload.png)

الثانية هنا خليتها Brute forcer عشان تجرب الحروف كلها وتعمل match مع الباسورد.

![intruder wordlist payload](./images/11-intruder-wordlist-payload.png)

## 8. نتيجة الـ Intruder

بعدين هنا نتيجة الـ Intruder.

![intruder results](./images/12-intruder-results.png)

## 9. الحل

![solved](./images/13-solved.png)
