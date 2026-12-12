# Building the Windows app

The Windows app is the game file (`play/index.html`) in an Electron window.

```
cd desktop
npm install
mkdir -p app && cp ../play/index.html app/index.html && cp build/icon.png app/icon.png
npx electron-builder --win dir --x64      # makes dist/win-unpacked, with the icon set by afterPack.js
makensis installer.nsi                    # makes dist/LightsOut-Setup-<version>.exe
```

Bump the version in `package.json` and `installer.nsi` together. Put the new installer in `../download/` and update the link on the website.
