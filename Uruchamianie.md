# Kolejność uruchamiania komponentów
![Topologia](https://github.com/PetrerW/TSST-Project/blob/master/Topologia.PNG)
Uruchamiamy programy ze ścieżki `<projekt>\bin\Debug`, gdzie `<projekt>` to nazwa projektu z Visual Studio, np. `ClientNode`.
## 1. CableCloud
Po prostu włączyć program `CableCloud.exe`.
## 2. Routery
Włączyć 7 programów z routerami (`NetworkNode.exe`) i wpisać na każdym liczbę, po kolei od 1 do 7. 
Poniżej adresy IP poszczególnych routerów:
1. Router 1 - IP 127.0.0.3
2. Router 2 - IP 127.0.0.5
3. Router 3 - IP 127.0.0.7
4. Router 4 - IP 127.0.0.31
5. Router 5 - IP 127.0.0.33
6. Router 6 - IP 127.0.0.35
7. Router 7 - IP 127.0.0.37
## 3. Podsieci
Włączyć 3 programy `SubNetwork.exe`. Wpisujemy w nich odpowiednio liczby 1, 2 i 5. 