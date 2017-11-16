# Nagłówek klasy Package
    W sumie ma 64 bajty, 24B na naglowek, a 40B na informację użytkową.
## Nagłówek:
### port
2B, indeksy od 0 do 1
Jest portem źródłowym, gdy wysyłamy do chmury, a docelowy, gdy pakiet leci od chmury do routera
### IP celu
4B. Indeksy od 2 do 5
### IP zrodla
4B, indeksy od 6 do 9
### EON
6B, indeksy od 10 do 15
### zarezerwowane
8B, indeksy od 16 do 23 - zarezerwowane na ewentualne przyszłe rzeczy. Np. nr pakietu, gdy dzielimy pakiet.

## Informacja uzyteczna (domyslnie):
Tekst+timestamp. Tutaj również ląduje wiadomość od i do NMSa.