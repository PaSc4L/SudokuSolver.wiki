## Welcome page:
Először a welcome page-et készítettem el, ami egy szimpla bemutatkozó része az oldalnak. Ezt Lorem ipsummal és egy képpel töltöttem fel.

## EmailForm:
A feliratkozásnak egy form-ot készítettem el, ahol ki lehet választani, milyen nehézségű sudokut szeretne a felhasználó emailben megkapni.

Az input fieldben beírt adatot a feliratkozom gombbal küldöm el a backendnek a localhost/8080-ra.
Mivel az alkalmazáshoz nincs backend, ezért ha nem sikerül a megadott endpointon a kérést elküldeni, egy catch-részben megnézem, hogy a proba123@gmail.com email cím-e az elküldött adat. Amennyiben igen, a felhasználó kap egy értesítést a sikeres feliratkozásról.

Normál esetben a fetch() utáni .then részben kellene kiírni a feliratkozás sikerességét, valamint a fetch előtt ellenőrizni, hogy az email cím formája megfelelő-e.

Mielőtt a kérést elküldjük a backendnek, előtte leellenőrzöm, hogy kitöltötték-e az email mezőt is,így üres inputot biztosan nem küld el a frontend a backendnek.