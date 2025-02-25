<dl>
  <dt>ADSR</dt>
  <dd>Koncept tzv. obálky přehrávaného zvuku, která jeho životní cyklus dělí na čtyři fáze:
    <ol>
      <li>Attack: čas od aktivace zvuku (stisku klávesy) do docílení plné hlasitosti</li>
      <li>Decay: čas od docílení plné hlasitosti do snížení na Sustain-level</li>
      <li>Sustain: období držení klávesy, během kterého je zvuk přehráván na Sustain-level</li>
      <li>Release: čas od deaktivace zvuku (uvolnění klávesy) do nulové hlasitosti</li>
    </ol>
    Konfigurace ADSR obálky je nedílnou součástí téměř všech elektronických nástrojů.
  </dd>

  <dt>Aftertouch</dt>
  <dd></dd>

  <dt>Arp(eggiator)</dt>
  <dd>Koncept hraní jednotlivých částí vícezvuku sériově, přestože jsou aktivovány paralelně. Obdoba <em>vybrnkávání</em> drženého akordu. Pořadí tónů je dáno nastavením arpeggiatoru &ndash; zpravidla vzestupně, sestupně či nahodile.</dd>

  <dt>Attack</dt>
  <dd>Čas od aktivace zvuku k dosažení jeho plné hlasitosti. Typicky se udává v milisekundách. Nulový Attack zpravidla není žádoucí, neboť rázový skok nula→plno vytváří nepříjemné lupnutí.</dd>

  <dt>Automation</dt>
  <dd>Koncept změny parametrů zvukového systému v čase, kdy krom hudebních dat (události typu <em>note_on(note, velocity)</em>) jsou zaznamenenávány také metadata (události typu <em>změna frekvence LFO</em>, <em>rekonfigurace ADSR</em> a podobně).</dd>

  <dt>Bar</dt>
  <dd>Takt. Zpravidla se uvažuje čtyřčtvrťový, tj. za minutu jich je BPM/4.</dd>

  <dt>BPM</dt>
  <dd>Beats Per Minute, tj. počet dob za minutu. Většinou se pohybuje v rozpětí od 60 do 180. Píseň s rychlostí 120 BPM má půl vteřiny mezi dvěma dobami.</dd>

  <dt>Choke</dt>
  <dd>Ztišení ostatních zvuků v okamžiku aktivace jiného. Nejčastěji se objevuje u bicích.</dd>

  <dt>Comp(ressor)</dt>
  <dd>Zvuková komponenta, která snižuje hlasitost signálu, pokud překročí danou mez. Kompresor je řízen <em>kompresním poměrem</em>, který říká, kolikanásobně bude zeslaben zvuk převyšující prahovou hodnotu. Extrémní případ kompresoru je Limiter.
  Použití kompresoru vyrovnává úroveň hlasitosti a zvětšuje Headroom, tj. dovoluje následně výraznější zesílení celého zvuku.
</dd>

  <dt>Decay</dt>
  <dd>Čas, během kterého klesne zvuk z plné síly (Attack) do dlouhodobé úrovně (Sustain-level). Je smysluplný jen pro zvuky, které mají Sustain-level nižší, než plnou hlasitost.</dd>

  <dt>Delay</dt>
  <dd>Efekt způsobující ozvěnu, tj. opakované přehrání generovaného zvuku. Může být opakovaná, s klesající hlasitostí, modulovaná a podobně.</dd>

  <dt>Drone</dt>
  <dd>Dlouho držený zvuk či souzvuk určený k obohacení výsledné skladby. Může nepřerušeně přetrvávat i několik taktů. Typický bývá tišší, než hlavní melodie.</dd>

  <dt>Dry/Wet</dt>
  <dd>Zvukové efekty (filtry, modulátory, kompresory, ...) na výstupu mixují původní zvuk (nazývaný <em>dry</em>) se zvukem upraveným (nazývaným <em>wet</em>). Poměr těchto dvou komponent (v procentech) se označuje jako dry/wet. 100% znamená jen zvuk upravený, 0% znamená zvuk původní (tedy efekt je fakticky deaktivován).</dd>

  <dt>EDM</dt>
  <dd>Electronic Dance Music &ndash; instrumentální hudba, charakteristická elektronickou produkcí, důrazem na rytmus, minimálním množství harmonie (akordů) a častým opakováním posloupností jednoho či více taktů.</dd>

  <dt>Filter</dt>
  <dd>Zvuková komponenta, která má za úkol odstranit některé frekvence. Nejčastější varianty:
    <ul>
      <li>Low-pass Filter: ořízne frekvence vyšší, než je zadaný práh</li>
      <li>High-pass Filter: ořízne frekvence nižší, než je zadaný práh</li>
      <li>Band-pass Filter: zachová pouze frekvence poblíž zadané centrální hodnoty</li>
    </ul>
  </dd>

  <dt>Gate</dt>
  <dd>Mechanismus aktivace zvuku, kdy je tento přehráván jen v době trvání nějakého aktivačního mechanismu (např. držené klávesy). Opakem je Trigger.</dd>

  <dt>Groove</dt>
  <dd></dd>

  <dt>Harmony</dt>
  <dd>Skladba zvuků za účelem tvorby akordů, skladba akordů za účelem tvorby libozvučné posloupnosti. V elektronické hudbě se harmonií myslí především doprovod, tj. vícezvuk tvořící pozadí k hlavní melodické lince.</dd>

  <dt>Headroom</dt>
  <dd>Rozpětí hlasitosti mezi nejsilnějším hudebním signálem a stropem přenosového média. Pokud má zvuk malý Headroom, při jeho zesílení dojde k (zpravidla nechtěnému) ořezu (clipping).</dd>

  <dt>Key</dt>
  <dd>Tónina.</dd>

  <dt>LFO</dt>
  <dd>Low Frequency Oscillator &ndash; nízkofrekvenční oscilátor (jednotky až desítky hertzů). Používá se jako zdroj periodické modulace (hlasitosti, frekvence, filtru, kompresního poměru, ...).</dd>

  <dt>Limiter</dt>
  <dd>Zvuková komponenta, která omezuje sílu signálu tak, aby nepřekročila zadaný práh. Jedná se o speciální případ Compressoru s kompresním poměrem <em>jedna ku nekonečnu</em>.</dd> 

  <dt>Melody</dt>
  <dd></dd>

  <dt>Modulation</dt>
  <dd></dd>

  <dt>Oscillator</dt>
  <dd></dd>

  <dt>Quantization</dt>
  <dd></dd>

  <dt>Release</dt>
  <dd>Dozvuk, tj. čas, během kterého dojde ke ztišení zvuku po jeho deaktivaci. Nulový Release zpravidla není žádoucí, neboť rázový skok plno→nula vytváří nepříjemné lupnutí.</dd>

  <dt>Resonance</dt>
  <dd></dd>

  <dt>Reverb</dt>
  <dd></dd>

  <dt>Sample</dt>
  <dd></dd>

  <dt>Sample chopping/slicing</dt>
  <dd></dd>

  <dt>Saw</dt>
  <dd>Nebo <em>sawtooth</em>. Tvar vlny generované oscilátorem. Jde o periodickou <em>zubatou</em> funkci, která reprezentuje ostřejší barvu zvuku (zejména v porovnání s hladkou sinusoidou).</dd>

  <dt>Sequencer</dt>
  <dd>Software, jehož úkolem je koordinovat přehrávání jednotlivých zvukových prvků v čase. Jeho hlavním prvkem je časová osa, do které je možné vkládat události související s přehráváním ("teď hraj tón C3"). Sequencer sám většinou nezodpovídá za výsledný zvuk; jeho výstupem jsou formalizované události typu MIDI, CV/Gate a podobně.</dd>

  <dt>Sidechaining</dt>
  <dd></dd>

  <dt>Sine</dt>
  <dd>Nejběžnější tvar vlny generované oscilátorem &ndash; sinusoida.</dd>

  <dt>Sustain</dt>
  <dd>Hlasitost, na kterou zvuk necháme poklesnou po dosažení maxima, tj. v čase Attack+Decay. Pokud je Sustain roven maximální hlasitosti, pak výslednou obálku tvoří jen Attack-Release.</dd>

  <dt>Synth</dt>
  <dd>Tvorba zvuku pomocí syntézy, nejčastěji skládáním a kombinováním oscilátorů a efektů. Protipólem syntézy je Sample.</dd>

  <dt>Tap tempo</dt>
  <dd></dd>

  <dt>Trigger</dt>
  <dd>Mechanismus aktivace zvuku, kdy je tento přehráván na základě jednorázového vstupního impulsu (např. stisk tlačítka). Opakem je Gate.</dd>

  <dt>Velocity</dt>
  <dd>Síla úderu/úhozu. Ve většině případů olivňuje hlasitost generovaného zvuku, ale může sloužit jako zdroj modulace pro jiné atributy (filtr, LFO a další).</dd>

</dl>