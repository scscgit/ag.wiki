Pre pracu na projekte budes pouzivat nasledujuce sluzby, v ktorych bude kazdy registrovany. Kazdy nazov je link na nasu stranku.
Prva registracia bude do systemu Trello, pri ktorom si vytvoris prvu "karticku" a nasledne dostanes pristup do ostatnych systemov.

# [Trello](https://trello.com/b/AK6R4j4Y/hackag)  
**Popis:** Sluzba pre pracu cez Scrum - iterativnu metodologia Agilneho vyvoja softveru.  
**Ulohy:**  
1. Pre registraciu napis Ruzovi a dostanes registracny link.  
2. Vstupis do nastenky HackAG a pripojis sa do nej ako clen (vpravo Zobrazit nabidku -> Pripojit se k nastence)  
3. Vytvoris pod stlpcom "otevrene ukoly" novu kartu s nazvom Nove ucty.  
4. Do jej popisu napises relevantne informacie podla nasledujucich uloh a tam dostanes aj odpovede.  

***

# [Coggle.it - Mind Map](https://coggle.it/diagram/WDcE2Twwb1cGkCIv)
**Popis:** Mapa na hladanie najlepsej temy, mozno tento system pocas hackathonu pouzijeme aj na nieco dalsie  
**Ulohy:**  
1. Pre pozvanku na moznost zmien v zdielanom dokumente napis svoj email (napriklad skolsky)  
2. Rozsiruj mapu, pridavaj kategorie, pridavaj temy (hrubym textom)  
3. Hlasuj v spolocnom chate o najlepsi - mozno bude Doodle

***

# [Slack](https://hackag.slack.com/)  
**Popis:** Chat medzi clenmi timu s integraciou sluzieb ako GitHub a Trello = po kazdej zmene notifikacia vo forme spravy.  
**Ulohy:**  
1. Pre registraciu nam napis svoj email (napriklad skolsky)  
2. Stiahni si [desktop klienta](https://slack.com/downloads) (je to ale nepovinne, staci aj cez web)  

***

# [Git](https://www.google.sk/?q=git+tutorial)  
**Popis:** System na spravu verzii zdrojoveho kodu a inych suborov suvisiacich s vyvojom.  
**Ulohy:**  
1. [Stiahut a nainstalovat](https://git-scm.com/downloads) - musi byt ovladatelny z konzoly, volitelne su lubovolne graficke rozhrania. V tejto distribucii je automaticky pribaleny Git GUI. Instalacia sa pyta na dost vela otazok, ale asi tam nie je nic dolezite, co by bolo potrebne zmenit.  
2. Kazdy by mal ovladat zaklady, teda ako vytvorit lokalny repozitar (git init), namapovat vzdialeny repozitar (git remote add), stiahnut vzdialeny repozitar (git pull) alternativa: (git fetch + git reset --hard), pridat subory medzi pripravene na commit (git add), spravit novy commit (git commit -m) a odoslat nove commity na server (git push).  
3. Tieto prikazy nie je nutne ovladat naspamat, kedze pomocou Git GUI staci klikat: najprv klikni pravym tlacidlom mysi do existujuceho Git repozitara vo Windows Prieskumnikovi a zvol Git GUI; vlavo hore su subory, ktore Git este nesleduje; vlavo dole subory, ktore su pripravene na commit.  
* Tlacidlo Rescan obnovi zoznam suborov (potrebny po kazdej zmene na disku).
* Tlacidlo Stage Changed vsetky nesledovane subory pripravi na commit.
* Tlacidlo Commit spravi novy commit so zvolenou spravou.
* Tlacidlo Push odosle vsetko na server (na vrchu je Remote/Add na pridanie serverov).

Menu Remote/Fetch from stiahne zmeny zo servera.  
Menu Repository/Visualize All Branch History otvori historiu commitov, medzi ktorymi funguje napriklad rightclick + Reset branch. Najvhodnejsi je Hard, ktory odstrani vsetky aktualne vykonane zmeny vo vsetkych suboroch a presunie branch na zvoleny commit. Ostatne sposoby resetu zmeny v suboroch na disku ponechaju, no branch sa aj tak presunie na novy commit.  

Poznamka: Pokial branch presunies v historii dozadu, k novsim commitom sa uz nedostanes. Zachranou by tu bolo hladanie stratenych commitov cez "git reflog".  

Pre viac informacii ohladom riesenia specifickejsich problemov bude sluzit stranka **[[Git advanced|Git advanced]]**

***

# [GitLab - Online repo pre Hackathon](http://hackathon.x-42.sk:8085/ag/ag)  
**Popis:** Online Git repozitar pre spolupracu na zdrojovom kode.  
**Ulohy:**  
1. Registracia  
2. Pridanie sa do nasej skupiny v ramci repozitara - napis svoje pouzivatelske meno **(nie iba email!)**  
3. Pridanie public ssh kluca (lokalne vygenerovanie cez ssh-keygen prikaz) do uctu: **[Stranka Keys (pozor, nie druha stranka Deploy keys!)](http://hackathon.x-42.sk:8085/profile/keys)**  
4. Lokalne stiahnutie repozitara podla uvodnej obrazovky, kde su na to prikazy  

***

# Wiki na GitHube - aktualne otvorena stranka  
**Popis:** Vzdy, ked bude niekto chciet s timom zdielat viac informacii (nieco, na co nestaci sprava v chate), alebo sa bude spolupracovat na nejakom texte / navode, moze sa vytvorit nova wiki stranka a odkaz na nu sa prida do stranky Home spolu s popisom - bude tam mapa celej wiki. Nie su ziadne striktne pravidla, proste kto chce moze spravit novu stranku.  
**Ulohy:**  
1. Po precitani nam daj feedback ohladom zrozumitelnosti a nedostatkoch obsahu, bol napisany asi za hodinu bez vacsej kontroly :)  
2. Priebezne opravuj chyby a dopisuj to, co by mohlo ostatnym chybat  
3. Ak nevies robit upravy, asi sa este nenachadzas v GitHub repozitari a teda (sprav si github ucet) nam napis meno uctu  

***

## TODO: Rozhodnut sa, v com sa bude programovat, testovat, deployovat a kde bude server.   
Potrebne navody: Instalacia prostredia, kompilacia, deploy (TravCI).  