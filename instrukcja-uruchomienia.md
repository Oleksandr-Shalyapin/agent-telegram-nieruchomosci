# Instrukcja uruchomienia agenta Telegram — nieruchomości

1. W Telegramie otwórz @BotFather, wyślij `/newbot`, nadaj nazwę
   wyświetlaną i nazwę użytkownika bota. BotFather wyśle token.
   Token to hasło do bota — nie wysyłaj go nikomu, wklejasz go
   tylko w swoim n8n.
2. W n8n zaimportuj `workflow-agent-telegram-nieruchomosci.json`
   (nowy workflow → trzy kropki → Import from File).
3. Kliknij węzeł Telegram Trigger, utwórz nowe poświadczenie
   (credential) Telegram API i wklej token z BotFather.
4. To samo poświadczenie wybierz w węźle „Telegram — odpowiedź".
5. Kliknij Execute workflow, potem napisz do swojego bota `/start`.
6. Przetestuj scenariusze z `scenariusze-testowe.md` po kolei.
7. Zrób zrzuty ekranu: workflow z zielonymi węzłami i rozmowa z botem.
   To dowód testu do portfolio i GitHuba.
