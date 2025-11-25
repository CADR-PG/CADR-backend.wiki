## Cel modułu
Pozwala autoryzowanym użytkownikom zarządzać projektami i plikami danych w aplikacji CADR. Dane na temat naszego projektu, takie jak nazwa, opis, data utworzenia i reprezentacja sceny zapisane są w bazie danych. Reprezentacja folderów również przechowywana jest w bazie danych natomiast pliki zapisywane są do AzureBlobStorage. 

## Zakres funkcjonalny
- dodawanie i usuwanie projektów,
- zwracanie wszystkich projektów użytkownika,
- modyfikowanie nazwy i opisu projektu
- zapisywanie i zwracanie sceny
- tworzenie i usuwanie plików oraz folderów,
- zwracanie drzewka plików projektu,
- przenoszenie plików pomiędzy folderami,
- zmiana nazwy lub zawartości pliku
- pobieranie informacji 
- pobieranie adresu do plików w AzureBlobStorage.