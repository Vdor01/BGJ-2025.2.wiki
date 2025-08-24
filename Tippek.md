# Tippek és trükkök

Néhány ajánlás, nem feltétlen kell követni őket, de itt-ott talán hasznosak lehetnek.

## public helyett [SerializeField] private
Ha egy mező public-nak van jelölve, akkor megjelenik az Inspector ablakban és lehet szerkeszteni is az értékét. Ezzel csak az a baj, hogy így kód szintjén is szerkeszthető lesz és emiatt könnyen sérülhet az adott objektum típusinvariánsa. Ehelyett érdemes privátnak jelölni és ellátni a [[SerializeField]](https://docs.unity3d.com/ScriptReference/SerializeField.html) attribútummal, amitől ugyanúgy látható és szerkeszthető lesz az Inspectorban, kódszinten viszont már privát elérésű lesz.

## C# kódkonvenciók és azonosítók elnevezése
Egységesebb kódot és könnyebben olvasható kódot eredményez, ha az ember követ konvenciókat kódírás közben, pl. hogy a {}-eket hová teszi, vagy mit hogyan nevez el. Vannak [gyakori C# kódkonvenciók](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions) és vannak [C#-os elnevezéses javaslatok](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/identifier-names) is. Persze ezekből elég sok van, nem is kell mindet követni, de pl. néhány frankóbbakat érdemes lehet, főleg mert ezek gyakrabban előfordulhatnak:
- privát változónevek prefixelése alávonással (pl. `private float _movementSpeed`)
- interface-ek neveinek prefixelése *I*-vel (pl. IInteractable)
- blokkok kezdő és csukó zárójelei önálló sorokban vannak
- osztálynevek, metódusnevek és property-k nevei PascalCase-t használnak, a változók nevei camelCase-t

## Property-k használata
A típusinvariáns megőrzéssel és a privát adattagokkal általában együtt járnak a getter/setter metódusok. C#-ban van erre egy fokkal elegánsabb módszer, amit [Property](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/properties)-nek hívnak. A property-k lényegében getter/setterek, csak "mezős" szintaxissal. Többféleképpen is megadhatóak és egy sima getter pl. akár egy sorban is elfér, így a kód is valamivel átláthatóbb lehet tőlük.

## GetComponent kerülése
Micsoda gyönyörű nap... egészen, amíg meg nem látod az ablakban a [`GetComponent<T>()`](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/GameObject.GetComponent.html) függvényt. Jó, ez talán túlzás, igenis lehetnek olyan esetek, ahol ezt érdemes használni, de mivel performance szempontjából elég húsosnak számít, ezért jobb kerülni. Gyakran lehet találkozni vele tutorialokban és példakódokban, de sok helyen a fentebb említett [SerializeField]-es megoldással még az Inspectorban hozzá lehet rendelni egy scripthez a megfelelő referenciákat és így nem kódszinten kell őket begyűjteni.
*Ami viszont nemhogy nem ajánlott, hanem lényegében tilos, az az `Update()`, vagy hasonló, gyakran futó metódusban való használata, az említett költsége miatt*.

## [AddComponentMenu] attribútum használata
Az [[AddComponentMenu](https://docs.unity3d.com/ScriptReference/AddComponentMenu.html)] attribútummal az Inspector komponens hozzáadó gombjának menüjét lehet bővíteni. Igaz, a játék funkcionalitásához nem tesz túl sokat hozzá, de legalább valamennyire fancy.

## Namespace-ek és mappák használata
A kód főbb különböző részeit érdemes namespace-ekbe szervezni, a mappastruktúrát pedig úgy kialakítani, hogy a namespace-ek szintjeinek megfeleljenek. Igaz, hogy ez nem kötelező, (nem Java-ban vagyunk) de így valamivel talán átláthatóbb. Egy teljes namespace-re érvényes dolgok meg mehetnek pl. egy *Utilities* nevű mappába.