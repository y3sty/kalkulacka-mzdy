# Kalkulačka čisté mzdy 2026 (ČR)

Zadej **hrubou měsíční mzdu bez bonusu** a volitelně **hrubý bonus**. Výsledek odděluje daň, sociální a zdravotní pojištění. Údaj o čistém bonusu je rozdíl mezi čistou mzdou s bonusem a bez něj.

## Spuštění

[Otevřít kalkulačku online](https://y3sty.github.io/kalkulacka-mzdy/)

Stáhni soubor [index.html](index.html) a otevři ho v prohlížeči. Není potřeba instalace, server ani přístup k internetu. Částky se neukládají ani neposílají. Stránku lze také nasadit na libovolný statický hosting bez sestavení.

Výchozí nastavení: běžný český pracovní poměr za celý měsíc, podepsané Prohlášení poplatníka, uplatnění minima pro zdravotní pojištění. Jiné slevy, děti, nezdanitelné části základu, dohody a neobvyklé situace nejsou zahrnuty. Výpočet měsíční zálohy nenahrazuje roční zúčtování. Oficiální zdroje jsou přímo ve stránce.

Základní kontrola: 40 000 Kč hrubého bez bonusu = 31 930 Kč čistého; s hrubým bonusem 5 000 Kč = 35 600 Kč čistého.

## Výpočet podle dnů

Druhý, nezávislý výpočet používá hrubou mzdu za plný měsíc a zadaný počet stejně dlouhých plánovaných pracovních dnů. Hrubá částka je `měsíční mzda × (dny na 100 % + 0,6 × dny na 60 %) / plánované dny`, zaokrouhlená na celé Kč. Součet placených dnů nesmí překročit plán. Nejde o výpočet náhrady mzdy za nemoc. Pro orientační čistou částku jsou v tomto bloku vlastní volby odvodů; bonus je pouze v měsíční kalkulačce.

[Русская версия](https://y3sty.github.io/kalkulacka-mzdy/?lang=ru)

Kontroly bez instalace: `node test.cjs`.
