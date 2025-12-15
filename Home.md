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

## Wzorce projektowe

## Utrzymywanie aplikacji
Platforma .NET, rozwijana przez społeczność na licencji open source, której rozwój koordynowany jest przez jej pierwotnego twórcę – firmę Microsoft – doskonale integruje się z chmurową platformą Microsoft Azure.

- Aplikacja backendowa (.NET) hostowana jest z wykorzystaniem usługi Azure Container Apps. Obraz aplikacji budowany jest na podstawie pliku Dockerfile i publikowany do Azure Container Registry za pomocą zdefiniowanego workflow GitHub Actions, który następnie automatycznie wdraża zmiany do środowiska Azure Container Apps.

Usługa Azure Container Apps zapewnia zarządzane, serverlessowe środowisko uruchamiania kontenerów z automatycznym skalowaniem horyzontalnym. Umożliwia łatwe monitorowanie logów, błędów aplikacji oraz metryk za pomocą Azure Monitor i Log Analytics. Każda rewizja aplikacji może posiadać własną konfigurację zasobów i zmiennych środowiskowych, co pozwala optymalizować koszty oraz zwiększać wydajność.

- Aplikacja frontendowa (Vite + React) hostowana jest jako statyczna strona internetowa. Proces wdrożenia realizowany jest poprzez narzędzie SWA CLI i polega na kompilacji kodu źródłowego, a następnie aktualizacji obrazu aplikacji w chmurze Azure. Wdrożenie jest relizowane również poprzez GitHub Actions.

Statyczna strona internetowa, hostowana w usłudze Azure Static Web Apps (SWA), umożliwia udostępnianie zawartości aplikacji użytkownikom końcowym, zapewniając jednocześnie niski koszt utrzymania. Jest to możliwe dzięki zastosowaniu mechanizmów cache zarówno po stronie infrastruktury Azure, jak i poprzez odpowiednią konfigurację pamięci podręcznej w przeglądarkach użytkowników.


