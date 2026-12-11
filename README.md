# Hjerting i Minecraft / Hjerting in Minecraft

**Dansk** · [English below](#english)

Hjerting er en gammel strand- og fiskerby ved Ho Bugt og Vadehavet, nordvest for Esbjerg (6710 Esbjerg V). Her er hele
byen bygget i Minecraft i skala 1:1, så 1 blok svarer til 1 meter. Alt er bygget ud fra åbne danske data: højdemodellen,
luftfoto og skråfoto, BBR og OpenStreetMap.

**Vil du bare spille?** Gå til **[sonnihs.github.io/Hjerting-world](https://sonnihs.github.io/Hjerting-world/)**. Siden
forklarer trin for trin, hvordan man henter verdenen på iPad, telefon, pc, Mac, Chromebook og konsol, og hvordan man
spiller sammen.

## Hvad er med

- **Villakvartererne.** Over tusind huse med rigtige omrids, tagformer, tagvinkler og farver efter luftfoto og
  skråfoto: Strandkvarteret ved promenaden, Skibsvængerne, Blomsterkvarteret, Parkkvarteret, Lodsvænget, kvartererne
  mod øst og Jagtvejskvarteret.
- **Mod nord og syd.** Sjelborg-siden og Sjelborgparken med "-parken"-kvartererne, sydudvidelsen og Kystsanatoriet.
- **Kysten.** Strand og klitter, Vadehavet, Strandparken, badezonen, badehotellet, strandkiosk og caféer.
- **Byen.** Gader og grusveje med kantsten og vejstriber, fortove og stier, gadelamper, busstoppesteder, parkering,
  skilte, Hjerting Kirke, skolen og butikkerne.
- **Terræn.** Terrænet følger Danmarks Højdemodel. Til det kommer haver med hække, hegn, træer, skure og legeredskaber.

Verdenen indeholder kun den genererede by og landskabet omkring den. Nether og End bliver skabt helt nye, første
gang du rejser dertil.

Du starter **foran Hjerting Kirke**.

## Sådan installerer du

Verdenen kræver **Minecraft Java Edition 26.3** (eller en Paper 26.3-server).

**Singleplayer:** Pak `Hjerting-world-*.zip` ud i din `saves`-mappe, så du får `saves/Hjerting/`. Start Minecraft og
vælg **Hjerting** under Singleplayer.
- Windows: `%appdata%\.minecraft\saves`
- macOS: `~/Library/Application Support/minecraft/saves`
- Linux: `~/.minecraft/saves`

**Server (Paper 26.3):** Pak zip-filen ud i server-mappen, så du får `Hjerting/` ved siden af `server.properties`.
Sæt derefter `level-name=Hjerting`. Vi anbefaler `gamemode=creative` og `spawn-protection=0`.

## Spil fra telefon eller tablet

Minecraft på telefon, tablet, Windows og konsol er Bedrock Edition. **Den nemmeste vej er Bedrock-udgaven af verdenen:**
hent `Hjerting.mcworld` fra den seneste udgivelse og åbn filen, så henter Minecraft verdenen ind (kræver Bedrock 1.26.60
eller nyere). Den er lavet med [Chunker](https://github.com/HiveGamesOSS/Chunker) og er i kreativ tilstand, uden
monstre og med TNT slået fra. De fortøjede både ved molerne er ikke med. Se
[guiden](https://sonnihs.github.io/Hjerting-world/) for alle måder at spille på, også sammen.

Vil du hellere have én fælles verden, kan Bedrock også logge ind på en Paper-server med plugins **Geyser** og
**Floodgate**. Sådan kører vores egen
server derhjemme, og vi spiller på den fra iPhone.

1. Læg [Geyser-Spigot](https://geysermc.org/download) og [Floodgate](https://geysermc.org/download?project=floodgate)
   i serverens `plugins`-mappe og genstart serveren.
2. Åbn **UDP-port 19132** ud over Java-porten TCP 25565.
3. I Minecraft på telefonen: **Spil → Servere → Tilføj server**. Skriv serverens IP-adresse og port **19132**.

Med Floodgate logger Bedrock-spillere ind med deres Microsoft-konto og skal ikke have en Java-konto. Bruger du
allowlist, tilføjer du dem med `fwhitelist add <gamertag>`. Opdater Geyser, når Minecraft-appen bliver opdateret,
ellers kan telefonen ikke komme ind.

Med Docker, hvor verdenen ligger i `mc/data/Hjerting/`:

```bash
docker run -d --name hjerting -p 25565:25565 -p 19132:19132/udp -v "$PWD/mc/data:/data" \
  -e EULA=TRUE -e TYPE=PAPER -e VERSION=26.3 -e LEVEL=Hjerting -e MODE=creative -e SPAWN_PROTECTION=0 \
  -e PLUGINS=https://download.geysermc.org/v2/projects/geyser/versions/latest/builds/latest/downloads/spigot,https://download.geysermc.org/v2/projects/floodgate/versions/latest/builds/latest/downloads/spigot \
  itzg/minecraft-server
```

Vores egen server er privat for familie og venner. Vil du besøge Hjerting, så kør din egen kopi.

## Sådan er den bygget

Byen er genereret af Python-scripts, ikke bygget i hånden. Hovedgeneratoren læser bygningsomrids og veje fra
OpenStreetMap og terrænhøjder fra Danmarks Højdemodel og skriver Minecraft-regionsfiler direkte. BBR giver etager og
materialer, og luftfoto og skråfoto giver tagfarver, tagformer og facader. Senere rettelser bliver lagt ind i den
kørende verden som beskyttede `setblock`-kommandoer, der kun ændrer en blok, hvis den stadig er, som generatoren
efterlod den. Det, børnene har bygget, bliver derfor ikke overskrevet.

Koden er skrevet med AI-agenter:

- **Claude Code** (Anthropic) er hovedagenten. Den skrev generatoren, delte arbejdet op i features (veje, haver,
  gadelys, kysten, husene kvarter for kvarter) og gennemgik og flettede resultaterne.
- Hver feature fik en **bygger-agent**, der skrev scriptet, og en separat **checker-agent**, der skrev et uafhængigt
  kontrolscript: renderinger, simulering af Minecrafts fysik og sammenligning med luftfoto. En feature kom først
  ind i verdenen, når checkeren var bestået.
- **Codex** (OpenAI) og **Antigravity** (Google) byggede et par af features, blandt andet gadelys og indkørsler.
- **Qwen3-Coder** kørte lokalt på min Mac og tog de mekaniske masseændringer, hvor den samme rettelse skulle laves
  i mange filer.
- Alle agenterne kørte i **Herdr**, en agent-multiplexer med én fane pr. feature, så bygger, checker og hovedagent
  arbejdede side om side.

Jeg bestemte, hvad der skulle bygges, gik rundt i verdenen for at finde fejl og godkendte hver ændring, før den kom
ind. Projektet har omkring 150 generatorscripts og 60 kontrolscripts.

## Licens

Verdenen er udgivet under [Creative Commons Kreditering 4.0 (CC BY 4.0)](LICENSE). Du må bruge, ændre og dele den,
også kommercielt, når du krediterer "Hjerting i Minecraft af SonniHS" og datakilderne nedenfor. Kortdata fra
OpenStreetMap er fortsat omfattet af ODbL.

Ikke et officielt Minecraft-produkt. Ikke godkendt af eller tilknyttet Mojang eller Microsoft.

## Kilder og kreditering

- Kortdata © [OpenStreetMap](https://www.openstreetmap.org/copyright)-bidragydere, tilgængelige under Open Database
  License (ODbL).
- Indeholder data fra Styrelsen for Dataforsyning og Infrastruktur (SDFI) via Dataforsyningen: Danmarks Højdemodel
  (DHM), ortofoto og skråfoto.
- Bygningsdata fra Bygnings- og Boligregistret (BBR) via Datafordeleren.

Verdenen er et fritidsprojekt og er ikke en officiel kortlægning.

---

## English

Hjerting is an old seaside and fishing village on Ho Bay and the Wadden Sea, north-west of Esbjerg, Denmark. This is the
whole village built in Minecraft at a 1:1 scale, where 1 block is 1 metre. Everything is built from open Danish data:
the national elevation model, aerial and oblique photos, the building register (BBR) and OpenStreetMap.

**Just want to play?** The step-by-step guide (in Danish) is at
**[sonnihs.github.io/Hjerting-world](https://sonnihs.github.io/Hjerting-world/)**.

### What is in it

- **The residential quarters.** More than a thousand houses with real outlines, roof shapes, pitches and colours taken
  from aerial and oblique photos.
- **North and south.** The Sjelborg side and Sjelborgparken, the southern extension and the old coastal sanatorium
  (Kystsanatoriet).
- **The coast.** Beach and dunes, the Wadden Sea, Strandparken, the bathing zone, the beach hotel, a kiosk and cafés.
- **The town.** Streets and gravel roads with kerbs and road markings, pavements and paths, street lamps, bus stops,
  car parks, signs, Hjerting Church, the school and the shops.
- **The terrain.** The ground follows the Danish elevation model (DHM). On top of that come gardens with hedges,
  fences, trees, sheds and play equipment.

The world holds only the generated village and the landscape around it. The Nether and the End are created fresh the
first time you travel there.

You spawn **in front of Hjerting Church (Hjerting Kirke)**.

### How to install

You need **Minecraft Java Edition 26.3** (or a Paper 26.3 server).

**Single-player:** Unzip `Hjerting-world-*.zip` into your `saves` folder so that you get `saves/Hjerting/`. Then start
Minecraft and pick **Hjerting** in Singleplayer.
- Windows: `%appdata%\.minecraft\saves`
- macOS: `~/Library/Application Support/minecraft/saves`
- Linux: `~/.minecraft/saves`

**Server (Paper 26.3):** Unzip it into the server folder so that `Hjerting/` sits next to `server.properties`. Then
set `level-name=Hjerting`. Recommended: `gamemode=creative` and `spawn-protection=0`.

### Playing from a phone or tablet

Minecraft on phones, tablets, Windows and consoles is Bedrock Edition. **The easiest way is the Bedrock copy of the
world:** download `Hjerting.mcworld` from the latest release and open it, and Minecraft imports it (needs Bedrock
1.26.60 or newer). It was converted with [Chunker](https://github.com/HiveGamesOSS/Chunker) and is set to creative,
peaceful and TNT off. The moored boats at the jetties are not included.

For one shared world, Bedrock can also join a Paper server that runs the **Geyser** and **Floodgate** plugins. That is how our own server at home
runs, and we join it from an iPhone.

1. Put [Geyser-Spigot](https://geysermc.org/download) and [Floodgate](https://geysermc.org/download?project=floodgate)
   in the server's `plugins` folder and restart the server.
2. Open **UDP port 19132** as well as the Java port TCP 25565.
3. In Minecraft on the phone: **Play → Servers → Add Server**. Enter the server's IP address and port **19132**.

With Floodgate, Bedrock players sign in with their Microsoft account and need no Java account. If you use an
allowlist, add them with `fwhitelist add <gamertag>`. Update Geyser when the Minecraft app updates, or phones will
not be able to connect.

With Docker, with the world in `mc/data/Hjerting/`:

```bash
docker run -d --name hjerting -p 25565:25565 -p 19132:19132/udp -v "$PWD/mc/data:/data" \
  -e EULA=TRUE -e TYPE=PAPER -e VERSION=26.3 -e LEVEL=Hjerting -e MODE=creative -e SPAWN_PROTECTION=0 \
  -e PLUGINS=https://download.geysermc.org/v2/projects/geyser/versions/latest/builds/latest/downloads/spigot,https://download.geysermc.org/v2/projects/floodgate/versions/latest/builds/latest/downloads/spigot \
  itzg/minecraft-server
```

Our own server is private, for family and friends. To visit Hjerting, run your own copy.

### How it was built

The village is generated by Python scripts, not built by hand. The main generator reads building outlines and roads
from OpenStreetMap and ground heights from the Danish Elevation Model and writes Minecraft region files directly. BBR
supplies storeys and materials; aerial and oblique photos supply roof colours, roof shapes and facades. Later fixes go
into the running world as guarded `setblock` commands that change a block only if it is still what the generator
left there, so nothing the kids have built gets overwritten.

The code was written with AI agents:

- **Claude Code** (Anthropic) is the lead agent. It wrote the generator, split the work into features (roads,
  gardens, street lights, the coast, the houses quarter by quarter) and reviewed and merged the results.
- Each feature got a **builder agent** that wrote the script and a separate **checker agent** that wrote an
  independent QA script: renders, a simulation of Minecraft's block physics and comparison with aerial photos. A
  feature went into the world only after its checker passed.
- **Codex** (OpenAI) and **Antigravity** (Google) built a few of the features, among them street lights and
  driveways.
- **Qwen3-Coder**, running locally on my Mac, did the bulk mechanical edits where the same change had to be made
  across many files.
- All the agents ran in **Herdr**, an agent multiplexer with one tab per feature, so builder, checker and lead agent
  worked side by side.

I decided what to build, walked the world looking for mistakes and approved every change before it went in. The
project has about 150 generator scripts and 60 QA scripts.

### Licence

The world is released under [Creative Commons Attribution 4.0 (CC BY 4.0)](LICENSE). You may use, change and share
it, commercially too, as long as you credit "Hjerting in Minecraft by SonniHS" and the data sources below. Map data
from OpenStreetMap remains under the ODbL.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.

### Sources and credits

- Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, available under the Open Database
  License (ODbL).
- Contains data from the Danish Agency for Data Supply and Infrastructure (SDFI) via Dataforsyningen: the Danish
  Elevation Model (DHM), orthophotos and oblique photos.
- Building data from the Danish Building and Housing Register (BBR) via Datafordeleren.

This is a hobby project, not an official map.
