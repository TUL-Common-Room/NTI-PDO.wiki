Labeling je nástroj, který slouží k anotaci dat pro následné trénování neuronových sítí. Anotace dat spočívá v manuálním označování a popisu důležitých objektů a oblastí na snímcích, čímž se vytváří informační ”mapy” pro strojové učení. Například při detekci vad se v labelingu označují oblasti, které obsahují vady na produktu.

> ![Screen Shot 2024-04-23 at 07 25 18](https://github.com/Bahamut731lp/PDO/assets/27443880/1cdc3921-17dc-4c55-b468-5828731d53d8)
> <p align="center">Obrázek rozhraní Labelingu</p>

# Fotky, snímky, datasety
> ![fotky_snimky_dataset](https://github.com/Bahamut731lp/PDO/assets/27443880/0febe7ce-d18a-4004-947e-2594aa1fd655)
> <p align="center">Schéma překrytí mezi fotkami, snímky a datasety</p>

# Podbalíčky
Podbalíčky jsou schématem ve výměnném formátu JSON, který slouží ke standardizaci struktury dat, které si jednotlivé systémy v CCM předávají. Reprezentují například označenou vadu, informaci o velikosti výrobku, zda-li je snímek připraven k trénování či jak model tuto fotku vyhodnotil.

> ```ts
> interface Subpackage {
>     name: string;
>     type: string;
>     value: unknown;
> }
> ```
> <p align="center">Schéma podbalíčku (Typescript)</p>

## Jak přidat podbalíček
Přidat podbalíček do snímku různými způsoby:
- Využití grafického rozhraní je doporučeno, pokud podbalíčky přidáváš manuálně.
- Webové rozhraní je doporučeným způsobem pro strojové úpravy pomocí dalších programů.
- Přímé úpravy nejsou doporučeny a mělo by se jim vyvarovat co nejvíce to jde.

### Pomocí grafického rozhraní


### Pomocí webového rozhraní
```bash
curl
```

### Pomocí úpravy souborů
>[!caution]
> - Při přímé úpravě obsahu souborů může dojít k syntaktickým chybám a rozbít tak celý Labeling! Při manipulaci **buď opatrný** a pro jistotu si po úpravě nech obsah zkontrolovat [validátorem](https://jsonlint.com/).
> - Pořádně si pročti dokumentaci k jednotlivým typům podbalíčků, abys věděl, jaké hodnoty očekává. Při zanedbání tohoto kroku hrozí exploze Labelingu!
> - Pozor na kódování souboru. Snímky musí používat kódování `utf-8`

1. Najdi složku, ve které máš uložené datasety
2. Otevři složku datasetu, ve kterém je snímek, který chceš upravit
3. Najdi soubor s názvem snímku, který chceš upravit, a příponou `.json`
4. Otevři tento soubor JSON textovým editorem
5. Soubor uprav a ulož

> [!TIP]
> Najít cestu ke složce s datasety je snadné. Podívej se do svojí konfigurace v CCM (složka `settings`) a vyhledej proměnnou `DATASETS_PATH`.