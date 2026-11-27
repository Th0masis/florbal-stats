# Florbal – statistiky zápasu

Jednoduchá webová aplikace pro zapisování střel během florbalového zápasu. Funguje v prohlížeči telefonu (Safari, Chrome, Opera), není potřeba instalace ani přihlášení.

## Zápis střely

1. **Klepněte na hřiště** na místo, odkud se střílelo. Tým se určí automaticky podle poloviny hřiště, kam tým útočí.
2. **Gól:** nejdřív stiskněte **Gól**, pak klepněte na hřiště.
3. **Dorážka:** nejdřív stiskněte **Dorážka**, pak klepněte na hřiště. Dá se kombinovat s gólem.
4. **Přesné místo:** podržte prst na hřišti. Objeví se lupa s křížem. Prstem upravte polohu a po zvednutí prstu se střela zapíše.
5. **Zpět** smaže poslední zápis.

Gól a Dorážka platí vždy jen pro jednu následující střelu.

## Legenda mapy

- **Plný puntík** – gól
- **Prázdný puntík** – střela, která nebyla gól
- **Barva** – tým (modrá domácí, červená hosté)
- **Čárkovaný kruh kolem puntíku** – dorážka
- **Velký čárkovaný oblouk u branky** – vzdálenost 6 m od branky. Podle něj se ve statistikách počítají střely „do 6 m“ (dál jsou pásma 6–12 m a nad 12 m).

## Ovládání

- **Tým: auto / Domácí / Hosté** – přepíná výběr týmu ručně, např. při střele z vlastní poloviny.
- **Strany** – prohodí směr útoku obou týmů.
- **Třetina** – přepíná 1. → 2. → 3. třetinu. Při přechodu na 2. a 3. se strany prohodí automaticky.

## Statistiky a export

Tlačítko **Statistiky** zobrazí tabulku (střely, góly, úspěšnost, dorážky, vzdálenost od branky, třetiny). Zde také upravíte názvy týmů, datum a soupeře.

Tlačítko **Export** vytvoří obrázek ke sdílení:
- **Vše / Společná / Po týmech** – volba rozsahu (společná mapa střel, tabulka, mapy jednotlivých týmů).
- **Sdílet obrázek** – uloží nebo sdílí PNG (v mobilu přes systémové sdílení).
- **Data CSV** – uloží jednotlivé střely pro Excel.

## Poznámky

- Data se ukládají jen v prohlížeči daného zařízení. Zápas zapsaný na jednom telefonu se jinde nezobrazí, sdílejte ho exportem.
- **Nový zápas** (ve Statistikách) smaže všechna data. Je potřeba potvrdit druhým klepnutím.
- Pro iPhone otevírejte stránku přes odkaz (https), ne jako soubor z aplikace Soubory.
