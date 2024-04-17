Nástroje (angl. __tools__) jsou způsob, jakým lze trénovat, vyhodnotit a měřit výkon algoritmů pro strojové vidění.

## Šablony nástrojů
Šablony nástrojů ([toolů](co_je_tool.md)) jsou předpřipravené nástroje, které si může uživatel při vytváření nového toolu v grafickém rozhraní zvolit a editovat tak již předpřipravený tool. Tyto šablony se nacházejí v adresáři `static/templates/tools`, kde jsou uloženy jako `.json` soubory.

### Formát šablony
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

### Přidání nové šablony
Přidání nové šablony spočívá v přidání `.json` souboru do adresáře `static/templates/tools`.

- Pro názvy souborů šablon používáme `snake_case`
- Do názvu souboru nepíšeme `tool` (je všem jasný, že json ve složce tools je tool.)

