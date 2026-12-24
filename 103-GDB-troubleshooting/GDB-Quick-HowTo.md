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
   c:\opt\arm\bin\arm-none-eabi-gdb.exe

9. prepojenie debugera s renode
   (gdb) target remote :7000

10. pozriet start vrchol zasobnika a start programu
    (gdb) x/2wx 0x0
    vypise 2 32-bit vektory: vrchol zasobnika a adresu programu po resete

