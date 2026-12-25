
# xPSR (Combined Program Status Register)

 je 32-bitový špeciálny register v procesoroch architektúry ARM Cortex-M, 
ktorý uchováva aktuálny stav procesora, výsledky aritmetických 
operácií a informácie o prerušeniach.

Register xPSR v skutočnosti spája tri samostatné stavové registre do jedného 32-bitového slova,
ku ktorým je možné pristupovať aj jednotlivo pomocou inštrukcií MRS a MSR.


1. Zloženie registra xPSR (xProgram Status Register)


Časť |  registra    | Význam |
-----|--------------|---------------------------------------------------------------------------|
APSR |	Application | Obsahuje príznaky (flags) výsledkov operácií z ALU (aritmeticko-logickej jednotky).|
IPSR |	Interrupt   | Obsahuje číslo aktuálne spracovávaného prerušenia (výnimky).|
EPSR |	Execution   | Obsahuje informácie o stave vykonávania (napr. režim Thumb alebo podmienky IT blokov).|


2. Bitová mapa xPSR (32 bitov)

Rozloženie jednotlivých bitov (od najvyššieho bitu 31 po najnižší bit 0):
- Bity [31:27] – APSR (Príznaky):
  - Bit 31 (N – Negative): Nastaví sa na 1, ak je výsledok operácie záporný (najvyšší bit výsledku je 1).
  - Bit 30 (Z – Zero): Nastaví sa na 1, ak je výsledok operácie nula.
  - Bit 29 (C – Carry): Nastaví sa na 1, ak pri sčítaní došlo k prenosu (pretečeniu bez znamienka) alebo pri odčítaní nedošlo k výpožičke.
  - Bit 28 (V – Overflow): Nastaví sa na 1, ak došlo k pretečeniu so znamienkom (výsledok sa nezmestí do daného rozsahu).
  - Bit 27 (Q – Saturation): Nastaví sa na 1, ak došlo k saturácii pri DSP inštrukciách (len pri jadrách s podporou DSP, napr. Cortex-M4/M7).
- Bity [26:25] a [15:10] – EPSR (ICI/IT):
  - Uchovávajú stav pre inštrukciu IT (If-Then bloky pre podmienené vykonávanie inštrukcií) alebo informáciu o prerušenej viacnásobnej inštrukcii (LDM/STM).
- Bit [24] – EPSR (T – Thumb state):
  - Určuje režim inštrukčnej sady. V architektúre Cortex-M musí byť tento bit vždy nastavený na 1 (podporuje len inštrukcie Thumb/Thumb-2). Pokus o jeho vynulovanie vyvolá chybu (UsageFault).
- Bity [23:16] – Rezervované (alebo GE[19:16] – Greater than or Equal príznaky pri jadrách s DSP rozšírením).
- Bit [9] – Zarovnanie zásobníka:
  - Indikuje, či bol zásobník pri vstupe do výnimky zarovnaný na 8 bajtov.
- Bity [8:0] – IPSR (ISR_NUMBER):
  - Číslo aktuálne aktívnej výnimky (prerušenia):
    - 0 = Thread mode (bežný beh programu, žiadne prerušenie).
    - 1 = Reset.
    - 2 = NMI.
    - 3 = HardFault.
    - 16 a viac = externé prerušenia (IRQ0, IRQ1, ...).

3. Prístup k registru v kóde

Pri ladení (debugovaní) sa hodnota xPSR často zobrazuje 
v okne registrov IDE (napr. STM32CubeIDE, Keil). 
Programovo sa k nemu pristupuje v assembleri alebo cez CMSIS funkcie v jazyku C:

V assembleri:
```text
armasm
MRS R0, xPSR    ; Načíta celý register xPSR do registra R0
MRS R0, APSR    ; Načíta len časť s príznakmi (APSR)
MSR APSR_nzcvq, R0 ; Zapíše nové hodnoty príznakov z R0 do APSR
```

V jazyku C (cez CMSIS):
```c
uint32_t psr = __get_xPSR(); // Prečíta hodnotu celého xPSR
uint32_t ipsr = __get_IPSR(); // Zistí číslo aktuálneho prerušenia
```
Poznámka: Pri vstupe do prerušenia (ISR) procesor automaticky uloží 
hodnotu xPSR na zásobník (spolu s registrami R0–R3, R12, LR a PC) 
a pri návrate z prerušenia ju automaticky obnoví.

# xpsr - ludsky vypis

```gdb

define xpsr
  set $val = $xpsr
  printf "xPSR = 0x%08x\n", $val
  printf "APSR (Application - Priznaky): N=%d Z=%d C=%d V=%d Q=%d | GE=0x%x\n", \
    ($val >> 31) & 1, ($val >> 30) & 1, ($val >> 29) & 1, \
    ($val >> 28) & 1, ($val >> 27) & 1, ($val >> 16) & 0xF
  printf "EPSR (Execution - Stav):     T=%d (Thumb) | ICI/IT=0x%02x\n", \
    ($val >> 24) & 1, (($val >> 25) & 0x3) | ((($val >> 10) & 0x3F) << 2)
  printf "IPSR (Interrupt - Vynimka/prerusenie):  ISR_NUMBER=%d ", $val & 0x1FF
  if ($val & 0x1FF) == 0
    printf "(Thread mode - normalny beh)\n"
  end
  if ($val & 0x1FF) == 3
    printf "(HardFault!)\n"
  end
  if ($val & 0x1FF) > 3 && ($val & 0x1FF) < 16
    printf "(Systemova vynimka)\n"
  end
  if ($val & 0x1FF) >= 16
    printf "(IRQ #%d)\n", ($val & 0x1FF) - 16
  end
end
```
