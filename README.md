Lihtne juhend Locust'iga stressitestimiseks

See juhend näitab, kuidas kontrollida veebirakenduse jõudlust, kui seda kasutab korraga palju kasutajaid.

1. Locust'i paigaldamine

Kõigepealt tuleb paigaldada locust teek. Veendu, et oled projekti kaustas ja virtuaalkeskkond on aktiveeritud.

Terminalis käivita:

pip install locust

2. Rakenduse ja Locust'i käivitamine

Käivita oma Flaski rakendus.

python3 app.py


Rakendus töötab pordil 5001 (nagu app.py failis kirjas).

Käivita Locust eraldi terminaliaknas.

Ava uus terminal samas kaustas ja käivita:

locust -f locustfile.py --host http://localhost:5001


-f locustfile.py – millist testiskripti kasutatakse.

--host http://localhost:5001 – millist rakendust koormatakse.

3. Testi seadistamine veebiliideses

Ava brauseris aadress:
http://localhost:8089

Avaneb Locust'i seadistusvaade, kuhu sisestad:

Number of users – kui palju virtuaalseid kasutajaid kokku (nt 100).

Spawn rate – mitu kasutajat sekundis lisandub (nt 10).

Alustamiseks vajuta "Start swarming".

4. Tulemuste jälgimine ja testi lõpetamine

Locust hakkab rakendust koormama ja näed, kuidas see koormusele reageerib.

Statistics – iga endpointi (/fast, /medium, /slow) kohta RPS, keskmine vastamisaeg, vigade arv jne.

Charts – samad andmed graafikuna.

Failures – nimekiri ebaõnnestunud päringutest.

Testi lõpetamiseks vajuta veebiliideses "Stop" või katkesta Locust terminalis klahvikombinatsiooniga Ctrl + C.

