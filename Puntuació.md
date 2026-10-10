# Algorisme de puntuació

La puntuació es calcula al servidor (`play.php`) quan acaba la partida i es guarda a `$_SESSION['puntuacio']`.

## Factors
| Factor | Efecte |
|---|---|
| Frase a endevinar | Més lletres = més punts (10 punts per lletra) |
| Errors | Cada error resta 20 punts |
| Temps | Cada segon per sota del temps màxim suma 1 punt |

## Fórmula

    base         = lletres × 10
    penalització = errors × 20
    temps màxim  = lletres × 4 segons
    bonus temps  = max(0, temps màxim − segons emprats)

    puntuació = max(0, base − penalització + bonus temps)

Només es compten les lletres (no espais ni signes de puntuació).
Si el jugador perd la partida (6 errors), la puntuació és **0**.

## Exemple
Frase "Més val tard que mai" (16 lletres), 1 error, 30 segons:

- base = 160
- penalització = 20
- bonus temps = 64 − 30 = 34
- **puntuació = 174**

## Justificació
- La base depèn de la frase perquè una frase llarga és més difícil.
- Els errors pesen més que el temps perquè fallar és pitjor que ser lent.
- El bonus de temps mai és negatiu: tardar molt no et treu punts, només no en dona.