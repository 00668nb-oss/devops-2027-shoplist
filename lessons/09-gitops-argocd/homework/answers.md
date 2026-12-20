# תשובות — שיעורי בית שיעור 9

### 1. למה ה-pipeline ב-GitHub לא יכול להריץ `helm upgrade` על ה-cluster שלי?

ה-cluster רץ בתוך Docker Desktop על המחשב שלי, ואין לו כתובת באינטרנט. ה-runner של GitHub נמצא מחוץ לבית ופשוט לא יכול להגיע אליו. לכן עובדים בשיטת pull: Argo CD, שנמצא בתוך ה-cluster, יוצא אל Git ומושך משם.

### 2. מה ההבדל בין Sync status ל-Health status? דוגמה ל-Synced וגם Degraded.

Sync אומר האם מה שרץ ב-cluster זהה למה שכתוב ב-Git, ו-Health אומר האם מה שרץ באמת עובד. לדוגמה, אם כתבתי ב-Git תגית של image שלא קיים: ה-cluster קיבל בדיוק את מה שכתוב, ולכן הוא Synced, אבל ה-pod לא מצליח למשוך את ה-image ולכן האפליקציה לא בריאה.

### 3. למה `helm list -n shop` ריק, למרות ש-ShopList רץ?

Argo CD לא מריץ `helm install`. הוא משתמש ב-Helm רק כדי להפוך את ה-chart ל-YAML (`helm template`), ומתקין את ה-YAML בעצמו. לכן לא נשמר release של Helm, ו-`helm list` לא רואה כלום.

### 4. הרצתי `kubectl scale`, וזה חזר. מה היה קורה בלי `selfHeal`?

השינוי היה נשאר ב-cluster: היו רצים 4 pods, למרות שב-Git כתוב 2. Argo CD היה מסמן את האפליקציה OutOfSync, אבל לא מתקן לבד, עד שמישהו ילחץ SYNC או עד commit חדש.

### 5. למה חוזרים אחורה עם `git revert`, ולא עם `helm rollback` או הכפתור ב-Argo CD?

ב-GitOps ה-Git הוא האמת. אם אחזיר רק את ה-cluster, Git עדיין יגיד את הגרסה החדשה ו-selfHeal יחזיר אותה. בנוסף, אין כאן release של Helm, והכפתור ROLLBACK לא עובד כשהסנכרון אוטומטי. `git revert` יוצר commit חדש, כך שגם נשאר תיעוד.

### 6. ה-job של deploy עושה push לריפו. למה זה לא מפעיל את ה-pipeline שוב, בלולאה?

ה-push נעשה עם `GITHUB_TOKEN`, ו-GitHub בכוונה לא מפעיל workflow חדש מ-push כזה. כך נמנעת לולאה אינסופית.

### 7. למה ה-job של deploy צריך `needs: build`? מה היה קורה בלעדיו?

בלי `needs` ה-jobs רצים במקביל, והתגית הייתה נכתבת ל-Git לפני שה-images עלו ל-`ghcr.io`, ואפילו אם הבדיקות נכשלו. Argo CD היה מנסה למשוך image שלא קיים, וה-pods היו נתקעים ב-`ImagePullBackOff`.

### 8. "מה רץ עכשיו ב-cluster?" איך עונים בלי `kubectl`?

מסתכלים ב-Git: ב-`values-registry.yaml` כתובה התגית, וה-commit האחרון `Deploy <תגית>` מראה מתי. באתר של Argo CD רואים שהאפליקציה Synced, ולאיזה commit בדיוק.
