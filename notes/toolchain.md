# ToolChain


```text
[zdrojak.s] --(as)--> [objekt.o] --(ld + linker.ld)--> [firmware.elf]
                                                        |
                        +-------------------------------+-----------------+
                        v                               v                 v
                  (objdump -d)                    (objcopy -O hex)     (gdb)
                 Kontrola kodu                   Pre realny HW     Ladenie v Renode
```


### List of arm\bin
```text
arm-none-eabi-addr2line.exe
arm-none-eabi-ar.exe
arm-none-eabi-as.exe
arm-none-eabi-c++.exe
arm-none-eabi-c++filt.exe
arm-none-eabi-cpp.exe
arm-none-eabi-elfedit.exe
arm-none-eabi-g++.exe
arm-none-eabi-gcc.exe
arm-none-eabi-gcc-14.2.1.exe
arm-none-eabi-gcc-ar.exe
arm-none-eabi-gcc-nm.exe
arm-none-eabi-gcc-ranlib.exe
arm-none-eabi-gcov.exe
arm-none-eabi-gcov-dump.exe
arm-none-eabi-gcov-tool.exe
arm-none-eabi-gdb.exe
arm-none-eabi-gdb-add-index
arm-none-eabi-gfortran.exe
arm-none-eabi-gprof.exe
arm-none-eabi-ld.bfd.exe
arm-none-eabi-ld.exe
arm-none-eabi-lto-dump.exe
arm-none-eabi-nm.exe
arm-none-eabi-objcopy.exe
arm-none-eabi-objdump.exe
arm-none-eabi-ranlib.exe
arm-none-eabi-readelf.exe
arm-none-eabi-size.exe
arm-none-eabi-strings.exe
arm-none-eabi-strip.exe
gccvar.bat
```

### List of arm\arm-none-eabi\bin
```text
ar.exe
as.exe
ld.bfd.exe
ld.exe
nm.exe
objcopy.exe
objdump.exe
ranlib.exe
readelf.exe
strip.exe
```

### Preklad, zostavenie a jazyky
- **gcc** - hlavny C kompilator, ktory na pozadi postupne zavola preprocesor, kompilator, assembler aj linker
- **cc1** - cc1.exe je kompilator klasickeho jazyka C ... ktory treba hladat hlbsie v knizniciach.
- **cc1plus** - cc1plus.exe je volany kompilator C++ jazyka a tiez ho treba hladat hlbsie v knizniciach
- **g++** - je obdoba gcc ovsem automaticky pripoji standartnu C++ kniznicu (povedane v skratke)
- **cpp** - cpp.exe je preprocesor, ktory spracovava direktivy ako #include #define #ifdef
- **gfortran** - kompilator fortranu (udajne stale aj ked zriedkavo na specificke vedecke vypocty)
- **as** - samotny assembler, preklasajuci .s/.S subory na .o subory, vyzadujuce dalej este linkovanie
- **ld.bfd** - BFD - Binary File Descriptor - konkretna implementacia klasickeho linkra

### Kniznice a LTO (Link-Time Optimization)
- **ar** - archivator, ktory spaja viacero objektov .o do jednej statickej kniznice .a
- **ranlib** - vygeneruje a do statickej .a kniznice zapise obsah, teda index symbolov (dnes aj ar.exe -s urobi to iste)
- **gcc-ar** - wrapper okolo ar.exe, ktory vie spracovat objektove subory, skompilovane s optimalizaciou LTO.
- **gcc-nm** - wrapper okolo nm.exe ktory dokaze citat zoznamy symbolov aj z objektov, skompilovanych s LTO
- **gcc-ranlib** - wrapper okolo ranlib ktory dokaze vygenerovat index symbolov aj pre kniznice, obsahujuce LTO.
- **lto-dump** - nastroj na nahliadnutie do internych dat (medzikodu), ktore si kompilator ulozil pri zapnutom LTO

### Konverzia a uprava binarnych suborov
- **objcopy** - kopiruje a konvertuje obsah binarnych suborov. Vyrobi s tym clovek z .elf napriklad .hex alebo .bin subory
- **strip** - odtranuje ladiace informacie z .elf alebo .o suborov
- **elfedit** - umoznuje priamo upravit polia v hlavicke .elf suborov (kod archytektury alebo verziu ABI) bez nutnosti prekladu

### Inspekcia a analyza kodu
- **objdump** - disassembler a inspektor, ktory rozoberie .elf alebo .o spat na assemblerovske instrukcie
- **readelf** - zobrazi kompletnu vnutornu strukturu .elf suboru, napriklad hlavicku,
   .text/.data/.bss pamatove sekcie, programove hlavicky, tabulky symbolov
- **nm** - vypise cisty zoznam vsetkych symbolov (nazvy funkcii a globalnych premennych - ich velkosti a adresy v pamati)
- **size** - spocita a vypise kolko bajto zaberaju jednotlive sekcie programu (.text/.data/.bss), teda kolko FLASH a kolko RAM
- **strings** - prehlada binarny subor (.elf / .bin) a vypise z neho vsetky citatelne textove retazce, ktore su v nom ulozene
- **c++filt** - prelozi zakodovane ("mangled") nazvy funkcii z C++ (napr. __Z4testi) spat do citatelnej podoby (test(int)) .
- **addr2line** - prevedie surovu hexadecimalnu adresu na meno suboru a cislo riadku v nom (podobne ako proc_trace)

### Ladenie a profilovanie
- **gdb** - interaktivny debuger na krokovanie krok-za-krokom aj po instrukciach
- **gdb-add-index** - pomocny skript, ktory doplni do .elf suboru ladiaci index, aby gdb nacitavalo velke projekty rychlejsie
- **gcov** - nastroj na meranie pokrytia kodu testami (Code Coverage) ... ukaze, ktore riadky C kodu  sa pri behu programu
              realne vykonali a kolko krat
- **gcov-dump** - vypise surovy obsah datovych suborov .gcno a .gcda, ktore si pre analyzu pokrytia generuje samotny gcov
- **gcov-tool* - nastroj na spajanie a upravu profilovacich dat, ktore si generuje gcov.
- **gprof** - profiler - zmeria a ukaze, kolko casu stravil procesor v ktorych funkciach

 

