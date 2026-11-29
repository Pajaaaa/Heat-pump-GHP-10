# Hardware a zapojení

## Kde se připojuje Raspberry Pi

![Otevřený nástěnný ovladač s popisy vodičů u konektoru](foto/ovladac.png)

Na desce ovladače jsou u konektoru CN2 popisy **B, A, GND, +12V**. Převodník USB–RS485 snímá diferenciální pár A/B paralelně k původnímu ovladači. Ověřte značení svorek na obou koncích konkrétní instalace. Barva vodiče sama jeho funkci neurčuje. Svorka +12V patří k napájení ovladače. Raspberry Pi i USB převodník mají vlastní napájecí cestu. Připojení referenční země se řídí provedením konkrétního převodníku.

![Venkovní jednotka s odkrytou elektronikou a potrubím](foto/jednotka.png)

Vpravo je řídicí deska venkovní jednotky. Přístup k telemetrii v této instalaci vede přes nástěnný ovladač. Při otevření venkovní jednotky jsou přístupné části se síťovým napětím. Servisní zásahy patří kvalifikovanému technikovi.

## Kde vzniká námraza

![Vnitřní strana lamelového výměníku, ventilátor a jeho motor](foto/vymenik.png)

Vzduch proudí přes lamely výměníku. Námraza na lamelách může omezit průtok vzduchu a snížit množství tepla, které jednotka získá z venku.

![Namrzlá venkovní plocha výměníku za ochrannou mřížkou](foto/namraza.png)

Při podezření v HA porovnejte stav lamel s průběhem teploty výměníku a časem posledního dokončeného odmrazení. Ze samotné fotografie nelze určit průtok vzduchu ani stavový bit regulátoru.
