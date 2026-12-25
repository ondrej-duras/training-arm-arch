

```python
python
import subprocess, tempfile, os

class AssembleCommand(gdb.Command):
    """Zapis assembler instrukcii do pamate: asm 0x20000000 "movs r0, #1; adds r0, #2" """
    def __init__(self):
        super(AssembleCommand, self).__init__("asm", gdb.COMMAND_DATA)

    def invoke(self, arg, from_tty):
        args = gdb.string_to_argv(arg)
        if len(args) < 2:
            print("Pouzitie: asm <adresa> \"<instrukcie oddelene bodkociarkou>\"")
            return
        addr = int(gdb.parse_and_eval(args[0]))
        code = ".syntax unified\n.thumb\n.cpu cortex-m4\n" + args[1].replace(";", "\n") + "\n"
        
        with tempfile.TemporaryDirectory() as tmp:
            s_file = os.path.join(tmp, "in.s")
            o_file = os.path.join(tmp, "out.o")
            bin_file = os.path.join(tmp, "out.bin")
            with open(s_file, "w") as f:
                f.write(code)
            subprocess.run(["arm-none-eabi-as", s_file, "-o", o_file], check=True)
            subprocess.run(["arm-none-eabi-objcopy", "-O", "binary", o_file, bin_file], check=True)
            with open(bin_file, "rb") as f:
                data = f.read()
            gdb.selected_inferior().write_memory(addr, data)
            print(f"Zapisanych {len(data)} bajtov na {hex(addr)}")

AssembleCommand()
end
```


pouzivanie
```text
asm 0x20000000 "movs r0, #42; adds r0, #8; b ."
```


