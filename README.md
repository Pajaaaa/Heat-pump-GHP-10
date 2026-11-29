# Grundig GHP-MM10 v Home Assistantu

Jak získat teploty, průtok, stav kompresoru a odmrazování přímo z tepelného čerpadla. Raspberry Pi sleduje komunikaci mezi venkovní jednotkou a nástěnným ovladačem GR-LC07. Home Assistant zobrazuje data přes MQTT a může požádat o změnu vybraných nastavení.

![Originální ovladač Grundig vedle Raspberry Pi s převodníkem USB–RS485](foto/raspberry-pi.png)

| Co chcete udělat | Kde začít |
|---|---|
| Najít konektor a poznat součásti jednotky | [Hardware a fotografie](hardware.md) |
| Zkontrolovat služby, sériovou linku nebo obnovit Pi | [Raspberry Pi](raspberry-pi.md) |
| Připojit MQTT, zobrazit teplotu a ověřit kartu | [Home Assistant](home-assistant.md) |
| Rozlišit námrazu, požadavek a skutečné odmrazování | [Námraza a odmrazování](odmrazovani.md) |

## Cesta měření

Venkovní jednotka zapisuje provozní hodnoty do ovladače. Pi dekóduje zachycené rámce a publikuje je do MQTT. Příkon má jiný zdroj – HA sčítá dva měřené elektrické kanály a posílá výsledek zpět monitoru na Pi. Monitor spojuje příkon s průtokem a teplotami vody a jednou za minutu publikuje vyhodnocení námrazy.

Dokumentace popisuje nasazení ověřené 29. listopadu 2026. Slouží k provozu a obnově existující instalace. Pro obnovu programu na prázdném Pi potřebujete soubory služeb a konfiguraci ze své zálohy. Rozbor interní komunikace navazuje na [GHP-MM-sniffer](https://github.com/a1bert01/GHP-MM-sniffer).
