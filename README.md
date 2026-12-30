# Agent Telegram — nieruchomości / zarządzanie najmem (prototyp portfolio)

Prototyp procesu i logiki zaprojektowany i testowany przez Oleksandra
Shalyapina z pomocą sztucznej inteligencji. Dane mieszkań są fikcyjne.

## Co robi
Agent w Telegramie obsługuje zapytania kandydatów i najemców firmy
zarządzania najmem:
- lista dostępnych mieszkań i szczegóły oferty (czynsz, opłaty, kaucja),
- oględziny: agent proponuje terminy, wizytę potwierdza koordynator
  (human-in-the-loop, termin nie rezerwuje się sam),
- zgłoszenia usterek: pilne awarie eskalowane natychmiast do człowieka,
- zasady czynszu i dokumentów przed umową,
- niezrozumiałe pytania przekazywane człowiekowi, agent nie zgaduje.

Kwalifikacja tylko kryteriami obiektywnymi: termin wprowadzenia,
liczba osób, budżet. Bez pytań o pochodzenie, wyznanie czy stan cywilny.

## Jak działa
1. Telegram Trigger odbiera wiadomość użytkownika.
2. Węzeł logiki rozpoznaje intencję i odpowiada na podstawie bazy
   mieszkań i zasad firmy.
3. Odpowiedź wraca do użytkownika w Telegramie.

W wersji produkcyjnej intencje rozpoznaje model językowy przez API,
a baza mieszkań pochodzi z systemu firmy. Zasady bezpieczeństwa
i human-in-the-loop zostają te same.

## Dowód testu
Bot „Agent Najmu Demo" uruchomiony i przetestowany na własnym koncie n8n:

![Workflow n8n po teście](zrzut-test-n8n.png)

Lista mieszkań, szczegóły oferty, oględziny do potwierdzenia
i eskalacja usterki:

![Lista mieszkań](zrzut-lista-mieszkan.png)

![Szczegóły mieszkania M-101](zrzut-szczegoly-m101.png)

![Oględziny do potwierdzenia](zrzut-ogledziny.png)

![Eskalacja usterki](zrzut-usterka.png)

## Test
Scenariusze rozmów w `scenariusze-testowe.md`: powitanie, lista mieszkań,
szczegóły, oględziny, usterka pilna, czynsz, dokumenty, pytanie
niezrozumiałe.

## Pliki
- `workflow-agent-telegram-nieruchomosci.json` — workflow n8n do importu
- `baza-wiedzy-mieszkania.json` — fikcyjna baza 3 mieszkań i zasad
- `scenariusze-testowe.md` — scenariusze rozmów z oczekiwanymi odpowiedziami
- `instrukcja-uruchomienia.md` — uruchomienie bota krok po kroku

## Umiejętności pokazane w projekcie
Telegram Bot API, n8n, projektowanie scenariuszy agenta, kwalifikacja
leadów, human-in-the-loop, eskalacja usterek, testowanie rozmów.
Kursy: Genius.Space „Tworzenie AI agentów" (moduł 2: agenci Telegram)
i „AI Money Maker 2.0".
