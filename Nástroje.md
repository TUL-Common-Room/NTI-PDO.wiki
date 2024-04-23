Nástroje (angl. __tools__) jsou způsob, jakým lze trénovat, vyhodnotit a měřit výkon algoritmů pro strojové vidění. 

```ts
interface Tool {
    "name": string;
    "type": "tool";
    "value": unknown;
}
```

# Správa nástrojů
## Pomocí Labelingu
Nástroje jsou v Labelingu zobrazeny v záložce `Autoeval`, která se nachází v pravém bočním panelu. V této záložce je skládací menu s názvem `Tools`, které po rozkliknutí zobrazí seznam nástrojů.

### Přidání nástroje
1. V Labelingu, záložce `Autoeval`, klikni na tlačítko `+Tool`
2. Otevře se okno s náhledem datové struktury nástroje vlevo a s výběrem šablony nástroje vpravo.
> ![image](https://github.com/Bahamut731lp/PDO/assets/27443880/2daf4702-3f95-4581-adf6-103d67361b64)
> <p align="center">První krok přidávání nástroje</p>
3. Po kliknutí na šablonu klikni na tlačítko `next` v pravé dolní části okna
4. Otevře se druhý krok, ve kterém uprav jednotlivé parametry nástroje
>[!TIP]
>Potřebuješ vyplnit název podbalíčku a neznáš přesně klíč? Z výběrového menu vedle textového pole přepni z režimu `Plain Text` na `Subpackage`. Tím se textové pole přepne na výběrové menu, kde můžeš vybrat podbalíček podle klíče 👍

> ![image](https://github.com/Bahamut731lp/PDO/assets/27443880/39baceec-87fa-4fb9-a487-5238492722f0)
> <p align="center">Druhý krok přidávání nástroje</p>

5. Klikni na tlačítko `next` v pravé dolní části okna
6. Otevře se třetí krok přidávání nástroje. Zde vyplň název klíče a ověř, že všechny kontroly jsou zelené
> ![image](https://github.com/Bahamut731lp/PDO/assets/27443880/54d83c0c-f1a8-4f13-8bcb-b05bf8282ef0)
> <p align="center">Třetí krok přidávání nástroje</p>

7. V náhledu si zkontroluj, že je nástroj opravdu správně nastaven
8. Klikni na tlačítko `save`
>[!tip]
>Pokud se nástroj uloží, okno se zavře a zobrazí se hláška o úspěšném uložení.

>[!caution]
>Pokud dojde k problémům během ukládání, okno se nezavře a zobrazí se hláška, že došlo k problému. V ten moment volej podporu.

## Pomocí souborového systému
`tools.json` je soubor s vyhrazeným názvem, který se nachází ve složce definované v proměnné prostředí `SETTINGS.DATASETS_PATH`. Do tohoto souboru se ukládají konfigurace všech nástrojů a [inspekcí](Inspekce).

# Šablony nástrojů
Šablony nástrojů jsou předpřipravené nástroje, které si může uživatel při vytváření nového toolu v grafickém rozhraní zvolit a editovat již předpřipravenou konfiguraci. Tyto šablony se nacházejí v adresáři `static/templates/tools`, kde jsou uloženy jako soubory ve výměnném formátu JSON.

## Formát šablony
```ts
export default interface Tool {
    name: string,
    type: "tool",
    description?: string,
    image?: string,
    value: {
        [key: string]: {
            value: unknown,
            readonly: boolean,
            type: string
        }
    }
}
```

## Přidání nové šablony
Přidání nové šablony spočívá v přidání textového souboru ve formátu JSON do adresáře `static/templates/tools`. 

1. Důkladně si prostuduj formát šablony, který je definovaný v předchozí kapitole
2. Ve složce `static/templates/tools` vytvoř soubor, jehož název bude odpovídat názvu nástroje.
> [!TIP] 
> - Pro názvy souborů šablon používáme `snake_case`
> - Do názvu souboru ani názvu nástroje nepíšeme `tool`, protože je všem jasný, že se jedná o nástroj.
> - Například pro nástroj pro oříznutí se hodí název `crop.json`, pro nástroj segmentace `segmentation.json`, nebo pro zarovnání do jednoho obrázku `align_one.json`
3. Do souboru zapiš výchozí konfiguraci podle šablony
4. Soubor ulož
5. V Labelingu jdi do záložky autoeval a vytvoř nový nástroj.
6. V postranním panelu bude vidět nová šablona

![image](https://github.com/Bahamut731lp/PDO/assets/27443880/2daf4702-3f95-4581-adf6-103d67361b64)
