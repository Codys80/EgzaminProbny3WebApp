# Część II. Aplikacja webowa  

### Utwórz aplikację webową, która działa jako przewodnik po miastach. Aplikacja musi wykorzystywać statyczne dane z pliku JS i musi działać offline. 
Elementy aplikacji: 
Dane: W pliku zaimplementuj tablicę JS danymi 
```
id: '1', 
name: 'Tokio', 
country: 'Japonia' , 
population: 13960000, 
id: '2', 
name: 'Paryż', 
country: 'Francja' 
population: 2141000, 
id: '3', 
name: 'Londyn' , 
country: 'Wielka Brytania' 
population: 8980000, 
{ 
id: '4', 
name: 'Warszawa', 
country: 'Polska', 
population: 1795000, 
id: '5', 
name: 'Kair', 
country: 'Egipt', 
population: 9845000, 
} 
```
### Działanie aplikacji: 
- Odczyt Danych: Zaimportuj dane z pliku  do komponentu  
- Wyświetlanie Listy: Zaimplementuj wyświetlanie wszystkich miast na liście  na tablicy danych . Wyświetl nazwę miasta oraz kraj i populację. 
- Mechanizm Filtrowania: Zaimplementuj pole tekstowe , które umożliwia dynamiczne filtrowanie listy miast. Filtrowanie musi działać na podstawie nazwy miasta, bez rozróżniania wielkości liter. 
- Obsługa Kliknięcia: Każdy element listy musi być klikalny. Kliknięcie musi wywoływać funkcję, która przekazuje obiekt wybranego miasta do komponentu głównego, co spowoduje przełączenie widoku na ekran szczegółów. 
- Zarządzanie Stanem: W komponencie App.jsx zaimplementuj zmienną stanu (np. selectedCity), która będzie przechowywać obiekt miasta (lub null, jeśli wyświetlana jest lista). 
- Po wykonaniu zadania do folderu webowa skopiuj pliki źródłowe JS i CSS oraz zapakuj folder src i dodaj go do folderu webowa. 
--- 
Podejmij próbę kompilacji i uruchomienia aplikacji. Wykonaj zrzut ekranu emulacji aplikacji, ze środowiskiem  
programistycznym w tle. Jeżeli aplikacja uruchamia się, na zrzucie należy umieścić okno z wynikiem  
emulacji, kilka zrzutów ekranu dokumentujących interakcje aplikacji, nazwane mobilna1, mobilna2 itd. oraz  
otwarte środowisko programistyczne z projektem. Jeżeli aplikacja nie uruchamia się, na zrzucie powinno być  
widoczne okno z błędami kompilacji oraz środowisko programistyczne. Zrzut zawierający cały obszar ekranu  
z widocznym paskiem zadań zapisz jako mobilna.jpg w folderze numerem zdającego/mobilna. 
