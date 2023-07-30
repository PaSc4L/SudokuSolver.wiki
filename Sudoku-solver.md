Létrehoztam a sudoku solver komponenst, ami 9x9-es input field-ekből áll.

## A sudoku elemeinek mentése:
Amikor egy érték változik az egyik input fieldben, akkor azt eltárolom Local Storage-ban. Ennek az azonosítója a sor és az oszlop száma, vagyis hogy hol helyezkedik ez az input field a sudokuban (emellett ez az input field azonosítója is).

## A táblába mentés és betöltés
A bevitt adatokat egy board változóban mentem el, ami egy 9x9-es mátrix.
A board változó az oldal megnyitásakor frissül azokkal az értékekkel, amik a local storage-ben megtalálhatóak, illetve minden adatváltoztatáskor ez is változik a localstorage értékekkel együtt. A board alap értékei mindig nullák.

## Reset gomb:
Megnyomáskor a localstorage értékeket törli, és frissíti az oldalt, vagyis egy új üres sudoku kerül elénk.

## Sudoku kiíratása:
board.map segítségével egy 9x9-es táblát tudok létrehozni. Amennyiben a mátrixban nincs elmentve felhasználó által beírt érték (vagyis 0 értéket találunk), akkor nem jelenítjük azt meg, ha viszont van valamilyen érték, akkor azt megjelenítjük.

## Megoldás gomb:
Meghívja a solver függvényt, ami megnézi, hogy megoldható-e a sudoku. Amennyiben megoldható, meghívja a solveSudoku függvényt, amennyiben pedig nem, vissza jelzi, hogy a sudoku nem megoldható.

## SolveSudoku függvény:
Bekéri a sudokut, valamint egy számot, amit el akar helyezni egy megadott helyen. Amennyiben elhelyezheti, elhelyezi azt, amennyiben nem, tovább próbálkozik egy másik számmal. Ha az adott pozícióra az összes számot megpróbálta már, akkor a szám helyére nullát helyettesít be, és az előző értéket próbálja meg megváltoztatni (backtracking). Amennyiben nincs több beírható érték, a függvény leáll.

## isSafe függvény:
Megnézi, hogy az adott szám a sudoku szabályai szerint elhelyezhető-e az adott ponton, vagyis:
1. A beírt szám nem szerepel már egyszer a jelenlegi sorban
2. A beírt szám nem szerepel már egyszer a jelenlegi oszlopban
3. A beírt szám nem szerepel már ugyan abban a jelenlegi 3x3-as négyzetben.
Amennyiben megfelel, az elem beírásra fog kerülni a SolveSudoku által.