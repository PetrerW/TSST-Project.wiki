# Jak obliczyć prędkość transmisji danych w łączu?
***
**Wydajność widmowa** to stosunek przepływności bitowej do zajętego pasma: `Gamma = Rb/B` i wyrażana jest w bit/s/Hz. [W tym artykule](https://pl.wikipedia.org/wiki/Wydajno%C5%9B%C4%87_widmowa#Wydajno.C5.9B.C4.87_widmowa_.C5.82.C4.85cza) z wikipedii napisane jest, że wydajność widmowa modulacji nie może przekroczyć `log2(M) = N`, gdzie M to **wartościowość modulacji** (ile symboli koduje, np. QAM ma cztery, a AM ma dwa), a N to **wydajność modulacji**. Zatem dane łącze będzie miało **stałą wydajność widmową `Gamma`**, a nie przepływność bitową `Rb`.
***
### Przykład
Dane:
* Dostępne pasmo `B=4kHz`
* Modulacja QAM

Jaka jest maksymalna przepływność bitowa w tym łączu z tą modulacją? (`Rb = ?`)

Modulacja QAM ma `M = 4`, czyli `N = log2(M) = 2`. `Gamma =< N`, a my przyjmujemy najlepszą możliwość, gdy `Gamma = N`.

`N = Gamma = Rb/B`, stąd `Rb = N*B`.

`Rb = 2*4kHz = 8kb/s`.

Zatem na naszym łączu przy modulacji QAM i takim paśmie mamy prędkość bitową **8kb/s**.