
Cyfrowy system transmisyjny
- źródło binarne ->  kompresja -> Szyfrator -> koder ->  modulator -> kanał telekomunikacyjny
- wyjście binarne <- dekompresja <- Deszyfrator <- dekoder <- demodulator <- kanał telekomunikacyjny

**kompresja stratna** - pozbywanie się części informacji ,która jest nieistotna (przy dekompresji nie można odtworzyć)
**kompresja bezstratna** - pozbyciu redundancja źródła informacji. Definijumeny np start-koniec taki poszczególny pixel zamiast pixel po pixelu (przy dekompresji można odtworzyć)

koder/dekoder - chroni przed przypadkowymi zakłóceniami. Pilnuje aby informacja nie uległa zakłamaniu.

Modulator/Demodulator - 


### Arytmetyka modularna

**Konguencja** - dwie liczby całkowite a i b dają taką samą resztę z dzielenia przez daną liczbę naturalną m (zwaną modułem )

![[Zrzut ekranu 2026-10-15 o 13.30.16.png]]

**Grupa Q**:
- suma dwóch elementów jest elementem grupy:
  a + b |= Q
- wynik sumowania nie zależy do kolejności składników sumy (łączności):
  a + (b + c) = (a + b) + c
- istnieje element neutralny r (prawo identyczności):
  a + e = e + a = a      e |= Q
- istnieją elementy odwrotne ( prawo odwrotności):

**Pierścień R** :


**Ciało:**



##### Test Millera-Rabina


### RSA

### Wprowadzenie do kryptografii

##### Nowoczesne algorytmy kryptograficzne
- DES (ang. Data Encryption Standard)
- AES (ang. Advanced Encryption Standard)

##### Metody łamania szyfrów
1. Atak bez tekstu jawnego
2. Atak ze znanym tekstem jawnym
3. Atak z wybranym tekstem jawnym
4. Atak z adaptacyjnie wybranym tekstem jawnym
5. Atak z wybranym szyfrogramem

##### enropia


##### Kodowanie Huffmana

##### algorytm ElGamala



##### Dla każdego języka można określić parametry:
- wskaźnik bezwzględny języka R 
 - wskaźnik względy języka r 
 - redundancja języka D=R-r

### Definicje
**Kanał telekomunikacyjny** - pojęcie określające ścieżkę komunikacji
**entropia** - miara ilości informacji w wiadomości, mierzy  nieokreśloność lub nieprzewidywalność informacji (Zerowa entropia oznacza, że wiadomość nie niesie żadnej informacji.)