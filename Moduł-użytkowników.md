## Cel modułu
Moduł umożliwia rejestrację i logowanie użytkowników w aplikacji CADR. Mechanizmy uwierzytelniania i autoryzacji opierają się na tokenach JWT oraz ciasteczkach HttpOnly, które zapewniają bezpieczne przechowywanie tokenów. Ponadto moduł odpowiada za identyfikację użytkownika w innych częściach systemu oraz zapewnia warstwę trwałego przechowywania podstawowych danych użytkownika, takich jak imię i nazwisko.

Dzięki kontraktom udostępnionym w części Shared projektu (klasy DTO i interfejsy), moduł pozwala także innym komponentom aplikacji zweryfikować tożsamość użytkownika oraz sprawdzić, czy posiada on odpowiednie uprawnienia do wykonania określonych operacji.

### Spis treści
1. Zakres funkcjonalny
2. Architektura i logika
3. Modele danych
4. Endpoints
5. Bezpieczeństwo

## 1. Zakres funkcjonalny
- rejestracja nowych użytkowników (email, hasło, imię nazwisko) wraz z potwierdzeniem adresu email
- logowanie i wydawanie JWTs (access i refresh token w HttpOnly cookies)
- mechanizm "sesji" do 5 urządzeń jednocześnie
- odświeżanie access tokena przy użyciu refresh tokena
- wylogowywanie (usuwanie HttpOnly cookies z access i refresh tokenem)
- udostępnienie innym modułom identyfikacji użytkownika
- pobieranie informacji o zalogowanym użytkowniku
- zmiana hasła jako opcja dla zalogowanych i niezalogowanych(DO ROZBUDOWY) użytkowników
- zmiana adresu email i podstawowych informacji o użytkowniku

## 2. Architektura i logika
1. Warstwa prezentacji i logiki (interejsy API)
> Jak w innych modułach, endpointy zaimplementowane są zgodnie z techniką [REPR](https://deviq.com/design-patterns/repr-design-pattern).
- endpointy zdefiniowane są w `src/Users/Users.Core/Features`
- wszystkie endpointy oprócz logowania, rejestracji i obłsugi owych akcji wymagają podania HttpOnly cookie z tokenem dostępowym

Serwisy / klasy pomocnicze:
- CookieTokenStorage: zawiera logikę([extensions method](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods) do [HttpContext](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/http-context?view=aspnetcore-9.0)) i nazwy HTTP-only cokkies do przechowywania tokenów potrzebnych do autoryzacji
- HashingService: udostępnia możliwość hashowania hasła i weryfikowania opakowująć wbudowaną klasę [PasswordHasher](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.identity.passwordhasher-1?view=aspnetcore-9.0)
- TokenProvider: odpowiada za tworzenie i weryfikację tokenów access i refresh
- UserMailingService: używa [MailKit](https://github.com/jstedfast/MailKit) jako klienta poczty IMAP do wysłania maili o potwierdzenie rejestracji, weryfikację adresu email oraz resety hasła dla niezalogowanych użytkowników

<br>

2. Warstwa dostępu i trwałości danych 
> Jak w innych modułach, za tę warstwę odpowiada [postgres](https://www.postgresql.org/) i [Entity Framework Core](https://learn.microsoft.com/en-us/ef/core/).
- encje bazodanowe, konfiguracje encji i `UsersDbContext` wraz z migracjami znajdują się `src/Users/Users.Core/Database`
- `UsersDbContext` będący implementacją [Unit of work](https://en.wikipedia.org/wiki/Unit_of_work) jest używany bepośrednio w funkcjach/klasach obsługujących o orkiertujący żądanie HTTP

<br>

3. Przepływ danych i logiki

   Rejestracja wymaga zweryfikowania adresu email podanego przez użytkownika - jeśli mail nie istnieje istnieje możliwość (możliwość ponownego wysłania maila potwierdzającego rejestrację, możliwa jest co 60 sekund): <br><br><img width="500" height="auto" alt="cadr flow register" src="https://github.com/user-attachments/assets/819ca256-26f6-44f0-9d64-cf5e70989911" /><br><br>

    W środowisku rozproszonym — mikroserwisów lub aplikacji skalowanych poziomo — optymalne utrzymanie sesji wymaga wydania tokenu dostępu, najczęściej JWT. Tak jest również w naszej implementacji. Ze względów bezpieczeństwa tokeny nie są jednak przekazywane użytkownikowi ani przeglądarce w sposób jawny, lecz przechowywane w ciasteczku HTTP-only. Dzięki temu każde żądanie do API może być obsłużone przez inną instancję, a mechanizm nadal zapewnia bezpieczne, bezstanowe uwierzytelnienie i autoryzację. Poniższy diagram ilustruje przepływ żądań HTTP do API:<br><br><img style="margin:auto" width="500" height="auto" alt="cadr flow uwierzytelnienia" src="https://github.com/user-attachments/assets/df13e90b-c903-4b6c-a9e6-e256a88f8e72" /><br><br>

    Po udanym zalogowaniu przeglądarka otrzymuje token JWT ważny przez 1 godzinę i w każdej chwili może sprawdzić jego ważność lub stan sesji, wysyłając żądanie do /users/me. Jeśli serwer zwróci kod statusu 401 — Unauthorized, oznacza to, że token wygasł. W takiej sytuacji przeglądarka może wysłać żądanie do /users/refresh, a serwer wyda nową parę tokenów: access (ważny 1 godzinę) i refresh (ważny 7 dni), przy czym stary refresh token zostanie unieważniony: <br><br><img width="500" height="auto" alt="cadr flow refresh" src="https://github.com/user-attachments/assets/15b5e0a8-05e5-47d3-8f58-33550f6859fa" />

## 3. Modele danych
Poniższe encje są podstawą do tworzenia tabel w bazie danych z konfiguracji i migracji EF Core.

```csharp
internal class User
{
	public required UserId Id { get; init; } // identyfikator użytkownika - GUID
	public required string FirstName { get; set; } // imię użytkownika
	public required string LastName { get; set; } // nazwisko użytkownika
	public string FullName => $"{FirstName} {LastName}"; // pomocniczna właściwość zwracająca pełne imię i nazwisko

	public required string Email { get; set; } // email użytkownika
	public EmailConfirmation EmailConfirmation { get; init; } = new(); // pole opisujące dane dot. potwierdzenia posiadania adresu email przez użytkownika
	public required string HashedPassword { get; set; } // hasło użytkownika zahashowane z użyciem HashingService
	public Guid? PasswordResetToken { get; set; } // token na potrzeby resetu hasła z poziomu niezalogowanego użytkownika
	public DateTime? PasswordResetExpiresAt { get; set; } // data wygaśnięcia tokenu na potrzeby resetu hasła z poziomu niezalogowanego użytkownika
	public required DateTime LastLoggedInAt { get; set; } // data ostatniego logowania
	public List<RefreshToken> RefreshTokens { get; set; } = []; // lista refresh tokenów (maks. 5 - "sesje")
}
```
Ponadto, klasa User zawiera metody na potrzeby zarządzania weryfikacją mailową, logowaniem i rejestracją, które enkapsulującą wskazaną logikę.
<br><br>
```csharp
public class EmailConfirmation
{
	public bool IsConfirmed { get; set; } // pole oznaczające czy email użytkownika został zweryfikowany
	public string? Code { get; set; } // tymczasowy kod do weryfikacji emailu użytkownika
	public DateTime? SentAt { get; set; } // data wysłania tymczasowego kodu do użytkownika na wskazany adres email
	public DateTime? ExpiresAt { get; set; } // data wygaśnięcja kodu do weryfikacji
}
```
Klasa EmailConfirmation jest klasą pomocniczą enkapsulującą i grupującą dane dot. weryfikacji adres email użytkownika.
<br><br>
```csharp
internal class RefreshToken
{
	public required TokenId Id { get; init; } // identyfikator tokenu
	public required DateTime ExpiresAt { get; init; } // data wygaśnięcia ważności tokenu
	public required DateTime CreatedAt { get; init; } // data wystawienia tokenu
	public required UserId UserId { get; init; } // identyfikator użytkownika, dla którego wystawiony został token
}
```
Klasa RefreshToken przechowującą rekordy reprezentujące refresh token, jaki został wydany użytkownikowi przy logowaniu.

## 4. Endpoints
  Dokumentacja endpointów znajduje się pod adresem: https://api.cadr.studio/docs/#tag/users

## 5. Bezpieczeństwo
  - Tokeny access i refresh zabezpieczone są długim losowym ciągniem znaków (przechowywanym w Azure Key Vault) i zakodowane przy użyciu [HMACSHA256](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.hmacsha256?view=net-9.0)
  - Tokeny access i refresh przechowywane są w HTTP-only cookie z flagami secure: true i same-site: Lax lub Strict; takie ustawienia gwarantują bezpieczeństwo przed próbami przechwycenia tokenów przez hakerów - nie są dostępne z poziomu kodu JavaScript i wysyłane są tylko do domeny lub subdomeny, która je wystawiła