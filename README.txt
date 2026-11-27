RUDRAKSH STAMP REGISTER - ANDROID APK PROJECT

આ ZIP માં તમારી હાલની HTML એપને Android APK માં build કરવા માટેનું GitHub project છે.

ફાઇલો:
- www/index.html : તમારી એપનું HTML
- package.json : Capacitor dependencies
- capacitor.config.json : Android app configuration
- .github/workflows/main.yml : GitHub Actions APK build workflow

GitHub પર APK બનાવવા:
1. આ ZIP extract કરો.
2. અંદરની બધી files અને folders GitHub repository ના root માં upload કરો.
3. Repository નું નામ કંઈપણ રાખી શકો. Workflow માટે branch main અથવા master હોવી જોઈએ.
4. GitHub માં Actions tab ખોલો.
5. "Build Rudraksh Stamp Register APK" workflow પસંદ કરીને Run workflow કરો.
6. Build complete થયા પછી નીચે Artifacts માંથી "Rudraksh-Stamp-Register-debug-apk" download કરો.
7. ZIP artifact extract કરો. તેમાં app-debug.apk મળશે. Android phone માં install કરો.

નોંધ:
- આ Debug APK છે, Play Store પર publish કરવા માટે signed release APK/AAB અલગથી બનાવવું પડશે.
- APK હજી GitHub Actions પર build કરવાનું છે; આ ZIP પોતે APK નથી.
- App માં PDF/file downloads Android WebView માં device પ્રમાણે વર્તી શકે છે; APK install કર્યા પછી PDF અને file save વ્યવહાર ચકાસો.
