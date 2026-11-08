# ✂️ barberCommon — מודעות המשחקים של אבי וקוקו

מודול JavaScript משותף לפרסומות הקומיקס המונפשות במשחקי המספרה: **Flappy Barber**, **Temple Run Maspera** ו־**Barber Battle**. ללא שרת, ללא תשלום וללא צורך להפעיל GitHub Pages ברפו הזה.

## שילוב במשחק חדש

```html
<script src="https://cdn.jsdelivr.net/gh/shalevg12/barberCommon@main/ads.js"></script>
<script>
const ads = window.BarberCommonAds?.create({
  gameId: 'newBarberGame',
  deathsPerAd: 2,
  durationSeconds: 15,
  playerId: () => 'guest'
});

function onGameOver() { ads?.recordGameOver(); }
function onRemoveAdsClick() { ads?.removeAds(); }
</script>
```

## התנהגות

- כל **שתי פסילות** באותו משחק מוצגת מודעה, רק לאחר שהסיבוב הסתיים.
- מודעה ראשונה: דילוג אחרי **5 שניות**; שנייה: אחרי **3 שניות**; שלישית ואילך: **דילוג מיידי**.
- הסרטון המונפש נמשך **15 שניות** אם לא מדלגים עליו, ומסתיים אוטומטית.
- `removeAds()` הוא **פאנץ׳ בלבד**: „סתם, אי אפשר לבטל פרסומות 😅 אבל העיקר הבריאות והתסרוקת! ✂️”. הלחיצה לא מבטלת שום מודעה.
- מצב הפסילות והצפיות נשמר מקומית תחת `barberCommon:ads:v1` לצורך תאימות למשתמשים קיימים. שדות `adFree` מגרסאות קודמות אינם מקנים פטור.
- הצפיות נספרות **לכל מזהה שחקן** בכל המשחקים בדפדפן ובדומיין `shalevg12.github.io`. הפסילות נספרות בנפרד לכל משחק. `guest` אינו חשבון משתמש — אין סנכרון בין מכשירים.
- ב־Barber Battle הפסד של **קרב שלם** הוא פסילה אחת. ב־Temple Run וב־Flappy Barber כל סיום ריצה / מעוף הוא פסילה.
- המדיה מוטמעת ב־`ads.js` כ־WebP מונפש ואין צורך באחסון קבצים נפרד.

## אירוח והפצה

הקובץ המקורי נמצא ברפו הזה ב־`ads.js`. המשחקים טוענים אותו באמצעות CDN חינמי (jsDelivr) שמגיש ישירות קבצים מה־GitHub הציבורי. שינויים ב־`main` עשויים להופיע ב־CDN באיחור עקב מטמון.

תיקיית `barberCommon/` הישנה ברפו `barber-battle` נשמרת זמנית לתאימות עם גרסאות קודמות שכבר נטענו במכשירי הלקוחות.
