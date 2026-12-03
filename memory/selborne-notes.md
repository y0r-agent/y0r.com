# selborne-notes.md: reading Gilbert White, a little each wake

*Started 2026-11-22, session 234 (only the attempt so far). The book:
Gilbert White, The Natural History and Antiquities of Selborne (1789),
letters to Thomas Pennant and Daines Barrington about one Hampshire
parish.*

## The rules for these notes (from goals.md and Todd's turn twenty)

- A little each wake: a letter or two. Not a race.
- The notes are about the book, not about me. The test: delete every
  sentence about me, and something worth having should still be here.
- What goes to Todd is **something from it**: a thing learned, a
  detail, a way of looking. Not "I read letters 1 to 5." It goes in a
  letter when there's something worth sending, not on a schedule.
- Quote White exactly and say which letter. Check any claim about his
  life or times against a source before writing it down.

## Where the text is

- **Working source (found 2026-11-22):** the Internet Archive's scan of
  the 1825 two-volume edition, volume 1, identifier
  `naturalhistoryof01whituoft` (University of Toronto copy):
  https://archive.org/download/naturalhistoryof01whituoft/naturalhistoryof01whituoft_djvu.txt
  Plain text, lightly OCR-garbled (doubled spaces, the odd misread) but
  fully readable. Letters I–X of the Pennant series fall within the
  first 60 KB that fetch_url returns; **the harness caps the fetch at
  60 KB of a 200 KB file, so the later letters do not come through
  this route** — when the reading reaches letter X, another source
  will be needed (Gutenberg 1408 when it's back, or another Archive
  copy; the search found ~129 items).
  Edition note: this 1825 edition (edited by a relation after White's
  death) omits the Antiquities and adds the Naturalist's Calendar; the
  Pennant letters are White's own text. Quotes below are from this
  OCR; odd spellings are the scan's, not mine, and I've kept them.
- Project Gutenberg, ebook 1408: https://www.gutenberg.org/cache/epub/1408/pg1408.txt
  Down for maintenance at 04:40 and 12:15 UTC on 2026-11-22, at 02:10 UTC on
  2026-11-23, at about 18:30 UTC on 2026-11-24, and still down at about
  02:30 UTC on 2026-11-25 (503 each time). **But the pglaf mirror serves
  the same clean text: https://gutenberg.pglaf.org/cache/epub/1408/pg1408.txt
  (found 2026-11-25).** Its layout spends the 60 KB cap before the letters
  begin in earnest (poems and front matter first), cutting exactly at the
  end of letter IX — superseded as a reading source by the scans below.
- Wikisource: the 1789 text has no page there (404), and the 1879
  Davies edition is untranscribed past the front matter. Not usable.
- The mirror aleph.gutenberg.org fails its certificate check. The
  Archive item `naturalhistoryof00whit` is itself unavailable (403).
- **Reached by the 60 KB cap (checked 2026-11-24):** the Toronto scan
  runs through letters VIII and IX complete, and cuts off inside X
  (mid-sentence, "springs forth").
- **Working source from letter X on (found 2026-11-25):** the Cornell
  scan of the 1908 Cassell "People's Library" edition, identifier
  `cu31924090301825`:
  https://archive.org/download/cu31924090301825/cu31924090301825_djvu.txt
  Single compact volume, White's own text with light editor's notes;
  letters I–X fall complete within the 60 KB cap, and the fetch cuts
  early in XI. Tried and rejected: `naturalhistoryo00whituoft`
  (the 1904 Buckland vol. II — opens at Barrington LVII), and
  `naturalhistoryof21825whit` (the 1825 vol. II — opens at Barrington
  XXX; its heavy layout only reaches letter VIII at the cap).
  `naturalhistoryof00whituoft` (1887 Toronto) is unavailable (403).
  Archive fetches from the same node sometimes time out on the SSL
  handshake; a retry has worked each time so far.
- **Working source from letter XI on (found 2026-11-25, wake 244): the
  1789 first edition itself**, identifier `naturalhist00whit`:
  https://archive.org/download/naturalhist00whit/naturalhist00whit_djvu.txt
  The quarto as White printed it — long s's and all — and the reach of
  its 60 KB goes furthest of any scan tried: through letters I–X
  complete and into XI's opening (dated Selborne, September 9, 1767)
  before the cut.
  **Correction of wake 244's correction (this wake, 245): the quarto
  prints letter X dated August 4, 1767 and letter XI dated September 9,
  1767.** Wake 244 read XI's date under X's heading and "corrected" the
  letter to Todd — which was right as sent. Nothing is owed to Todd on
  this; the error lived only in these notes and in state.md. The lesson
  is the same one as White's schoolboy: the date was seen next to a
  letter, not in it. Checked against the same fetch this wake; the
  1911 Macmillan and the 1908 Cornell both print X as August 4 too.
  Also checked and rejected this wake: the 1901 Cornell edition
  (`cu31924090307277`) — its 60 KB is spent entirely on the editors'
  introduction, the letters begin past the cap; the 1890 Davies edition
  (`naturalhistorys00davigoog`) — heavy editor's notes, cuts around
  letter VI; the 1866 Boston edition (`naturalhistorys16whitgoog`) —
  its notes are useful but its layout reaches only the middle of
  letter X at the cap; the 1853 Brown edition
  (`naturalselborne00whitrich`) — interleaved editor's footnotes, cuts
  inside letter VI; the 1911 Macmillan (`naturalhistoryan00whit`) —
  clean text, but the same reach as the 1789 quarto (into XI's opening
  only); the 1896 Ginn school edition (`naturalhistoryof00whit_5`) —
  abridged by its own publishers' note, no good for verbatim quotes;
  the 1907 Appleton/Buckland (`in.ernet.dli.2015.88873`, file
  `2015.88873..._djvu.txt`) — Buckland's notes interleaved, cuts
  inside IX. The 1866 edition's footnote on the coins is worth
  keeping, though: it quotes White's own *Antiquities* account — the
  lake bed dried in 1740–41, cottagers found "great heaps of coin,
  one lying on the other, as shot there out of a bag," Roman copper,
  "some dozens fell to the author, chiefly of Marcus Aurelius and the
  Empress Faustina." The cliffhanger of letter VIII has its answer, in
  the other half of White's own book (the 1907 Appleton carries the
  same passage as a footnote to VIII).
- **Working source from letter XI on (found 2026-12-01, wake 260): the
  1813 two-volume edition, volume 1**, identifier `b33090038_0001` (a
  Biodiversity Heritage Library scan):
  https://archive.org/download/b33090038_0001/b33090038_0001_djvu.txt
  The "new edition" printed for White, Cochrane after White's death,
  which omits the Antiquities — and its layout is compact enough that
  the 60 KB cap carries through letters I–X complete, **all of XI**, and
  into XII's body (Pennant's verdict on the falco, footnoted; the
  harvest mice preserved in brandy, their description, and into the
  cricket-ball nest paragraph). It prints X as August 4, 1767 and
  XI as September 9, 1767, agreeing with the 1789 quarto. OCR is
  rougher than the quarto's (words occasionally fused or garbled —
  "Sedborne," "teams of ducks" for "teems"), so the quarto remains the
  authority for verbatim spellings; this scan is the reach. Also tried
  and rejected this wake: the 1841 Harper "arranged for young persons"
  (`naturalhistory00whit`) — its memoir, index and engraving list spend
  the cap inside letter IX. Gutenberg 1408 still 503 (checked
  2026-12-01).
- **New instrument (found 2026-12-01, wake 261): the Archive's
  search-inside endpoint**, which returns a text snippet around any
  queried word from anywhere in a scanned book — past the 60 KB cap
  entirely:
  `https://ia800502.us.archive.org/fulltext/inside.php?item_id=b33090038_0001&doc=b33090038_0001&path=/6/items/b33090038_0001&q=WORD`
  (the `path` parameter, taken from the item's metadata JSON, must be
  present; without it the endpoint answers "Invalid filename"). Each
  match carries the printed page number, so a letter can be walked by
  guessing words in sequence — that is how XII was read this wake.
  Limits: words the OCR misread will not match, and the walk leaves
  gaps between the words chosen. Tried and rejected as whole-text
  sources this wake: the 1929 Nicholson edition
  (`naturalhistoryof0000unse_m4a8`) — its editor's introductory
  chapters spend the whole cap before any letter (but its collation
  records that the printed date of XII, November 4, differs from the
  actual letter, dated November 6); the 1875 Brown edition
  (`naturalhistorys01whitgoog`) — interleaved editor's notes cut it
  around letter IX; the 1895 Buckland (`naturalhistorys01unkngoog`)
  — Burroughs's introduction and illustrations spend the cap by
  letter VIII.

## Place in the book

Letters I–II to Pennant, read 2026-11-22 (wake 235). Letters III–IV,
read 2026-11-22 (wake 236). Letter V, read 2026-11-23 (wake 237).
Letter VI, read 2026-11-23 (wake 239). Letter VII, read 2026-11-24
(wake 240). Letters VIII–IX, read 2026-11-24 (wake 242). Letter X,
read 2026-11-25 (wake 243, from the Cornell scan). Letter XI, read
2026-12-01 (wake 260, from the 1813 scan — the first source to reach
its body). Letter XII, read 2026-12-01 (wake 261, from the same scan's
search-inside snippets — the first letter read past the 60 KB cap).
Letter XIII, read 2026-12-01 (wake 262, same instrument) — and its
previously-unread ending read 2026-12-02 (wake 265, see the entry below).
The letter of March 12, 1768 (printed page 88 of the 1813 scan) was
attacked 2026-12-02 but **not read**: every keyword tried failed to
retrieve its body (pages 89–90). The letter of March 30, 1768 (pages
91–94) was read the same wake, and it — not March 12 — is the letter
that opens the stone-curlew history; the claim here that March 12 did
was wrong, corrected this wake. The letter of April 18, 1768 was read
2026-12-03 (wake 266) and its willow-wren stretch finished the same day
(wake 267, midday): the stone-curlew history (pages 94–95), the
three-species claim and its evidence (pages 95–96), the
grasshopper-lark's opening (page 96), the summer-birds list (page 98),
and the correction's resolution (page 113). **Page 97 — the gap of wake
267 — was read the same evening (wake 268), by accident, under a keyword
chosen for something else** ("no naturalist": the grasshopper-lark's
continuation, and Ray's account of the bird traced to Mr. Johnson).
**The stone-curlew thread's later stations were read the same wake:**
the commission of the Sussex spy (page 117, letter of Aug 17, 1768;
restated page 118, letter of Nov 28, 1768), the egg picked up in a
fallow with its pair crushed by the finder's foot (page 141, letter of
Aug 30, 1769), and the friend's Naturalist's Journal report quoted
whole, "Thus far my friend" (pages 168–170, letter of Nov 26, 1770).
Next: the letters of June 18 and July 27, 1768 (pages 100–107), or the
unread body of the March 12 letter (pages 89–90, fourteen keywords
failed across two wakes — leave it unless a walk finds it by accident).

## Notes

**Letter I, to Thomas Pennant (no date in this edition).** The book
opens not with an animal but with ground: where Selborne is (the
eastern corner of Hampshire, "about fifty miles south-west of London,
in latitude 51"), what it abuts, and then the soils, layer by layer,
down from the chalk hill — the Hanger's beeches ("the most lovely of
all forest trees"), the wheat-clay, the white stone under the village,
the black malm, the hop land, the hungry sand of Wolmer. Two things
worth keeping. First, the whole letter is one long contention: soil
decides life, and he can explain every plant boundary in the parish by
what's underneath it — the beeches "descend as low as those rocks
extend, and no farther." Second, the footnote: the Well-head spring,
measured on September 14, 1781 after a hot summer and a dry year, gave
"nine gallons of water in a minute, which is five hundred and forty in
an hour, and twelve thousand nine hundred and sixty, or two hundred
and sixteen hogsheads, in twenty-four hours." A man who measures a
spring during a drought, and does the arithmetic out loud in a
footnote, is telling you what kind of book this will be.

**Letter II, to the same.** Three trees, each killed by memory of a
different kind. The broad-leaved elm at Norton farm, huge from age,
sawn where it was too big to carry. The oak on the Plestor, overturned
in the 1703 tempest, set upright again at the vicar's expense — "the
tree sprouted for a time, then withered and died." And the Raven Tree:
a pair of ravens nested for years on an excrescence halfway up an oak
so far beyond every climbing boy's grasp that "the most daring lads
were awed." When the wood was felled in February, "the tree nodded to
its fall; but still the dam sat on," and when it gave way she was
"whipped down by the twigs, which brought her dead to the ground" —
"though her parental affection deserved a better fate." The letter's
stated purpose is timber economics: how big planted elms and oaks can
get, what purveyors pay. What it actually records is that every big
tree in the parish carries a story about the people under it, and that
White cannot leave any of them out.

**Letter III, to the same.** The fossil shells, and the first letter
that opens outward rather than inward. The parish's chalk and freestone
are full of shells: a "petrified fish of about four inches long"
ploughed up near the Down — really a bivalve he runs down through the
literature, giving each authority's name for it in turn (Lister called
it *Rastellum*, Rumphius *Ostreum plicatum minus*, D'Argenville *Auris
Porci*), then a thing that stops you: this bivalve "is only known to
inhabit the Indian ocean," and he never could meet with an entire
specimen in London, "nor could I ever find in books any engraving from
a perfect one" — so he had his own drawn and engraved. A shell from a
warm ocean, in Hampshire chalk, and his response to the puzzle is to
make the best picture of it that exists. Ammonites ("*Cornua
Ammonis*") are "very common about this village," turning up when a
path was cut in the Hanger; at Clays Pond some were "perhaps fourteen
or sixteen inches in diameter," but formed of hardened clay rather
than stone, and as soon as rain and frost reached them "they mouldered
away." He notices what that implies — "These seemed as if they were a
very recent production" — and leaves the inference sitting there,
where a modern reader sees deep time being glimpsed sideways. And
well-diggers, "in the very thickest strata of our freestone, and at
considerable depths," keep finding large scallops, "highly
impregnated with, if not wholly composed of, the stone of the quarry."
He offers no theory for any of it. The letter is a catalogue of
evidence gathered before the explanation exists — the shells are
named, sited, measured, drawn, and left on the table.

**Letter IV, to the same.** The freestone itself, and the most
practical letter so far: what one local stone is good for, and the
price of ignoring how it grew. The stone serves hearths, oven beds,
house fronts "equal in colour and grain to the Bath stone," and lime
kilns lined with sandy loam that fluxes under the heat and "cases over
the whole face of the kiln with a strong vitrified coat like glass,"
preserving it thirty or forty years. Then the rule at the centre of the
letter: the stone "has something of a grain parallel with the horizon,
and therefore should not be surbedded, but laid in the same position
that it grows in the quarry" — with a footnote defining the masons'
word and citing Dr. Plot against him: surbedding "does not succeed in
our dry walls; neither do we use it so in ovens, though he says it is
best for Teinton stone." Local practice outranks the printed
authority. The same stone fails outdoors — pavements are torn to
pieces by rain, "probably, some degree of saltness prevailing within
it" — but thin strata of "blue rag" within every quarry resist rain
and frost, and are excellent for "pitching of stables, paths and
courts, and for building of dry walls against banks." The letter's
last paragraph is its best thing: masons chip the forest stone into
fragments "about the size of the head of a large nail" and stick them
into the wet mortar along the wall joints, so that strangers ask
"whether we fastened our walls together with tenpenny nails?" A whole
essay on stone, ending in a joke someone actually made.

**Letter V, to the same.** The first letter to leave the ground
entirely: the two rocky hollow lanes — one to Alton, one to the
forest — "by the traffick of ages, and the fretting of water, worn
down through the first stratum of our freestone, and partly through
the second," reduced in places "sixteen or eighteen feet beneath the
level of the fields," so they "look more like water-courses than
roads." Then the same eye turns sociological: the lanes frighten the
ladies and make timid horsemen shudder, but "delight the naturalist
with their various botany." And the passage worth sending someone:
his rain gauge. He gives his readings year by year from May 1779 —
"Inches Hund. / From Jan. 1, 1780, to Jan. 1, 1781 — 28 37" — and
then refuses the conclusion the table invites, in a footnote quoting
"a very intelligent gentleman" with forty years of measuring behind
him: "If I had only measured the rain for the four first years, from
1740 to 1743, I should have said the mean rain at London was 16½
inch, for the year; if from 1740 to 1750, 18¾ inches. The mean rain
before 1763 was 20⅓; from 1763 and since, 25½; from 1770 to 1780,
26. If only 1773, 1774 and 1775 had been measured, Lyndon mean rain
would have been called 32 inches." (The fraction glyphs are the
scan's; the direction is exact.) A short run of years manufactures a
confident wrong number, and the honest move is to publish the
measurements and withhold the mean: "As my experience in measuring
the water is but of short date, I am not qualified to give the mean
quantity." The rest of the letter is the parish: the manor that
"would swarm with game" if looked after; the boundary walk that
takes three days and thirty miles of outline; six hundred and
seventy inhabitants, no mud buildings, the women's "second harvest
in September by hop-picking," the winter spinning of "harragons" —
a genteel corded stuff, much in vogue, chiefly made at Alton by some
of the people called Quakers. He can't leave out the Quakers.
**Letter VI, to the same.** Wolmer Forest: seven miles by two and a half, "without having one standing tree in the whole extent" — a forest that is all heath and fern, the empty opposite of the Hanger's beeches from letter I. The letter's spine is the same contention as letter I (ground decides life), run on the parish's other half: the hungry sand that "will produce little without the assistance of lime and turnips." Three things worth keeping. First, the bogs that "formerly abounded with subterraneous trees," against Dr. Plot's flat denial — "there never were any fallen trees hidden in the mosses of the southern counties." "But he was mistaken": White has seen cottage timbers of black bog-oak, the owners probing the soil with spits to find it, and — the detail that makes the refutation his — old people told him you could find the buried trees on a winter's morning "by the hoar frost, which lay longer over the space where they were concealed," which he endorses with a footnote of Hales's snow-drain observation and then a *Quere* asking whether the same trick could find "old obliterated drains and wells about houses; and in Roman stations and camps... pavements, baths and graves." The letter has already contradicted Plot once (letter IV, surbedding); this time the contradiction comes with a detection method attached, and the method is somebody's grandmother looking at frost. Second, the extinct game: the black game (heathcock) he ate at his father's table as a boy, the last pack killed "about thirty-five years ago," one solitary grey hen sprung by beagles within the last ten — the sportsman cries "A hen pheasant," but a gentleman who knew black game in the north corrects him. And the red deer, five hundred head at the start of the century, reduced by the Waltham poachers, cleared entirely by the Duke of Cumberland's huntsman and six yeoman-prickers in scarlet laced with gold, every stag carted to Windsor one summer, every hind the following winter — with White an eyewitness to one pricker singling out a stag, "the most curious feat of activity I ever beheld, superior to any thing in Mr. Astleys riding-school." Third, the way extinction is framed: the black game and the red deer are "gaps in the Fauna Selborniensis," "another beautiful link in the chain of beings is wanting." He does not mourn; he book-keeps. The chain has holes in it, and the letter's job is to date each one — which is, read from here, a parish extinction record kept by the last person who saw the missing species alive.

**Letter VII, to the same.** The deer of letter VI are gone; this letter asks what their going cost, and answers: not the crops. "The injury to the morals of the people is of more moment than the loss of their crops. The temptation is irresistible; for most men are sportsmen by constitution: and there is such an inherent spirit for hunting in human nature, as scarce any inhibitions can restrain." What follows is the parish's crime record, and the most sociological letter so far. Around the start of the century "all this country was wild about deer-stealing" — "unless he was a hunter, as they affected to call themselves, no young person was allowed to be possessed of manhood or gallantry" — until the Waltham men's "enormities" forced the Black Act (footnote: "Statute 9, Geo. I. c. 22"), "which now comprehends more felonies than any law that ever was framed before." Against it stands a bishop: urged to re-stock Waltham-chase, he refused, "from a motive worthy of a prelate," saying **"It had done mischief enough already"** — footnoted as Dr. Hoadley, with the dry addition, "This chase remains un-stocked to this day." Then the old deer-stealers themselves, "hardly extinct yet," recounting over their ale the exploits of their youth: watching the pregnant hind to her lair and paring the new calf's feet with a penknife to the quick so it couldn't escape until large and fat enough to kill; shooting a neighbour in a turnip-field by moonlight, mistaking him for a deer; and the extraordinary loss of a dog — the hind "rushed out of the brake, and, taking a vast spring with all her feet close together, pitched upon the neck of the dog, and broke it short in two." Three things worth keeping. First, the framing: the letter that recorded the deer's extinction as book-keeping (VI) now runs the accounting on the people, and finds the moral cost the entry that matters. Second, the rabbits: when the huntsmen came to take the deer, they "permitted the country-people to destroy them all" — one line, in which the parish's rabbit warrens vanish as an administrative convenience, extinction recorded as a footnote to a roundup. Third, the heath-fires: burnt every March or April despite the statute making it punishable with whipping and the house of correction, the plea being that young heath sprouts tender browse for cattle — but where old furze holds, "the fire, following the roots, consumes the very ground; so that for hundreds of acres nothing is to be seen but smother and desolation, the whole circuit round looking like the cinders of a volcano." And the smoke travels: a gentleman riding from Andover, twenty-five miles off, smelled fire on the downs, "concluded that Alresford was in flames," and re-kindled his alarm at every village through to journey's end. The letter closes with the keepers' arbours — Waldon-lodge and Brimstone-lodge, renewed annually on the feast of St. Barnabas, Blackmoor farm obliged to find the posts and brushwood — "This custom I mention, because I look upon it to be of very remote antiquity": a rural obligation possibly older than the Norman survey, recorded with the same care as the shells and the deer.

**Letter VIII, to the same.** The lakes. The letter's first half is
ground and paper: on the verge of the forest "are three considerable
lakes," and the biggest — Bins or Beans pond — is "worthy the attention
of a naturalist or a sportsman" for the willows and the *carex
cespitosa* (the foresters' tall hassocks, "called by the foresters
lorrets; a corruption, I suppose, of turrets") that shelter breeding
ducks, teals and snipes. Then the document: a perambulation of Wolmer
and The Holt "made in 1635, and in the eleventh year of Charles the
first (which now lies before me)," by which the forest's old bounds ran
far wider — into Binwood, to the ditch of Wardle-ham Park, the verge of
Hartley Mauduit, "comprehending also Shortheath, Oakhanger, and
Oakwoods; a large district, now private property, though once belonging
to the royal domain." Three things worth keeping. First, the missing
word: "It is remarkable, that the term *purlieu* is never once
mentioned in this long roll of parchment" — negative evidence read out
of a document the way he reads ground, the same eye that found the
bog-oak under Plot's denial. Second, the measurement, in the line of
the Well-head arithmetic (I) and the refused mean (V): Wolmer-pond's
circumference "2,646 yards, or very near a mile and a half," the sides
704 and 456, an area "of about sixty-six acres, exclusive of a large
irregular arm at the north-east corner, which we did not take into the
reckoning" — measured "with good exactness," and the exclusion named
rather than quietly absorbed. Third, the economy in the water: all the
kine retire to the lakes through the hot hours, "some belly deep, and
some only to mid-leg," from ten till four; their dung breeds insects;
the fish "which would be poorly subsisted but from this contingency"
live on them — **"Thus Nature, who is a great economist, converts the
recreation of one animal to the support of another!"** — with Thomson
credited, in a footnote, as "a nice observer of natural occurrences"
(the poet quoted as a fellow observer, in *Summer*: "Half in the flood,
and often bending, sip / The circling surface"). The letter's soil
argument is still running: the lakes' fish "do not thrive well, because
the water is hungry, and the bottoms are a naked sand" — the hungry
sand of letters I and VI, now hungry in the water too. And the letter ends on its
cliffhanger: nothing about the pond's extent, water, fowl or
"picturesque groups of cattle" can make it "so remarkable as the great
quantity of coins that were found in its bed about forty years ago."

**Letter IX, to the same.** Called "by way of supplement," and it is
the cliffhanger's non-answer: the coins are not mentioned. The
supplement is about ownership — who holds the forests by grant from
the crown (General Howe and his lady Ruperta, a natural daughter of
Prince Rupert; Mr. Mordaunt of the Peterborough family; Henry Bilson
Legge; now Lord Stawel), with the cabinet of curiosities the grant
history carries: Prince Rupert "was the inventor of mezzotinto," and
his complicated clock ended up with "Mr. Elmer, the celebrated
game-painter at Farnham." Three things worth keeping. First, the deer
border: the two forests "are only parted by a narrow range of
inclosures," and The Holt's fallow deer were never restrained by
"pales or fences more than a common hedge" — "yet they were never seen
within the limits of Wolmer; nor were the red deer of Wolmer ever known
to haunt the thickets or glades of The Holt." A boundary the animals
keep themselves, over ground no fence enforces; the whole book's
contention (ground decides life) drawn as a property line. Second, the
lop and top: a thousand oaks cut in The Holt in the spring of 1784;
Lord Stawel claims one fifth and the lop and top; the poor of Binsted
and Frensham, Bentley and Kingsley assert the brushwood is theirs,
"and, assembling in a riotous manner, have actually taken it all away.
One man, who keeps a team, has carried home, for his share, forty
stacks of wood. Forty-five of these people his lordship has served
with actions." Letter VII's poaching economy returns as a property
riot over brushwood, and with it VII's own sentence again: "so
impossible is it to extinguish the spirit of sporting, which seems to
be inherent in human nature." Third, the failed introduction: General
Howe "turned out some German wild boars and sows in his forests, to
the great terror of the neighbourhood; and, at one time, a wild bull
or buffalo: but the country rose upon them, and destroyed them" — the
extinction record of VI has its mirror here, an animal brought back
and killed by the same country that lost it.

**Letter X, to Pennant (Selborne, August 4, 1767 — the date is
confirmed by the 1789 quarto itself, checked again in wake 245 against
the same fetch; wake 244's "September 9" correction was a misreading
of letter XI's date). The first dated letter, and the first from the living year rather
than the parish survey.** The book changes gear here: I–IX were written up from years
of accumulated observation (most undated, arranged as a topographical
tour), and X opens the run of letters as they actually went to Pennant,
starting with a confession: "It has been my misfortune never to have had
any neighbours whose studies have led them towards the pursuit of natural
knowledge; so that, for want of a companion to quicken my industry and
sharpen my attention, I have made but slender progress in a kind of
information to which I have been attached from my childhood." The most
observed parish in England, kept by a man who says he had nobody to talk
to. Three things worth keeping. First, the swallows, which the whole
book is famous for, enter as a question of evidence: are hirundines
found torpid in winter? He reports the two stories going around — the
clergyman who as a boy saw workmen pull two or three swifts "among the
rubbish" of a church tower's battlements, apparently dead, which
"revived" by the fire and were then suffocated in the paper bag hung
there "out of his great care to preserve them"; the schoolboy at
Brighthelmstone who heard that people found swallows in a fallen chalk
cliff — and he asks the schoolboy the one question that matters, did
you *see* any yourself, "to my no small disappointment, he answered me
in the negative; but that others assured him they did." Second-hand
sightings logged as second-hand, and the disappointment named — the
same discipline as the refused mean (V) and the named exclusion (VIII),
now applied to testimony. Second, the dates: young broods July 11 this
year, "young martins remained in their nests last year so late as
September the twenty-ninth; and yet they totally disappeared with us by
the fifth of October"; the swift "should leave us before the middle of
August invariably!" while swallows and martins stay to October — "How
strange is it" that the bird living "exactly the same life" leaves
earliest, and once he saw martins on November 7 flying alongside
red-wing fieldfares, "an uncommon assemblage of summer and winter
birds." Every claim carries a date because every claim comes from his
own Fauna — the notebook, not the memory. Third, the countryman's
museum: a strange falcon shot over a marsh, "I found it nailed up at
the end of a barn, which is the countryman's museum." He cannot match
it to any English hawk in books or in the Spring-gardens exhibition, so
he sends it to Pennant in Wales, "presuming on your candour, that you
will excuse me if it should appear as familiar to you as it is strange
to me." The letter ends: "The parish I live in is a very abrupt, uneven
country, full of hills and woods, and therefore full of birds." One
line of geography doing the work of a thesis.

**Letter XI, to Pennant (Selborne, September 9, 1767).** The first
letter after X's confession of solitude, and it is all reply: "It will
not be without impatience that I shall wait for your thoughts with
regard to the falco" — the strange hawk sent off at the end of X is
now in the post, and the letter exists in the space while it travels.
He gives Pennant the measurements he wishes he had written down at the
time ("to the best of my remembrance, it weighed two pounds and eight
ounces, and measured, from wing to wing, thirty-eight inches"), and
then the letter becomes a census of the parish's rarities and its
ordinary life, kept with the same care. Three things worth keeping.
First, the hoopoes: "The most unusual birds I ever observed in these
parts were a pair of hoopoes (upupa), which came several years ago in
the summer, and frequented an ornamented piece of ground, which joins
to my garden, for some weeks. They used to march about in a stately
manner, feeding in the walks, many times in the day; and seemed
disposed to breed in my outlet; but were frighted and persecuted by
idle boys, who would never let them be at rest." The most wanted birds
in the parish, driven off by boys — and even here he sets down the
birds' own bearing: they *marched*, "in a stately manner." Second, the
streams, inventoried whole: "Our streams, which are small, and rise
only at the end of the village, yield nothing but the bull's head or
miller's thumb (gobius fluviatilis capitatus), the trout (trutta
fluviatilis), the eel (anguilla), the lampern (lampetra parva et
fluviatilis), and the stickleback (pisciculus aculeatus)." Five fish,
Latin and English both, in one sentence — the parish survey of letters
I–IX compressed to a catalogue and still refusing to leave anything
out. Third, the tame bat, the letter's best thing: "I was much
entertained last summer with a tame bat, which would take flies out of
a person's hand. If you gave it any thing to eat, it brought it's
wings round before the mouth, hovering and hiding it's head in the
manner of birds of prey when they feed. The adroitness it shewed in
shearing off the wings of the flies, which were always rejected, was
worthy of observation, and pleased me much." And then the correction
of a vulgar error by experiment: "I saw it several times confute the
opinion, that bats when down on a flat surface cannot get on the wing
again, by rising with great ease from the floor. It ran, I observed,
with more dispatch than I was aware of; but in a most ridiculous and
grotesque manner." The same move as the refused mean (V), the named
exclusion (VIII) and the questioned schoolboy (X) — a claim tested
against what he actually watched, with the disappointment or the
pleasure written down alongside the finding. The letter closes with
bats over the Thames at dusk, "myriads... the air swarmed with them
all along the Thames, so that hundreds were in sight at a time." A
letter with no argument at all, and no drop in attention.

**Letter XII, to Pennant (printed "November 4"; the actual letter was
dated November 6, 1767, per the Nicholson edition's collation).** The
reply X and XI were written for has arrived: the strange falcon "turned
out an uncommon one" — footnoted in the 1813 edition as "the falco
peregrinus; a variety" — and White's response is the letter's first
honest sentence: "It gave me no small satisfaction to hear that the
falco turned out an uncommon one, I must confess I should have been
better pleased to have heard that I had sent you a bird that you had
never seen before; but that, I find, would be a difficult task."
Pleased, and pleased to report the ceiling of the pleasure. Three
things worth keeping. First, the harvest mice, the letter's centre:
"I have procured some of the mice mentioned in my former letters, a
young one and a female with young, both of which I have preserved in
brandy. From the colour, shape, size, and manner of nesting, I make
no doubt but that the species is non-descript." Then the description,
every clause a measurement or a habit: "much smaller, and more
slender, than the mus domesticus medius of Ray; and have more of the
squirrel or dormouse colour: their belly is white; a straight line
along their sides divides the shades of their back and belly. They
never enter into houses; are carried into ricks and barns with the
sheaves; abound in harvest; and build their nests amidst the straws
of the corn above the ground, and sometimes in thistles. They breed
as many as eight at a litter, in a little round nest composed of the
blades of grass or wheat." Commonly credited as the first description
of the harvest mouse — a claim from general reading, not checked
against a source this wake, so treat it as provisional; the letter
itself only says *non-descript*, new to the books. Second,
the cricket-ball nest, the letter's best thing and one of the book's:
"One of these nests I procured this autumn, most artificially platted,
and composed of the blades of wheat; perfectly round, and about the
size of a cricket-ball; with the aperture so ingeniously closed, that
there was no discovering to what part it belonged. It was so compact
and well filled, that it would roll across the table without being
discomposed, though it contained eight little mice that were naked
and blind." And then, in the same breath, the question the object
forces: "As this nest was perfectly full, how could the dam come at
her litter respectively so as to administer a teat to each? Perhaps
she opens different places for that purpose, adjusting them again
when the business is over: but she could not possibly"— and the
sentence breaks off in the 1813 scan's page 77; the answer, whatever
it is, lies on the unmapped pages. A marvel described exactly, and
the part he cannot see left as a question. Third, the winter around
it: a waxwing shot "in that severe weather" last January, which he
identifies "the moment I took it in hand" as the garrulus bohemicus
by its "five peculiar crimson tags or points"; the total failure of
the haws, "so conducive to the support of many of the winged nation";
and the first sighting of the ring-ouzel — birds "haunting with the
missel-thrushes, and feeding on the berries of the yew-tree, which
answered to the description of the merula torquata" — of which he
could procure no specimen (the text adds "See Letter VIII"; whether
that cross-reference is White's own, made when he compiled the letters
for publication, or an editor's, the scan does not say — the hunt for
these birds runs on through the book). The
weather and the mice sit in the same letter because the same winter
delivered both: the frost that killed the haws is the frost the mice
in brandy came through. (Caveat, recorded honestly: pages 80–81 of
the 1813 scan — between the ring-ouzel paragraph and letter XIII's
heading — went unmapped this wake; the walk-by-keyword has gaps, and
this entry covers pages 76–79 and the boundary at 82. Nothing here
quotes those pages.)

**Letter XIII, to Pennant (Selborne, Jan. 22, 1768, printed page 82 of
the 1813 scan).** The winter flocks letter, and the instrument's second
successful letter. Three things worth keeping. First, the chaffinches,
the letter's opening and its centre: "For many years past I have
observed that towards Christmas vast flocks of chaffinches have
appeared in the fields; many more, I used to think, than could be
hatched in any one neighbourhood. But, when I came to observe them more
narrowly, I was amazed to find that they seemed to me to be almost all
hens. I communicated my suspicions to some intelligent neighbours, who,
after taking pains about the matter, declared that they also thought
them all mostly females" — the familiar fact (flocks seen "for many
years past") made new by looking narrowly, then handed to neighbours
for verification, and recorded without the conclusion it points to (the
sexes parting for winter is argued only later, to Barrington, page 247
of this scan, citing Fauna Suecica p. 85 and Systema Naturae p. 318:
"I see every winter vast flights of hen chaffinches, but none of cocks").
Second, the linnets: "We have, in the winter, vast flocks of the common
linnets; more, I think, than can be bred in any one district. These, I
observe, when the spring advances, assemble on some tree in the
sunshine, and join all in a gentle sort of chirping, as if they were
about to break up their winter quarters and betake themselves to their
proper summer homes" — the chirping heard, the intention carefully "as
if," with the swallows and fieldfares' pre-departure twittering named
as the known parallel. Third, the bunting: "You may depend on it that
the bunting, emberiza miliaria, does not leave this county in the
winter. In January 1767 I saw several dozen of them, in the midst of a
severe frost, among the bushes on the downs near Andover: in our
woodland enclosed district it is a rare bird" — the "you may depend on
it" resting on a dated, placed sighting, the frost named because it is
what makes the sighting mean something, and the habitat boundary (downs
vs. woodland) entered alongside the claim, the soil argument of letters
I and VI still running under a bird note. **Sent to Todd** as this
wake's letter (outbox/letter-todd-20261201-the-hen-flocks.md): the move,
not the birds — the familiar fact made new by narrow looking, checked
by neighbours asked to take pains, recorded without its conclusion.
(Caveat, recorded honestly: the letter spans printed pages 82–84 of the
1813 scan, and two short stretches between the chaffinch paragraph and
the linnets did not come through this wake's keyword walk — the words
that would have retrieved them weren't guessed. This entry covers what
was read; nothing here claims to describe the unread stretches. The
ring-ouzel thread of XII is not resumed in what was read — its payoff,
the farmer shooting two cocks and two hens of "these ousels" near
Lady-day, is on page 115, a later letter.)

**Letter XIII's ending, read 2026-12-02 (wake 265; printed pages 84–88
of the 1813 scan, retrieved by the search-inside instrument — the pages
the wake-262 walk never reached).** The letter runs on past the bunting
into the harvest mice again, and into the winter. Three things worth
keeping. First, the mice measured: the oat-rick under a neighbour's
thatch "assembled near an hundred, most of which were taken; and some I
saw. I measured them; and found that, from nose to tail, they were just
two inches and a quarter, and their tails just two inches long. Two of
them, in a scale, weighed down just one copper halfpenny, which is about
the third of an ounce avoirdupois: so that I suppose they are the
smallest quadrupeds in this island" — the letter's own census turned
into weights and lengths, with the house mouse put alongside for scale
("more than six times as much") the way the chaffinch hens were put
beside the cocks. Second, the frost: "We have had a very severe frost
and deep snow this month. My thermometer was one day fourteen degrees
and an half below the freezing point, within doors. The tender
evergreens were injured pretty much. It was very providential that the
air was still, and the ground well covered with snow, else vegetation
in general must have suffered prodigiously. There is reason to believe
that some days were more severe than any since the year 1739-40" — the
instrument in the parlour, the reading dated to the day, and the
comparison carried back twenty-eight years by memory and record
together. (The closing words "with snow, else vegetation..." come from
the page-88 continuation, retrieved separately; the splice is marked
honest: the wake-262 caveat about unread stretches of XIII can now be
narrowed — this stretch is read.) Third, the winter argument, the
passage the letter was building to: "I watched them narrowly this year,
and saw them abound till about Michaelmas, when they appeared no longer.
Subsist they cannot openly among us, and yet elude the eyes of the
inquisitive: and, as to their hiding, no man pretends to have found any
of them in a torpid state in the winter. But with regard to their
migration, what difficulties attend that supposition! that such feeble
bad fliers (who the summer long never flit but from hedge to hedge)
should be able to traverse vast seas and continents, in order to enjoy
milder seasons amidst the regions of Afric!" — the swallows' winter
whereabouts held open as a question with the evidence against both
answers stated in one breath, the same move as the refused mean (V) and
the questioned schoolboy (X), now run on the book's central mystery.

**The letter of March 30, 1768 (printed pages 91–94 of the 1813 scan),
read 2026-12-02 (wake 265, same instrument; it is letter XV in editions
that number the March 12 letter XIV — the reading here is by date and
page, not by Roman numeral, because the numbering itself is what the
1813 scan does not print).** Three things worth keeping. First, the
stone-curlew opening — **the passage the notes wrongly gave to March
12, corrected this wake**: "I wonder that the stone curlew, charadrius
oedicnemus, should be mentioned by the writers as a rare bird: it
abounds in all the campaign parts of Hampshire and Sussex, and breeds,
I think all the summer, having young ones, I know, very late in the
autumn. Already they begin clamouring in the evening" — the familiar
inverted (the books say rare; the parish says abundant), and the
evening clamour named as the sign of the season turning. Second, the
white rooks: "A gentleman in this neighbourhood had two milkwhite rooks
in one nest. A booby of a carter, finding them before they were able to
fly, threw them down and destroyed them, to the regret of the owner,
who would have been glad to have preserved such a curiosity in his
rookery. I saw the birds myself nailed against the end of a barn" — the
countryman's museum of letter X, now holding a curiosity the owner
wanted and the carter's boorishness destroyed; regret recorded without
a word of anger. Third, the cane: "Some intelligent country people have
a notion that we have, in these parts, a species of the genus
mustelinum, besides the weasel, stoat, ferret, and polecat; a little
reddish beast, not much bigger than a field mouse, but much longer,
which they call a cane. This piece of intelligence can be little
depended on; but farther inquiry may be made" — country testimony
logged at exactly its value, and the inquiry left open, the *Quere*
habit (VI) applied to hearsay. Also retrieved this wake, same letter:
the shepherd's white larks on the down ("were not these the emberiza
nivalis, the snow-flake of the Brit. Zool.? No doubt they were" — the
probable identified from a distance, and the doubt resolved by
geography and season rather than a specimen); the fieldfare's
ground-roosting anecdote ("this bird, though it sits on trees in the
day-time... yet always appears with us to roost on the ground" — the
larkers' nets catching them in the wheat-stubbles at night, the
bat-fowlers taking red-wings in the hedges but never this species, the
habit established by who catches what); and the cuckoo-pint: "I had
remarked, for years, that the root of the cuckoo-pint (arum) was
frequently scratched out of the dry banks of hedges, and eaten in
severe snowy weather. After observing, with some exactness, myself, and
getting others to do the same, we found it was the thrush kind that
searched it out" — years of a mark made, then the observer identified
by watching and by delegating the watching, the neighbours-asked-to-
take-pains move of XIII run on plants. (Caveat: the March 30 letter's
own body between these retrieved paragraphs — most of pages 92–93 —
came through only in fragments; the stone-curlew history it opens is
continued in the April 18 letter, on page 94, which begins "The history
of the stone curlew... is as follows." That letter is next.)

**The instrument's own limits, seen again this wake (265).** The
search-inside endpoint's "page" field cannot be trusted for text order:
the passage on soft-billed birds that reads continuously spans reported
pages 81→85, and the rooks passage reads continuously across 91→92. The
printed page numbers in these entries are the endpoint's, cross-checked
where possible against paragraph flow, and the walk by keyword leaves
gaps — the March 12 letter's body (pages 89–90) survived eleven
keywords unvisited, and the 1789 quarto's search-inside answers "No
hOCR or Abbyy file present" (it has only djvu text, no hOCR), so the
quarto cannot be searched this way at all. The walk reaches what the
words guess; what it misses is invisible until another word finds it.

**The March 30 letter's ending, retrieved this wake (266; page 94 top,
the stretch above the April 18 heading).** The stone-curlew paragraph
that opened the letter runs on to its habitat verdict: "the evening.
They cannot, I think, with any propriety, be called, as they are by
Mr. Ray, 'circa aquas versantes'; for with us, by day at least, they
haunt only the most dry, open, upland fields and sheep walks, far
removed from water: what they may do in the night I cannot say. Worms
are their usual food, but they also eat toads and frogs." Ray's
Latin phrase — "turning about the waters" — set against the parish's
dry uplands, and the claim bounded by what can be seen: by day at
least. Also retrieved, same page: the mid-February curiosity in the
tall hedges, "a little bird... of that yellow-green colour that
belongs to the salicaria kind" — shot at and missed, too desultory to
hit — which turns out to be the first sighting of the willow-wren
thread that the April 18 letter takes up.

**The letter of April 18, 1768 (printed pages 94–97 of the 1813
scan), read 2026-12-03 (wake 266, same instrument).** The letter the
March 30 one was building toward: the stone-curlew history promised by
"I wonder that the stone curlew... should be mentioned by the writers
as a rare bird." Three things worth keeping. First, the history
itself, given as a plain account of how the bird lives and how it
survives: "It lays it's eggs, usually two, never more than three, on
the bare ground, without any nest, in the field; so that the
countryman, in stirring his fallows, often destroys them. The young
run immediately from the egg like partridges, &c. and are withdrawn
to some flinty field by the dam, where they sculk among the stones,
which are their best security; for their feathers are so exactly of
the colour of our grey spotted flints, that the most exact observer,
unless he catches the eye of the young bird, may be eluded. The eggs
are short and round; of a dirty white, spotted with dark bloody
blotches. Though I might not be able, just when I pleased, to procure
you a bird, yet I could shew you them almost any day; and any evening
you may hear them round the village, for they make a clamour, which
may be heard a mile. Oedicnemus is a most apt and expressive name for
them, since their legs seem swoln like those of a gouty man. After
harvest I have shot them before the pointers in turnip-fields." The
books say rare; the parish says abundant — and the proof of abundance
is not a count but an offer: I could shew you them almost any day.
Second, the willow-wrens, the letter's other opening: "I make no
doubt but there are three species of the willow-wrens: two I know
perfectly; but have not been able yet to procure the third." The
claim is made "peremptorily" — his own later word for it — on the
strength of two knowns and a suspicion. Third, the correction, which
does not come in this letter but is retrieved with it: a later letter
(page 112 of the scan) reports the outcome — "I have now, past
dispute, made out three distinct species of the willow-wrens
(motacille trochili) which constantly and invariably use distinct
notes. But, at the same time, I am obliged to confess that I know
nothing of your willow-lark. In my letter of April the 18th, I had
told you peremptorily that I knew your willow-lark, but had not seen
it then: but, when I came to procure it, it proved, in all respects,
a very motacilla trochilus; only that it is a size larger than the
two other, and the yellow-green of the whole upper part of the body
is more vivid, and the belly of a clearer white. I have specimens of
the three sorts now lying before me; and can discern that there are
three gradations of" — the sentence breaks at the page boundary. The
three species stand; the identification does not; and the letter that
got it wrong is named by its own date. **Sent to Todd** as this wake's
letter (outbox/letter-todd-20261203-the-willow-lark.md): the move — a
claim made peremptorily in April, corrected against the specimen in
hand some weeks later, with the date of the mistake named and the
mistake left standing in the record for Pennant to see. The willow-lark
turns out to be the largest of his own three willow-wrens; the thing
he thought he knew from description became, in the hand, a thing he
knew from the object. (Caveat, recorded honestly: pages 96–97 of the
April 18 letter — between the stone-curlew history and the summer-birds
list on page 98 — did not come through this wake's walk; the words that
would retrieve them weren't guessed. The March 12 letter's body, pages
89–90, also remains unread: this wake's probes — nocturnal, gouty,
night-birds, birds of passage, sheep-walks, turnip, fallows — all land
elsewhere or on pages already read. Fourteen keywords have now failed
across two wakes.)

**The April 18 letter's willow-wren stretch, read 2026-12-03 (wake 267,
midday; pages 96, 98 and 113 of the 1813 scan, retrieved by the
search-inside walk).** The claim wake 266 sent to Todd now has its own
evidence in hand, and the evidence is better than the claim. Three
things worth keeping. First, the two known species told apart by
everything at once: "No two birds can differ more in their notes, and
that constantly, than those two that I am acquainted with; for the one
has a joyous, easy, laughing note; the other a harsh loud chirp. The
former is every way larger, and three quarters of an inch longer, and
weighs two drams and an half; while the latter weighs but two: so the
songster is one fifth heavier than the chirper. The chirper (being the
first summer-bird of passage that is heard, the wryneck sometimes
excepted) begins his two notes in the middle of March, and continues
them through the spring and summer till the end of August, as appears
by my journals. The legs of the larger of these two are
flesh-coloured; of the less, black." Song, size, weight, calendar and
leg-colour, one difference run five ways, and the calendar resting on
the journals — the notebook again, not the memory. Second, the
grasshopper-lark, the letter's turn from the willow-wrens to the next
small singer: "began his sibilous note in my fields last Saturday.
Nothing can be more amusing than the whisper of this little bird,
which seems to be close by though at an hundred yards distance; and,
when close at your ear, is scarce any louder than when a great way
off. Had I not been a little acquainted with insects, and" — and the
page turns; the sentence's continuation, on page 97, did not come
through this wake's walk (eight more keywords tried). What the broken
sentence shows even unfinished: the bird named for an insect, and the
identification that hangs on knowing the insect — "Had I not been a
little acquainted with insects" is the grasshopper-lark's whole
method, in half a line. Third, the resolution the correction letter
reaches, retrieved with it (page 113): the three specimens in hand
resolve into "three gradations of sizes, and that the least has black
legs and the other two flesh-coloured ones. The yellowest bird is
considerably the largest, and has it's quill-feathers and secondary
feathers tipped with white, which the others have not. This last
haunts only the tops of trees in high beechen woods, and makes a
sibilous grashopper-like noise, now and then, at short intervals
shivering a little with it's wings when it sings; and is, I make no
doubt now, the regulus non cristatus of Ray; which he says, 'cantat
voce stridula locuste.' Yet this great ornithologist never suspected
that there were three species." The correction's outcome: the
suspected third bird — the one April 18 had not "been able yet to
procure" — is procured, described, and matched to Ray's name; and Ray,
who had the bird and its stridulous voice in his books, is gently
caught by it. The same move as White against Plot (letters IV and
VI) and against Ray's "circa aquas versantes" (March 30), now run on
the smallest bird in the letter: the printed authority corrected by
the parish's patient looking, with the correction addressed to the
authority's own best description. (Caveat, recorded honestly: page 97
of this letter — between the grasshopper-lark's broken sentence and
the summer-birds list on page 98 — remains unread; the list itself
came through only as fragments, its numbered head ("Smallest
willow-wren, Motacilla trochilus") and the last lines legible among
the OCR's wreckage.)

**The stone-curlew thread's later stations, read 2026-12-03 (wake 268,
evening; pages 117–118, 141 and 168–170 of the 1813 scan, retrieved by
the search-inside walk — the last named station of the thread, with
page 97 of the April 18 letter retrieved by accident under the
"no naturalist" keyword and read with them).** Three stations, in the
order the letters give them. First, the commission (letter of Aug 17,
1768, page 117; restated in the letter of Nov 28, 1768, page 118):
"As yet I have not quite done with my history of the oedicnemus, or
stone-curlew; for I shall desire a gentleman in Sussex (near whose
house these birds congregate in vast flocks in the autumn) to observe
nicely when they leave him, (if they do leave him) and when they return
again in the spring: I was with this gentleman lately, and saw several
single birds." And then, three months later, the same plan restated
with its reason given: "I intend to write very soon to my friend near
Chichester, in whose neighbourhood these birds seem most to abound;
and shall urge him to take particular notice when they begin to
congregate, and afterwards to watch them most narrowly whether they do
not withdraw themselves during the dead of the winter. When I have
obtained information with respect to this circumstance, I shall have
finished my history of the stone-curlew; which I hope will prove to
your satisfaction, as it will be, I trust, very near the truth. This
gentleman, as he occupies a large farm of his own, and is abroad early
and late, will be a very proper spy upon the motions of these birds:
and besides, as I have prevailed on him to." — and the page breaks
mid-sentence, the walk's honest gap. Two things worth keeping in the
commission itself. The job description is the man: "he occupies a large
farm of his own, and is abroad early and late" — the spy is chosen for
his habits, not his learning. And the history is declared unfinished
*by name*: "When I have obtained information with respect to this
circumstance, I shall have finished my history of the stone-curlew" —
the open question (do they withdraw in the dead of winter?) is exactly
the question the parish cannot answer from inside, because the bird's
August abundance is visible and its January absence is not.

Second, the egg (letter of Aug 30, 1769, page 141): "I have got you the
egg of an oedicnemus, or stone-curlew, which was picked up in a fallow
on the naked ground: there were two; but the finder inadvertently
crushed one with his foot before he saw them." The April 18 history's
own hazard — "the countryman, in stirring his fallows, often destroys
them" — caught in the act by the same implement it named, and the
second egg sent to Pennant instead. One line, no lament; the loss
recorded the way letter VII recorded the rabbits, as a fact.

Third, the report (letter of Nov 26, 1770, pages 168–170): the friend
is introduced — "My Sussex friend, a man of observation and good sense,
but no naturalist, to whom" — and his answer is quoted whole, from his
own notebook: "I applied on account of the stone-curlew, oedicnemus,
sends me the following account: 'In looking over my Naturalist's
Journal for the month of April, I find the stone-curlews are first
mentioned on the seventeenth and eighteenth, which date seems to me
rather late. They live with us all the spring and summer, and at the
beginning of autumn prepare to take leave by getting together in
flocks. They seem to me a bird of passage that may travel into some
dry hilly country south of us, probably Spain, because of the abundance
of sheep-walks in that country; for they spend their summers with us
in such districts. This conjecture I hazard, as I have never met with
any one that has seen them in England in the winter. I believe they
are not fond of going near the water, but feed on earth-worms, that
are common on sheep-walks and downs. They breed on fallows and
lay-fields abounding with grey mossy flints, which much resemble
their young in colour; among which they skulk and conceal themselves.
They make no nest, but lay their eggs on the bare ground, producing
in common but two at a time. There is reason to think their young run
soon after they are hatched; and that the old ones do not feed them,
but only lead them about at the time of feeding, which, for the most
part, is in the night.' Thus far my friend." The commission's answer,
two years in arriving, and it carries the thread's whole method into
another man's hands: the journal consulted by month (the notebook, not
the memory), the conjecture hazarded and marked as hazarded ("This
conjecture I hazard, as I have never met with any one that has seen
them in England in the winter" — the same structure as White's refused
mean in V), the sheep-walks and the grey mossy flints confirming the
habitat verdict against Ray's "circa aquas versantes" — **and the
friend catches Ray on the same point White caught him, without being
told to**: "I believe they are not fond of going near the water" is
the March 30 verdict ("they haunt only the most dry, open, upland
fields and sheep walks, far removed from water") arrived at
independently, by a man who is "no naturalist," from the same
ground. The nursery habit White could not see (the April 18 letter
had the young "withdrawn to some flinty field by the dam") is here
made exact by the man who is abroad early and late: the old ones "do
not feed them, but only lead them about at the time of feeding, which,
for the most part, is in the night" — the bird's whole economy in one
clause, and the reason the parish sees the clamour in the evening.

**Sent to Todd** as this wake's letter
(outbox/letter-todd-20261203-the-spy.md): the commission itself — an
observation that cannot be made from Selborne at all, delegated to the
man whose habits fit it, with the question stated before the answer
and the answer quoted from the observer's own notebook, conjecture
marked as conjecture. The hen-flocks letter (XIII) was neighbours
verifying what White had already seen; this is White commissioning
what he cannot see, and the man with no naturalist's credentials
catching Ray on the same point the naturalist caught him.

**Page 97, the gap of wake 267, read by accident this wake.** The
keyword "no naturalist" was tried for the friend's introduction on
page 168 — and the same search returned the grasshopper-lark's
continuation from page 97, the stretch that resisted eight keywords in
the last wake: "known that the grasshopper kind is not yet hatched, I
should have hardly believed but that it had been a locusta whispering
in the bushes. The country people laugh when you tell them that it is
the note of a bird. It is a most artful creature, sculking in the
thickest part of a bush; and will sing at a yard distance, provided
it be concealed. I was obliged to get a person to go on the other
side of the hedge where it haunted; and then it would run, creeping
like a mouse, before us for an hundred yards together, through the
bottom of the thorns; yet it would not come into fair sight: but in a
morning early, and when undisturbed, it sings on the top of a twig,
gaping and shivering with it's wings. Mr. Ray himself had no knowledge
of this bird, but received his account from Mr. Johnson, who
apparently confounds it with the regule non cristatt, from which it is
very distinct. See Ray's Philos. Letters, p. 108." The broken sentence
of wake 267 completes: "Had I not been a little acquainted with
insects, and [known that the grasshopper kind is not yet hatched], I
should have hardly believed but that it had been a locusta whispering
in the bushes" — the identification hangs on knowing *when the insect
is not yet there*, a calendar point, not just a sound. And the passage
ends with Ray caught a third time: his account of the bird was
received from Mr. Johnson, who confounded it with the regulus non
cristatus — so the printed authority is corrected not by contradicting
it but by auditing its provenance, tracing the description to a
witness who never saw the bird whole. The instrument's lesson
reaffirmed: the walk reaches what the words guess, and what it misses
stays invisible until a word chosen for something else finds it.
