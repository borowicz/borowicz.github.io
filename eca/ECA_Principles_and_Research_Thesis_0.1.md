# ECA — Evolutionary Cryptographic Architecture

## Principles, teza badawcza i podstawa dowodowa

**Wersja:** 0.1  
**Status:** Research concept / hypothesis — nieudowodniona  
**Dziedzina:** kryptografia, systemy bezpieczeństwa, AI-assisted research, formal methods  
**Data:** 8 grudnia 2026

---

## Streszczenie

**Evolutionary Cryptographic Architecture (ECA)** to proponowana architektura infrastruktury kryptograficznej, której stabilny kontrakt operacyjny pozostaje niezmienny, natomiast wewnętrzny rdzeń kryptograficzny, zakres ochrony, parametry i mechanizmy bezpieczeństwa mogą ewoluować w kolejnych generacjach.

ECA zakłada wykorzystanie autonomicznych lub półautonomicznych agentów AI do badania, projektowania i atakowania konstrukcji kryptograficznych, ale nie traktuje AI jako ostatecznego arbitra bezpieczeństwa. Każda nowa generacja wymaga niezależnej weryfikacji. System łączy kryptograficzną elastyczność, kontrolę temporalną, fizyczne źródła entropii, kontrolowaną granicę zaufania i zarządzanie migracją danych.

Celem nie jest stworzenie jednego algorytmu, który pozostanie bezpieczny na zawsze. Celem jest zaprojektowanie infrastruktury zdolnej do ewolucji wraz ze wzrostem możliwości atakujących, przy zachowaniu ciągłości ochrony i jawnych, weryfikowalnych warunków bezpieczeństwa.

**ECA jest na tym etapie syntezą istniejących idei oraz hipotezą badawczą. Nie jest nowym standardem, gotowym protokołem ani udowodnionym paradygmatem kryptograficznym.**

## 1. Definicja

ECA to architektura, w której:

1. aplikacje korzystają ze stabilnego, niezależnego od algorytmu kontraktu kryptograficznego;
2. rdzeń kryptograficzny może być rozszerzany, zastępowany i wzmacniany;
3. nowe generacje zachowują kontrolowaną możliwość odczytu danych historycznych;
4. nowe zapisy używają aktualnie zatwierdzonego profilu bezpieczeństwa;
5. dane mogą być migrowane do kolejnych generacji kryptograficznych;
6. AI wspomaga badania i ewolucję, ale wyniki podlegają niezależnej weryfikacji;
7. klucze i operacje odszyfrowywania są chronione przez kontrolowaną granicę zaufania;
8. źródła fizycznej entropii mogą zasilać mechanizmy generowania kluczy i losowości.

ECA traktuje kryptografię jako ewoluującą usługę infrastrukturalną, a nie zestaw niezależnych implementacji zaszytych w każdej aplikacji.

## 2. Główna teza badawcza

> **Evolutionary Cryptographic Security Hypothesis**
>
> System kryptograficzny oparty na stabilnej architekturze, ewoluującym rdzeniu kryptograficznym, niezależnej weryfikacji, fizycznych źródłach entropii oraz temporalnej kontroli danych może zachowywać określony poziom bezpieczeństwa pomimo wzrostu możliwości obliczeniowych i analitycznych przeciwnika, pod warunkiem że każda zaakceptowana generacja spełnia jawnie zdefiniowany model bezpieczeństwa, a przejście między generacjami zachowuje wymagane własności.

Teza zakłada długoterminowy, potencjalnie nieograniczony rozwój modeli AI i ich możliwości obliczeniowych. Nie zakłada jednak, że skończony algorytm z kluczem o skończonej długości może pozostać bezpieczny wobec przeciwnika o nieograniczonych zasobach.

Hipoteza dotyczy zdolności architektury do adaptacji i zachowania bezpieczeństwa względem kolejnych, jawnie określonych modeli zagrożeń — nie wiecznej odporności pojedynczego szyfru.

## 3. Pięć wymiarów ECA

### I. Mathematics — matematyka

Matematyka określa konstrukcje kryptograficzne, ich założenia i formalne własności.

Zakres:
- konstrukcje kryptograficzne i ich parametry;
- teoria liczb, teoria informacji i złożoność obliczeniowa;
- formalne modele przeciwnika i eksperymenty bezpieczeństwa;
- dowody bezpieczeństwa i redukcje;
- formal verification, proof assistants i niezależne sprawdzanie dowodów;
- analiza kompozycji wielu mechanizmów kryptograficznych.

**Pytanie:** czy konstrukcja spełnia precyzyjnie zdefiniowane własności bezpieczeństwa w określonym modelu?

### II. Physics — fizyka

Fizyka dostarcza źródeł nieprzewidywalności, niezależnych od zdolności predykcyjnych modeli AI.

Zakres:
- szum termiczny i elektroniczny;
- fizyczne procesy chaotyczne;
- źródła kwantowe;
- sprzętowe generatory entropii;
- estymacja min-entropy, conditioning i testowanie źródeł.

Fizyczne źródło nieprzewidywalności nie zastępuje mocnego algorytmu ani poprawnego zarządzania kluczami.

**Pytanie:** skąd pochodzi losowość i jakie uzasadnione ograniczenie można nałożyć na wiedzę przeciwnika o jej wartości?

### III. Time — czas

Czas organizuje ewolucję algorytmów, kluczy i zaszyfrowanych danych.

Zakres:
- generacje kryptograficzne (*epochs*);
- temporal asymmetry i kierunkowa kompatybilność;
- okresy używania kluczy;
- rotacja, rekeying i migracja;
- aktualizacja ciphertext;
- forward secrecy i post-compromise security;
- kontrola wieku danych i historycznych kopii.

Podstawowa reguła kompatybilności:

**Read Old — Write New.**

Nowszy system może odczytywać starsze generacje, o ile zachowano właściwe klucze, dekodery i wymagane zabezpieczenia. Nowe zapisy powinny używać aktualnie zatwierdzonego profilu. Stary klient nie może wymusić przejścia na słabszy algorytm.

Sam numer generacji nie chroni przed rollbackiem. Metadane wersji muszą być uwierzytelnione, a stan polityki i minimalnej generacji chroniony przed cofnięciem.

**Pytanie:** jak zachować ochronę danych przez kolejne generacje technologii, w tym po ujawnieniu słabości wcześniejszego rdzenia?

### IV. Computational Power — moc obliczeniowa

Moc obliczeniowa wpływa zarówno na zdolność ataku, jak i na możliwości badawcze obrońcy.

Zakres:
- AI research agents;
- automatyczna kryptanaliza;
- generowanie i analiza nowych konstrukcji;
- adversarial testing;
- automatyzacja formalnej weryfikacji;
- skalowanie parametrów względem modelu przeciwnika;
- pomiar i jawne raportowanie budżetu atakującego.

Wzrost mocy obliczeniowej nie poprawia automatycznie bezpieczeństwa. Może zwiększyć zdolność znalezienia ataku, poprawić analizę albo umożliwić badanie większej liczby hipotez. Wynik wymaga niezależnej oceny.

**Pytanie:** czy możliwości obrony, weryfikacji i ewolucji mogą nadążać za możliwościami atakującego?

### V. Physical Access — dostęp fizyczny

Fizyczny dostęp określa część granicy zaufania wokół kluczy, sprzętu i operacji kryptograficznych.

Zakres:
- Cryptographic Gateway;
- HSM i TPM;
- hardware-backed key storage;
- secure boot i attestation;
- kontrola dostępu do operacji odszyfrowywania;
- odporność na manipulację sprzętem;
- ochrona przed wyciekiem kluczy i atakami side-channel.

Fizyczna ochrona nie eliminuje ataków sieciowych, software'owych, błędów konfiguracji ani side-channel. Nie może być traktowana jako jedyna granica bezpieczeństwa.

**Pytanie:** kto, w jakich warunkach i poprzez jaki interfejs może uzyskać dostęp do kluczy lub operacji odszyfrowywania?

## 4. Warstwa przekrojowa: Independent Assurance

Niezależna weryfikacja obejmuje wszystkie pięć wymiarów. Nie jest kolejnym źródłem bezpieczeństwa, lecz mechanizmem oceny twierdzeń i zmian.

Zasady:

- AI nie zatwierdza własnego kodu, dowodu ani projektu.
- Wyniki powinny być reprodukowalne i opatrzone artefaktami dowodowymi.
- Dowody formalne są sprawdzane przez niezależne, możliwie małe i zaufane mechanizmy weryfikujące.
- Poprawność proof checkera nie dowodzi poprawności specyfikacji.
- Testy i brak znalezionego ataku nie są dowodem bezpieczeństwa.
- Każde twierdzenie musi wskazywać model przeciwnika, założenia, zakres i ograniczenia.
- Należy rozdzielać statusy: hipoteza, reprodukcja, weryfikacja maszynowa i niezależna walidacja.

Kluczowa zasada: **Untrusted Prover, Trusted Checker** — model może generować dowody, ale nie musi być darzony zaufaniem, jeśli poprawność dowodu może sprawdzić niezależny mechanizm. Nadal trzeba jednak ufać specyfikacji, założeniom i samemu checkerowi.

## 5. Zasady architektoniczne

| Zasada | Znaczenie |
|---|---|
| Invariant Interface | Stabilny kontrakt operacyjny niezależny od konkretnego algorytmu |
| Evolutionary Core | Wymienny i rozszerzalny rdzeń kryptograficzny |
| Monotonic Security Policy | Brak automatycznej degradacji wymaganego poziomu bezpieczeństwa |
| Temporal Asymmetry | Nowa generacja może obsługiwać historię; stara nie musi rozumieć przyszłości |
| Ciphertext First | Dane domyślnie pozostają zaszyfrowane w storage i podczas transportu |
| Gateway-Mediated Access | Operacje kryptograficzne przechodzą przez kontrolowaną domenę |
| Physical Entropy | Entropia pochodzi z walidowanych źródeł, także fizycznych |
| Independent Assurance | Każda generacja wymaga niezależnej walidacji |
| Cryptographic Agility | Możliwość wymiany algorytmów, parametrów i providerów |
| Continuous Data Migration | Dane mogą być migrowane wraz z ewolucją rdzenia |

### Stabilny interfejs i ewoluujący rdzeń

Aplikacje korzystają z abstrakcji takich jak `encrypt`, `decrypt`, `sign`, `verify`, `deriveKey` i `migrate`. Nie powinny być ściśle związane z konkretną rodziną algorytmów.

Rdzeń może zmieniać algorytmy, parametry, kombinatory i mechanizmy ochrony, ale każda zmiana musi zachować semantykę interfejsu albo zostać wprowadzona jako kontrolowana, wersjonowana zmiana kontraktu.

### Cryptographic Gateway

Gateway centralizuje:
- kontrolę tożsamości i autoryzacji;
- wybór zatwierdzonego profilu kryptograficznego;
- zarządzanie kluczami i rotację;
- odszyfrowywanie i szyfrowanie;
- obsługę historycznych generacji;
- migrację i ponowne szyfrowanie danych;
- sprawdzanie wersji, polityk i dowodów aktualizacji.

Storage nie powinien otrzymywać kluczy ani niekontrolowanego dostępu do plaintextu. Gateway jest jednak krytyczną granicą zaufania i wymaga izolacji, redundancji, kontroli dostępu oraz odporności na kompromitację.

### Ewolucja danych

Przy zmianie całej rodziny algorytmów migracja może wymagać odszyfrowania i ponownego zaszyfrowania danych. W wybranych konstrukcjach możliwa jest transformacja ciphertext bez ujawnienia plaintextu, ale nie jest to uniwersalna właściwość wszystkich schematów.

Migracja musi uwzględniać:
- integralność danych przed i po migracji;
- backupy, repliki, eksporty i archiwa;
- historyczne kopie ciphertext pozyskane przez przeciwnika;
- okresy wycofywania starych rdzeni i kluczy;
- ryzyko downgrade i rollback.

## 6. Proponowana formalizacja hipotezy

Niech:

- `E_n` oznacza generację kryptograficzną;
- `C_n` oznacza zatwierdzony rdzeń w generacji `n`;
- `Q_n` oznacza budżet obliczeniowy przeciwnika;
- `A_n` oznacza zbiór dostępnych strategii ataku;
- `Adv_ECA(n)` oznacza przewagę przeciwnika w precyzyjnie zdefiniowanym eksperymencie bezpieczeństwa;
- `ε` oznacza dopuszczalny górny limit tej przewagi.

Robocza hipoteza:

\[
\forall n:\quad
\operatorname{Approved}(C_n, A_n, Q_n)
\land
\operatorname{SecureTransition}(E_{n-1},E_n)
\Rightarrow
\operatorname{Adv}_{ECA}(n)\leq\varepsilon.
\]

Interpretacja: każda zaakceptowana generacja może zachować zadany poziom bezpieczeństwa, jeżeli rdzeń został zweryfikowany wobec aktualnego modelu przeciwnika, a przejście między generacjami zachowuje wymagane własności.

**Ta formuła nie jest dowodem ani kompletnym twierdzeniem.** Predykaty `Approved`, `SecureTransition` i eksperyment `Adv` wymagają ścisłych definicji. Należy określić, czy bezpieczeństwo dotyczy poufności, integralności, autentyczności, odporności na kompromitację, czy ich jawnie zdefiniowanej kompozycji.

### Warunkowa zasada zachowania bezpieczeństwa

Można sformułować słabsze, warunkowe twierdzenie dla konkretnego modelu:

Jeżeli każda zatwierdzona generacja spełnia ograniczenie przewagi atakującego `ε_crypto`, a odchylenia wynikające z entropii, implementacji, migracji i weryfikacji są ograniczone odpowiednio przez `ε_entropy`, `ε_impl`, `ε_migration` i `ε_verification`, to — przy poprawnym zdefiniowaniu eksperymentów i przy spełnieniu założeń odpowiedniego argumentu hybrydowego — można uzyskać ograniczenie postaci:

\[
\operatorname{Adv}_{system}
\leq
\varepsilon_{crypto}
+\varepsilon_{entropy}
+\varepsilon_{impl}
+\varepsilon_{migration}
+\varepsilon_{verification}.
\]

Jest to ogólny schemat argumentu kompozycyjnego, a nie dowód bezpieczeństwa ECA. W konkretnym systemie trzeba sprawdzić zależności między eksperymentami, kompozycję protokołów, wielokrotne użycie kluczy, wycieki, zachowanie gatewaya i założenia o specyfikacji.

## 7. Ograniczenia i nierozwiązane problemy

| Problem | Znaczenie |
|---|---|
| Nieograniczony przeciwnik | Żaden skończony klucz nie zapewnia ogólnej odporności na nieograniczony brute force |
| Nieznane ataki strukturalne | Zwiększanie długości klucza nie naprawia każdej klasy podatności |
| Tempo ewolucji | AI nie ma gwarancji znalezienia lepszego rdzenia |
| Problem weryfikacji | Dowód poprawności matematycznej nie gwarantuje poprawności specyfikacji |
| Historyczne ciphertext | Późniejsza migracja nie zabezpiecza kopii skradzionych wcześniej |
| Gateway | Centralizacja tworzy krytyczną granicę zaufania i ryzyko pojedynczego punktu awarii |
| Physical access | Ochrona sprzętowa nie eliminuje ataków sieciowych, software'owych i side-channel |
| Kompatybilność | Obsługa starych formatów może pozostawiać ścieżki downgrade |
| Migracja | Nie każdą konstrukcję da się aktualizować bez odsłonięcia plaintextu |
| Dostępność | Polityka fail-closed może zatrzymać operacje, jeśli nie ma zatwierdzonego rdzenia |

ECA nie może zagwarantować, że bezpieczniejsza generacja zawsze będzie dostępna. Może natomiast wymagać, aby system nie uznawał niezweryfikowanej generacji za bezpieczną i nie obniżał automatycznie polityki tylko po to, aby kontynuować działanie.

## 8. Podstawa badawcza i istniejące rozwiązania

ECA łączy obszary, które są już badane lub wdrażane. Poniższe źródła uzasadniają poszczególne fundamenty, ale żadne z nich nie dowodzi całej architektury ECA.

### Cryptographic agility

- [NIST CSWP 39-upd1 — Considerations for Achieving Crypto Agility: Strategies and Practices (2026)](https://doi.org/10.6028/NIST.CSWP.39-upd1) — wymiana i adaptacja algorytmów w protokołach, aplikacjach, software, hardware, firmware i infrastrukturze przy zachowaniu bezpieczeństwa i ciągłości działania.
- [IETF RFC 7696 — Guidelines for Cryptographic Algorithm Agility](https://www.rfc-editor.org/rfc/rfc7696) — wytyczne dotyczące projektowania protokołów umożliwiających zmianę algorytmów.
- [MAgiCS 2026 — Migration and Agility in Cryptographic Systems](https://doi.org/10.1007/978-3-032-28946-9) — zbiór prac o migracji i elastyczności kryptograficznej, w tym rozdział *Cryptographic Agility for Applications: An Assessment Framework and Principled API Design*.

### Entropy and physical randomness

- [NIST SP 800-90B — Recommendation for the Entropy Sources Used for Random Bit Generation](https://csrc.nist.gov/pubs/sp/800/90/b/final) — wymagania dotyczące źródeł entropii i ich walidacji.
- [NIST SP 800-90C — Recommendation for Random Bit Generator (RBG) Constructions](https://csrc.nist.gov/pubs/sp/800/90/c/final) — konstrukcje generatorów łączących źródła entropii i DRBG.
- [NIST SP 800-90A — Recommendation for Random Number Generation Using Deterministic Random Bit Generators](https://csrc.nist.gov/pubs/sp/800/90/a/r1/final) — deterministyczne generatory bitów pseudolosowych.

### Cryptographic gateway and key lifecycle

- [HashiCorp Vault — Transit Secrets Engine](https://developer.hashicorp.com/vault/docs/secrets/transit) — przykład cryptography-as-a-service, wersjonowania kluczy, rotacji i rewrap ciphertext.
- [Google Tink](https://developers.google.com/tink) — biblioteka kryptograficzna z abstrakcjami i keysets wspierającymi kontrolowaną rotację i obsługę starszych kluczy.

### AI-assisted migration and research

- [Can AI Migrate Us to the Post-Quantum Era? — arXiv:2612.11211](https://arxiv.org/abs/2612.11211v1) — przegląd roli AI w odkrywaniu zasobów kryptograficznych, migracji postkwantowej i zapewnianiu bezpieczeństwa. Publikacja dotyczy migracji, a nie autonomicznego projektowania nowych szyfrów.
- [MAgiCS 2026 Proceedings](https://doi.org/10.1007/978-3-032-28946-9) — kontekst aktualnych prac nad migracją, architekturą i crypto agility.

### Uwagi bibliograficzne

Lista jest punktem wyjścia, a nie kompletnym systematic literature review. Przed publikacją naukową należy sprawdzić wersje, daty, autorów, status recenzji i dokładny zakres każdego źródła, a także rozszerzyć przegląd o updatable encryption, proxy re-encryption, robust combiners, secure enclaves, HSM, formal verification i AI-assisted cryptanalysis.

## 9. Program badawczy

| Etap | Problem | Oczekiwany rezultat |
|---|---|---|
| R1 | Formal Architecture | Definicje, komponenty, kontrakt i granice zaufania ECA |
| R2 | Temporal Security | Modele generacji, starzenia i migracji danych |
| R3 | Composable Cryptography | Warunki bezpiecznego łączenia i rozszerzania rdzeni |
| R4 | Physical Entropy & Trust | Model źródeł entropii i sprzętowej granicy zaufania |
| R5 | Autonomous Research | Role AI Designer, Attacker i niezależnego weryfikatora |
| R6 | Security Preservation | Dowód, ograniczenie lub kontrprzykład dla monotoniczności bezpieczeństwa |
| R7 | Prototype & Evaluation | Prototyp gatewaya, format danych, migracja i testy przeciwników |

Zalecana kolejność: najpierw R1–R3. Dopiero po formalnym określeniu własności systemu warto implementować autonomiczny silnik badawczy.

## 10. Kluczowe pytania badawcze

1. Czy można zdefiniować stabilny kontrakt kryptograficzny niezależny od rodziny algorytmów?
2. Jakie warunki wystarczają, aby bezpiecznie rozszerzyć lub zastąpić rdzeń bez degradacji właściwości całego systemu?
3. Kiedy można aktualizować ciphertext bez ujawnienia plaintextu, także przy migracji między różnymi rodzinami algorytmów?
4. Jak formalnie opisać temporalną kompatybilność i zapobiegać downgrade oraz rollback?
5. Czy AI może samodzielnie generować konstrukcje i dowody, które pozostają niezależnie weryfikowalne?
6. Jak uwzględnić wzrost mocy przeciwnika, w tym nowe algorytmy ataku, a nie tylko większy budżet brute force?
7. Jak chronić dane historyczne przed scenariuszem *Harvest Now, Decrypt Later*?
8. Jak ograniczyć zaufanie do gatewaya i zapewnić odporność na jego kompromitację?
9. Jak rozdzielić gwarancje matematyczne, entropię fizyczną, ochronę sprzętową i bezpieczeństwo implementacji?
10. Czy istnieje sensowna definicja monotonicznej ewolucji bezpieczeństwa dla całej infrastruktury, a nie tylko pojedynczego algorytmu?

## 11. Konkluzja

ECA nie zakłada, że jeden szyfr będzie zawsze bezpieczny. Zakłada, że kryptografia powinna być projektowana jako infrastruktura zdolna do kontrolowanej ewolucji.

Jej pięć wymiarów to:

1. **Mathematics** — formalne podstawy bezpieczeństwa.
2. **Physics** — fizyczne źródła nieprzewidywalności.
3. **Time** — ewolucja generacji i danych.
4. **Computational Power** — zdolność ataku, analizy i adaptacji.
5. **Physical Access** — ochrona sprzętu, kluczy i granicy zaufania.

Wszystkie obejmuje **Independent Assurance**.

Główne pytanie badawcze brzmi:

> Czy można zbudować system kryptograficzny, który ewoluuje wraz z możliwościami atakujących, zachowuje ciągłość ochrony danych i nie wymaga zaufania do AI jako ostatecznego arbitra bezpieczeństwa?

Na obecnym etapie odpowiedź pozostaje hipotezą. Istniejące standardy i badania potwierdzają wykonalność wielu składników, ale nie dowodzą, że ich integracja zapewni wszystkie postulowane własności.

**Proponowany status projektu: Research Hypothesis — ECA Principles and System Model 0.1.**
