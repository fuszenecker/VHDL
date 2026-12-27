# ⚡ VHDL oktatási segédlet

**A nyelv alapjaitól a működő FPGA-tervig, 54 oldalon, magyarul.** A példák szimulátorban és valódi
FPGA-kártyán is ki lettek próbálva.

📥 **[VHDL.pdf](VHDL.pdf)** (1.13-as verzió, 2008) · szerkeszthető forrás: [VHDL.odt](VHDL.odt)

*A Hungarian-language introduction to VHDL: language basics, hardware description, test benches and worked examples.*

## Kinek szól?

Annak, aki ismeri a digitális technika alapjait (kapuk, tárolók, számlálók), és szeretné ezeket
hardverleíró nyelven megfogalmazni. A jegyzet nem referencia, hanem érthető bevezetés.

## Tartalom

| Fejezet | Miről szól? |
| --- | --- |
| 1. Nyelvi elemek | Lefoglalt szavak, azonosítók, számok, karakterek, bit-sztringek |
| 2. Típusok | Egész, lebegőpontos, idő, felsorolás, `boolean`, `bit`, `std_logic`, tömbök |
| 3. Vezérlési szerkezetek | `if`, `case`, `loop`, `while`, `for`, `assert` |
| 4. A hardver leírása | `entity`, `architecture`, `process`, példányosítás, test bench, könyvtárak |
| 5. Mintafeladatok | Kombinációs és szekvenciális hálózatok |

**Mintafeladatok:** aszinkron D-tároló és inverter · 1 bites komparátor · bővített komparátor
(`==`, `<`, `>`) · szinkron T-tároló · 8 bites számláló

## Ízelítő

Egy szinkron, törölhető 8 bites számláló:

```vhdl
library ieee;
use ieee.std_logic_1164.all;
use ieee.numeric_std.all;

entity counter is
    port (
        clk   : in  std_logic;
        reset : in  std_logic;
        q     : out std_logic_vector(7 downto 0)
    );
end entity;

architecture rtl of counter is
    signal value : unsigned(7 downto 0) := (others => '0');
begin
    process (clk)
    begin
        if rising_edge(clk) then
            if reset = '1' then
                value <= (others => '0');
            else
                value <= value + 1;
            end if;
        end if;
    end process;

    q <= std_logic_vector(value);
end architecture;
```

*(Ez a kódrészlet ehhez az oldalhoz készült; a jegyzet saját példái a PDF-ben vannak.)*

## Próbáld ki FPGA nélkül

A [GHDL](https://ghdl.github.io/ghdl/) szabad szimulátor, a [GTKWave](https://gtkwave.sourceforge.net/)
pedig megjeleníti a jelalakokat:

```bash
sudo apt install ghdl gtkwave

ghdl -a counter.vhd counter_tb.vhd     # elemzés
ghdl -e counter_tb                     # összeállítás
ghdl -r counter_tb --vcd=wave.vcd --stop-time=1us
gtkwave wave.vcd
```

A `counter_tb` a saját test bencsed; a megírását a 4.4. fejezet mutatja be.

## Licenc

A jegyzet a szövege szerint a GNU Free Documentation License, a benne lévő forráskód a GNU GPL 3 alatt
használható. A repóban [MIT licenc](LICENSE) is található.
