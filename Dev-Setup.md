Hi Matthias,

falls du mal im Frontend codest:

# IDE

Ich empfehle [VisualStudio Code](https://code.visualstudio.com/). Folgende Plugins solltest du installieren:

* es6-string-html
* ESLint
* jshint
* HTMLHint

Folgende Plugins sind ansonsten noch empfehlenswert:

* IntelliSense for CSS class names in HTML
* Template Literal Editor 
* JavaScript Booster
* Apache Conf

# Build-Skripte

Du brauchst [npm](https://www.npmjs.com/get-npm). Das ist quasi das Maven-Äquivalent in der JS-Welt.

Zum Entwickeln machst du folgendes:

```
git clone ... && npm install
npm run dev
```

Das startet einen Webserver auf localhost:3000, der gegen das Test-Backend geht. Dafür hast du die Subdomain angelegt. Jegliche Codeänderung ist sofort und ohne Umwege im Browser sichtbar. Du musst noch nichtmal F5 drücken.

Zum Bauen vor dem Deployment machst du 

```
npm run build
```

Das was dann im Verzeichnis `dist` liegt, muss auf den Server.