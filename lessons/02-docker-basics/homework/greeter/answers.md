
# שיעור 2 — חלק 2: פקודות Docker

### שאלה 1
איזו פקודה בונה image בשם greeter עם התגית v1?

```bash
docker build -t greeter:v1 lessons/02-docker-basics/homework/greeter
```

### שאלה 2
איזו פקודה מריצה את הקונטיינר ברקע בפורט 9000?

```bash
docker run -d -p 9000:8000 --name greeter greeter:v1
```

### שאלה 3
מה מוסיפים כדי שהברכה תהיה Shalom?

```bash
docker run -d -p 9000:8000 --name greeter -e GREETING=Shalom greeter:v1
```

הדגל -e מגדיר משתנה סביבה בתוך הקונטיינר.

### שאלה 4
מה תחזיר הכתובת localhost:9000/hello/Rivka?

```json
{"message":"Shalom, Rivka!"}
```

### שאלה 5
מה קורה ל-cache כשמשנים את app.py ובונים מחדש?

השלבים FROM, WORKDIR, COPY requirements.txt
ו-RUN pip install יישארו ב-cache,
כל עוד הקבצים וההגדרות שלהם לא השתנו.

השלב COPY app.py ירוץ מחדש כי הקובץ השתנה.
גם השלבים שאחריו ייבדקו מחדש לפי ה-cache.

כך Docker חוסך זמן ולא מתקין שוב את הספריות
בכל שינוי בקוד.
