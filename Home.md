## Stos technologiczny
Projekt realizowany jest w oparciu o technologię ASP.NET Core na platformie .NET 9 oraz język C# w wersji 13. Nowoczesne wydania platformy .NET charakteryzują się znacząco wyższą wydajnością oraz lepszymi możliwościami skalowania w porównaniu do wcześniejszych rozwiązań (m.in. .NET Framework oraz pierwszych wersji .NET Core). Dodatkowo wybrany framework ASP.NET Core wyróżnia się znacznie większą efektywnością niż inne platformy i języki wysokiego poziomu uruchamiane przez maszyny wirtualne (np. JVM dla Javy czy Kotlina), jak również języki skryptowe, takie jak TypeScript i JavaScript działające w środowisku Node.js.

Tworzenie endpointów API realizowane jest zgodnie z nowoczesnym podejściem oferowanym przez ASP.NET Core, czyli przy użyciu Minimal API, które zapewnia elastyczny i uproszczony sposób definiowania punktów końcowych aplikacji. Alternatywą jest podejście oparte na kontrolerach (Controller Based APIs), wywodzące się z architektury MVC (Model–View–Controller), z której usunięto warstwę widoku. Ze względu na złożoność i ograniczenia tego rozwiązania, powszechnie uznawanego za problematyczne w kontekście API, zdecydowano się na wykorzystanie bardziej nowoczesnego i lżejszego mechanizmu Minimal API.

Kluczowym elementem backendu aplikacji jest warstwa trwałości danych, czyli baza danych, w której przechowywane będą informacje o użytkownikach, projektach oraz grach. Ze względu na niezawodność, bardzo dobrą opinię w środowisku deweloperskim oraz licencję open source wybrano bazę danych PostgreSQL. Zapewnia ona łatwą skalowalność oraz możliwość rozszerzania funkcjonalności za pomocą dodatkowych rozszerzeń.

Uzupełnieniem klasycznej bazy danych, w celu zapewnienia maksymalnej wydajności operacji zapisu i odczytu przy jednoczesnej optymalizacji kosztów, jest Azure Blob Storage. Rozwiązanie to, będące częścią Azure Storage Account, zostało wykorzystane do przechowywania plików projektowych. Oferuje ono wydajne i niskokosztowe składowanie danych nieustrukturyzowanych oraz dodatkowe mechanizmy optymalizacji kosztów przechowywania.

Podsumowanie stosu technologicznego:
- Aplikacja: ASP.NET Core (.NET 9, C# 13)
- Warstwa trwałości danych: PostgreSQL, Azure Blob Storage (w ramach Azure Storage Account)
- Dodatkowe serwisy: Azure Storage Account

Dodatkowe rozszerzenia (NuGet) aplikacji:
- Entity Framework Core – warstwa infrastruktury aplikacji odpowiedzialna za komunikację z bazą danych oraz implementację mechanizmu ORM (Object-Relational Mapping), umożliwiającego mapowanie encji bazy danych (SQL lub NoSQL) na obiekty w języku C#
- Npgsql – dostarcza implementację interfejsów Entity Framework Core, umożliwiając integrację ORM z bazą danych PostgreSQL
- FluentValidation – pozwala na łatwe i czytelne definiowanie walidatorów danych wejściowych w stylu funkcyjnym; w połączeniu z Minimal API Filters oraz typami generycznymi umożliwia tworzenie reużywalnych reguł walidacyjnych
- MailKit – biblioteka open source oferująca bezpiecznego klienta SMTP, stanowiąca nowoczesną alternatywę dla przestarzałej klasy SmtpClient platformy .NET
- Microsoft.AspNetCore.OpenApi – umożliwia automatyczne generowanie dokumentacji modeli oraz endpointów API w standardzie OpenAPI w postaci plików JSON
- Scalar – odpowiada za prezentację dokumentacji OpenAPI w przeglądarce internetowej poprzez konwersję plików JSON do interaktywnej strony HTML z wykorzystaniem JavaScript/TypeScript
- SonarAnalyzer – dostarcza dodatkowe reguły analizy jakości kodu, umożliwiając definiowanie poziomów ich istotności oraz wymuszanie wyższych standardów jakości poprzez zgłaszanie błędów na etapie kompilacji
- Azure.Core – udostępnia mechanizmy komunikacji z usługami Azure Storage Account oraz Azurite, wspierając integrację z kontenerem DI (Dependency Injection)

## Struktura projektu
```
├── _solution items/ - pliki ogólne solucji (predefiniowanie nugets, wersji, etc.)
│ ├── Directory.Build.props
│ ├── Directory.Packages.props
│ └── README.md
├── _tools/ - narzędzia do celów programistycznych
│ ├── docker/ - pliki do obsługi narzędzia docker
│ │ ├── api.Dockerfile
│ │ ├── docker-compose.api.yaml
│ │ └── docker-compose.services.yaml
│ └── efcore/ - skrypty (bash) do obsługi narzędzia Entity Framework Core
│ │ └── update-database.sh
├── src/
│ ├── Projects/ - moduł projektów gier przeglądarkowych
│ │ └── (...)
│ ├── Users/ - moduł użytkowników
│ │ ├── Users.Contracts/ - projekt kontraktów używanych przez inne projekty w src/ oraz implementowany w Users.Core
│ │ ├── Users.Core/
│ │ │ ├── Clients/ - klienci zewnętrznych serwisów API
│ │ │ ├── Database/ - definicja DbContext, zawiera konfiguracje encji bazodanowych i migracje
│ │ │ ├── Entities/ - encje bazodanych
│ │ │ ├── Features/ - definicje i implementacje punktów końcowych API
│ │ │ │ ├── Login/ - implementacja punktu końcowego API logowania
│ │ │ │ └── (...)
│ │ │ ├── ReadModels/ - obiekty DTO współdzielone przez implementacje punktów końcowych API
│ │ │ ├── Services/ - definicje i implementacje seriwsów używane przez implementacje punktów końcowych API
│ │ │ ├── Settings/ - definicje ustawień odczytywanych z plików konfiguracjynych/zmiennych środowiskowych
│ │ │ ├── ValueObjects/ - definicje obiektów wartościowych (np. Id)
│ │ │ ├── Errors.cs - definicje błędów jakie mogą wystąpić przy odpytywaniu punktów końcowych API
│ │ │ └── UsersModule.cs - rejestracja serwisów i modułu dla modułu wykonywalnego aplikacji
│ │ └── Users.Tests/ - projekt testów integracyjnych modułu użytkowników
│ ├── API/ - moduł wykonywalny aplikacji (punkt startowy)
│ └── Shared/ - projekt testów integracyjnych modułu użytkowników
```

## Architektura
Aplikacja backend i frontend działają w powszechnie stosowanej architekturze klient-serwer. Dzięki współczesnym technologiom, choć serwer API jest dostępny pod jednym adresem URL w sieci Internet, każde żądanie może być obsłużone przez osobny proces. Umożliwia to łatwe skalowanie horyzontalne, dzięki bezstanowemu charakterowi połączeń, realizowane przez load-balancery lub bramy API, które odpowiednio kierują żądania do dostępnych serwerów.

<img width="500" height="auto" alt="cadr flow refresh_2025-12-16_20-29-17" src="https://github.com/user-attachments/assets/0aab6383-e27e-44aa-b1d9-e018a89d0b25" />

## Wzorce projektowe
### REPR (Request-Endpoint-Response)
Alternatywą dla tradycyjnych Controller-Based API jest podejście Minimal API, realizujące koncepcję REPR, które sprowadza się do prostej, bezpośredniej obsługi żądań HTTP poprzez definiowanie endpointów i odpowiadanie na nie bez konieczności tworzenia pełnych klas kontrolerów, zapewniając większą wydajność i elastyność programowania.

<img width="500" height="auto" alt="cadr flow refresh_2025-12-16_20-38-05" src="https://github.com/user-attachments/assets/86bf5b5c-5ff7-4c8c-973c-2dfca2763014" />

### CQRS (Command Query Responsibility Segregation)
Dzięki podejściu REPR naturalnie pojawia się możliwość projektowania rozwiązań w duchu CQRS – każdy endpoint ma jasno określoną odpowiedzialność: zapis lub odczyt danych.
- Command (polecenie) odpowiada za zmianę stanu systemu,
- Query (zapytanie) odpowiada za odczyt stanu systemu.

<img width="500" height="auto" alt="cadr flow refresh_2025-12-16_20-50-15" src="https://github.com/user-attachments/assets/8dad526a-111b-4eb5-9ac8-dff65232f98d" />

### SOLID, DRY, YAGNI
Dobrze znane zasady programowania poprawiające jakość kodu.

## Utrzymywanie aplikacji
Platforma .NET, rozwijana przez społeczność na licencji open source, której rozwój koordynowany jest przez jej pierwotnego twórcę – firmę Microsoft – doskonale integruje się z chmurową platformą Microsoft Azure.

- Aplikacja backendowa (.NET) hostowana jest z wykorzystaniem usługi Azure Container Apps. Obraz aplikacji budowany jest na podstawie pliku Dockerfile i publikowany do Azure Container Registry za pomocą zdefiniowanego workflow GitHub Actions, który następnie automatycznie wdraża zmiany do środowiska Azure Container Apps.

Usługa Azure Container Apps zapewnia zarządzane, serverlessowe środowisko uruchamiania kontenerów z automatycznym skalowaniem horyzontalnym. Umożliwia łatwe monitorowanie logów, błędów aplikacji oraz metryk za pomocą Azure Monitor i Log Analytics. Każda rewizja aplikacji może posiadać własną konfigurację zasobów i zmiennych środowiskowych, co pozwala optymalizować koszty oraz zwiększać wydajność.

- Aplikacja frontendowa (Vite + React) hostowana jest jako statyczna strona internetowa. Proces wdrożenia realizowany jest poprzez narzędzie SWA CLI i polega na kompilacji kodu źródłowego, a następnie aktualizacji obrazu aplikacji w chmurze Azure. Wdrożenie jest relizowane również poprzez GitHub Actions.

Statyczna strona internetowa, hostowana w usłudze Azure Static Web Apps (SWA), umożliwia udostępnianie zawartości aplikacji użytkownikom końcowym, zapewniając jednocześnie niski koszt utrzymania. Jest to możliwe dzięki zastosowaniu mechanizmów cache zarówno po stronie infrastruktury Azure, jak i poprzez odpowiednią konfigurację pamięci podręcznej w przeglądarkach użytkowników.


