# שאלון ערעור על ציון הגשה — אנגלית

## מטרת הפרויקט
טופס ערעור לתלמידים המבקשים לשנות ציון הגשה באנגלית.

## טכנולוגיות
- הקובץ `index.html` — טופס חד-שלבי, HTML סטטי, Vanilla JS
- הקובץ `dashboard.html` — דשבורד עם Chart.js, טעינת נתונים דרך JSONP
- שימוש ב-Apps Script המרכזי המשותף לכל שאלוני המשוב

## Apps Script — פרטים טכניים
- כתובת ה-URL: `https://script.google.com/macros/s/AKfycbyFDlBHn07-bzcBGhok5pVsrFsQcvwspYEf8DF8toXFzog-qhkerIbNc361-Xij3W2VAg/exec`
- שאלון זה שולח `sheetName: 'ערעור אנגלית'` — נתונים נשמרים בגיליון "ערעור אנגלית"
- שיטת שליחה: hidden iframe POST
- שיטת קריאה לדשבורד: JSONP עם פרמטר `callback` ו-`sheetName`

## עיצוב
- סגנון Clarity: לבן, טורקיז (#0891B2), פונט Heebo
- מינימליסטי ונקי

## קהל יעד
תלמידים הרוצים לערער על ציון הגשה באנגלית

## מבנה הנתונים ב-Google Sheets (גיליון "ערעור אנגלית")
עמודות: חותמת זמן, שם מלא, קבוצת לימוד, ציון קיים, ציון מבוקש, סיבה לבקשה

## מורים
אבי, אימאן, יפה, רותם, שני

## עדכון נדרש ב-Apps Script
יש להוסיף לקובץ `feedback/גדנע/apps-script.js` את הקונפיגורציה הבאה ב-SHEETS_CONFIG:
```js
'ערעור אנגלית': {
  headers: ['חותמת זמן','שם מלא','קבוצת לימוד','ציון קיים','ציון מבוקש','סיבה לבקשה'],
  fields:  ['timestamp','fullName','group','currentGrade','requestedGrade','reason']
}
```
לאחר העדכון יש לפרוס מחדש (New deployment) ב-Google Apps Script.
