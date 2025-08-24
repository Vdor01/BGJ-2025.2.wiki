# Architektúra

A játék MV (model-view) architektúrára épül. Ez lényegében azt jelenti, hogy van a model, ami az "üzleti logikáért" felel, vagyis a játék konkrét működéséért, és van a view, a grafikus felhasználói felület, ami megjelenít dolgokat és lehetőséget nyújt egyéb interakciókra. Általában szokott még lenni egy Controller ([MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)), vagy egy Viewmodel ([MVVM](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel)), ami a model és a view között közvetít, az egyszerűség és időhiány kedvéért itt most teljesen jó lesz, ha közvetlenül egymással beszélgetnek, legalább jobban megismerik egymást. A model hierarchia tetején a GameMananger (Game), a view hierarchia tetején pedig a GUIManager (GUI) található.

## GameManager

### Player
A játékot játszó játékos, a összefogja a működéséért felelős főbb részegységeket, ún. komponenseket (PlayerComponent).

#### Input
Billentyűzet / egér / gamepad inputokat fogad be és továbbít a megfelelő részegységekhez.
#### Movement
A játékos térben való irányításáért felel.
#### View
A játékoshoz tartozó kamera mozgatását intézi.
#### Interaction
A különböző tárgyakkal való interakciót biztosítja.
#### Appearance
A játékos megjelenéséért (modell, animációk, ilyesmi) felel.

### LeaderboardHandler
A játékos, valamint mások által elért eredmények közzétételéért és lekéréséért felel.

### TaskHandler
A játékos által elvégzendő feladatok létrehozását, kiosztását, befejezését kezeli.

## GUIManager
A GUI-t menük építik fel. Számon tartja, hogy épp melyek vannak megnyitva és rajta keresztül lehet elérni őket, pl. nyitogatás / csukogatás céljából. Egy menü akár tartalmazhat egy, vagy több almenüt is ha szükséges, a lények, hogy a menük viszonylag önálló egységek, amik nagyrészt maguk kezelik a saját állapotukat.

### MainMenu
A játék főmenüje, innen lehet játékot indítani, megnézni a krediteket, vagy a ranglétrát.

### CreditsMenu
Itt láthatóak a fejlesztők, a felhasznált szoftverek és egyéb termékek, valamint a ✨ *verziószám* ✨

### LeaderboardMenu
Itt lehet megnézni a top eredményeket és a játékos saját elért eredményét.

### OverlayMenu
Ez látszódik játék közben, az aktuális infókat mutatja, viszonylag visszafogott, minimális, nem túl sok elemmel.

### PauseMenu
A játék szüneteltetésekor jön fel, vissza lehet menni vele a főmenübe.