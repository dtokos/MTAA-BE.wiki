# Akceptačné testy

## Test 1: VZOR Vytvorenie nového článku
<table>
    <tr>
        <td><b>Vstupné podmienky</b></td>
        <td>Používateľ ktorý má rolu administrátora je prihlásený v aplikácií, aplikácia má pripojenie na Internet</td>
    </tr>
    <tr>
        <td><b>Výstupné podmienky</b></td>
        <td>V aplikácií pribudne článok, ktorý sa uloží do databázy a bude možné ho zobraziť.</td>
    </tr>
    <tr>
        <td><b>Postup</b></td>
        <td>
            <ol>
                <li>Používateľ stlačí tlačidlo MENU, ktoré sa vyroluje zľava</li>
                <li>Používateľ stlačí tlačidlo NOVÝ ČLÁNOK</li>
                <li>Zobrazí sa formulár na pridanie článku</li>
                <li>Používateľ vyplní nadpis, text článku, a vyberie obrázok</li>
                <li>Používateľ klikne na tlačidlo ULOŽIŤ</li>
                <li>Zobrazí sa informácia o vytvorení článku</li>
                <li>Po 3 sekundách je používateľ v aplikácií presmerovaný na nový článok</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td><b>Výsledok</b></td>
        <td>:green_circle: Pass / :red_circle: Fail</td>
    </tr>
</table>