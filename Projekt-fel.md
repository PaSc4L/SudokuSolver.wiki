## Verziók:
* node.js verzió: 18.16.0
* npm verzió: 9.5.1
* react verzió: 18.2.0
* Az applikációt a Vite 4.1.0-ás verziójával generáltattam le.
* A frontendden a bootstrap 5.2.3-as verzióját alkalmaztam.

## Az oldal felépítése
A generálás után létrehoztam egy components mappát, amiben tároltam a további komponenseket: Welcome, EmailForm, SudokuSolver.
Az app komponens-ben létrehoztam a navbart, amin keresztül fogunk navigálni az oldal komponensei között.

Importáltam a routert, aminek segítségével a react applikációm egy single page application lett. Minden komponensnek megadtam a saját útvonalát a main.tsx-ben, amelyeket a avbar linkeken keresztül el lehet érni.