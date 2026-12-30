# Lab: Visible Error-Based SQL Injection

## 1. اختبار الحقن بـ single quote

أول حاجة بص لما حطيت `single quote '` طلعلي الايرور اللي ظاهر ده.

بعدها هجرب أعمل واحدة كمان و comment. ملحوظة: فكرة الـ comment زي إنه `--'` وبياخدها مع البداية، زي اللي في الاسكتش.

بعد كدا روحت عملت check عشان أشوف الدنيا ماشية إزاي.

![single quote error](./images/01-single-quote-error.png)

## 2. تحويل الشرط لـ boolean

طلب مني إن الـ `AND` تبقى `boolean`، وبعدها روحت عملتهالة.

![boolean and error](./images/02-boolean-and-error.png)

## 3. اختبار سحب البيانات

بعدها هروح أعمل إني ينفع أسحب بيانات وأشوف هيرجعلي إيه.

![cast check](./images/03-cast-check.png)

طلعلي اللي ظاهر قدامكم هنا، بعدها هروح أشوف اللي ظاهرلي لما أحاول أشيل الكوكي.

![remove cookie test](./images/04-remove-cookie-test.png)

## 4. تقليل عدد الصفوف (Reduce rows)

ظهرلي إنه فيه، بس لازم أقلل عدد الجداول.

![reduce rows error](./images/05-reduce-rows-error.png)

## 5. تطبيق نفس المنطق على الباسورد

هروح بنفس المنطق أجرب الباسورد.

![password query](./images/06-password-query.png)

![response render](./images/07-response-render.png)

## 6. النتيجة النهائية

![final result](./images/08-final-result.png)
