# Lab: Blind SQL Injection with Conditional Responses

## 1. اختبار الحقن الأساسي

أول حاجة هروح أشوف الداتا بتقبل `'` ولا لأ، وقبلت بالفعل بس مرجعتليش `WELCOME BACK`، بالتالي هي في Blind فالموضوع.

فروحت جربت أحط `1=1`، لقيتها قبلت ورجعتلي Welcome back.

![check quote and 1=1](./images/01-check-quote-and-11.png)

## 2. التحقق من اختفاء الرسالة مع شرط خاطئ

هروح أجرب `1=0` أو `1=2`. بص هنا اختفت، فبالتالي كدا هو مش بيظهرهالي في الريسبونس لكن بستعلم عنها عن طريق أسئلة.

هننزل بعد كدا لحتة إني روحت أستعلم عنه إن في داتا بيز اسمها `users`:
```sql
and (select 'a' from users limit 1) ='a'
```
هنا حطيت الـ limit واحد عشان أنا فقط بتأكد من وجود الداتا بيز والجدول، وليس عايز أعرف عددهم.

![check 1=0 and 1=2](./images/02-check-10-and-12.png)

## 3. الوصول لليوزر administrator

بعدها انا كل هدفي الأساسي إني أوصل للأدمن، فروحت طبقت التالي:
```sql
AND (select 'a' from users where username ='administrator')='a'--
```

![check admin exists](./images/03-check-admin-exists.png)

كدا أنا وصلت إني عندي users = اسم الجدول (table_name=users)، وعندي username = admin، فبعدها محتاج أتأكد من طول الباسورد.

## 4. التأكد من طول الباسورد

عن طريق التالي:
```sql
AND (select 'a' from users where username ='administrator' AND LENGTH(password)>20)='a'--
```
مدانيش Welcome back إذا طول الباسورد بتاعي أقل من 20.

![check password length](./images/04-check-password-length.png)

## 5. سحب حروف الباسورد (SUBSTRING)

عايز أشوف أي حروف في الباسورد عبارة عن إيه، فهحط التالي:
```sql
AND (select SUBSTRING(password,1,1) from users where username ='administrator')='a'--
```
وبكدا أنا بختار من الباسورد اللي في جدول الـ users بحيث شرط الأدمن، وهسيب شرط التحقق بتاع حرف الإيه اللي برا عشان كدا كدا هبعته للـ Intruder وهعمل عليه payload، ومخليها هنا Cluster Bomb عشان التخمين.

![substring payload](./images/05-substring-payload.png)

## 6. إعداد Intruder

بعدها هنا روحت عملت التالي:

![intruder positions](./images/06-intruder-positions.png)

أول واحدة خليتها أرقام دي بتاعت ترقيم الباسورد، وعددهم من 1 لـ 20.

![intruder numbers payload](./images/07-intruder-numbers-payload.png)

التانية هنا خليتها Brute force عشان تجرب الحروف كلها وتعمل match مع الباسورد.

![intruder bruteforce payload](./images/08-intruder-bruteforce-payload.png)

## 7. نتيجة الـ Intruder

بعدين هنا نتيجة الـ Intruder.

![intruder results](./images/09-intruder-results.png)

## 8. تجميع الباسورد وتسجيل الدخول

هروح أطلع الباسورد بالترتيب بقى: `qx8r4kg80o5zlh1s0mp2`

وبعد تسجيل الدخول بيه كـ administrator، الحل خلص.

![solved](./images/10-solved.png)
