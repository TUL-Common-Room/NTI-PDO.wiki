Labeling je nástroj, který slouží k anotaci dat pro následné trénování neuronových sítí. Anotace dat spočívá v manuálním označování a popisu důležitých objektů a oblastí na snímcích, čímž se vytváří informační ”mapy” pro strojové učení. Například při detekci vad se v labelingu označují oblasti, které obsahují vady na produktu.

> ![Screen Shot 2024-04-23 at 07 25 18](https://github.com/Bahamut731lp/PDO/assets/27443880/1cdc3921-17dc-4c55-b468-5828731d53d8)
> <p align="center">Obrázek rozhraní Labelingu</p>

## Fotky, snímky, datasety
Při práci s Labelingem se pracuje v datasetech

>[!IMPORTANT]
> <dl>
>   <dt>Fotky</dt>
>   <dd>Soubory obrázků (standardně ve formátech `JPG` nebo `PNG`)</dd>
>   <dt>Snímky</dt>
>   <dd>Soubor JSON, který obsahuje <a href="#podbalíčky">podbalíčky</a></dd>
>   <dt>Datasety</dt>
>   <dd>Složka snímků a fotek, ve které se nachází i <code>info.json</code></dd>
> </dl>

Pro účinné využití nástroje Labeling je nezbytné mít k dispozici data. Na začátku jsou sbírána ručně, kdy jednotlivé kusy jsou snímány pracovníkem
u zákazníka. Po instalaci kontrolní stanice na výrobní lince se začnou snímky pořizovat automaticky v rámci kamerové kontroly, která zpočátku pouze fotografuje. Tyto snímky však nevytvářejí žádný výstup pro další části výrobní linky, například pro odklon vadných kusů. Následně jsou tyto
fotografie tříděny do složek. Proces třídění se mírně liší v závislosti na potřebách zákazníka, ale výsledkem je vždy několik složek obsahujících snímky, které jsou připraveny k anotaci. Z fotografií, které jsou připraveny k anotaci, vytvoří Labeling snímky. Každý snímek obsahuje jeden soubor ve formátu JSON a jednu nebo více fotografií. Tento soubor pak obsahuje podbalíčky, což jsou malé datové struktury, jež reprezentují entity v grafickém rozhraní. Nejmenší snímek obsahuje pouze jeden podbalíček s informací o výchozí fotografii. Jakmile jsou všechny fotografie zpracovány do snímku, složka se stává datasetem. Dataset kromě snímků obsahuje také soubor s vyhrazeným názvem ”info.json”, který obsahuje informace sdílené napříč celým datasetem, jako jsou výsledky trénování, definice tříd pro klasifikaci a další.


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
Přidání podbalíčku do snímku