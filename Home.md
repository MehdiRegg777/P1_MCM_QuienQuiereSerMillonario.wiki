# Documentació del _wireframe_ i els diagrames de flux
Hem fet la maquetació en una pàgina anomenada [Figma](https://www.figma.com). Podeu veure la nostra maquetació [aquí](https://www.figma.com/file/DAdGMPvnU4jp1njC9RVMqo/Untitled?type=design&node-id=2%3A42&mode=design&t=9NQziBx9GftEf78S-1).

La paleta de 5 colors utilitzada ha estat la següent: un blau amb el codi hexadecimal #080357;
tres taronjes amb el codis hexadecimals, #FF9F1C, #FFC15E i #F5FF90; i finalment, un verd amb el codi hexadecimal #D6FFB7. Hem escollit aquestes car són els colors que donen personalitat al programa original i voliem que la nostra página sigués fidel a la realitat.

El nostre diagrama de fluxe és el següent:
![Projecte20232024 (1) drawio](https://github.com/MehdiRegg777/P1_MCM_QuienQuiereSerMillonario/assets/119882400/5f3e7c3f-f817-430e-89e6-6298af70b226)

# Algorisme de puntuació

L'algoritme de puntuació s'utilitza per calcular els punts obtinguts al joc en funció del temps transcorregut i el nombre de respostes correctes.

## Factors de puntuació

- Temps: S'atorguen punts en funció del temps emprat per completar el joc. A menys temps, més punts. El rang de temps considerat per guanyar punts va des d'1 segon fins a 1200 segons (20 minuts). Si el temps supera aquest rang, no s'atorguen punts basats en el temps.
- Punts màxims per temps: 1,200 punts.
- Punts mínims per temps (si se supera el rang): 0 punts.
Respostes Correctes: S'atorguen punts pel nombre de respostes correctes al joc. Cada resposta correcta suma una quantitat fixa de punts.
- Punts per resposta correcta: 1,300 punts.
- Punts màxims per respostes (18 respostes correctes): 23,400 punts.
- Càlcul de Punts Totals: Els punts totals es calculen sumant els punts basats en el temps i els punts basats en les respostes correctes. Tot i això, si no s'ha obtingut cap resposta correcta (0 respostes correctes), la puntuació total és 0, independentment del temps.

# Comodí del públic
## Animació i música
Quan l'usuari fa clic al botó del comodí del públic, s'obre una petita finestra a la mateixa pàgina, on comença a escoltar-se una cançó. Hem escollit la cançó de "_Victory_" de Thomas Bergersen com a música épica. Mentre va sonant, apareix una imatge de un públic la qual fa _zoom_ i torna a la seva posició original unes quantes vegades fins que pasen els cinc segons de duració de l'animació. Després d'aquesta espera, apareixen les estadístiques mentre encara va sonant la música. Si l'usuari tanca aquesta finestra la música deixa de sonar i el botó del comodí del public es queda bloquejat i no es pot utilitzar més.