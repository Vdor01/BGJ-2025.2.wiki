# Verziókezelés

Egy-egy nagyobb fejlesztéshez érdemes új branch-et kezdeni és azon dolgozni. Miután nagyjából kész van, merge-eléssel, vagy rebase-eléssel áthozhatóak a változtatások a *main* branch-re. Közvetlenül a *main* branch-en lehetőleg csak kisebb változtatások és a *Main* scene aktualizálása legyen. Mit kell "*Main* scene aktualizálás" alatt érteni?

**FONTOS**: Merge conflictokat viszonylag nehéz a scene fájlokban kezelni, ezért a változtatások előtt másold le a Main scene-t (ami a teljes játékot tartalmazza), nevezd el úgy, hogy látszódjon, hogy a tiéd és abban dolgozz a branch-eden. Amikor már áthoztad a változtatásaid a *main* branch-re, ott vidd át a sajád scene-edből *Main*-be a változtatásokat Unity-n belül és úgy commitold be. Ha más nem nyúlt a *Main* scene-hez a legutóbbi commitod óta, akkor elég egyszerűen törölni, duplikálni a saját scene-t és visszanevezni *Main*-re, egyéb esetbe kézzel kell átvinni a változtatásokat.

Verziókezelésnél a commit/push/pull műveleteken kívül hasznos lehet még a:
- amend: commit javítása / módosítása
- squash: kettő, vagy több commit összevonása
- reorder: commitok sorrendjének módosítása
- cherry pick: commit áthozása másik branch-ről
- rebase: két branch commitjait lehet vele összefésülni
- force push: már push-olt változtatások erőszakos felülírása - ez lényegében a föntiek bármelyikével kiváltható

Force push nyugodtan használható olyan branch-en, amin csak egy ember dolgozik, *main*-en viszont inkább kerülendő, mert problémát okozhat másoknak.

A talpraesettebb verziókezelő kliensek általában biztosítanak lehetőséget ezekre.