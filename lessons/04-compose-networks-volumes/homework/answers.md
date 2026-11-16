# שיעור 4 — תשובות (ד10)

**1. ל-backend אין `ports`. איך stats מגיע אליו? ואיך הדפדפן מגיע אליו?**

stats מגיע ל-backend דרך הרשת הפנימית ש-Compose יצר, לפי שם ה-service (`http://backend:5000`), ולכן לא צריך `ports`. הדפדפן לא מגיע ל-backend ישירות: הוא פונה ל-Nginx ב-`localhost:8080`, ו-Nginx מעביר כל בקשה שמתחילה ב-`/api/` אל `backend:5000`.

**2. עושים `docker compose down` ואחר כך `up`. המוצרים נשארו? ומה אם עושים `down -v`? הסבירו לפי סוג ה-volume.**

המוצרים נשארו, כי הם שמורים ב-named volume בשם `postgres-data`, ו-`down` מוחק רק את ה-containers ואת הרשת. `down -v` מוחק גם את ה-named volume, ולכן כל המוצרים נמחקים והמסד מתחיל מחדש.

**3. השורה `../sql/init.sql:/docker-entrypoint-initdb.d/init.sql`: איזה סוג volume זה, ואיך יודעים? מה יקרה אם תשנו את `init.sql` אחרי שהמסד כבר נוצר?**

זה bind mount, כי הצד השמאלי הוא נתיב שמתחיל ב-`../`, כלומר קובץ מהמחשב שלנו ולא שם של volume. שינוי ב-`init.sql` אחרי שהמסד נוצר לא ישפיע, כי postgres מריץ אותו רק בהפעלה הראשונה כשה-volume ריק, וכדי שהשינוי ייכנס צריך `down -v` ואז `up`, מה שמוחק את הנתונים.

**4. מה שם הרשת ש-Compose יצר, ומה שם ה-volume? (להריץ `docker network ls` ו-`docker volume ls`, ולהסביר מאיפה הגיעו השמות.)**

הרשת נקראת `docker_default` וה-volume נקרא `docker_postgres-data`. Compose מוסיף לפני כל שם את שם הפרויקט, שהוא שם התיקייה של קובץ ה-Compose (`docker`): לרשת הוא נותן את השם `default` כי לא הגדרנו רשת בעצמנו, ול-volume את השם שכתבנו בקובץ, `postgres-data`.

**5. ב-`Dockerfile.multistage`: מה יש ב-image הסופי ומה אין? למה אין `CMD`? ולמה ל-stats לא צריך multi-stage?**

ב-image הסופי יש רק Nginx, את `nginx.conf` ואת קובצי האתר המוכנים מ-`dist`, ואין בו Node ולא את `build.js`, כי הם היו רק בשלב הבנייה. אין `CMD` כי הוא עובר בירושה מה-image של nginx, ול-stats לא צריך multi-stage כי אין לו שלב בנייה ואין חבילות להתקין, אז אין כלים שצריך להשאיר מאחור.

**6. שלושת הגדלים מ-ד8 (`single`, `multi`, `kitchen`). למה `multi` כמעט בגודל של `single`?**

`single` הוא 92.8MB, `multi` הוא 92.7MB ו-`kitchen` הוא 244MB. `multi` כמעט בגודל של `single` כי שניהם בנויים על אותו `nginx:1.30-alpine` עם קובצי אתר קטנים בלבד, ושלב ה-Node הגדול (שרואים ב-`kitchen`) לא נכנס ל-image הסופי.

**7. ב-`nginx.conf`: בקשה ל-`/api/stats` מתאימה גם ל-`location /api/`. למה היא מגיעה ל-stats? ומה קורה לבקשה `/api/products` בגלל הלוכסן בסוף `http://backend:5000/`?**

Nginx בוחר את ה-`location` עם הקידומת הארוכה ביותר שמתאימה, ו-`/api/stats` ארוך יותר מ-`/api/`, ולכן הבקשה הולכת ל-stats. בגלל הלוכסן בסוף `http://backend:5000/`, Nginx מוריד את `/api/` מהנתיב, ו-`/api/products` מגיע ל-backend בתור `/products`.
