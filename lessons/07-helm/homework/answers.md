# שיעור 7 — תשובות

## ד6 — האפליקציה עובדת כשה-image שבור?

כן. אחרי `--set backend.image.tag=oops` נוצר pod חדש של backend ב-`ErrImageNeverPull`, אבל שלושת ה-pods הישנים נשארו `1/1 Running`, ול-`backend` היו עדיין שלוש כתובות ב-endpoints. הדף נפתח, והמוצרים הופיעו.

## ד9 — שאלות

**1. מה ההבדל בין chart ל-release?**
chart הוא התבנית: התיקייה `helm/shoplist` עם ה-templates וה-values, כמו עיצוב ההזמנה בבית הדפוס. release הוא התקנה אחת של ה-chart, עם שם וב-namespace. מאותו chart התקנתי שני releases: `shop` ב-30080 ו-`shop2` ב-30081.

**2. למה הסרנו את `namespace.yml`, ומה מחליף אותו?**
כי ה-namespace לא צריך להיות כתוב בתוך ה-chart. בוחרים אותו בזמן ההתקנה, עם `-n`, וכך אותו chart יכול להיכנס לכל namespace. את `namespace.yml` מחליף `--create-namespace`, ובתבניות `{{ .Release.Namespace }}`. כמו הכתובת שכותבים על המעטפה ולא בתוך ההזמנה.

**3. מאיפה הגיעו שאר הערכים בד5, למשל `nodePort`?**
מ-`values.yaml`, שהוא ברירת המחדל. `values-big.yaml` רק דורס את שני הערכים שכתובים בו, וכל השאר נלקח מ-`values.yaml`, כולל `nodePort: 30080`.

**4. למה האפליקציה עבדה גם כשה-image היה שבור?**
בגלל readinessProbe ו-rolling update. Kubernetes מעלה pod חדש, מחכה שיהיה מוכן, ורק אז מוריד ישן. ה-pod החדש אף פעם לא היה מוכן, אז הישנים לא ירדו, וה-Service המשיך לשלוח אליהם.

**5. למה אחרי ה-rollback יש 4 revisions ולא 2?**
כי Helm לא מוחק היסטוריה. rollback יוצר revision חדש (4), שהתוכן שלו זהה ל-revision 2. ככה רואים מה קרה ומתי, כמו היסטוריית גרסאות ב-Google Docs.

**6. מה היה קורה לשלושת המוצרים בד7 בלי `helm.sh/resource-policy: keep`?**
`helm uninstall` היה מוחק גם את ה-PVC, וכל המוצרים היו נמחקים איתו. בהתקנה מחדש הייתה נוצרת ארונית ריקה, והרשימה הייתה ריקה.

**7. `{{ .Values.backend.replica }}` בלי s. מה קרה, ואיך מגלים?**
Helm לא מצא ערך כזה, ולכן השאיר את החור ריק, בלי שגיאה. ‏`replicas:` יצא ריק, ו-Kubernetes השתמש בברירת המחדל שלו, 1. כך גם `values-big.yaml` עם 3 לא היה משנה כלום. מגלים עם `helm template`: רואים שורת `replicas:` ריקה.

**8. postgres מעל 512Mi זיכרון, ומעל ליבה אחת של CPU?**
מעל 512Mi זיכרון: ה-container נהרג (`OOMKilled`), ו-Kubernetes מפעיל אותו מחדש. מעל ליבה אחת: הוא לא נהרג, רק מואט (מחכה בתור לתנור). ההבדל: זמן CPU אפשר פשוט לחלק ולתת פחות, אבל זיכרון שכבר נתפס אי אפשר לקחת בחזרה, אז הדרך היחידה היא לעצור את ה-container.

**9. למה הגיבוי הוא CronJob ולא Deployment?**
גיבוי הוא משימה שצריכה לרוץ ולהיגמר, ו-CronJob מריץ אותה לפי שעון (כל לילה ב-02:00). Deployment דואג שה-pod ירוץ **תמיד**: כשהגיבוי היה נגמר, הוא היה מקים אותו שוב ושוב, והיינו מקבלות גיבויים בלי סוף ו-pod שכל הזמן "נופל".

## בונוס ד10 — שתי ShopList

התקנתי release שני מאותו chart:
```powershell
helm install shop2 ./helm/shoplist -n shop2 --create-namespace --set frontend.nodePort=30081 --set postgres.password=shoppass
```
ב-`localhost:30080` יש חלב, לחם ותפוחים, וב-`localhost:30081` יש ביצים ועגבניות. לכל release מסד נתונים וארונית משלו, באותו chart.

## בונוס ד11 — סיסמה שחובה למלא

ב-`values.yaml` הסיסמה ריקה (`""`), וב-`postgres-secret.yml` יש `required`. בלי סיסמה, `helm template` נכשל:
```
Error: execution error at (shoplist/templates/postgres-secret.yml:10:24): חסרה סיסמה: --set postgres.password=...
```
עם `--set postgres.password=shoppass` זה עובד.

למה זה טוב יותר: הסיסמה לא נכנסת לגיט בתוך `values.yaml`, ומי שמתקינה חייבת להעביר אותה בזמן ההתקנה. ואם שכחה, ההתקנה נכשלת מיד עם הודעה ברורה, במקום לעלות עם סיסמה ריקה או ישנה.
