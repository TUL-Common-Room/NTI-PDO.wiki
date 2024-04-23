Nástroje (angl. __tools__) jsou způsob, jakým lze trénovat, vyhodnotit a měřit výkon algoritmů pro strojové vidění. 

```ts
interface Tool {
    "name": string;
    "type": "tool";
    "value": unknown;
}
```

# Tools.json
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
