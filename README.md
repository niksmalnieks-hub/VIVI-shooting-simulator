# VIVI-shooting-simulator
## Niks Mālnieks 11.6.
Spēle tika iedvesmota no Space Invaders: https://www.taito.co.jp/en/mob/0000030019
Spēlētājs ir vivi vilciens, kurš apšauda svešus vilcienus, šaujot nevis ar ieroci bet ar vivi sēdekļiem un sitot uz to svešo vilcienu 3-5 reizes, svešais vilciens uzprāgsts, taču ja svešais vilciens iznīcina spēlētāju, tad viņš uzsprāgts un ir game over.
Sitot ar sēdekli, iznāk audio no vivi kā "Nākamā pietura", "Uzmanību Durvis aizveras", "Cienijamie pasažieri" un "Paldies, ka izvēlaties vivi priecāsimies redzēt jūs atkal".
Galvenais uzdevums spēlētājam ir iznīcināt enemies un tikt pie bosa un spēlētājs level up un var iegūt jaunus rīkus, kā piemēram, vilciena durvis.
No Orģinālās spēles idejas tiks atstāts enemies un boss fight un no savas puses es pievienošu jaunu gear lai būtu interesantāk spēlēt.

## Mērķis
Spēlētājs mēģina aizsargāt sevi no vilcieniem, jo vilcieni ir ļoti ļoti bīstami un tas arī sasaita no ikdienas dzīves. Progresu var noteikt iegūstot level up un jaunus gear. piemēram, Vilciena durvis lvl 5, Vagons lvl 10, Tablo lvl 15 utt.
Spēlētājs MAX lvl ir 100 un sasniedzot to, Spēle ir pabeigta un nosauc spēlētāju par Ultimate VIVI aizsargs, spēlētājam ir divi options sākt spēli no jauna vai spēlēt endless mode ar visiem gear.
Zaudējot enemie uzspridzina spēlētāju un ir GAME OVER un restartējas rounds.\
| Soļi| Cikli|
|---|---|
|1 | Ir tutorial kā spēlēt un kādas ir kontroles|
|2 | Sākas spēlē un uzbrūk enemies |
|3| Sākas boss fights pēc enemies uzbrukšanas|
|4| Jauns Gears|
|5| Turpināt spēlēt (bez tutorial) vai back to menu|
## Vadība
W - Uz augšu
S- Uz leju
Spacebar/Enter- šaut
LMB- Reaģēt uz pogām.
## Spēles objekti un mehānikas
|Obejkts|Uzdevums|
|---|---|
|VIVI vilciens|Spēlētājs, kurš uzbrūk un iznīcina enemies |
|Enemies(Svešie vilcieni)| Vilcieni, kuri uzbrūk spēlētājam|
|Gear|Ierocis ar kuru spēlētājs izmantos, lai iznīcinātu enemies|
|Boss|Tas pats, kā enemie taču ar vairāk health size ir lielāks.|

Galvenās mehānikas ir:
-Uzbrukšanas ar gear
-Pārvietošana
-Izvēlēšana menu

## Spēles ekrāna makets
![Vivifight](./Vivifight.png)

## Īss tehniskais plāns C++
Spēle tiks izstrādāta C++
Mainīgie būs:
- lvl up
- Damage
- Pārvietošana
  
## Minimālā spēlējamā versija un darba plāns
Funkcijas pirmajā spēlējamā versijā būs- Menu kur spēlētājs var izvēlēties New Game vai Continue, pārvietošana, uzbrukšana un GEAR select.
|Posmi|Rezultāts|
|---|---|
|1.|Tutorial/Atkātojums par kontrolēm|
|2.|Uzbrūk enemies metot gear|
|3.|Uzbrūk boss, kurš lēni kustāts un iegūst jaunu gear|

Papildu idejas, ko pievienošu vēlāk ir endless mode un veikalu kur var iegūt vēl vairāk gear.

## Pārbaudes plāns 
|Tests|Rezultāts|
|---|---|
|sākuma stāvoklis| ...|
|spēlētāja darbība|...|
|Beigu Stāvoklis|...|

Velāk pēc visas spēļu izveides, testēšu visu.
## Avoti
- Iedvesma spēle: https://www.taito.co.jp/en/mob/0000030019
- VIVI :https://vivi.lv/lv/
- Enemies/BOSS: https://ltglink.lt/en
- Enemies/BOSS #2: https://elron.ee/
- Enemies/BOSS #3: https://www.amtrak.com/home
- GEAR:https://tv3cdn.lv/2015/07/beidzot-tuvako-divu-nedelu-laika-pasazieru-vilciens-izsludinas-jauno-vilcienu-iepirkumu-55af79e7065c7.jpg
- GEAR #2:https://www.cfla.gov.lv/files/cfla-s3/s3fs-public/styles/100_style/public/gallery_images/f64_pasazieru_vilciens_20220907_010.jpg?itok=iEC7kOkW
- GEAR #3:https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRQwIvzZYDYH1n1LHsiLxcRkD55oanLl7MJcV1AZMMdtYB1z6xl91bTaSc&s=10
