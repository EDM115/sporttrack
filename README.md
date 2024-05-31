# `sporttrack`
A long-running SportTrack coursework folder where the same sports/activity-tracking theme gets rebuilt across several stacks. It starts with PHP + SQL, moves through JavaScript data access/modeling, then shifts into Java/Maven, and later ends up with a more complete web/backend setup.  
The nice thing about this folder is the timeline : each `TP` is less a separate random project and more another version of the same domain. Early folders are simple PHP pages and database scripts, later folders include Java services/controllers, JSON file storage, and in `TP8`, a Vue/Vuetify/Pinia frontend paired with a Java backend.  
Use the README inside later TP folders when it exists. Otherwise, pick the stack you care about :
```bash
# PHP versions
cd TP1
php -S localhost:8000
```
```bash
# Vite frontend in the later version
cd TP8/Webapp
npm install
npm run dev
```
The exact backend command depends on the TP, but Maven/IDE entry points are the usual path for the Java versions.
