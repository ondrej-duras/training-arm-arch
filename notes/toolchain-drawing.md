<svg xmlns="http://w3.org" viewBox="0 0 820 230" width="820" height="230">
  <defs>
    <marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#475569"/>
    </marker>
    <style>
      .box { fill: #f8fafc; stroke: #334155; stroke-width: 2; rx: 6; }
      .title { font-family: monospace; font-size: 15px; font-weight: bold; fill: #0f172a; text-anchor: middle; }
      .cmd { font-family: monospace; font-size: 13px; fill: #2563eb; text-anchor: middle; font-weight: bold; }
      .desc { font-family: sans-serif; font-size: 13px; fill: #334155; text-anchor: middle; }
      .line { stroke: #475569; stroke-width: 2; fill: none; }
    </style>
  </defs>

  <!-- Horný riadok: Hlavný pipeline -->
  <rect x="20" y="25" width="130" height="40" class="box"/>
  <text x="85" y="50" class="title">zdroják.s</text>

  <line x1="150" y1="45" x2="230" y2="45" class="line" marker-end="url(#arrow)"/>
  <text x="190" y="35" class="cmd">(as)</text>

  <rect x="235" y="25" width="120" height="40" class="box"/>
  <text x="295" y="50" class="title">objekt.o</text>

  <line x1="355" y1="45" x2="535" y2="45" class="line" marker-end="url(#arrow)"/>
  <text x="445" y="35" class="cmd">(ld + linker.ld)</text>

  <rect x="540" y="25" width="150" height="40" class="box" style="fill: #eff6ff; stroke: #2563eb;"/>
  <text x="615" y="50" class="title">firmware.elf</text>

  <!-- Vetvenie z firmware.elf -->
  <path d="M 615 65 L 615 105" class="line"/>
  <path d="M 270 105 L 740 105" class="line"/>

  <!-- Ľavá vetva -->
  <line x1="270" y1="105" x2="270" y2="145" class="line" marker-end="url(#arrow)"/>
  <text x="270" y="170" class="cmd">(objdump -d)</text>
  <text x="270" y="192" class="desc">Kontrola kódu</text>

  <!-- Stredná vetva -->
  <line x1="530" y1="105" x2="530" y2="145" class="line" marker-end="url(#arrow)"/>
  <text x="530" y="170" class="cmd">(objcopy -O hex)</text>
  <text x="530" y="192" class="desc">Pre reálny HW</text>

  <!-- Pravá vetva -->
  <line x1="740" y1="105" x2="740" y2="145" class="line" marker-end="url(#arrow)"/>
  <text x="740" y="170" class="cmd">(gdb)</text>
  <text x="740" y="192" class="desc">Ladenie v Renode</text>
</svg>



