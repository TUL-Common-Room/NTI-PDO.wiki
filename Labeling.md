Labeling je nástroj, který slouží k anotaci dat pro následné trénování neuronových sítí. Anotace dat spočívá v manuálním označování a popisu důležitých objektů a oblastí na snímcích, čímž se vytváří informační ”mapy” pro strojové učení. Například při detekci vad se v labelingu označují oblasti, které obsahují vady na produktu.

> ![Screen Shot 2024-04-23 at 07 25 18](https://github.com/Bahamut731lp/PDO/assets/27443880/1cdc3921-17dc-4c55-b468-5828731d53d8)
> <p align="center">Obrázek rozhraní Labelingu</p>

## Fotky, snímky, datasety
> ![fotky_snimky_dataset](https://github.com/Bahamut731lp/PDO/assets/27443880/0febe7ce-d18a-4004-947e-2594aa1fd655)
> <p align="center">Schéma překrytí mezi fotkami, snímky a datasety</p>

## Podbalíčky
Podbalíčky jsou schématem ve výměnném formátu JSON, který slouží ke standardizaci struktury dat, které si jednotlivé systémy v CCM předávají. Reprezentují například označenou vadu, informaci o velikosti výrobku, zda-li je snímek připraven k trénování či jak model tuto fotku vyhodnotil.

> ```ts
> interface Subpackage {
>     name: string;
>     type: string;
>     value: unknown;
> }
> ```
> <p align="center">Schéma podbalíčku (Typescript)</p>

### Jak přidat podbalíček
Přidat podbalíček do snímku 

#### Pomocí grafického rozhraní
#### Pomocí webového rozhraní
#### Pomocí úpravy souborů