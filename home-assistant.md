# Home Assistant

## Připojení a první měření

V **Nastavení → Zařízení a služby → MQTT** použijte stejný broker jako na Pi. V nastavení integrace spusťte poslech tématu **GHP/#**. Sledujte několik nově příchozích zpráv. První zpráva může být poslední uložená hodnota brokeru (retain).

| Téma | Co v něm najdete |
|---|---|
| GHP/bridge/availability | Stav spojení brány s brokerem, online nebo offline |
| GHP/10/240/300 | Pole 16 hodnot. Index 0 je frekvence kompresoru, 2 venkovní teplota, 3 výstupní voda, 6 výměník |
| GHP/10/240/316 | Vratná voda na indexu 13 |
| GHP/10/240/332 | Index 5 dělený deseti dává průtok v m³/h |
| GHP/10/240/1000 | Na indexu 0 znamená nastavený bit 0x02 probíhající odmrazování |
| GHP/3/240/2000 | Sedm nastavení ovladače. Index 4 je žádaná teplota topné vody |
| GHP/icing/ha_power | Součet dvou příkonů ve W a čas staršího hlášení measured_at v sekundách Unix |
| GHP/icing/state | Výsledek monitoru, čas výpočtu, důvod, odhad COP a tepelného výkonu |

Indexy začínají nulou. Pokud obnovujete HA, nejprve obnovte zálohu s MQTT integrací, definicemi čidel, automatizací příkonu a panelem. Při ruční konfiguraci lze první čidlo vyzkoušet tímto příkladem. Položku připojte ke stávajícím senzorům v sekci mqtt a ověřte konfiguraci HA.

~~~yaml
mqtt:
  sensor:
    - name: "GHP výstupní voda"
      unique_id: ghp_priklad_vystupni_voda
      state_topic: "GHP/10/240/300"
      value_template: "{{ value_json[3] }}"
      device_class: temperature
      state_class: measurement
      unit_of_measurement: "°C"
      availability_topic: "GHP/bridge/availability"
      payload_available: "online"
      payload_not_available: "offline"
~~~

## Co hledat na kartě tepelka

Tabulka **Námraza a ruční odmrazení** používá stav sensor.ghp_namraza_status a jeho atribut reason. Zobrazuje desetiminutový COP a výkon, referenční COP, rozdíl venek–výměník, průtok a obě interní teploty vody. Skutečné odmrazování ukazuje binary_sensor.ghp_mm10_defrost_active. Ovládání obstarává button.ghp_mm10_nucene_odmrazeni a výsledek sensor.ghp_mm10_pozadavek_odmrazeni. V konkrétním HA ověřte názvy entit v registru. Použitá složená karta vyžaduje vlastní prvek stack-in-card.

Automatizace **GHP: příkon pro detekci námrazy** při startu HA a každých 15 sekund sečte sensor.tepelko_channel_1_power a sensor.tepelko_channel_2_power. Přidá starší z jejich časů last_reported. Při nečíselné hodnotě odešle prázdné měření. Při výměně elektroměru zkontrolujte oba zdroje a jejich jednotky.

## Povely z HA

Obecný zápis používá GHP/set/240/ČÍSLO_REGISTRU a celočíselnou hodnotu. Odesílejte jej bez retain. Výsledek sledujte na GHP/write/240/ČÍSLO_REGISTRU. Stav sent znamená odeslání, verified potvrzenou hodnotu. Při rejected nebo failed otevřete pole reason.

| Registr | Nastavení | Rozsah přijatý bránou |
|---|---|---|
| 2000 / 2001 | Režim / hlavní vypínač | 1, 2, 4, 8, 9, 10 / 0 nebo 1 |
| 2002 | Tichý režim | 0 nebo 1, brána mění bit 0x10 |
| 2003 / 2004 / 2005 | Žádaná voda pro chlazení / topení / TUV | 7–25 / 20–45 / 25–55 °C |
| 2100 | Diference opětovného startu topení | 1–5 °C |
| 2115 | Horní limit frekvence kompresoru | 30–85 Hz |
| 2154 | Limit ventilátoru v tichém režimu | 44 nebo 53, odpovídá 660 nebo 795 ot./min |

Limit vyjadřuje horní mez. Skutečné otáčky a frekvenci dál volí regulátor.

## Když údaje chybějí

| Příznak | Co ověřit |
|---|---|
| Brána hlásí online, teploty stojí | V poslechu MQTT musí přibývat nové zprávy GHP/10/240/300. Pak zkontrolujte sériový port a pár A/B. |
| Teploty chodí, monitor hlásí chybějící data | Zkontrolujte všechny čtyři provozní bloky, nastavení 2000 a obě měření příkonu. Čerstvá zpráva MQTT může obsahovat starý čas měření. |
| Po restartu chybí COP | Desetiminutový průměr potřebuje deset po sobě jdoucích platných vzorků. Referenci monitor získá po dokončeném odmrazení. |
| Tlačítko odmrazení reaguje, jednotka zatím topí | Otevřete GHP/defrost/result a porovnejte stav se skutečným bitem odmrazování. [Význam stavů](odmrazovani.md) |
