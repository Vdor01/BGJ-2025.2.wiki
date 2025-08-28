# Feltöltés

A projekt gyökerében található **upload.cmd** fájl használatával egyszerűbb, gyorsabb és praktikusabb feltölteni [itch.io](https://itch.io)-ra a buildeket. A nagy előnye, hogy nem az itch.io-s felületen kell kattintgatni, hanem szimplán csak magától felmegy a fájl. Ezenkívül általában nem a teljes fájlokat tölti fel, hanem a már fent lévőeket patch-eli, emiatt is gyorsabb. Még egy pozitív tulajdonsága, hogy letölthető fájloknál (pl. desktop buildek) ezzel a módszerrel nem resetelődik a download counter.

## Telepítés
Ahhoz, hogy működjön a script, először az itch.io [butler](https://itch.io/docs/butler/) nevű command line toolját kell feltenni: [Hivatalos telepítési útmutató](https://itch.io/docs/butler/installing.html)

Ez lényegében egy .exe fájl, amit Windows-on a környezeti változókon hozzá kell adni a PATH-hoz. Akinek fent van az [itch.io app](https://itch.io/app), az annak a directory-jából is hozzáadhatja külön letöltés nélkül, bár ezt az app frissítheti, ami miatt változhat az elérési út és akkor törik a path.

## Használat
Több script is van, platformonként egy, meg egy, ami az összeset feltölti. Mindegyik script a butler jelenléte mellett még azt is feltételezi, hogy a projekt könyvtárral egy szinten van egy *Builds* nevű mappa, benne a megfelelő fájl(okk)al.

Az első használatkor be kell majd jelentkezni: [Hivatalos bejelentkezési útmutat](https://itch.io/docs/butler/login.html), utána viszont már elég csak futtatni a kiválasztott scriptet és a többi megy magától.
