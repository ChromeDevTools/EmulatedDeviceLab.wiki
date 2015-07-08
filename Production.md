Extension runs out of the box using on the fly transpilation. For better performance, code can be transpiled offline:

## Copy all static files
    mkdir bin/ bin/lib/
    cp -r css bin/css
    cp -r device-art bin/device-art
    cp -r fonts bin/fonts
    cp -r icons bin/icons
    cp -r welcome-videos bin/welcome-videos
    cp lib/browser-sync.js bin/lib/browser-sync.js
    cp manifest.json bin/manifest.json
    cp *.html bin/

## Transpile code and bundle imports
    jspm bundle-sfx lib/background bin/lib/background.js --skip-source-maps -y
    jspm bundle-sfx lib/devtools bin/lib/devtools.js --skip-source-maps -y
    jspm bundle-sfx lib/edl bin/lib/edl.js --skip-source-maps -y

## Fix &lt;script&gt;'s in the HTML files
For all HTML files

    <script src="es6-support/traceur.js"></script>
    <script src="es6-support/es6-module-loader.js"></script>

have to be removed and

    <script src="lib/loaders/load-background.js"></script>

has to be changed to

    <script src="lib/background.js"></script>

## Enjoy

Load extension from the `bin` folder.