# Nagłówek klasy Package
    W sumie ma 64 bajty, 24B na nagłówek, a 40B na informację użytkową.
## Nagłówek:
### port
2B, indeksy od 0 do 1
Jest portem źródłowym, gdy wysyłamy do chmury, a docelowy, gdy pakiet leci od chmury do routera
### IP celu
4B. Indeksy od 2 do 5
### IP źródla
4B, indeksy od 6 do 9
### Numer pakietu
2B, indeksy od 10 do 11
### Numer częstotliwości
2B, indeksy od 12 do 13. 

Liczba typu short, ponieważ jest to numer wielokrotności 12.5GHz, która jest dodana do częstotliwości bazowej w III oknie transmisyjnym światłowodu (około 193 000 GHz). [Więcej informacji](https://github.com/PetrerW/TSST-Project/wiki/Link-flow#za%C5%82o%C5%BCenia-projektowe)
### pasmo
2B, indeksy od 14 do 15.

To liczba wielokrotności 12.5 GHz, która jest kwantem podziału tzw. __superkanału__ na mniejsze pasma w elastycznej sieci optycznej. [Więcej informacji](https://github.com/PetrerW/TSST-Project/wiki/Link-flow#za%C5%82o%C5%BCenia-projektowe)
### Długość informacji użytkowej
2B, indeksy od 16 do 17
### zarezerwowane
6B, indeksy od 18 do 23 - zarezerwowane na ewentualne przyszłe rzeczy. Np. nr pakietu, gdy dzielimy pakiet.

## Informacja uzyteczna (domyslnie):
Tekst+timestamp. Tutaj również ląduje wiadomość od i do NMSa.