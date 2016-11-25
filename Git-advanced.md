# Pokročilejšie informácie ohľadom Gitu.  

Pokiaľ dvaja spravia commit, ktorého rodič je rovnaký spoločný commit tak ten, kto bude chcieť pushovať ako druhý to nebude vedieť spraviť, keďže branch (vetva) vie pokračovať iba smerom dopredu. Rebase je zlá praktika, takže nám zostáva iba "git merge" na spojenie dvoch vetiev, konkrétne lokálnej a vzdialenej. Najprv je samozrejme potrebné tú vzdialenú stiahnuť cez "git fetch". TODO: syntax, pouzitie, prepinace...  

Keďže merge je relatívne zložitá záležitosť, ktorá často robí začiatočníkom problém v prípade konfliktov súborov, zostáva ešte alternatíva pomocou príkazu "git branch" vytvoriť novú vetvu a cez "git push" odoslať na server túto, ktorá nemá žiaden konflikt. Potom môže jej merge spraviť niekto iný. TODO: syntax, pouzitie, prepinace...  

# Git Merge

Tak uspesne som vyskusal tuto moznost:  
### Instalacia
*[meldmerge.org](http://meldmerge.org/)*, vpravo dole je odkaz na stiahnutie  
V konzole zadat `git config --global mergetool.meld.path "/c/Program Files (x86)/meld/meld.exe"` ([zdroj](http://stackoverflow.com/questions/12956509/how-to-set-meld-as-git-mergetool))  

### Vykonanie spojenia vetiev
(vojst do prvej vetvy, napr. `git checkout a`)  
vykonat spojenie s druhou, `git merge b` (nastal konflikt)  
spustit mergetool: `git mergetool`  
Cez GUI **meld** porozdelovat konflikty  
pre default správu bez dalsich argumentov `git commit` a zatvorit okno so spravou (pripadne ju prepisat)  
zmazat docasne subory meldu: `git add .` na najdenie vsetkych suborov a nasledne `git reset --hard`  

Velmi sa mi to riesenie nepaci, ale asi bude fungovat...