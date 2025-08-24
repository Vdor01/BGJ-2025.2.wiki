# Verziókezelés

Egy-egy nagyobb fejlesztéshez érdemes új branch-et kezdeni és azon dolgozni. Miután nagyjából kész van, merge-eléssel, vagy rebase-eléssel áthozhatóak a változtatások a *main* branch-re. Közvetlenül a *main* branch-en lehetőleg csak kisebb változtatások és a *Main* scene aktualizálása legyen. Mit kell "*Main* scene aktualizálás" alatt érteni?

**FONTOS**: Merge conflictokat viszonylag nehéz a scene fájlokban kezelni, ezért a változtatások előtt másold le a Main scene-t (ami a teljes játékot tartalmazza), nevezd el úgy, hogy látszódjon, hogy a tiéd és abban dolgozz a branch-eden. Amikor már áthoztad a változtatásaid a *main* branch-re, ott vidd át a sajád scene-edből *Main*-be a változtatásokat Unity-n belül és úgy commitold be.

Verziókezelésnél a commit/push/pull műveleteken kívül hasznos lehet még a:
- amend: commit javítása / módosítása
- squash: kettő, vagy több commit összevonása
- reorder: commitok sorrendjének módosítása
- cherry pick: commit áthozása másik branch-ről
- rebase: egy másik branch commitjainak behozása az aktuális branch commitjai elé
- force push: már push-olt változtatások erőszakos felülírása - ez lényegében a föntiek bármelyikével kiváltható

A talpraesettebb verziókezelő kliensek általában biztosítanak lehetőséget ezekre.