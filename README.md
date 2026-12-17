# KeyLauncher (מלא) – לאנצ'ר למכשירי מקשים

גרסה מלאה של הלאנצ'ר `com.example.keylauncher` למכשירי אנדרואיד עם מקלדת פיזית / D-pad, עם מערכת הגדרות מודולרית ושמירת פריסה.

## יכולות

- **מסך בית** – גריד אפליקציות עם ניווט מקשים וסימון פוקוס, תמיכה בווידג'טים (`AppWidgetHost`), תיקיות, שינוי שם, הסרה והסתרת אפליקציות.
- **חיפוש אפליקציות** (`AppSearchDialog`).
- **מצב עכבר** – הפעלה/כיבוי של עכבר וירטואלי (הזזת פריטים באמצעות תפריט "הזז").
- **מסך הגדרות** (`SettingsActivity`, `SettingsAdapter`, `SettingsManager`) עם קטגוריות:
  - `DesktopSettings` / `DesktopLayoutManager` / `DesktopSerializer` / `DesktopItem` – פריסת שולחן העבודה ושמירתה
  - `DisplaySettings` – תצוגה
  - `KeySettings` – מקשים
  - `FolderSettings` – תיקיות
  - `WidgetSettings` – וידג'טים
  - `MouseSettings` – עכבר
  - `AppSettings`, `BackupSettings` – אפליקציות וגיבוי/שחזור

## בנייה

פרויקט Android/Gradle סטנדרטי – פתחו ב-Android Studio ובנו APK.
