# Agenda:

Stretnúť sa s klientom a dohodnúť sa na presných detailoch aplikácie, rovnako po funkčnej ako aj po UI stránke

# Výsledok stretnutia:

* Znečisťujúce látky PM10 - hodinové hodnoty (najmenšia jednotka je vždy hodina)
			- 12 hodinový kĺzavý priemer
			- 24 hodinový kĺzavý priemer
		   SO2	- hodinové hodnoty
		   Ozón - hodinové hodnoty
		   NO2 - hodinové hodnoty
PM2,5
PM10 bude prvá hodnota v poradí
* uloha1: na grafe sa budú dať zapínať a vypínať látky ktoré budú zobrazené, može si aj navoliť kombinácie
* uloha2 : PM10,SO2,Ozon, NO2 natvrdo a ďalšie volitelné, alebo pevné vypnúť

* uloha1: Na mape sa vyberá zo znečisťujúcich látok, ktorá sa má zobraziť
* uloha2: Na mapke sa zobrazí najvačšia hodnota zo všetkých znečisťujúcich látok a pri kliknutí sa zobrazí látka ktorá to je
alebo po prejdení ponad hodnotu sa zobrazí ktorej znečisťujúcej látke patrí tá hodnota


Obrázok bude vytvorený napr. index vetra(ventilačný index), je na 72 hodín, treba urobiť šípky kde sa bude hýbať po hodinách 
Pridanie informácie či za posledných 12 hodín bol výpadok alebo tam chýba nejaká hodnota. pre podobnú tabuľku ako je
na webe http://www.shmu.sk/sk/?page=1&id=oko_imis... skombinovanie informácii, či došlo k výpadku alebo či došlo k dosiahnutiu oranžovej, žltej alebo červenej hranice

Treba komplexnú informáciu o tom z každej stanice, pre každú znečisťujúcu látku či za posledných 12 hodín prišlo k nejakému výpadku dát, či tam
nechýba nejaká hodnota(je tam hviezdicka) resp. najhoršiu farbu ktorá bola dosiahnutá za posledných 12 hodín --- urobit do tabulky

Pouzivatel si bude moct preklikať medzi zobrazením grafu, tabuľky alebo mapy ? Ano

Voliteľný parameter iba ventilačný index a vietor.


Zobrazenie hodnot koncentracie ako na linku http://www.shmu.sk/sk/?page=1&id=oko_imis

Pridanie žltej červenej a oranžovej hranice do grafu. tabuľka s hranicami je na stránke http://www.shmu.sk/sk/?page=1&id=oko_imis
Zobrazenie na mape bude v obĺždnikoch, aby to bolo čitateľné. Obdĺžniky budú podfarbené podľa farieb z tabuľku.

Bude naša aplikácia bežať na rovnakom servery ako databáza ? Nie, databáza je na inom servery, ale databáza
je prísupná z toho servera na ktorom bude bežať aplikácia.

Aký operačný systém beží na servery ? Všetky servery sú Linuxové.

Vytiahneme si z databázy dáta a budeme pracovat offline a keď to bude hotové prenesieme to k nim a rozbeháme to na ich servery

Používateľ sa prihlási na server, ďalšie prihlasovanie nebude, čiže registráciu a prihlasovanie neriešime.

Aplikácia bude sputiteľná len ak bude používateľ pripojený cez VPN.

Treba urobiť tabuľku, kde používateľ bude môcť doplniť ďalšie hodnoty koncentrácie PM10 na ďalšie hodiny: +1,+2,+3,+4,+5
a dopočíta to 12 hodinový kĺzavý priemer, aký bude o jednu dve tri styri pat hodin, tabulka bude simulovat vývoj 12 hodinového
kĺzavého priemeru. Tabuľka bude pod grafom. Treba pridať nejaké defaultné hodnoty, ktoré si budú môcť zvoliť, tieto 
defaultné hodnoty sa budú môcť editovať.

Urobíme HTML stránku kde by bol urobený interface v Pythone. Prihlásenie a prácu s databázou sme si už odkúšali,
podľa nej si urobíme vlastnú databázu s ktorou budeme pracovať. Najlepšie bude keď to budeme robiť na minuloročných zimných dátach
lebo na letných dátach nebudeme mať žiadne prekročenie.
