# Raspberry Pi

## Co na Pi běží

| Služba | Soubory v nasazení | Úloha |
|---|---|---|
| ghp-mm2mqtt.service | /home/pi/ghp-mm2mqtt.py, ghp_config.py | Čte USB–RS485, kontroluje CRC rámců, publikuje MQTT a vyřizuje povolené zápisy. |
| ghp-icing-monitor.service | /home/pi/ghp-icing-monitor.py, ghp_icing.py | Odebírá MQTT, počítá tepelný výkon a porovnává provoz s referencí po odmrazení. |
| Stav monitoru | /home/pi/ghp-icing-state.json | Uchovává vzorky, referenci a čas posledního pozorovaného konce odmrazení. |

V konfiguraci brány jsou proměnné SERIAL_PORT, MQTT_BROKER, MQTT_PORT, MQTT_TOPIC_PREFIX, MQTT_USERNAME a MQTT_PASSWORD. Příklady používají předponu GHP. Pro sériový port použijte stabilní identifikátor převodníku z následujícího výpisu, pokud ho systém nabízí.

~~~sh
ls -l /dev/serial/by-id/
systemctl show -p User -p ExecStart ghp-mm2mqtt ghp-icing-monitor
systemctl is-active ghp-mm2mqtt ghp-icing-monitor
journalctl -u ghp-mm2mqtt -u ghp-icing-monitor --since "15 minutes ago" --no-pager
~~~

## Sériová komunikace

Modbus RTU používá 9600 baudů, 8 datových bitů, žádnou paritu a jeden stop bit. Jednotka řídí komunikaci s ovladačem na adrese 240. Funkcí 0x10 zapisuje bloky měření, funkcí 0x03 čte nastavení. Část názvu tématu MQTT označuje funkci v šestnáctkovém zápisu. Proto jsou měření pod GHP/10/240/ a nastavení pod GHP/3/240/.

Brána vloží povolený zápis po odpovědi ovladače, až když v přijímacím bufferu nic nečeká. Ověří ho zpětným čtením. Samotná ozvěna zápisu FC06 přijetí nepotvrzuje. Přístup ke sdílené lince otevírejte jedinou instancí brány.

## Obnova existující instalace

1. Před výměnou Pi zazálohujte výše uvedené soubory včetně stavu monitoru. Zjistěte cesty k oběma jednotkám přes příkaz níže a uložte také jejich soubory a případné drop-in konfigurace. Soubor s heslem k MQTT uchovávejte soukromě.
2. Na náhradním Pi obnovte soubory do stejných cest. Zajistěte stejný účet služby, přístup k sériovému zařízení (obvykle skupina dialout) a právo monitoru zapisovat stav do pracovního adresáře.
3. Obnovte Python 3 a moduly pyserial a paho-mqtt ve verzích z funkční instalace. Zkontrolujte SERIAL_PORT a dostupnost brokeru. Starou bránu před přepojením odstavte.
4. Na novém Pi načtěte služby a ověřte příjem měření v HA podle další kapitoly.

~~~sh
systemctl show -p FragmentPath -p DropInPaths ghp-mm2mqtt ghp-icing-monitor
/usr/bin/python3 -c "import serial, paho.mqtt.client"
sudo systemctl daemon-reload
sudo systemctl enable --now ghp-mm2mqtt.service ghp-icing-monitor.service
systemctl is-active ghp-mm2mqtt ghp-icing-monitor
~~~

Dvě odpovědi active potvrzují běh procesů. Funkční datovou cestu ověří až nově přijaté bloky měření a stav monitoru. [Kontrola v Home Assistantu](home-assistant.md)
