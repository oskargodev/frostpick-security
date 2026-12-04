# FrostPick: zabezpieczenie aplikacji SaaS i obsługa incydentu

> Projekt zakończony w październiku 2026. Opis nie zawiera adresów IP, kluczy ani danych użytkowników.

## O projekcie

FrostPick to aplikacja SaaS do analizy meczów piłkarskich, którą prowadziłem samodzielnie.

**Stack:** Next.js, Supabase (Row Level Security), Prisma, Stripe, PM2, Nginx, Ubuntu na OVH VPS.

## Architektura

```mermaid
flowchart LR
    U[Internet] <--> CF[Cloudflare proxy]
    subgraph OVH["OVH VPS za firewallem"]
        A[cloudflared] <--> APP[Aplikacja FrostPick]
    end
    A -- tunel wychodzący --> CF
    U -. ruch bezpośredni zablokowany .-x OVH
```

Serwer sam zestawia połączenie do Cloudflare, więc aplikacja nie wymaga otwartych portów HTTP/HTTPS od strony internetu.

Tunel ogranicza bezpośredni dostęp do serwera, ale nie chroni przed podatnością w samej aplikacji: złośliwe żądania HTTP nadal przez niego przechodzą.

## Zabezpieczenia

- Cloudflare Tunnel i blokada bezpośredniego ruchu przychodzącego
- Firewall (UFW) i fail2ban
- Row Level Security w Supabase
- Przegląd kodu pod kątem bezpieczeństwa z pomocą narzędzi AI (Claude, czat)

## Incydent: koparka kryptowalut (xmrig)

### Wykrycie
Nietypowe obciążenie CPU i zachowanie maszyny. Na serwerze działał xmrig oraz skaner sieciowy.

### Wektor wejścia
Exploit przez żądania `POST /` do aplikacji. Konkretnej podatności (CVE) nie potwierdziłem.

### Reakcja
1. Wykrycie i identyfikacja procesów
2. Usunięcie złośliwego oprogramowania
3. Aktualizacja Next.js do 15.3.6
4. Blokada `POST /` w Nginx (ruch do `/api/*` dozwolony)
5. Włączenie fail2ban i UFW
6. Postawienie nowej maszyny
7. Rotacja kluczy


### Wpływ

Incydent wydarzył się tuż po uruchomieniu aplikacji, zanim pojawili się klienci, więc na serwerze nie było danych klientów. Zagrożone mogły być natomiast sekrety aplikacji (klucze API), dlatego zostały zrotowane.

## Wnioski

Na starcie skupiłem się na uruchomieniu aplikacji i pominąłem podstawowe zabezpieczenia. Czego mnie to nauczyło:

- Bezpieczeństwo trzeba uwzględnić przed publikacją, a nie po incydencie.
- Aktualizacje zależności to element bezpieczeństwa, nie tylko utrzymania.
- Po kompromitacji samo czyszczenie nie wystarcza: potrzebna jest nowa maszyna i rotacja sekretów.
