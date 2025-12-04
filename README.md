Lihtne juhend stress-testimiseks Locust tööriistaga

See juhend näitab samm-sammult, kuidas kontrollida veebirakenduse jõudlust, lastes suurel hulgal kasutajatel rakendust samaaegselt koormata.

1. Paigaldamine

Kõigepealt tuleb paigaldada locust teek.
Veendu, et oled oma projekti kaustas ja virtuaalne keskkond on sisse lülitatud.

Käivita terminalis käsk:

pip install locust

2. Testi käivitamine

Käivita Flaski rakendus.
Terminalis:

python3 app.py


Rakendus käivitub pordil 5001 (nagu app.py failis määratud).

Käivita Locust eraldi terminalis.
Ava uus terminaliaknas sama projekti kaust ja käivita:

locust -f locustfile.py --host http://localhost:5001


-f locustfile.py – faili nimi, kus sinu Locust’i testistsenaarium asub.

--host http://localhost:5001 – testitava rakenduse aadress.

3. Testi seadistamine veebiliideses

Ava brauseris aadress:
http://localhost:8089

Avaneb Locust’i seadistusekraan. Täida väljad:

Number of users – kui palju virtuaalseid kasutajaid kokku simuleeritakse (nt 100).

Spawn rate – kui kiiresti uusi kasutajaid lisatakse (nt 10 kasutajat sekundis).

Kui väljad on täidetud, vajuta nuppu „Start swarming”, et koormustest alustada.

4. Tulemuste jälgimine

Pärast testi käivitamist näed, kuidas rakendus koormuse all käitub.

Statistics – näitab iga endpointi (nt /fast, /medium, /slow) kohta:

päringute arvu sekundis (RPS),

keskmist vastamisaega,

vigade arvu ja protsenti.

Charts – graafikud koormuse, vastamisaegade ja vigade muutumise kohta ajas.

Failures – detailne loend ebaõnnestunud päringutest ja vastavatest veateadetest.

Testi lõpetamiseks:

vajuta Locust’i veebiliideses „Stop”, või

katkesta Locust’i protsess terminalis klahvikombinatsiooniga Ctrl + C.
