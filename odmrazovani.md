# Námraza a ruční odmrazení

## Jak vzniká odhad

Monitor používá interní výstupní a vratnou teplotu vody z čerpadla. Odhad tepelného výkonu v kW je **1,16 × průtok v m³/h × (výstup − vratka) v °C**. COP za deset minut je poměr součtu odhadovaných tepelných výkonů k součtu měřených elektrických příkonů ve stejných jednotkách. Přesnost závisí zejména na průtoku, rozdílu teplot a složení topné kapaliny.

Po dokončeném odmrazení monitor hledá alespoň 15 platných minutových vzorků mezi 15. a 35. minutou. Tím získá referenci pro očištěný výměník. Pro srovnání vyžaduje podobnou frekvenci, teplotu vody, průtok a stejný tichý režim. Venkovní teplota smí proti referenci klesnout nejvýše o 2 °C.

| Podmínka pro hlášení pravděpodobné námrazy | Mez v nasazeném monitoru |
|---|---|
| Souvislý běh kompresoru / odstup od konce odmrazení / stabilní požadavek vody | 45 / 60 / 20 minut |
| Desetiminutový COP | Nejvýše 70 % referenčního COP |
| Průměrná teplota výměníku | Nejvýše −5 °C |
| Rozdíl venkovní teploty a výměníku | Alespoň o 2 °C větší než v referenci |
| Žádaná teplota minus průměrná výstupní voda | Alespoň 2 °C |
| Trvání současně splněných podmínek | Alespoň 15 minut |

Monitor odmítne provozní blok starší 20 sekund, zprávu o příkonu starší 45 sekund nebo měření příkonu starší 120 sekund. Po výpadku obnoví sledování souvislého běhu a stability žádané teploty. Stav **Čeká na ustálení** proto může být správný i u zapnutého čerpadla. Výsledek je provozní odhad pro tuto instalaci. O spuštění manuálního cyklu rozhoduje obsluha.

## Co udělá stisk tlačítka

1. HA odešle PRESS na GHP/command/defrost bez retain. Brána vyžaduje čerstvá data, zapnutý regulátor v režimu 2 nebo 10, běžící kompresor a oběhové čerpadlo, topný směr, kladný průtok a bezchybný stav. Obě kontrolované teploty vody musí být alespoň 15 °C a výměník nejvýše 0 °C.
2. Po čerstvém čtení nastavení brána nastaví v registru 2002 bit 0x0001 a zachová ostatní příznaky včetně tichého režimu. Po deseti sekundách při vhodném čtení zkontroluje, zda je třeba požadavek smazat.
3. Úspěch potvrdí až bit 0x02 ve stavovém slově jednotky. Pokud se do 120 sekund neobjeví, požadavek skončí jako nepotvrzený. Po odeslání platí v běžícím procesu desetiminutová blokace opakování. Zamítnutý požadavek před odesláním tuto lhůtu nespustí.

Na skutečné jednotce byl zachycen fyzický stisk na ovladači a následný dokončený cyklus. Po poslední opravě prošly simulované testy příkazu a živá kontrola telemetrie. Ta další fyzické odmrazení nevyvolala.
