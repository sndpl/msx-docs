# CURSUS CLOCK-KIJKEN, de clock-chip nader bekeken.

Dat de  clock-chip in de MSX  gebruikt wordt om de tijd in bij
te houden,  zullen de meeste mensen wel kunnen gokken, maar er
schuilt heel wat meer achter die "32 bytes S-RAM".

## DE TIJD

De tijd,  want dat is  toch waarvoor  men de  klokchip meestal
zal  gebruiken.  In BASIC  is  dat  niet  zo'n  probleem,  een
simpele GET TIME helpt de BASIC-er wel aan de juiste tijd, ter-
wijl onder een DOS  omgeving een  BDOS call naar $002C ook het
probleem  wel  uit de  wereld  helpt.  In  een  BASIC omgeving
wellicht  makkelijk,  maar in machinetaal wordt het  echter al
een stuk moeilijker, tenzij men natuurlijk naar  dezelfde BDOS
call grijpt,  maar  hoe zit het eigenlijk met alle andere infor-
matie in de clock-chip??

## DE OPBOUW

```
De  opbouw van  de clock-chip  doet ietwat  vreemd aan,  in de
eerste plaats staat de  data al niet in echt S-RAM,  en is het
geheel niet opgedeeld in bytes, hetgeen de aanhalingstekentjes
in de inleiding verklaart. Eigenlijk is de clock-chip verdeeld
in 4 blokken van 16 vierbits registers. Nybble werk dus, YUK!!
```

Gelukkig voorziet het BIOS in een routine om de clock-chip uit
te lezen, hetgeen de minder ervaren programmeurs weer een paar
uur scheelt. Dus, 64 nybbles om alle data in op te slaan, maar
waar staat  dan wat?  Dat was het  eerste probleem  waar ik op
stuitte bij mijn speurtocht door de clock-chip. Over de eerste
twee blokken,  die voor de tijd &  datum gebruikt worden,  was
nog wel  informatie  te vinden.  Over de  laatste twee blokken
echter, was niets te vinden. Nu is het ongetwijfeld zo dat wel
in een of ander technical-databook deze informatie staat, maar
via 'normale' wegen, bleek het niet makkelijk om deze informa-
tie te achterhalen.  Mij is dit dan ook  alleen gelukt via het
befaamde "trial & error" proces, waarbij de nadruk toch wel op
error lag...

NYBBLE WERK...

Vierenzestig nybbles dus, die via de de BIOS routine $01F5 uit
de SUB-ROM te lezen zijn. De nybbles waarin de data staat bom-
barderen we maar even tot registers, en dan zijn er dus nog de
vier blokken die te selecteren zijn. De eerste twee blokken wa-
ren dus voor de tijd en datum, de overige twee voor de instel-
lingen van BASIC. Als invoer heeft de BIOS routine in register
C "twee variabelen" nodig.  In bit 4 & 5 van  register C staat
welk blok  we wensen  te lezen, 0-3 dus.  In bit 0-3 staat dus
het registernummer 0-15. Als output komt de routine met in reg
A het gelezen  nybble.  De laaste 4  bits dienen  genegeerd te
worden. Maak deze dus maar voor het  gemak 0. En dan nu dus de
tabel,  die ik zoals gezegd heb moeten  uitvogelen door domweg
wat te proberen.  Van 3 reg's ben ik niet te weten gekomen wat
hun functie is, en de laatste 3 registers zijn voor intern ge-
bruik  waar men dus niets aan heeft.  Het enige dat ik er van
weet is dat het respectievelijk de MODE, TEST en RESET regis-
ters zouden moeten zijn, hun functie is mij onduidelijk.

```
REG     │ block 0    │ BLOCK 1    │ BLOCK 2    │ BLOCK 3    │
────────┼────────────┼────────────┼────────────┼────────────┤
$00     │ SEC 2      │ ONGEBRUIKT │ -ONBEKEND- │ STRING I.D │
$01     │ SEC 1      │ ONGEBRUIKT │ ADJUST   X │ CHR0    LN │
$02     │ MIN 2      │ MIN 2 (AL) │ ADJUST   Y │ CHR0    HN │
$03     │ MIN 1      │ MIN 1 (AL) │ -ONBEKEND- │ CHR1    LN │
$04     │ UUR 2      │ UUR 2 (AL) │ WIDTH   LN │ CHR1    HN │
$05     │ UUR 1      │ UUR 1 (AL) │ WIDTH   HN │ CHR2    LN │
$06     │ DAG V WEEK │ DAG V WEEK │ VOOR KLEUR │ CHR2    HN │
$07     │ DAG 2      │ DAG 2 (AL) │ ACHT KLEUR │ CHR3    LN │
$08     │ DAG 1      │ DAG 1 (AL) │ RAND KLEUR │ CHR3    HN │
$09     │ MAAND 2    │ ONGEBRUIKT │ SCREEN SET │ CHR4    LN │
$0A     │ MAAND 1    │ 12/24 UURS │ "BEEP"INFO │ CHR4    HN │
$0B     │ JAAR 2     │ SCHRIKKELJ │ LOGO KLEUR │ CHR5    LN │
$0C     │ JAAR 1     │ ONGEBRUIKT │ -ONBEKEND- │ CHR5    HN │
$0D     │ MODE------ │ MODE------ │ MODE------ │ MODE------ │
$0E     │ TEST------ │ TEST------ │ TEST------ │ TEST------ │
$0F     │ RESET----- │ RESET----- │ RESET----- │ RESET----- │
────────┼────────────┼────────────┼────────────┼────────────┤
```

Ervaren ML-programmeurs  kunnen hiermee uit  de voeten,  voor
het geval dat er echter nog  het een en ander  onduidelijk is
zal ik alles even apart behandelen.

## NOG EENS DE TIJD

Zoals in de tabel  te zien is komen  sommige variabelen  voor
met een 1 en een 2 erachter. Dit zijn dus Binairy Coded Deci-
mals. Voor diegenen die niet weten wat dit inhoud; Gewoon het
eerste getal, dat het tweede cijfer voorstelt,  met 10 verme-
nigvuldigen en de andere nybble  erbij optellen.  Overal waar
LN en HN staat bedoel ik HighNybble en LowNybble, wat dat in-
houd behoeft naar  ik aanneem  geen uitleg.  Van de registers
waar -ONBEKEND- staat heb  ik simpelweg de  functie niet  van
kunnen achterhalen.Mocht iemand wel weten waar deze registers
(paren) voor dienen, of mocht  iemand andere onvolkomendheden
in de tabel  ontdekken, dan wordt  het zeer op  prijs gesteld
als die persoon ons hiervan op de hoogte stelt. -Xela?-
(NvdR: en jij optimist meent dat daar iemand op reageert?)

## ANDERE OPSLAG METHODEN

Een uitzondering is bijvoorbeeld al het jaartal, dit wordt ge
vormd door (JAAR2\*10)+8  en de andere nybble.  De offset voor
het jaar is dus eigenlijk 1980.

Dag v week is simpelweg de dag van de week.

12/24Uurs geeft aan of de 12uurs klok  of de 24uurs klok door
de gebruiker is ingesteld.

Schrikkelj is een tellertje voor intern gebruik waar wordt
bijgehouden of we wel of niet met een schrikkeljaar te maken
hebben. Deze is overigens 2 bits lang.

De ADJUST X & Y zijn de waarden  die we in BASIC met  het SET
ADJUST commando kunnen instellen. Hierbij gaat het om 2-compl
nybbles.

De registers WIDTH tm RAND KLEUR spreken voor zich.

Dan komt er een register dat volledig uit losse bits is opge-
bouwd.  Bit0: Functie toesten                 (0:uit  1:aan )
Bit1: Key Klick                       (0:uit  1:aan )
Bit2: Type printer                    (0:MSX  1:IBM )
Bit3: Standaard Baudrate              (0:1200 1:2400)
Bij gebrek aan een betere naam noem ik dit maar "SCREEN SET".

```
Dan het register met de BEEP informatie:   Bit 0-1: Type BEEP
                                           Bit 2-3: Volume /4
```

Vervolgens het register dat de  kleur van het MSX-logo bij de
reset routine representeerd.

Het register dat ik STRING-ID heb genoemd heeft betrekking op
de daarop volgende  registers.  STRING-ID bepaald  de functie
van de daarop volgende STRING. De STRING kan namelijk PROMPT,
TITLE & PASSWORD zijn. Bij resp. 1,0 & 2 voor STRING-ID.

De rest van de registers zijn dus gereserveerd voor de STRING
die door STRING-ID een functie had gekregen.

En dan hebben we zo'n beetje alle registers gehad. Waarmee de
clock-chip dus ook zo'n beetje afgehandeld zou mo
