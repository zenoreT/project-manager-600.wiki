# Logowanie, rejestracja oraz autoryzacja:
1. Użytkownik niezalogowany ma dostęp tylko do strony startowej, formularza logowania oraz formularza rejestracyjnego. 
2. Wpisując ręcznie adresy URL w adres przeglądarki, jeśli użytkownik nie posiada uprawnień do przeglądania danej strony zostaje przekierowany na stronę startową.
3. Na stronie logowania użytkownik nie jest informowany o wymaganiach złożoności haseł, aby utrudnić włamania osobom trzecim.
4. Po zalogowaniu się zostaje stworzona sesja, która pozwala przeglądać strony, do których niezalogowany użytkownik nie ma dostępu.
5. Na formularzu rejestracyjnym została dołączona walidacja po stronie klienta (w przeglądarce) zrealizowana w jQuery sprawdzająca minimalną oraz maksymalną długość wprowadzanej nazwy użytkownika oraz hasła. Dodatkowo hasło jest sprawdzane pod kątem zawartości znaków. Musi składać się co najmniej z jednej małej litery, jednej dużej litery oraz jednej cyfry.