**4.1 Emițător:**
Clasa emițătorului trebuie să rețină variabile precum dimensiunea ferestrei, numărul ultimei secvențe ce a fost trimisă, numărul ultimei confirmări și numărul secvenței ce urmează a fi trimisă. Când ajunge o confirmare, emițătorul mută fereastra spre dreapta transmițând un nou pachet și asociază un nou timer pentru acel pachet.

**4.2 Receptor:**
Clasa receptorului trebuie să rețină variabile precum dimensiunea ferestrei care este egală cu 1, numărul de secvență al celui mai mare cadru acceptabil și numărul de secvență al ultimului pachet primit.

**4.3 Timer:**
Această clasă este folosită și de emițător și de receptor pentru a ține evidența timpului de expirare a ferestrei și timpul maxim dintre primirea a două pachete consecutive.

**4.4 Handler de pachete:**
În această clasă vom găsi structura pachetelor, conversia pachetelor din date în bytes (și invers) și verificările aferente pachetului (verificăm daca este complet).

**4.5 UDP:**
Clasa UDP va retrage trimiterea și primirea pachetelor în funcție de verificarea pe care handler-ul de pachete o va returna.