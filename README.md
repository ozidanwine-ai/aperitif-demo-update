# Aperitif Design Demo

סקיצת HTML סטטית לעיצוב אתר Aperitif.

## מה יש כאן

- `index.html` - הדמו הראשי לפרסום ב-GitHub Pages.
- `preview.html` - עמוד בדיקה עם כפתורי Desktop / Tablet / Mobile.
- `aperitif-assets/` - תמונות ונכסים שהדמו משתמש בהם.
- `.nojekyll` - קובץ קטן שמונע מ-GitHub Pages לעבד את האתר דרך Jekyll.

## פרסום מהיר ב-GitHub Pages

1. פותחים GitHub ומתחברים לחשבון.
2. לוחצים על `New repository`.
3. שם מומלץ: `aperitif-demo`.
4. בוחרים `Public`.
5. לוחצים `Create repository`.
6. במסך הריפוזיטורי החדש לוחצים `uploading an existing file`.
7. גוררים פנימה את כל תוכן התיקייה הזו:
   - `index.html`
   - `preview.html`
   - `.nojekyll`
   - התיקייה `aperitif-assets`
8. לוחצים `Commit changes`.
9. נכנסים ל-`Settings` ואז `Pages`.
10. תחת `Build and deployment` בוחרים:
    - Source: `Deploy from a branch`
    - Branch: `main`
    - Folder: `/root`
11. לוחצים `Save`.

אחרי דקה-שתיים האתר יהיה זמין בכתובת בסגנון:

```text
https://USERNAME.github.io/aperitif-demo/
```

עמוד התצוגות יהיה זמין כאן:

```text
https://USERNAME.github.io/aperitif-demo/preview.html
```

אם מעלים לריפוזיטורי בשם `USERNAME.github.io`, הכתובת תהיה:

```text
https://USERNAME.github.io/
```
