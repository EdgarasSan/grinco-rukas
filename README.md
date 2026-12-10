# Grinčo trukdis Nr. 9: Žalias rūkas 🌫️🎄

Grinčas paleido žalią rūką. Nuvesk elfą nuo **pradžios** iki **eglutės**. Jei elfas patenka į rūką, jis **teleportuojamas atgal į žaidimo pradžią**.

## Kaip paleisti

Atsisiųsk ir atidaryk `index.html` naršyklėje. Nieko diegti nereikia.

GitHub Pages: **Settings → Pages → Branch: `main` / root**. Žaidimas bus pasiekiamas adresu `https://<vartotojas>.github.io/<repo>/`.

## Valdymas

| Veiksmas | Klavišai |
|---|---|
| Judėti | Rodyklės arba WASD |
| Pradėti / tęsti | Tarpas arba spustelėjimas |
| Telefone | Ekrano rodyklių mygtukai |

## Lygiai

| Nr. | Pavadinimas | Kas vyksta |
|---|---|---|
| 1 | Lengvas rūkas | 3 rūko debesys lėtai slenka per lauką |
| 2 | Pulsuojantis rūkas | 4 debesys, kurie išsipučia ir susitraukia |
| 3 | Grinčo kaminai | Kaminai pučia rūką skersai kelio, o žalia lemputė įspėja prieš pūtimą |

## Mechanika

- Rūkas sudarytas iš kelių apskritų „kamuolių“. Jei elfas yra arčiau nei ~78 % kamuolio spindulio, jis yra rūke.
- Patekęs į rūką, elfas akimirksniu grįžta į pradžią ir 1 sekundę būna nepažeidžiamas (mirksi), kad nepatektų į rūką iš karto vėl.
- Pradžios ir eglutės zonose rūko niekada nebūna.
- Rekordas saugomas kiekvienam lygiui atskirai (`localStorage`): pirmiausia mažiausiai teleportų, po to greičiausias laikas.

```js
if (!safe && invuln <= 0 && inFog()) teleport();
```

## Nustatymai

| Nustatymas | Ką keičia |
|---|---|
| Rūko greitis (0,5–2×) | Debesų judėjimo ir kaminų pūtimo greitį |
| Rūko tankis (0,5–2×) | Debesų skaičių (lygis prasideda iš naujo) |
| Rodyti rūko ribas | Raudonai parodo tikrąsias rūko ribas |

## Lygių keitimas

Masyve `LEVELS`:

```js
{ name: 'Grinčo kaminai', clouds: 3, speed: 60, pulse: 0.25, vents: 3, ventEvery: 2.4 }
```

- `clouds`: kiek klajojančių debesų
- `speed`: debesų greitis (px/s)
- `pulse`: kiek debesys pulsuoja (0 reiškia, kad nepulsuoja)
- `vents`: Grinčo kaminų skaičius
- `ventEvery`: kas kiek sekundžių kaminas išpučia rūką
