# GDB Quick How-To

...cize:
1. debuger zapracujeme do .resc prikazom **machine StartGdbServer 7000**

2. nastarujeme renode prikazom **renode --console 003-LED-ON.resc**

3. V renode nastartuje emulaciu prikazom **start**

4. V renode mozno skontrolovat stav GDB servera prikazom **machine IsGdbServerConnected 7000**

5. Teda v 1.17 renode to funguje takto:
  ```text
    (ubit2-1) machine IsGdbConnectedToServer 7000
    True
  ```
  True, ak je GDB pripojeny
  False, ak sice server bezi, ale ziadny GDB k nemu zatial pripojeny nieje

6. kontrola, ze na porte 7000 nieco pocuva:
   ```text
   linux:
   ss -tulnp | grep 7000
   lsof -iTCP:7000 -sTCP:LISTEN
   windows:
   netstat -ano | findstr 7000
   ```

7. GDB server mozno z renode zapinat / vypinat
   ```text
   machine StartGdbServer
   machine StopGdbServer
   machine IsGdbServerConnected.
   ```
8. nastartovanie debugera
   ```text
   c:\opt\arm\bin\arm-none-eabi-gdb.exe
   ```

9. prepojenie debugera s renode
   ```text
   (gdb) target remote :7000
   (gdb) info target
   ```

10. skontrolovanie relacie na strane GDB
   ```text
   (gdb) info target
   (gdb) show commands
   (gdb) show commands 1
   (gdb) # ine nieje ...
   ```

11. pozriet start vrchol zasobnika a start programu
   ```text
    (gdb) x/2wx 0x0
    0x0:    0x20020000      0x00000009
   ```
    - vypise 2 32-bit vektory: vrchol zasobnika a adresu programu po resete
    - vrchol zasobnika normalne ukazuje na koniec SRAM (128kB u nRF52833)
    - a smernik zaciatku programu (po resete) ukazuje na adresu 0x8
    - +1 znamena, ze instrukcie su Thumb rozsirenie

12. pozretie obsahu registrov
   ```text
    (gdb) info registers
    r0             0x50000000          1342177280
    r1             0x1                 1
    r2             0x10000000          268435456
    r3             0x200000            2097152
    r4             0x0                 0
    r5             0x0                 0
    r6             0x0                 0
    r7             0x0                 0
    r8             0x0                 0
    r9             0x0                 0
    r10            0x0                 0
    r11            0x0                 0
    r12            0x0                 0
    sp             0x20020000          0x20020000
    lr             0x0                 0
    pc             0x26                0x26
    xpsr           0x1000000           16777216
    fpscr          0x0                 0
    msp            0x20020000          537001984
    psp            0x0                 0
    vpr            0x0                 [ P0=0 MASK01=0 MASK23=0 ]
    primask        0x0                 0
    basepri        0x0                 0
    faultmask      0x0                 0
    control        0x0                 0
    p0             0x0                 0
    (gdb)
   ```

13. registre sa daju pozerat aj po jednom
   ```text
    (gdb) info register r0 pc sp xpsr
    r0             0x50000000          1342177280
    pc             0x26                0x26
    sp             0x20020000          0x20020000
    xpsr           0x1000000           16777216
    (gdb)
  ```

14. pozeranie obsahu pamate - prikaz 'x' = explain
    priklad: **x/2bu 0x20000000**
    - **x/** - prikaz explain
    - 2 - dve polozky
    - b - bajty b=byte,s=16-bit,h=16-bit taktiez(halfWord),w=32-bit,d=64-bit,f=float,i=instruction
    - u - format u=unsigned,d=decimal_signed,x-hexa
    - 0x20000000 - adresa 2000 0000hexa = prvy byte SRAM chipu

15. prezretie disassemblatu
    ```text
    (gdb) disassemble /r 0x08,0x028
    Dump of assembler code from 0x8 to 0x28:
       0x00000008:  f04f 40a0       mov.w   r0, #1342177280 @ 0x50000000
       0x0000000c:  2101            movs    r1, #1
       0x0000000e:  f8c0 1754       str.w   r1, [r0, #1876] @ 0x754
       0x00000012:  f8c0 1770       str.w   r1, [r0, #1904] @ 0x770
       0x00000016:  f04f 5280       mov.w   r2, #268435456  @ 0x10000000
       0x0000001a:  f8c0 250c       str.w   r2, [r0, #1292] @ 0x50c
       0x0000001e:  f44f 1300       mov.w   r3, #2097152    @ 0x200000
       0x00000022:  f8c0 3508       str.w   r3, [r0, #1288] @ 0x508
    => 0x00000026:  e7fe            b.n     0x26
     ```

16. zapisanie do a precitanie z BINarneho suboru
    ```text
     dump binary memory c:\tmp\data.bin 0x08 0x40
     restore c:\tmp\data.bin binary 0x20000000
   ```
   tym sa dosiahlo prekopirovanie bloku pamate s programom z FLASH do SRAM

17. sposob zapisu a precitania ihex formatu
   ```text
   dump ihex memory /tmp/code.hex 0x00000008 0x00000040
   restore /tmp/code.hex
   ```
   Pozor ! IHEX uz adresy obsahuje, tak ak clovek chce presunut blok dat,
   tak cielove adresy si musi prepisat v IHEX subore editorom.

18. zapisanie disassemblatu
   ```text
    set logging file /tmp/disasm.txt
    set logging enabled on
    x/16i 0x00000008
    set logging enabled off
  ```
19. sledovanie zivej konverzacie medzi renode a gdb
   ```text
   set debug remote 1
   ```
20. popis udaja, napriklad registra po bitoch
   ```text
    (gdb) p/t $xpsr
    $1 = 1000000000000000000000000
   ```

21. tabulka vektorov ...aspon prvych par:
 - 0x00000000 – Počiatočná hodnota Stack Pointera (SP, napr. 0x20020000 – koniec 128 kB SRAM v nRF52833).
 - 0x00000004 – Reset Vector (adresa, kde začína tvoj kód + 1 kvôli Thumb režimu, napr. 0x00000009).
 - 0x00000008 – NMI Handler (adresa prerušenia Non-Maskable Interrupt).
 - 0x0000000C – HardFault Handler.

22. prikazy stepi a nexti
  prikazy pre dalsi krok.
  Prikaz **stepi** vykona dalsiu instrukciu.
  Ak narazi na volanie podprogramu, tak vojde do podprogramu a pokracuje v nom
  Naopak prikaz **nexti** sice tiez vykona jednu instrukciu, avsak ak narazi
  na volanie podprogramu, tak vykona cely podprogram ako jeden krok.
  ... Ovsem ... zo zaciatku pravdepodobne treba zosynchronizovat
  procesor emulovanej platformy s debugerom a to tak,
  ze sa procesor vyresetuje z debugera

23. re-synchronizacia renode a debura
  ```test
  (gdb) monitor cpu Reset
  (gdb) monitor cpu Step
  (gdb) set $pc=0x20000001
  (gdb) monitor cpu Step
  (gdb) stepi
  (gdp) nexti
  ```
  Ten **monitor cpu Reset** je pre zosynchronizovanie
  debugera s emulatorom nutny.
  Kontrola adresy dalsej vykonavanej instrukcie sa da nasledne
  previest prikazom **monitor cpu Step**  .
  Az potom si mozme nastavit adresu v registri na lubovolnu
  a pokracovat prikazmi **stepi** (skratene si), alebo 
  **nexti** (skratene ni) .
  Pozor: Netreba zabudat na Step a Reset, ze sa pisu velkymi pismenami.
  a tiez na to, ze Thumb mode sa dosahuje adresou dalsej instrukcie +1.
  Cize na Cortex-M4F ak chceme pokracovat na prvej sdrese SRAM,
  tak musime set $pc=0x20000001 a nie 0x20000000.

24. vypisanie binarnych a znakovych dat, pripadne retazcov
   ```text
    (gdb) x/10c
    0x52:   0 '\000'        0 '\000'        0 '\000'        0 '\000'        0 '\000'        0 '\000'        0 '\000'        0 '\000'
    0x5a:   0 '\000'        0 '\000'
    (gdb) x/10c 0x8
    0x8:    79 'O'  -16 'đ' -96 ' ' 64 '@'  1 '\001'        33 '!'  -64 'Ŕ' -8 'ř'
    0x10:   84 'T'  23 '\027'
    (gdb) x/10t 0x8
    0x8:    01001111        11110000        10100000        01000000        00000001        00100001        11000000        11111000
    0x10:   01010100        00010111
    (gdb) x/s 0x20000000
    0x20000000:     "Ahoj svet"
  ```

25. prepisovanie pamate kusmi dat
   ```text
    set {int}0x20000000 = 0xdeadbeef
    set {short}0x20000004 = 0x1234
    set {char}0x20000006 = 0xff
    set {int[4]}0x20000010 = {10, 20, 30, 40}
    set {char[6]}0x20000020 = "Ahoj!"
    set {char[9]}0x20000020 = "Ahoj svet"
   ```


