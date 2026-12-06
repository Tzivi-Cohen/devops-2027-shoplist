# שיעור 6 — תשובות

## ד10 — שאלות

**1. למה `shoplist-backend:local` ולא `docker-backend`? ומה בלי `imagePullPolicy: Never`?**
את השם `docker-backend` Compose בחר לבד, לפי שם התיקייה, ואנחנו רוצות שם קבוע שאנחנו קובעות ושכתוב בקובץ ה-YAML. בלי `imagePullPolicy: Never`, אם ה-image לא נמצא במחשב (או שהתג הוא `latest`), Kubernetes מנסה להוריד אותו מ-Docker Hub, לא מוצא, וה-pod נתקע ב-`ErrImagePull`. ‏`Never` אומר: לא להוריד בכלל, רק מה שבמחשב.

**2. פענוח `POSTGRES_PASSWORD`**
הרצתי:
```powershell
$b = kubectl get secret postgres-secret -n shoplist -o jsonpath="{.data.POSTGRES_PASSWORD}"
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($b))
```
יצא `shoppass`. זה אומר ש-base64 הוא לא הצפנה, רק כתב ראי: כל מי שיכולה לקרוא את ה-Secret יכולה לפענח אותו בפקודה אחת. מה ששומר באמת הוא מי רשאית לפתוח את המעטפה (הרשאות).

**3. מי שומר על המוצרים?**
`postgres-pvc.yml`: ה-PVC הוא הארונית, והוא נשאר גם כשה-pod נמחק. ה-pod החדש מתחבר לאותה ארונית. מה שכן היה מוחק את המוצרים: `kubectl delete pvc postgres-pvc -n shoplist` (ה-`down -v` של Kubernetes).

**4. אין `depends_on`. מה אם backend עולה לפני postgres?**
ה-backend עולה, אבל ה-readinessProbe שלו (`/health`) נכשל, אז הוא נשאר `0/1` וה-Service לא שולח אליו בקשות. Kubernetes ממשיך לבדוק, וכשהוא מוכן השלט מתהפך ל"פתוח" (`1/1`).

**5. ד8: selector עם `app: backnd`**
בדפדפן הנוריות נהיו אדומות, ו-`/api/...` החזיר `502 Bad Gateway` מ-Nginx. ה-pods של backend לא נפלו, הם נשארו `1/1 Running`. ‏`get endpoints backend` הראה `<none>`, כי ה-Service חיפש pods עם המדבקה `backnd`, ואין אף pod עם מדבקה כזו. ה-Service קיים, אבל אין מאחוריו אף pod. אחרי שתיקנתי ל-`app: backend` חזרו שתי כתובות והנוריות ירוקות.

**6. שיניתי את `app-config` וה-backend רואה ערך ישן. למה?**
משתני סביבה נקראים רק כשה-pod עולה, ו-`apply` של ConfigMap לא מפעיל מחדש pods שכבר רצים. הפתרון: `kubectl rollout restart deployment/backend -n shoplist`, ואז ה-pods החדשים קוראים את הערך החדש.

**7. כמה פעמים `shoplist`?**
בתור namespace, פעם אחת בכל קובץ: ‏`name: shoplist` ב-`namespace.yml`, ו-`namespace: shoplist` בכל השאר. אצלי בתיקייה יש 14 קבצים (כולל `postgres-configmap-init.yml`), אז 14 פעמים. חוץ מזה `shoplist` מופיע גם בשמות ה-images (`shoplist-backend:local` וכו') ובשם מסד הנתונים, אבל אלה לא ה-namespace. כדי להריץ עותק ב-`shoplist-test` צריך לשנות **את כל הקבצים**, כל אחד ביד. זה בדיוק מה ש-Helm יפתור בשיעור 7: לכתוב את הערך פעם אחת.

## בונוס

### ד11 — frontend מ-multi-stage
כששיניתי את ה-image ל-`shoplist-frontend:multi`, ה-Deployment יצר pod חדש עם ה-image החדש, ורק אחרי שהוא עלה מחק את ה-pod הישן (rolling update). בתחתית הדף הופיעה השורה `Build: ...`, שמגיעה מ-`build.js` במטבח.
האם הייתה שנייה שהאפליקציה לא עבדה? בפעם הראשונה כן: בדקתי את הדף כל חצי שנייה, והיו כמה שניות של שגיאות. ל-frontend אין readinessProbe, אז Kubernetes שולח אליו בקשות ברגע שה-container עלה, גם אם Nginx עוד לא מוכן. בפעם השנייה (`rollout restart`) כל הבקשות הצליחו.

### ד12 — livenessProbe ל-backend
עם readiness בלבד: backend שנתקע יוצא מה-endpoints, וה-Service מפסיק לשלוח אליו, אבל אף אחד לא מעיר אותו. הוא נשאר תקוע לתמיד, `0/1`.
עם liveness: אחרי 3 כישלונות ברצף ה-kubelet מפעילה את ה-container מחדש, והוא חוזר לעבוד לבד (כמו לעורר את האופה שנרדמה).
אסור ש-liveness יבדוק את postgres: אם postgres נופל לדקה, כל ה-backends ייכשלו ב-liveness ויופעלו מחדש שוב ושוב, בדיוק כשהמערכת חלשה, ולא יעזור כלום. liveness בודק רק שה-backend עצמו חי. אצלנו `/health` מחזיר `ok` בלי לפנות למסד הנתונים, אז הוא מתאים.
