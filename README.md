# repozitorij redizajna web stranice organizacije PLIVA 

ovdje se nalazi html, css i javascript kod izmjene ove stranice

Adresa web stranice je https://www.pliva.hr/

# 27.11. Do sada sam ostavio kod u Wordu zato jer sam krivo shvatio način predaje zadatka
Uglavnom promjene koje bih implementirao na ovu stranicu su
Responzivnost za karticu s novostima, 
Hijerarhijsko i estetsko poboljšanje stranice (povećavanje sitnog logotipa, dodavanje fontova i slično)
Pojednostavljivanje (maknuti ogromne količine teksta)

Prvi problem je taj što nedostaje glavni h1, Umetnuti prije prvog glavnog naslova "Info kutak", unutar glavnog sadržaja stranice.
Drugi problem je engleski naziv polja u tražilici (zbog mogućih korisnika s čitačima ekrana)
Treći Problem je u tome što društvene mreže nemaju nazive
Četvrti problem je preskakanje veličina naslova (nema "regular" svojstvo koliko vidim)
Peti problem je u css-u, treba nam focus-visible i prefers-reduced-motion kako se animacije nebi kretale u pozadini, osim ako hoveramo nad njima 

Koristio sam
HTML5, CSS i gledao sam izvorni kod stranice
za sada nisam koristio Javascript
