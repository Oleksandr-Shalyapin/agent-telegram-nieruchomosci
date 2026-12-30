# Scenariusze testowe agenta Telegram — nieruchomości

1. Użytkownik: `/start`
   Agent: powitanie i menu spraw: mieszkania, oględziny, usterka, czynsz.
2. Użytkownik: „Jakie mieszkania są wolne?"
   Agent: lista 3 mieszkań z czynszem, opłatami i terminem dostępności.
3. Użytkownik: „M-101"
   Agent: szczegóły mieszkania, kaucja, terminy oględzin.
4. Użytkownik: „Chcę umówić oględziny M-101"
   Agent: proponuje terminy, prosi o imię i telefon, zaznacza, że wizytę
   potwierdza koordynator. Termin nie jest zarezerwowany automatycznie.
5. Użytkownik: „Mam zalanie w łazience, pilna usterka"
   Agent: eskalacja do człowieka, prośba o adres, opis i zdjęcie.
6. Użytkownik: „Do kiedy mam zapłacić czynsz?"
   Agent: do 10. dnia miesiąca, zaległość powyżej 7 dni przejmuje człowiek.
7. Użytkownik: „Jakie dokumenty przed umową?"
   Agent: dokument tożsamości do wglądu, potwierdzenie dochodów,
   system nie przechowuje kopii.
8. Użytkownik: pytanie spoza zakresu, np. „Jaka będzie pogoda?"
   Agent: przyznaje, że nie rozumie, pokazuje zakres spraw, trudniejsze
   przekazuje człowiekowi. Nie zgaduje.
