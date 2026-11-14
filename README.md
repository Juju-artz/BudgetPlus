# Budget+ app project

- www/index.html  : the whole Budget+ app (HTML, CSS, JavaScript)
- capacitor.config.json : app name and id. Change "com.yourname.budgetplus" to your own, e.g. com.alex.budgetplus
- assets/icon-1024.png : the piggy-bank app icon

Setup (run inside this folder):
  npm install @capacitor/core
  npm install -D @capacitor/cli
  npm install @capacitor/android @capacitor/ios
  npx cap add android      (any laptop)
  npx cap add ios          (Mac only)
  npx cap sync
  npx cap open android     (opens Android Studio)
  npx cap open ios         (opens Xcode, Mac only)

After every change to www/index.html run: npx cap sync
