Protocolul cu fereastră glisantă este folosit acolo unde este necesară livrarea fiabilă în ordine a pachetelor, reprezentând astfel modelul TCP. Acest protocol face ca transmisia de flux să fie eficientă.

Scopul aplicației noastre este de a transfera în mod fiabil pachete prin comunicație UDP (User Datagram Protocol) folosind algoritmul Go Back N.

Pentru a realiza siguranța, emițătorul transmite un pachet și apoi așteaptă o confirmare înainte de a trimite altul. Datele călătoresc între mașini doar într-o singură direcție la un moment de timp chiar dacă rețeaua este capabilă să susțină o comunicație simultană în ambele direcții. Rețeaua poate fi complet nefolosită în timpul în care mașina așteaptă răspunsul.

Pentru început, emițătorul asignează câte un număr de secvență pentru fiecare pachet ce dorește a fi trimis. Acesta poate transmite pachetele din fereastră fără să recepționeze o confirmare (ACK, în engleză: acknowledgement), dar pornește câte un cronometru (Timer) care va semnaliza depășirea unui interval de timp prestabilit pentru fiecare dintre pachete. Receptorul trebuie să confirme fiecare pachet primit, indicând numărul de secvență al ultimului pachet recepționat corect, urmând ca emițătorul să deplaseze fereastra (să o gliseze) la fiecare mesaj de confirmare.

Un protocol cu fereastră glisantă întotdeauna știe care pachete au fost confirmate și păstrează un timer separat pentru fiecare pachet neconfirmat. Daca un pachet este pierdut, timerul expiră și emițătorul retransmite acel pachet.

![](https://raw.githubusercontent.com/cosmin-pandeleanu/photos/main/ImgGit1.png)