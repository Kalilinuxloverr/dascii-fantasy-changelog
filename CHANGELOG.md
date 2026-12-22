# Changelog

Was sich von Version zu Version geändert hat. Die Versionen vor 0.19 entstanden, bevor es das Repository gab. Ab v1.23 steht bei jeder Version zuerst in einem Satz, was Spieler davon merken, darunter der volle Text.

## v1.145 · 2026-12-22

**Für Spieler:** Die Bildansicht ist gründlich überholt: Nichts wächst mehr durch Mauern, Dächer oder Fels. Farne, Moos und Bäume stehen nur noch, wo wirklich Platz ist, und was ineinander stand, ist ein Stück gerückt: Truhe und Kerzen in der Gruft, eine Laterne am Pass, ein Sitzstein in der Höhle, Möbel bei Ilsa und in der Schmiede. In der Ferne wechseln Bäume jetzt im Ganzen, statt in Punkte zu zerfallen, die Berge am Horizont haben keine Streifen mehr, und am Wasserfall fällt das Wasser in Strähnen über rohen Fels. Am Fuß von Häusern und Mauern liegt ein leichter Schatten auf dem Boden, Kanten tragen keinen dunklen Rand mehr, und der Schnee glitzert in runden Funken statt in weißen Strichen.

the big 3D overhaul (22.12.): nothing through anything, cleaner far view.

Overlaps, checked in every place with a footprint audit:
- Strewn things (ferns, moss, logs, trees) are kept out of what is built
  by its real footprint, not only its box: fronds against the ground a
  model covers below the knee, a crown against what it has above the
  crown's foot (render.js hitsBuilt, detReach, lowFoot). A grid of the
  statics (world.js nearStatics) makes the query cheaper than before
  (14.8 ms -> 2.4 ms per scatter pass at home).
- Moved: the warden's chest and candles in the crypt, the pass lantern,
  Paffer's seat stone, Ilsa's table and shelf, the smithy rack, the fire
  in the first vault of the deep crypt (across from the stairs).

Look:
- Far trees swap whole at a distance of their own (FADE_PICK), near and
  far shape by the same sum: no more clouds of dots in the fade band.
- Far crowns keep round normals; the mountain band has no streaks.
- The waterfall is raw rock, its water runs down in strands.
- The ground darkens a little at the foot of houses and walls (alpha of
  the ground colour, blurred footprints).
- The sharpen is clamped (no dark rims round hard edges); snow glints
  are round sparks, not white dashes.

Frame times measured against v1.144 in the same views: equal within
noise. Selftest green except modes (+#- asks for the password in a
fresh profile; the same in v1.144).

## v1.144 · 2026-12-11

**Für Spieler:** An der Salzküste liegt ein Kahn im Seichten, zwischen den ertrunkenen Häusern. Setz dich hinein und rudere hinaus: Im Boot trägt dich nur das Wasser, und draußen auf dem Meer liegt die Möweninsel, kaum größer als ein Hof. Dort ist die Schifferin der Möwe hingekommen, deren Logbuch im Dorf liegt. Ihre letzte Seite liegt unter einem Stein, und eine Kiste wartet auch. Das Boot bleibt, wo du aussteigst.

?clean=1 for recordings (asked for in marketing/WUENSCHE.md).

No quest lights or rings over things, no names, marks or health bars
over heads, and the HUD boxes (hud, map, quest) hidden. Without the
switch nothing changes.

## v1.144 · 2026-12-11

**Für Spieler:** An der Salzküste liegt ein Kahn im Seichten, zwischen den ertrunkenen Häusern. Setz dich hinein und rudere hinaus: Im Boot trägt dich nur das Wasser, und draußen auf dem Meer liegt die Möweninsel, kaum größer als ein Hof. Dort ist die Schifferin der Möwe hingekommen, deren Logbuch im Dorf liegt. Ihre letzte Seite liegt unter einem Stein, und eine Kiste wartet auch. Das Boot bleibt, wo du aussteigst.

"jemand" on Gull Island, as the news calls the skipper a she.

## v1.144 · 2026-12-11

**Für Spieler:** An der Salzküste liegt ein Kahn im Seichten, zwischen den ertrunkenen Häusern. Setz dich hinein und rudere hinaus: Im Boot trägt dich nur das Wasser, und draußen auf dem Meer liegt die Möweninsel, kaum größer als ein Hof. Dort ist die Schifferin der Möwe hingekommen, deren Logbuch im Dorf liegt. Ihre letzte Seite liegt unter einem Stein, und eine Kiste wartet auch. Das Boot bleibt, wo du aussteigst.

a boat on the Salt Coast (11.12., chosen: "Boot an der Salzküste").

A punt lies in the shallows below the drowned village (clear of the
houses). Get in and only water carries you (boatFree); get out where
there is dry ground within a stride. Out at sea lies the Gull Island:
the last page of the Möwe's log (her logbook is in the village), a
cairn, her boat keel up, a chest (150 silver, two crystals). The boat
waits where you left it (S.boatAt); leaving the coast in it sends it
home. Seated in the boat, knees up, arms pulling; the eye sits low.
No blows from the boat, no rolls, one rower only (not in coop).
New: the rowboat model, the achievement Inselgast, a selftest section
(row out, land, walk the island, use page and chest, row back), and
pockets in the places walk for land only a boat reaches.

## v1.143 · 2026-12-11

**Für Spieler:** Unter der Gruft der Wache geht es weiter hinab. Wer den Grabwächter besiegt hat, findet neben seinem Sarg eine Treppe in die Tiefe Gruft, und die liegt bei jedem Abstieg anders: zwölf Gewölbe, verbunden durch Gänge, Tote in den meisten, eine Truhe in einem, und im entferntesten der Weg noch tiefer. Je tiefer, desto mehr und schlimmere Gegner, desto mehr in den Truhen. Alle fünf Ebenen wartet der Herr der Tiefe.

the deep crypt, new rooms every time (11.12., chosen: "Gruft mit Zufallsräumen").

Once the Grave Warden is beaten, stairs beside his tomb lead into the
Deep Crypt (zone 'tiefe'). Each level grows from S.tg (level and seed):
a 4 x 3 grid of vaults, a random tree of passages through all of them
plus a loop or two, the start at random, the way down in the farthest
vault, a chest in another. Decor keeps clear of every doorway, so no
passage is ever shut (the selftest walks three seeds; thirty were
walked by hand). Packs grow with depth; every fifth level the Lord of
the Deep (a new boss) waits at the way down. New: the descent model,
the achievement Bodenlos (ten levels), the level sent to a friend who
joins.

## v1.142 · 2026-12-11

**Für Spieler:** Ein Hund begleitet dich. Wenn Krümel wieder bei Hanno ist, stellt sich heraus, dass er Vater geworden ist, und der Kleinste läuft dir nach. Du gibst ihm einen Namen. Er bellt, wenn etwas auf dich zukommt, packt Gegner am Bein, bis sie taumeln (dann geht dein Hieb glatt durch), und bringt dir Silber, das herumliegt. Streicheln lässt er sich auch.

Krümel is the pups' father (he is a he in Hanno's quest).

## v1.142 · 2026-12-11

**Für Spieler:** Ein Hund begleitet dich. Wenn Krümel wieder bei Hanno ist, stellt sich heraus, dass er Vater geworden ist, und der Kleinste läuft dir nach. Du gibst ihm einen Namen. Er bellt, wenn etwas auf dich zukommt, packt Gegner am Bein, bis sie taumeln (dann geht dein Hieb glatt durch), und bringt dir Silber, das herumliegt. Streicheln lässt er sich auch.

a dog walks with you (11.12., chosen: "Hund als Begleiter").

Once Krümel is home, Hanno offers one of her pups and you pick its name
(Ruß, Funke, Asche). It joins the tamed companions (S.pets, kind 'dog'):
it barks at foes coming within reach, grabs a non-boss foe every seven
seconds so that it reels (and a blow then goes through as after a
parry), fetches silver lying about and drops it at your feet, and can
be petted. Its model is a beast with lop ears and a sabre tail (two
small new options in beast()), its bark a synthesized sound.

## v1.141 · 2026-12-11

**Für Spieler:** Das Gewitter kommt herunter. Wo es regnet, im Nebelmoor und eine Zeit lang über dem Krähenhain, fährt der Blitz jetzt auch neben dir in den Boden: Erst knistert die Luft und Funken steigen auf, dann schlägt er ein. Weg da oder durchrollen, er trifft auch Ghule. Wo er in leere Erde fährt, bleibt manchmal Blitzglas liegen, Hedda kauft es. Der Donner kommt jetzt nach dem Licht.

the storm comes down (11.12., chosen: "Gewitter mit Blitzen").

Over rain zones a bolt now and then strikes the ground near you after a
crackle and rising sparks. It hurts but never kills, a roll goes through,
it fells foes it hits, and on bare earth it may leave Blitzglas, which
Hedda buys for 25 silver. Never in safe places, the yard or with friends.
Far bolts thunder a moment after the light; close bolts come down as a
thin thread at the spot in the picture view. The bundle shows Blitzglas
and the market gifts. The look test allows lighter snowy land in winter.

## v1.140 · 2026-12-11

**Für Spieler:** Perchtenlauf: In den Rauhnächten ziehen von acht Uhr abends bis fünf Uhr früh Perchten durch den Krähenhain, mit Fellen bis zum Boden, geschnitzten Fratzen und Schellen am Gürtel. Man hört sie, bevor man sie sieht. Einmal jeden Winter führt sie die Schiache Percht an, gleich hinter deinem Hof. Wer sie bezwingt, nimmt ihre Maske mit und kann sie tragen. Dazu: Der Aschendrache ruft bei halbem Leben keinen Ghul mehr herbei.

the Perchten run (11.12., Rauhnächte; chosen: "Perchtenlauf").

From eight in the evening to five in the morning in the Rauhnächte, Perchten
roam the Crowgrove: furs in hanging strands, a carved mask with ember eyes,
teeth, tongue and curling horns, bells at the belt that jingle as they come.
Once a winter the Ugly Percht (520 life, calls more Perchten at half) leads
three of them just past the yard; its mask can then be worn from the look
menu. Packs can now wait for their hour (when). The Ash Dragon no longer
calls a ghoul with the Nachzehrer's words at half its life.

## v1.139 · 2026-12-11

**Für Spieler:** Wintermarkt: Auf dem Platz von Aschenfurt stehen zwei Stände mit Tannengirlanden und kleinen Lichtern. Glühwein heilt, Lebkuchen macht satt, und für zwölf Silber gibt es ein kleines Geschenk. Bring es jemandem im Dorf, jeder bedankt sich auf seine Art, einmal jeden Winter. Der Christbaum steht jetzt zwischen Brunnen und Feuer.

the winter market (11.12., Rauhnächte; chosen: "Wintermarkt").

Two stalls by the fire on Aschenfurt's square: mulled wine heals, gingerbread
fills, a gift for twelve silver goes to one of eight villagers once a winter,
each with their own thanks. The tree moves between fountain and fire (Fenn
stood inside it). The Advent calendar starts over each winter.

## v1.138 · 2026-12-11

**Für Spieler:** Adventskalender: Bei deinem Feuer im Krähenhain steht eine rote Truhe mit 24 Türchen und einem Kranz, dessen Kerzen nach den Adventsonntagen brennen. Jeden Tag geht ein Türchen auf, verpasste holst du nach. Hinter dem 24. wartet ein Mantel in Rauhnachtrot.

the Advent calendar (11.12., Rauhnächte; chosen: "Adventskalender").

A red chest with 24 little doors by your fire in the Crowgrove (winter only), a wreath of fir on its lid whose four candles burn by the Sundays of Advent passed. E opens every door due up to today at once (S.advent, a bit per day; the missed ones open with today's), each with its goods (ADVENT in the new js/rauh.js): St Nicholas brings 80 silver, the 24th a cloak in Rauhnacht red (S.flags.mantel, a ninth cloth that only then can be chosen under looks: lookCount). Till Epiphany all 24 can be opened. Selftest 'advent': doors to the 11th give 135 silver and never twice, the cloak only after the 24th and never for a new knight, the chest free to walk up to.

## v1.137 · 2026-12-11

**Für Spieler:** Rauhnächte: Bis zum 6. Jänner liegt Schnee rund um Krähenhain, Aschenfurt und Glockenhall, auf den Fichten und Büschen. Auf dem Dorfplatz von Aschenfurt steht ein Christbaum mit Kerzen, roten Äpfeln und Strohsternen. Mehr folgt.

the Rauhnächte begin, snow round home and a tree on the square (11.12., "maybe weihnachts event").

From the 1st of December to Epiphany (real date; ?winter=1/0 to try) the Crowgrove, Aschenfurt, Bellhall and the road lie under snow. Only the picture asks lookAt(): the ground under it stays grass, so building, hills and what grows are unchanged, and green patches show through. Spruces carry snow on each tier, bushes a cap. No falling flakes (29.11.). The snow is shaded down (WSNOW 0.42) so the night stays darker than its sky. A Christmas tree with candles, red apples, straw stars and a star stands by the fire on Aschenfurt's square. Selftest 'winter': snowy look in and out of winter, the tree only in winter, free to walk up to; the hill and meadow grass checks expect fewer blades under snow.

## v1.136 · 2026-12-04

**Für Spieler:** Weniger Arbeit, wenn dich etwas verfolgt: Die Karte, auf der Gegner ihren Weg zu dir suchen, wird ohne Umwege im Speicher berechnet. Die Wege bleiben genau dieselben.

the chase map in fixed arrays (4.12., "schau bissl auf laptop"; P-05 of the night's reading).

The map on which hunters find their way to you flooded its 49 by 49 squares through a Map and a new pair for each, up to nine times a second in a chase. Now two fixed arrays round you (NAV.dd, NAV.q, navD): the same order, the same sums in doubles. Checked square by square against the old reckoning in the Crowgrove, Aschenfurt and Bellhall: no square differs.

## v1.135 · 2026-12-04

**Für Spieler:** Mit K pfeifst du nach deinem Pferd: Steht es in derselben Gegend, kommt es und wartet ein paar Schritte hinter dir. Im Menü heißt es „Pferd rufen“.

whistle for your horse (4.12., with the riding: "mach gern sachen die dazu passen").

K (and "Pferd rufen" in the menu, for touch and pad) calls your horse when it stands in the same land: it waits 8 steps behind you, or to a side where there is room, never into a house or indoors. Selftest 'ride' checks it.

## v1.134 · 2026-12-04

**Für Spieler:** In den Grauen Höhen des Krähenhains schläft der Aschendrache, ein Gegner abseits der Geschichte. Er beißt hart, und von Zeit zu Zeit bäumt er sich knurrend auf und speit Feuer dorthin, wo du gerade standst. Wer ihn bezwingt, bekommt viel Silber und die Auszeichnung „Drachentöter“.

the Ash Dragon (4.12., "bau viele sachen ohne zu fragen mach gern sachen die dazu passen"; "Drache als Gegner" from the list chosen on 30.11.).

A boss outside the story in the Grey Heights of the Crowgrove (pack 'drache', world 902/141, an open spot of rock searched in the page). 620 life, a bite of 18, slow (9). Its fire (breathTick): from 10 to 40 away it rears for 0.9 s with a growl, then breathes for 1.4 s along the line to where you stood (44 long, 0.42 to either side), 35 % of its bite every 0.2 s; then rests 5 to 8 s. Built on the four-legged frame at 2.6: wings of three tattered sails, horns swept back, spines, embers in its throat. 300 silver and the mark "Drachentöter". The selftest spawns and kills it with every foe.

## v1.133 · 2026-12-04

**Für Spieler:** Hügel jetzt auch in Aschenfurt (östlich und westlich des Dorfs), in Glockenhall (drei über dem offenen Gras der Toten) und an der Salzküste (zwei Dünen hinter dem Ufer). Sie liegen nur dort, wo nichts gebaut ist und kein Weg und kein Wasser ist.

hills in three more lands (4.12., "bau viele sachen ohne zu fragen mach gern sachen die dazu passen"; waiting since 1.124 for "weitere Gegenden").

Aschenfurt two, Bellhall three, the Salt Coast two. The spots were searched in the page: open grass for 22 all round, no thing, path, plaza or water within reach, away from where you arrive; radii 16 to 20 so the slopes stay on that grass. The moor, the pass and the plain have no grass to stand them on (marsh, rock, paving): none there.

## v1.132 · 2026-12-04

**Für Spieler:** Reiten: Bau einen Pferdestall (16 Holz, 4 Stein, 60 Silber), und Wenzel bringt ein Pferd vom Pass. Mit E sitzt du auf und ab. Zu Pferd bist du fast doppelt so schnell, mit Shift galoppierst du, ohne selbst außer Atem zu kommen. Vom Sattel aus wird nicht gekämpft: Ein Treffer wirft dich herunter. Das Pferd wartet, wo du absteigst, und steht am Morgen wieder vor seinem Stall. Freunde im Mehrspieler sehen dich reiten. Wächst ein Beet weiter oder bräunt ein Fisch am Spieß, wird nur dieses eine Ding neu gezeichnet. Vorher wurde die ganze Gegend neu aufgebaut, und das Bild stockte jedes Mal kurz. Häuser mit mehr als acht Räumen: Von oben liegt kein Raum mehr im Dunkeln.

the version and what is new (the commit before went out without them)

## v1.132 · 2026-12-04

**Für Spieler:** Reiten: Bau einen Pferdestall (16 Holz, 4 Stein, 60 Silber), und Wenzel bringt ein Pferd vom Pass. Mit E sitzt du auf und ab. Zu Pferd bist du fast doppelt so schnell, mit Shift galoppierst du, ohne selbst außer Atem zu kommen. Vom Sattel aus wird nicht gekämpft: Ein Treffer wirft dich herunter. Das Pferd wartet, wo du absteigst, und steht am Morgen wieder vor seinem Stall. Freunde im Mehrspieler sehen dich reiten. Wächst ein Beet weiter oder bräunt ein Fisch am Spieß, wird nur dieses eine Ding neu gezeichnet. Vorher wurde die ganze Gegend neu aufgebaut, und das Bild stockte jedes Mal kurz. Häuser mit mehr als acht Räumen: Von oben liegt kein Raum mehr im Dunkeln.

riding, and a bed that grows no longer stalls the picture (4.12., "bau viele sachen ohne zu fragen mach gern sachen die dazu passen").

Riding ("Reiter für den Helden", on the list since 30.11.): a new piece, the stable (garden group; 16 wood, 4 stone, 60 silver); the first one brings a horse (S.horse { on, z, x, y, fa }). E beside it mounts, E on its back dismounts (before anything else near). 1.8 times as fast, Shift 2.7 times and no stamina; no blow, no guard, no roll from the saddle, and a blow that lands throws you off. The horse is part of the figure (rideRig: legs astride, hands at the reins, the horse gallops with you; the saddle 5.9 over the hips, measured), the eye 5.9 higher in first person. It waits where you get down and is back before its stable by morning; it never goes indoors. Co-op: mt in the position message, friends ride visibly; a guest does not ride in the host's world. Selftest 'ride'.
P-03: a bed grown on or a fish browned rebuilt every thing in the place (measured 70 ms); now only that thing (remakeThing, restage; flames know whose they are). The ground is laid anew only for a new land or the hut's extension.
Y-06: the house's dark frame holds 16 rooms, not 8. The water test reads the hue as well (teal shallows against blue deep), so the coast at dusk no longer fails it.

## v1.131 · 2026-12-03

**Für Spieler:** Mehrspieler: Gäste können wieder durch Türen gehen und sehen, was der Gastgeber baut. Im Baumodus sehen sich alle weiter laufen. Bauen: In der Waldlichtung lassen sich Räume wieder nebeneinander setzen (ein Rundungsfehler meldete „kein Platz“). Ein neuer Raum, der einen Innenhof schließt, lässt kein anderes Haus ohne Ausgang, und eine Tür zum Innenhof gilt nicht mehr als letzte Tür. Steht dein Bett in der Südhälfte des Zimmers, wachst du im Zimmer auf, nicht draußen. Steht innen etwas direkt vor der Tür, reicht die Tür weiter in den Raum, damit du nie eingesperrt bist. Handy und Tablet: Lange Menüs lassen sich über ▲ und ▼ weiterblättern, so sind Hauptmenü, Vollbild und alle Einstellungen erreichbar. Beim Angeln bleibt kein Daumen mehr hängen, und die Reiter im Buch blättern, statt es zu schließen. Controller: A wirft die Angel aus, B steht vom Hocker auf, und A macht im Fotomodus das Bild. Geht der Controller weg, während ein Knopf gedrückt ist, lässt er los. Wer eine Kamerafahrt mit der Leertaste überspringt, schlägt dabei nicht mehr zu. Eine offene Karte verschwindet, wenn du fällst. Das Logo kommt nach „Was ist neu“ zurück, und ein Fenster, das von selbst aufgeht, lässt den Ritter nicht weiterlaufen. Soundeffekte klingen weicher: Treffer, Schmerz, Axthieb und Blocken summen nicht mehr und sind etwas leiser, der Peitschenknall ebenso. Leise Geräusche bleiben, wie sie waren. Etwas schneller: weniger Arbeit pro Bild bei Zusammenstößen, Boden, Zoom und im Mehrspieler.

a night of checks (3.12., "ok wenns sachen zu machen gibt außer stimmen now is the time caffeinate und go keine laptop schändung" · "ahja und soundeffekte fällt mir grad ein nicht zu aggresiv aber schon").

The full selftest in all six modes, one at a time with rests, silent: the smithy's door swung open when you had just gone through another (the swing is now tied to the door gone through), and an evening visitor by the wall took E in hardcore (the test clears visitors).
Three readers went through the code (no browser); every finding was checked before it was fixed:
- Guests could use no door since 1.127 (interactTarget dropped `door`); guests never got what the host built (the world key lacked the yard; now part of it, and checked ten times a second, not every frame); in place mode the host's position was not sent.
- The forest clearing lies at 108.00000000000001: rooms side by side were refused (overlaps and houseDark now tolerate the last bit).
- A bed in the south half woke you outside; furniture right inside a door shut you in (the door now reaches deeper into the room when the step inside it is taken; a ban on such furniture was tried first and left the old hut's things no room); a room closing an inner yard could leave another house without a way out; a door into an inner yard counted as the last one.
- Phones: long menus showed 9 rows and the rest could not be reached (the roll lines are tappable; on a pad the key mark walks a long list); fishing by touch left a ghost thumb; the book's tabs closed it. Pads: A could not cast, nothing got you off the stool, A in photo mode left without a picture, a pad gone with a button held kept it held. Space skipping a shot swung the blade; a map open when you fell stayed; the logo stayed hidden after "Was ist neu"; a form that opened by itself swallowed a key's release.
- Frame cost: free() builds no strings per call, the ground asks terrainAt once per cell, the ink gain is found once per letter size, far villagers are not raycast in first person.
Sound effects, measured silent offline: hit, hurt, chop, block and snap round instead of buzzing (triangle for square and saw), 1 to 3 dB lower; the whip's crack 2 dB lower; quiet ones unchanged (a compressor was tried and lifted the quiet ones 4 to 6 dB: out again).

## v1.130 · 2026-12-02

**Für Spieler:** Im Haus flackert nichts mehr: Die Lampe im Zimmer flackerte wie ein Lagerfeuer, und dein Ritter sprang dabei zwischen schwarz und hell. Jetzt brennt sie ruhig, und die Laterne hat kein Zufallsflackern mehr. Die Haustür schwingt nach innen auf, und man sieht sie offen stehen. Vorher stand sie mit der Kante zur Kamera, als steckte sie in der Wand.

nothing flickers in the house, the door opens inward and shows (2.12., "immer noch am flackern und tür buggt in die wand").

His pictures: in the house the knight black, then lit, then black. A figure is drawn only where more than 0.17 of light falls on it; the room's lamp flickered like a campfire (7 % on a sine and 5 % drawn anew each frame) and the lantern drew 4 % anew each frame, so about that edge the whole knight went black and pale by turns and the floor's letters with him (the measure in 1.128 had held the dice still and so missed it). The room's lamp burns steady (a fifth value in rfloor's light), the lantern has no dice and burns steady under a roof, fires flicker smoothly on two sines, and a figure fades in from 0.17 to 0.22 instead of jumping. In the house over 60 frames the floor moves by 0.16, frame to frame by 0.01.

The door swung out to 94 degrees: edge-on to the camera, a thin line as if in the wall, and onto the knight just put outside. It swings in to 69 degrees and shows as a leaf standing in the room. Selftest: shut before E, open into the room after (house, smithy).

## v1.129 · 2026-12-02

**Für Spieler:** Die Blumen im Gras sind wieder wie vorher. Rund ums Lager am Anfang liegen dafür etwa ein Viertel weniger Äste und Steine. Gefällte Bäume wachsen nach: zehn Minuten nach dem Fällen, sobald du nicht hinsiehst. Bisher kamen sie nur zurück, wenn du geschlafen hast.

the flowers as they were, a quarter fewer twigs and stones round the camp, felled trees grow back (2.12., "nein blumen passten eh meinte steine und stöcke am anfang ganz bissl weniger" · "und bäume sollen nachwachsen wenndas nicht eh so is").

Flowers back to 1.127. DET.camp: 4 pickups of 8 tries, not 4 of 7, in an order that leaves enough on low graphics (counted round the camp: high 19 twigs and 27 stones instead of 25 and 36, low 8 and 8 instead of 8 and 14; the selftest wants 6 of each). Trees came back only when you slept (gone.clear) or reloaded, and before the first bed never: goneAt notes when one fell, and regrow (from clockTick) lets it stand again after ten hours of the clock, ten minutes of play, never before your eyes (more than 90 away, or another land). Checked in the page: felled pine, a stump; walked off, back, a pine. Selftest tools: not in sight, yes out of it.

## v1.128 · 2026-12-02

**Für Spieler:** Der Wasserfall fällt wieder nach unten: Die Streifen liefen hinauf. Er fällt jetzt bis ganz hinunter in den Teich, der Bach oben liegt flach, und am Fuß sprüht Schaum statt einer hellen Scheibe. Weniger Blumen im Gras und weniger Kiesel im Bach, und die Kiesel sind grau: Sie sahen aus wie Dinge zum Aufheben. Beim Zoomen bleibt das Bild gleich hell. Vorher wurde der Boden bei einer Stufe um ein Drittel dunkler. Die Haustür geht erst auf, wenn du mit E hindurchgehst, und schließt sich hinter dir.

the waterfall falls, fewer things that look like loot, the floor keeps its light when zooming, the door opens with E (2.12., "das sieht max komisch aus und er fließt aufwärts wos fallen sollte ... und es sind ein tick zu viel items" · "beim zoomen und gehen im haus flackert der boden hell dunkel und die tür soll erst nach E aufgehen").

The fall's strokes ran up (- uTime); now down. Water falls where its face stands up (upright(): two cells up the screen it is higher), not above 5.5: the brook over the fall fell too and the fall's foot lay upright as a still pool. The foam plate (one flat glowing ball, a disc of beads in letters) is seven small tufts. Flowers a third fewer, pebbles half and grey. Zoom: the same rug measured 89 78 70 70 47 43 44 40 37 35 from 3 to 12 pixels (at 7 the bold went and the gain fell); the fine letters stay bold and inkGain matches the ramp's ink to 6 pixels: 74 71 69 69 65 63 62 57 53 50. Walking measured frame by frame: no flicker. The door swings open only after E (doorT), shut again after 1.4 s; selftest checks shut before E, open after (house, smithy).

## v1.127 · 2026-12-02

**Für Spieler:** Häuser betrittst und verlässt du wieder mit E an der Tür, wie früher die Hütte. Einfach hineinlaufen geht nicht mehr, auch in Aschenfurt nicht. Beim Hineingehen kippt die Kamera nicht mehr langsam nach oben (dabei flackerte das ganze Bild), sie steht sofort im Winkel für drinnen. Beim Hinausgehen genauso. Mehrspieler: Mitspieler und Gegner bewegen sich jetzt flüssig. Vorher ruckten sie bei jeder Nachricht, 15-mal in der Sekunde, und ihre Beine liefen ungleichmäßig.

houses by E again, no flicker going in, smooth co-op (2.12., "und schau das multiplayer wirklich smooth läuft und im haus will ich wieder mit e reingehen einfach reinwalken ist komisch das war früher besser und wenn du reingehst und die kam hoch tilted dann flackert alles komplett").

- A house is gone into with E at its door, not walked into. The doorway had been open since 1.43; E (throughDoor, 1.112) was only a second way. crossesDoor (yard.js) now refuses any step of the knight's that would take him into a room or out of one (game.js, both axes); Ashford's houses get the same door (doorThing); a guest may use doors.
- The flicker: going in, the camera tilted from 47 to 61 degrees over a second and a half, and as the rows slid over the land every letter flipped (measured with the knight standing: the picture changed by 2.5 and 0.3 in turn until the camera settled, then 0). Through the door now the dark round the house and the angle change at once (after the cut 0.01 to 0.07).
- Co-op: knights and monsters chased the last message (15 and 10 a second), a jolt at each, and legs that hurried and slowed with it. Now snapshot interpolation (msgTime, snapIn, snapAt): the sender's clock plus the smallest delay seen, drawn 110 ms (knights) or 150 ms (monsters) behind on a straight line between two messages; a jump stays a jump, a reloaded sender's clock starts anew. In node with 20 ms of jitter the spread of the step per frame went from 0.094 to 0.009 (ideal 0.333).
- Selftest house: walking in and out without E fails, E at the door changes the view at once.

Checks: check.js, i18n, mp-test; selftest house, home, places, village ok (12 s, one mode; the full run waits until the user is not playing).

## v1.126 · 2026-12-02

**Für Spieler:** Mehrspieler: Ein Treffer oder eine Parade eines Gastes zählt nur noch, wenn er lebt, in derselben Gegend steht und der Gegner in Reichweite seiner Klinge ist, und nicht öfter, als eine Klinge schwingt. Vorher hätte ein Gast jeden Gegner und jeden Boss von überall aus treffen können.

a guest's blows and parries are checked by the host (2.12., "fix"). Before, the host believed every 'hit' and 'parry': a friend in the lobby could strike or stun any foe or boss in the host's land from anywhere, as often as they liked. mayStrike (coop.js) lets one count only from a living friend in the same land, within a blade's reach of the foe (40: the longest blade 8, a thrust 2.2, the body 3, the biggest foe 9, the rest for the lag), and no faster on the same foe than a blade swings (blows 0.15 s, parries 0.5 s, each with its own time). Tested in node with eight cases (in reach, too fast, parry after a blow, too far, another land, dead, a stranger).

## v1.125 · 2026-12-02

**Für Spieler:** Große Prüfrunde: 17 Fehler gefunden und behoben. Die Hohle Burg hat wieder ihre zwei Fackeln mit kaltem Feuer an der Treppe. Seit 1.121 fehlten sie. Glockenhall, der Giftsee und die Gruft der Wache teilten sich die Namen ihrer Gruppen: Wer eine in einer Gegend besiegte, traf sie in den anderen nie. Jetzt hat jede Gegend ihre eigenen. Läuft ein Goblin aus der Gruppe des Goblinkönigs davon, zählt die Gruppe trotzdem als besiegt. Vorher kam der König zurück. Bauen: Brichst du den ersten Raum oder das erste Bett beim Setzen ab, bekommst du genau zurück, was du bezahlt hast (vorher mehr). Reißt du eine Truhe oder einen Kleiderständer ab, bekommst du zurück, was darin lag oder daran hing. Gefallen kannst du nichts mehr benutzen und keinen Trank mehr trinken. Torvin gibt sein Schwert auch, wenn du das Goblinnest ausgeräuchert hast. Sehr alte Spielstände (vor 0.83): Was du gebaut hast, zieht jetzt mit dem größeren Hain mit. Der Erfolg „Das Ende der Nacht“ kommt jetzt auch, wenn der Abspann nicht lief. Mehrspieler: Als Gastgeber siehst du wieder die Kapitelbilder und den Abspann. Gäste behalten Axt, Spitzhacke und Fische. Die Truhen des Gastgebers bleiben zu. Ein fremdes Spiel kann dein Bild nicht mehr einfrieren und deine Lobby nicht schließen. Nach einem abgebrochenen Eingabefenster (Lobby beitreten, Namen ändern) reagieren die Tasten wieder.

a big round of checks (2.12., "mach mal einnfach eine große prüfrunde und bugfix runde"). Four readers went through saves and quests, combat and world, UI and co-op, lands and rendering; every finding was checked in the code before it was fixed.

- The Hollow Keep's two cold-fire torches had stood behind the stairs' comment since 1.121. check.js now also catches a call or a plain table entry at the very end of a comment (it would have caught 1.121 and 1.122; no false alarm over 80 versions).
- Bellhall, the Poison Lake and the Crypt of the Watch shared the pack ids g1-g3, so beating one beat them all; the lake's are now s1/s2, the crypt's w1-w3.
- A pack member that ran off for good (goblin, imp) never closed its pack: the Goblin King came back. packDone runs when the last one falls or flees.
- Building: putting back the discounted first room or bed refunded the full price (wood and stone could be multiplied); now exactly what was paid (lastPaid). Tearing down a chest or a stand destroyed what was in it; now it comes back.
- The fallen could still talk (E) and drink (R); not any more, and a window left open closes when you rise.
- Torvin's six goblins could not be had after smoking out the nest; the smoke counts.
- Saves from before 0.83 never moved their built pieces (fresh() filled in yardK); load reads the save's own.
- "The End of the Night" is also given by S.flags.finale, not only in the credits.
- Co-op: the host threw at every chapter picture (CHAPTER.includes on an object), so no credits; guests lost axe, pick and fish (KIT); a guest could empty or fill the host's chests; an armour number out of range froze the picture; 'full' and 'you' were believed from anyone; a cancelled text form left mode 'dialog' with no window, keys dead.
- Leaks: the walls' geometry on every zone change, the music's reverb and echo sends on every piece change.
- Selftest: the clock checks read clockShown (a narrow window puts the hour in the hero's box).

Checks: check.js, i18n (0/2091), mp-test, selftest sections places, saves, zones, clock, modes ok (16 s, one mode; the full run was stopped at the user's request, CPU at 108 degrees).

## v1.124 · 2026-12-01

**Für Spieler:** Die Hügel im Krähenhain sieht man jetzt auch von oben: Die Seite nach Nordwesten liegt im Licht, die andere im Schatten. Auf der Karte stehen sie als ^, westlich der Hütte und etwas südlich, auf halbem Weg zum See. Rehe, Hasen und der Fuchs sind zurück im Krähenhain.

the hills show from above, and on the map (1.12., "bin südwestlich da ist nichts"). They were there, and the eye's own view showed the slope; but from above the letters' grass knows only lit or in shadow (and by day the light is cut off at the top), so a slope looked like the plain. The cell pass now gets the hills (uHill) and shades the grass by its slope, light from the north-west as on a map (0.5 to 1.4); the picture's ground and tufts stay as they were. The map marks them ^ (thick at the top, thin at the foot), even where you have not been, and the legend names them. Found on the way: since 1.122 the Crowgrove had no deer, hares or fox; a comment in the middle of the line had swallowed its critters.

## v1.123 · 2026-12-01

**Für Spieler:** Die Angelplätze stehen als J auf der Karte, auch dort, wo du noch nicht warst. Die Angel baust du an der Werkbank. Das Bild ist einen Strich heller, bei Tag und bei Nacht. Ein Dach über dem Kopf ist fertig, sobald ein Raum und ein Bett stehen, auch wenn das Bett draußen steht.

fishing on the map, the first house, a notch brighter (1.12., while playing). "ich find nicht wo man angeln kann": the stools on the shore were on no map; they stand there now as J (gold), even where you have not been, and the legend names them where a place has one. "bett hab ich und haus und trotzdem ist die hauptquest 1 nicht fertig": the task asks for a room and a bed, but houseStands wanted the bed inside the room, and the building plan lets it stand outside; now a room and a bed anywhere will do (Grimm comes). "einen strich zu dunkel": the picture's last pass lifts everything a notch (1.08/1.04 to 1.16/1.12 by day/night); measured in the Crowgrove, mean light 77 to 82 by day, 16 to 19 at night.

## v1.122 · 2026-11-30

**Für Spieler:** Das Land ist nicht mehr flach: Im Krähenhain liegen südwestlich der Hütte zwei sanfte Hügel. Du gehst hinauf und hinab, oben siehst du über das Land; Gras, Bäume, Steine, Tiere und Gegner stehen auf dem Hang.

hills, in one land first (vault/Treppen Und Höhenstufen.md, part two). A land may have Z.hills [[x, y, r, h]] in the world: round and soft; groundAt (world.js) goes into heightAt, and standAt takes the ground under a rail. The flat ground stays; over it lies a fine grid (1.6) painted with the ground's own material, only where the land rises and a hair above the flat (syncHills, its texture coordinates following the ground's window). Grass tufts, the far wood, blood, every thing (place) and figure (moveActor) stand on it; footOf measures knee and head from where a thing stands. The Crowgrove: two hills (14 and 9) south-west of the hut, where nothing is built (at a house they lift 0.12 at most, at a way 0.63). The stairs selftest walks over one and finds grass on it.

## v1.121 · 2026-11-30

**Für Spieler:** Treppen haben echte Höhe: Die Treppe zur Hohlen Burg hat acht Stufen bis auf Kniehöhe, oben führt ein Absatz durch das Portal bis hinter das Tor, innen geht es wieder hinab in die Halle. Du steigst hinauf, die Sicht steigt mit, Gegner stehen auf ihrer Stufe; über das Geländer kommst du nicht. Auf Trittsteinen im Bach und auf Bootsstegen stehst du oben, nicht im Wasser darunter. Nach der Ausweichrolle blinkt der Ritter nicht mehr kurz nach.

stairs with real height, part one (vault/Treppen Und Höhenstufen.md). Things you stand on carry in KIND a function h(lx, lz) of their top in their own frame; heightAt (world.js) takes the highest, standAt never a rail. The knight (P.h), every figure (moveActor), the first-person eye, the lantern, the roll and whatever stands on a riser (place: the door, the bars) rise with it; up goes at most STEP_UP 2.2 a step, for foes too (climbs), down always (you drop, you glide up). Risers block only by their height (no footprint), a rail is a height of 60. The keep's stairs: eight real steps to 4.8 (they were 0.34 each, a ramp), a landing on through the portal past the gate (keeplanding), stairs down into the hall inside (a bone pile moved off them). Stepping stones (1) and jetties (1.5). The roofs check measures above the step one stands on. Selftests stairs and roll put off a story that starts on the way. The last 0.04 s of the dodge's grace no longer blink.

## v1.120 · 2026-11-30

**Für Spieler:** Bei der Blinden Abtei fällt am Waldrand ein Wasserfall in einen Teich; der Bach läuft quer über die Lichtung, wo du ankommst, über Trittsteine am Weg und neben der Kutsche in den Wald.

falling water at the Blind Abbey. A waterfall at the edge of the wood east of where you arrive, its pool, and a brook (ABROOK) across the clearing, over the way under two stepping stones and past the coach into the trees. Only Crowgrove, Ashford and Bellhall had brooks; the other lands have water of their own kind (the moor, the coast, the poison lake, the keep's lava).

## v1.119 · 2026-11-30

**Für Spieler:** Die Ausweichrolle ist eine Rolle: Der Ritter taucht nach vorn, zieht sich zusammen, überschlägt sich einmal und steht wieder; vorher duckte er sich nur und blinkte. Mitspieler rollen genauso. In Aschenfurt liegen hinter drei Häusern kleine Kräutergärten mit Zaun; das Dorf hatte keinen einzigen Zaun.

a real roll, and gardens in Ashford. The dodge roll was a duck and a blink: rollPose (render.js) tucks the knight in (knees to the chest, arms round them, head down), turns him once over forward about the middle of the tucked body and lifts him by his hull so he rolls on the ground, never through it; no blinking while he rolls. A friend's roll is counted out here the same way (his game only says that he rolls). Selftest roll. Ashford had not one fence: three small herb gardens behind houses, towards the wall (VGARDENS), one fence long and one deep, the corners meeting.

## v1.118 · 2026-11-30

**Für Spieler:** Der Knochenkönig sieht aus wie in der Vorlage: ein Schädel mit runden, dunklen Augenhöhlen, rotem Glühen darin, Nasenloch und Zähnen (er hatte Lider und eine Nase), weiße Rippen auf dem schwarzen Gewand (sie waren schwarz auf schwarz) und der Mantel über Schoß und Knien bis zum Boden (vorher lagen fleischige, helle Schenkel frei). Klaus, das Gerippe mit Hut, bekommt denselben Schädel.

the Bone King as in IMG_6274 (Plan 2.0, L6). A flag bones gives a skull's face without a bare body: round deep sockets, the glow small in them, no lids, no muzzle, a nose hole, the jaw of bone; legs and ribs of bone (his ribs were black on his black robe). Any seat now lays the robe over the knees and down to the ground, not only the low one: on his throne the king's pale fleshy thighs lay bare. Klaus gets the same skull. Compared to their templates: the pass and its gate, the keep's stair, the chain tower are close; the violet plain follows the video (V6) on purpose.

## v1.117 · 2026-11-30

**Für Spieler:** Die Fenster der Kirche in Glockenhall sind aus Bleiglas in Violett, Blau und Rosa, mit steinernem Mittelpfosten; die Rosette hat einen Steinring und ein Herz aus anderem Glas. Sev sitzt am Feuer, das Gewand fällt als ein Tuch über die Knie bis zum Boden; vorher standen zwei Röhren um die Schienbeine.

leaded glass and a robe over the knees (Plan 2.0, L7 and 2.9). The church's lancets were one flat violet with a black cross: bands of glass in three colours (violet, blue, rose), leaded between, a stone mullion, the point in rose; the rose window gets a stone ring and a heart of other glass. Sev sitting low by the fire: the robe over his shins was two tubes; one cloth now falls from both knees to the ground, round over the knees. Seats looked at (Sev, Paffer, the Bone King): no cloth through a seat. The pass walls are masonry as in the template, the striped rock face is gone; leaves lie everywhere already.

## v1.116 · 2026-11-30

**Für Spieler:** Hufe und Pfoten: Rehe, Ziegen, Kühe und Schafe stehen auf gespaltenen Hufen mit Kronrand und Afterklauen statt auf schwarzen Röhren; Fuchs, Katze, Wolf und Hase auf Pfoten mit Ballen und vier Zehen, die Jäger mit kleinen Krallen. Am Fuß von Häusern, Mauern und Türmen wachsen Moospolster, Gras und Farne.

hooves, paws and the foot of walls. A hoof was one black tube: cloven now, two toes with a cleft, the hairy rim of the coronet over them, the dewclaws behind; a paw was one ball: a pad and four toes in an arc, a hunter's with small claws. A new ground thing, moss (soft flat cushions), and at the foot of houses, walls and towers (WALLISH) moss, grass and ferns grow (WALL_DET; 35 cushions round the ten houses of Ashford). Fences are not strewn: one across a way would bar it; they are for places chosen by hand.

## v1.115 · 2026-11-30

**Für Spieler:** Wo die Wiese an einen Weg oder Platz stößt, liegt ein ausgefranster Rand aus getretener Erde; das Gras lief vorher wie ausgeschnitten bis an die Steine. Wegränder sind dichter: Grasbüschel, Farne und kleine Steine wachsen und liegen am Rand, einen Schritt neben den Steinen.

verges (Plan 2.0, 2.2 and 2.6). Where the meadow meets a way or a square the ground shader lays a ragged rim of trodden earth (the grass ran up to the stones as if cut out); beside a way the grass grows thick with ferns and small stones (EDGE_DET), a step off the stones (a way's stones are laid whole past the cell's edge, and a tuft lay on them). Capes measured against the legs standing, walking and running (the knight in three armours, Grimm, the revenant, the Nachzehrer): not one of 6,300 points of cloth inside a leg; nothing to mend there.

## v1.114 · 2026-11-30

**Für Spieler:** Tiere von nah: Die Nase sitzt flach und feucht glänzend vorn auf der Schnauze statt als schwarze Kugel, eine dunkle Maullinie läuft von der Nase zur Backe, und das helle Kinn hängt nicht mehr wie eine Wurst unter dem Maul.

animals up close. The nose was a black ball standing on the muzzle: flat on its end now and wet (NOSE_WET, smooth and glossy); a dark line of the mouth runs on each side from the nose back to the cheek; the pale chin is smaller and close under the jaw (it hung there like a sausage).

## v1.113 · 2026-11-30

**Für Spieler:** Die Augen der Tiere tragen einen feuchten Glanzpunkt; vorher waren es stumpfe schwarze Knöpfe.

the animals' eyes carry a wet glint (EYE_GLINT, on the eye's surface, its normal by the way the eyes look: forward on a hunter, to the side on the hunted); they were dull black balls that read as buttons.

## v1.112 · 2026-11-30

**Für Spieler:** Dein Haus hat menschliche Maße: Die Wände waren nur 1,70 m hoch und die Tür 1,30 m, der Ritter stand einen Kopf darüber. Jetzt Wände von 2,50 m, eine Tür von 2 m, Fenster auf Augenhöhe; die Häuser in Aschenfurt aus denselben Teilen ebenso. An der Haustür bringt dich E hinein und wieder hinaus. Die Tür zur Wand umbauen geht an der Wand daneben. Im ersten Raum stehen eine Werkbank für Werkzeuge und ein Werktisch, an dem du das Haus einrichtest: Bett, Truhe, Tisch, Kleiderständer, Kamin, Küche. Wer auf dem Heimweg hängen blieb, ging dort ins Haus, wo er stand, unsichtbar, und E klopfte bei ihm an, manchmal an deiner eigenen Tür. Jetzt geht jeder an seiner eigenen Tür hinein.

your house, as seen at 16:05 on 30.11. "i bin irgendwie zu groß": a room's walls were 17 high, its door 13, its ceiling 16.7, and the knight is 17.6; now ROOM_H 25, the door 20, the panes at a man's eyes, lamp, poster, ceiling and roof with them (the houses of Ashford are built of the same parts). "mit E reingehen": E at the door gave the wall's menu (the whole wall's reach tied with the door's, and the wall came first); the door has its own close reach now and takes you in or out (doorThing, throughDoor); the side still changes at the wall beside it. "innen einen craftingtable für indoor sachen und den für werkzeuge": in the first room a workbench (craftMenu) and a worktable (furnishing: the board's HOUSE group without rooms), by the walls where nothing stands (houseBenches). The knock at your own door: Hanno or Morwen went inside wherever their way ended; held up at your walls they stood unseen before your door and E knocked on them. They go in at their own door now. Selftest home; house changes a door from the wall beside it.

## v1.111 · 2026-11-30

**Für Spieler:** Äste und lose Steine sieht man jetzt: Statt vier dünner, dunkler Stäbchen im Gras liegt ein Haufen heller, trockener Äste über Kreuz, und lose Steine liegen als helles Häufchen da, auch nachts.

twigs and loose stones you can see. A twig was four thin dark sticks (radius 0.09 to 0.13) flat in the grass, hidden by it ('äste sieht man nit'): it is a heap of seven pale dry sticks now, crossed, some forked, up to a hand high; loose stones a pale little heap of five.

## v1.110 · 2026-11-30

**Für Spieler:** Kleidung der Leute: Die Ärmel liegen am Arm an und fallen in Falten, statt als Säcke abzustehen; die Puffschulter ist schmaler. Kittelröcke und Kettenhemden hängen in Falten, die zum Saum hin tiefer werden. Das Webmuster des Stoffs liegt nur noch als feiner Schimmer darüber, nicht mehr in Streifen.

people's clothes ("gogo mach passend"). The sleeves stood off the arm as two bags (from the front they read as boards): they follow the arm now, six folds down it, a little wider at the cuff (drapeGeo 0.56/0.58 above the elbow, 0.5/0.57 below, 18 sides), no deltoid under a sleeve and a slimmer puff at the shoulder seam. The tunic's skirt and the mail shirt hang in folds that deepen towards the hem (SKIRT_FOLDS) instead of a smooth cone. The weave of living cloth is fainter (depth .18 for .3, relief .32 for .4); at .12 raven-black rags at the coach window fell under the line where the rider is seen. Selftest coach: the camera took the window on the lamp's side or the shaded one depending on where the head sat against the coach's middle (18 or 27 from run to run, already in v1.106); it looks through both now and the lit one counts, so the line is 18 again (v1.109 had lowered it to 15).

## v1.109 · 2026-11-30

**Für Spieler:** Körper statt Puppenröhren: Rumpf und Glieder sind aus feineren Formen mit Muskeln, mit Bizeps und Trizeps, Unterarmbeugern, Oberschenkel mit dem Wulst über dem Knie, Wade und Schienbein, Brust, Brustbein, Schulterblättern und der Rinne der Wirbelsäule. Bei Monstern deutlich, unter Kleidung leicht, unter Plattenrüstung gar nicht. Die Arme hängen nicht mehr an einem Zapfen: Der Rumpf reicht auf Schulterhöhe bis zum Arm, und eine runde Schulter geht mit dem Arm mit.

bodies instead of puppet tubes (the user's choice after v1.108). Torso and limbs are drawn through more rings (smoothPf; the torso 24 sides, a limb 14) and the muscles swell on them where they lie (BODY_BUMP): biceps and triceps, the forearm's flexors, the quadriceps with its drop over the knee and the hamstrings, the calf in two heads and the shin's edge; on the torso the pectorals, the breastbone, the shoulder blades, the groove of the spine, the lats and the waist. How much shows (MK): bare skin all, a starved thing 0.8, cloth 0.45, mail 0.35, plate and bare bone nothing. The arms hung from a peg: the torso reaches out to the arm at the height of the shoulders (a girdle in the torso's bump) and a deltoid rides on each arm. A goblin is 11,500 triangles, a villager 14,300, built in 3 to 5 ms; the village at night (1920 x 1200, high, nine people) 9.1 to 9.4 ms a frame. Selftest faces checks the muscles and the budget. Selftest coach: the rags in raven black measure 18 or 27 from run to run, alike in v1.106 and v1.109; the black shape it guards against was 0 to 5, so the line is 15, not 18. The black void in a deep hood is faceted again (a smooth one was tried in v1.107).

## v1.108 · 2026-11-30

**Für Spieler:** Die Hände der Leute sind Hände: Handballen, Finger in drei Gliedern mit Knöcheln, ein Daumen und kurze helle Nägel statt runder Röhren. Handschuhe und Panzerhandschuhe bleiben, wie sie waren.

people's hands. A bare hand (cloth, rags) was a ball for a palm and four tubes; it is creatureHand now without claws, with short pale nails of its own (NAIL, smooth): palm, fingers in three joints with knuckles, a thumb on its mound. Gloves (mail) and gauntlets (plate) keep handOf.

## v1.107 · 2026-11-30

**Für Spieler:** Menschengesichter von nah: Die Köpfe der Leute sind keine Eier mehr. Sie haben eine Nase vom Brauenansatz bis zur Spitze mit Nasenflügeln, Augen in ihren Höhlen mit Augapfel, Iris, Pupille und Lid, geschlossene Lippen, Kinn und Wangenknochen. Die Haut der Leute ist glatter, sie sah aus der Nähe wie zerknittertes Papier aus. Brauen sind schmaler, die Lippen tragen kein Stoffmuster mehr. Odilas Tuch über den Augen ist ein Tuch statt eines eckigen Klumpens, und Klaus hat unter seinem Hut denselben Schädel wie die anderen Toten.

people's faces up close. The villagers' heads were eggs with a nose of balls, lips of striped cloth, eyes of woven white and a skin that read as crumpled paper. sculptHead carves a person's face too (o.human): a nose from the brow down to its tip and wings, the eyes a little in, closed lips and the line between them (their own colour, a shade redder), cheekbones, chin, the angle of the jaw, in finer rings over the face (44 x 40). Eyeball, iris and pupil are smooth and wet (tex 17) instead of cloth, the lid higher (lower, every face looked sleepy), the brows slimmer. People's skin in the shader is finer (cloth with tex 13: grain .42, depth .13, relief .18). Odila's cloth over her eyes is faceted cloth, not a lump of twenty faces; Klaus (a skeleton in a hat) is carved as the other dead. Selftest faces: villagers' heads carved, no woven eye whites.

## v1.106 · 2026-11-30

**Für Spieler:** Alle glühenden Augen sind rund, auch in Kapuzen, unter Helmen und bei den vielen Augen des Hohlen; vorher glühten sie als Sechsecke. Glöckner, Sammler und die anderen Gestalten in Kutten haben jetzt dieselben Krallenhände aus Knöcheln und dunklem Horn wie die übrigen Monster statt weißer Spieße.

the rest of the monsters' eyes and hands. Every glowing eye still built of twenty faces (in a hood, under a great helm, the many eyes of the Hollow, the beasts' heads) glowed as a hexagon; they are rounder spheres now. The shapes in cowls with claws (the Bellringer, the Collector) wear cloth and so had the people's hand with white spikes; a clawed hand is creatureHand now whatever it wears, with claws of horn. The fiend keeps its split skull: it is only on the title picture, tuned there.

## v1.105 · 2026-11-30

**Für Spieler:** Am Anfang: Äste und lose Steine ums Lager lassen sich jetzt wirklich aufheben. Sie lagen da, aber das Spiel fand sie nie. Ums Feuer liegen mehr davon, und es gibt sie auf jeder Grafikstufe. Das Irrlicht im Lager zeigt, was das Lager als Nächstes braucht: einen Ast oder Stein zum Aufheben, dann die Werkbank, dann den Bauplan. Es setzt sich genau auf die Stelle und erlischt, wenn du dort stehst, statt zu einem leeren Platz zu führen und gleich wieder aufzutauchen. Die Karte ist ruhiger: Die Wiese ist kein Meer aus Zeichen mehr, Bäume, Büsche und Felsen sind je ein Buchstabe, Werkbank und Bauplan sind eingezeichnet, die Auftragsmarke zeigt am Anfang auf die Werkbank, und Truhen im Unerforschten bleiben dunkel.

the start, as played on 30.11. at midday. "das mit stein und holz finden ist zu schwer": twigs and loose stones lay round the camp as details and even carried their node, but nearNode only looked in objectsIn, so they could never be picked up; it looks among detailsIn now (so does the pale ring for the first twig and stone), more of them lie round the fire (DET.camp, within 60), and on the lowest graphics the first try still lays what can be picked up (64 round the camp on high, 22 on low and middle). "die irrlichter machen nicht wirklich sinn": in the camp the guiding wisp led to where Grimm's coach will stand, an empty spot, went out there without a sign and came straight back every frame (hintT stayed over 180, outside the camp too); now it shows what the camp needs (campGoal): the nearest twig or stone while wood or stone is short, then the workbench, with the hatchet the building board; it settles on the spot and goes out only when you stand there, then rests. The quest mark shows the bench, then the board (there was none at the start). "die map ist ziemlich unübersichtlich": the meadow is a few dots instead of a wall of quotes, trees, bushes and rocks one letter each (MAP_PLAIN), bench W and board B on the map and in the legend, and in unexplored land only the quest mark shows (gold chests gave away the farm, the mill and the island). Selftest section camp checks each, red with the old nearNode.

## v1.104 · 2026-11-30

**Für Spieler:** Monstergesichter von nah: Die Köpfe sind keine glatten Eier mehr, sondern geformt, mit Brauenwulst, tiefen Augenhöhlen, Wangenknochen, eingefallenen Wangen, Schläfen und einem Mund mit Lippen, der quer durchs Gesicht schneidet. Die Zähne sitzen einzeln, schief und lückenhaft. Die Augen glühen rund statt als Sechsecke, die großen mit Pupille und einem Lid, das böse herabhängt; leere Augenhöhlen sind dunkel und tief, mit einem Funken darin. Skelette haben einen Schädel mit Nasenloch und einem Unterkiefer aus Knochen. Monsterhände haben Handballen, Knöchel, Finger in drei Gliedern und einen Daumen, und gebogene Krallen aus dunklem Horn statt weißer Spieße.

the monsters' faces and hands up close. Every creature's head was the same turned egg with hexagons for eyes and a strip of black with triangles for a grin. sculptHead carves the skull's profile in fine rings (closer round the face than over the back) and presses into it and draws out of it a face: the ridge of the brow, sockets as wide as the eye in them (empty ones wide and deep), cheekbones with the cheek fallen in below, temples, a snout, the hole of the nose, a mouth cut from cheek to cheek with lips round it, the angle of the jaw, the chin. The dark of the mouth and of the sockets is laid on what is carved, teeth stand one by one, crooked and with gaps, of bone (a yellowish white was read as mail). Eyes glow round, a big one with a pupil and a lid that hangs low over the inner corner; a skeleton's sockets hold a spark, its lower jaw is a bow of bone with teeth (mandible), the roof of its open mouth dark. bareHead (the fused one, the crawler) is carved the same. creatureHand (by the technical-artist of a /team-polish run): palm with heel and knuckle ridge, fingers in three joints with knuckles that show, a thumb on its mound, curved claws of dark horn growing from a nail bed instead of white spikes; people keep handOf. A kind's head and hands are carved once and copied (SCULPT_MEMO, HAND_MEMO): a further goblin builds in 1.9 to 2.9 ms, as a villager. Twelve goblins in view cost what twelve villagers do (M4, 1920 x 1238, high). Selftest section faces: a carved head, skin and dark facing out (they were turned in once), round eyes, no cloth in a face, horn claws, build time.

## v1.103 · 2026-11-30

**Für Spieler:** Ego-Sicht: Die Klingen haben jetzt einen echten Schliff aus Stahl mit Mittelfuge, dazu Parierstangen, Knäufe und Zwingen aus Metall statt Stoff. Die Finger liegen am Griff, der Daumen um ihn herum statt mitten hindurch. Schilde sind für die Nähe gebaut: der Rundschild aus Brettern mit Eisenrand, Bändern und Buckel, der Turmschild mit Holzrücken und Armriemen. Die Faust hält die Griffstange, beim Tragen wie beim Blocken. Blut liegt als dunkle, nasse Lache mit ausgefranstem Rand und Spritzern am Boden statt als rotes Achteck. Die Monster sind wirklicher: Haut mit Flecken und Adern, Erdtöne statt Neonfarben, sehnige Glieder, ein Skelett aus Knochen, und der Wolf ist jetzt ein Wolf, mit Fell, Nackenhaar und roten Augen. Blasse Haut glänzt nicht mehr wie Chrom. Die Nebelsperre ist durchscheinender Nebel, der grüne Brunnen zeigt keine schwarzen Kästen mehr, Fichten werden in der Ferne nicht mehr durchsichtig, und der Lavaboden der Hohlen Burg flimmert nicht mehr. Die Kirche von Glockenhall ist höher, ihr Turm mit Spitze und Kreuz steht über dem Dorf. Der Nachthimmel der Bildansicht ist etwas dunkler. Werkstatt: alle Gegenstände auf einen Schlag, alles bauen (überall, kostenlos), die Uhr vorstellen, und eine Anzeige mit FPS, Bildzeit, Zeichenaufrufen, Dreiecken, Speicher, Auflösung und Gegnern, jede einzeln an und aus.

what the user saw on the morning of 30.11. In first person the thumb ran through the grip: fistModel takes the radius of what it holds, the fingers lie on it and the thumb goes round it in an arc. The shield hand held nothing: fpShield is a shield built for close up (round: six boards, rim, bands, boss; heater: steel face, wooden back, arm strap) with a slanted bar behind its middle (SH_BAR); the shield is placed first, the fist sits on the bar, the forearm follows. Blades, guards, pommels and ferrules are steel now (hexLoft, fpBlade, fpGuard; tex 20/21): the cloth they wore read as planks. Blood is a lit pool cut from a quad (BLOOD_CUT, BLOOD_PIC; a red octagon before). The mist that bars a way is see-through (MIST_M). The dragon fountain's water and rim no longer share a plane (black blocks). The far wood is there on every graphics level (on the lowest the spruces dithered into nothing), tinted like the near needles, the haze over it. The lava of the Hollow Keep is mostly crust with glowing cracks and breathes slowly, its seams soft far off. The night sky of the picture is about 15 % lower. The church of Bellhall is taller (walls 35, tower 96, spire to 146), same ground plan. Monsters: hide with blotches and veins, earth tones, sinewy limbs, a skeleton of bone without the black plate in its ribs, pale skin no longer taken for plate steel (HIDE; the fused one shone like chrome), black holes no longer mirror the sky, and the wolf is grown from the beasts' body (wolfBeast): fur, low head, brush, hackles, fangs, red eyes. The workshop: all items, build everything (any piece, anywhere, for nothing: S.flags.devBuild), the clock three hours on, and gauges over the game (OPT.devG, devTick): frames a second, frame time, draw calls, triangles, memory, dynamic resolution, foes, and a panel of figures, each on or off. Selftest section morning checks each of these.

## v1.102 · 2026-11-29

**Für Spieler:** Bleibst du stehen, landet deine Krähe vor dir, ein wenig links, wo du sie sitzen siehst, und nicht mehr irgendwo hinter deinem Rücken.

the crow lands where you see her. Standing still a while, she came down at whatever point of her circle round you she had reached, often behind your back; now she lands before you and a little to the left (P.fa - 0.55, at 6), in sight in the picture view. Selftest crow: she does not land behind you.

## v1.101 · 2026-11-29

**Für Spieler:** Klaus singt jetzt auch von deiner Krähe, mit ihrem Namen, und davon, wie viele Gesuchte vom Brett du erlegt hast. Fällst du in Light-Hardcore, greifst du an der Stelle zuerst dein Bündel und nicht das Kreuz daneben. Vorher kam man an das Bündel nicht mehr heran. Irrlichter fängst du jetzt aus jeder Richtung; wer nach Norden oder Süden ging, scheuchte sie vorher auf, als würde er rennen. Nach einem Ortswechsel schleudert die Laterne nicht mehr; der Pfosten der Krähe bleibt an seinem Platz; ein Haus um einen größeren Innenhof behält seine Tür nach draußen. Im Mehrspieler sehen Gäste die Gesuchten groß und hören ihren Namen, und gefangene Irrlichter bleiben ihnen. Die Unterarme in der Bildansicht sind zum Ellbogen hin voller und am Handgelenk schmal, eher Arm als Rohr.

what a second fresh reviewer found in v1.92 to v1.99, and two small things. (S1) In light hardcore the new cross stood on the very spot of the bundle, both of no size, and the pick took the first: the cross; the bundle could not be reached any more. The bundle now comes first in STATIC. (S2) The wisps heard the pace as hypot(vx, vy * A), but a step on the ground is hypot(vx, vy): walking north or south counted as running and scared them off. (S3) A jump of place still flung the lantern for some frames (the speed was smoothed in before its cap): a speed over 80 is no speed. The crow's post was tested against STATIC while the place's things were being made, which is still the last place's: it is placed by your own yard now. A guest kept no wisps (KIT) and saw the named beasts plain (the foe message carries their name now, checked against WANTED). The courtyard fix of v1.95 knew a yard of one cell only: enclosedAt floods the empty cells and calls a yard closed when the flood never leaves the house. The selftest's lantern check looked at the ring, not the panes. Each finding has a check in the selftest now (falls, wisps, fp, crow, house). Klaus sings of your crow by name and of the wanted you slew; the forearms are fuller towards the elbow and slim at the wrist.

## v1.100 · 2026-11-29

**Für Spieler:** Im Fotomodus geht das Auge mit Q (oder Bild ab) in Stufen hinunter bis knapp über die Halme und sieht dabei weiter, bis etwa hundert Grad: der Blick von unten wie in den Vorbild-Videos. R (oder Bild auf) hebt es wieder. Beim Verlassen ist alles wie vorher.

a low eye for the photo mode (vault/Video-Inspo.md V5). The reference videos look up at their world from just over the ground, wide; the player's eye stays at its height, but in the photo mode Q (or Page Down) now takes it down in eight steps to 6 over the ground (just above the grass) and widens the view from 84 to 102 degrees, R (or Page Up) raises it again; leaving the photo mode puts both back (photoH, ui.js; fpPlace, fp.js). Selftest photo: q goes low and wide, r raises, nothing stays after (the photo mode draws every second frame, so it steps two).

## v1.99 · 2026-11-29

**Für Spieler:** In der Bildansicht hängt die Laterne an einem Bügel unter deiner Faust und pendelt echt: Drehst du dich, bleibt sie zurück und schwingt nach, gehst du los oder bleibst stehen, schwingt sie mit, und nach zwei, drei Schwüngen hängt sie wieder still. Sie hängt jetzt frei neben deinem Arm statt dahinter. Der Schild liegt am Unterarm in seinen Riemen, und du siehst seine Rückseite mit Armriemen, Griff und Polster, wie man einen Schild eben sieht. Beim Blocken hebt er sich weich vor dich, aufrecht und mit dem Gesicht zum Gegner; vorher zeigte er dir sein Wappen. Die Angelrute ist aus heller Esche, etwas kräftiger und an den Ringen mit dunklem Garn umwickelt: Vorher verschwand sie vor dem Nachthimmel.

hands that hold things (the user, 29.11. night: "die laterne in der hand in dk ansicht braucht noch physik und das modell wie er waffen schilde und laterne und vermutlich auch angel hält benötigt viel verbesserung"). The lantern was a rigid thing on a stick under the fist, hanging behind the forearm and out of sight; now the grip with a ring at its foot stays in the fist and the lantern hangs from the ring on its bail and swings (swingLantern, fp.js): a weight on a string under the world's gravity, worked out round the eye in the world's directions, so that turning, looking up or down, a blow or a step move the ring and it follows late; starting and stopping push it (the eye's own speed, smoothed, a jump of place ignored); friction calms it in two or three swings, and it never swings more than about 52 degrees. The left elbow lies further out, so the lantern hangs clear beside the arm. The shield was held backwards: at rest you saw its face from the side, blocking it showed you its crest; now it lies along the forearm in its straps (the forearm gives its width, held more upright, upright when blocking), its back to you with an arm strap, a grip and a pad, and it comes up before you eased instead of in one jump. The fishing rod is pale ash, stouter, its rings bound with dark thread: a dark thin rod vanished against the night. Selftest fp: the left elbow out of sight, the lantern in sight, hanging still, swinging when you turn and settling again; the shield shows its back and stands upright to block.

## v1.98 · 2026-11-29

**Für Spieler:** Drei Oberflächen aus den Vorbild-Videos: In der Kristallgrotte zieht sich ein Netz blau glühender Adern durch den Fels am Boden, auf der Violetten Ebene leuchten die Fugen zwischen den losen Platten kalt cyan, und in der Hohlen Burg fließt Lava zwischen blau marmorierten Platten.

three surfaces of the reference videos (vault/Video-Inspo.md V6). The ground shader takes uGlow per place (veins, seams, lava in the zone table): in the crystal grotto a net of electric blue veins over the rock underfoot (Voronoi edges bent by noise, pulsing, only in patches, with a faint halo); on the Violet Plain the seams between the loose plates shine a cold cyan; in the Hollow Keep the seams between the slabs are lava, orange to yellow and drifting, wider, throwing a glow onto the slab edges, between the blue marbled slabs the night already gave them. The selftest: the named beasts of v1.97 could walk into other sections' places (a goblin in the smoked nest): play() marks them slain for the rest of the test; the wisp section clears a fall left over from another.

## v1.97 · 2026-11-29

**Für Spieler:** Am Pranger in Aschenfurt hängen Steckbriefe: Gustav der Ungewaschene, Lieselotte, Herr Krummbein, der Graf von Gestern, Onkel Moder und Mutter Zwölfauge, drei auf einmal. Jeder geht nachts in seinem Gebiet um, größer und viel zäher als seinesgleichen. Erlegst du einen, bekommt sein Steckbrief einen roten Stempel, und am Brett wartet das Kopfgeld. Wer alle sechs holt, ist Kopfgeldjäger.

wanted posters (vault/Fünf Sachen 2.md, the fifth of five). By the pillory on the square of Ashford stands a roofed board (wantedboard) with three posters at a time out of six (WANTED, game.js): Gustav the Unwashed (a ghoul of the Mistmoor), Lieselotte (a she-wolf of the Raven Pass), Mister Crookleg (a goblin of the crystal grotto), the Count of Yesterday (a skeleton of the Blind Abbey), Uncle Mould (a crawler of the poison lake), Mother Twelve-Eyes (an aufhocker of the grotto), each with a few dry lines and its bounty. When foes roam, once a visit, the named one is sent into its place 70 to 95 away (wantedTick): 3.5 times the life, 1.4 times the blow, 2.5 times the poise, drawn 1.4 times as big; coming within 45 you hear its name. Slain, it is marked; its poster gets a red stamp across it, the bounty waits at the board, and when it is paid the next poster goes up. An achievement for all six, Bounty Hunter. Selftest section wanted.

## v1.96 · 2026-11-29

**Für Spieler:** Die Irrlichter im Nebelmoor lassen sich fangen. Geh auf eines zu, es treibt vor dir her, aber langsamer, als du gehst; wer rennt, ausweicht oder zuschlägt, scheucht es hoch und davon. Drei Irrlichter leuchten in einer Irrlichtlaterne, die du auf deinem Hof bauen kannst, kalt und blau. Morwen kauft sie auch, acht Silber das Stück.

will-o'-wisps to catch (vault/Fünf Sachen 2.md, the fourth of five). The wisps that drift over the land (seven in the Mistmoor, three elsewhere) can be caught now (updateWisps): walk up to one and within 3.6 it is yours; while you walk within 12 it drifts ahead of you at 9, slower than you walk (15); whoever runs (faster than 20), rolls or strikes within 22 scares it up and away, rising till it is gone. S.wisp is carried (CARRY: hardcore loses it, the bundle keeps it). Three of them, two wood and an ore make a wisp lamp for the yard (wisplamp, in the catalogue from the start, under yard): a cage of iron on a post with three cold lights in it and a blue light round it. Morwen buys them, eight silver each. In the inventory with what they are good for. Selftest section wisps.

## v1.95 · 2026-11-29

**Für Spieler:** Beim ersten Besuch bleibt der Hinweis stehen, wenn du das Handy drehst; vorher sprang ein halb fertiges Hauptmenü an seine Stelle. Ein Haus von früher, dessen Räume einen Hof ganz umschließen, behält seine Tür nach draußen und nicht die in den Hof. Ein Todesstoß lässt keinen alten Blitz mehr am Himmel aufleuchten, auch nicht bei klarem Wetter. Steht die Grafik auf niedrig, spart sich das Spiel das Sortieren der Schatten, die es dann gar nicht gibt. Von oben im eigenen Haus verschwindet jetzt auch der Balken über der Südtür mit ihrer Wand.

what a fresh reviewer found in v1.80 to v1.91 (the big check of 29.11.). (1) On the first visit, turning the phone or resizing the window put a half-built main menu over the notice, whose buttons the notice's guard then swallowed: the resize redraws the main screen only once the notice is accepted. (2) A house from before whose eight rooms close round an empty yard could keep, as its one door, the door into that yard: a side opens to the outside only if the cell beyond it is not closed in on all four sides (openSide, used for counting, keeping and adding doors; the walls round the yard still stand). (3) A death blow or the boss's beam flashed the last bolt again at its old place, also out of a clear sky: a bolt is made only for a flash of the storm, and shows for 0.45 s after (boltAt). (4) shadowLod walked the scene even with no shadows (graphics low): it returns at once. (5) A hut that could not move yet got its one-door migration before it had rooms, and two doors after: the migration waits for the rooms. (6) The beam over a south door stayed standing over the doorway seen from above inside: the door is cut away with its wall (yard and village). Selftest: a ring of rooms in house, a new section bolt.

## v1.94 · 2026-11-29

**Für Spieler:** Wo du fällst, steht danach ein Holzkreuz auf einem Erdhügel. Seine Inschrift sagt, wer schneller war, und fällst du am selben Fleck noch einmal, wie oft schon: für jedes Mal eine Kerbe im Querholz.

a cross where you fell (vault/Fünf Sachen 2.md, the third of five). When the knight falls (markFall, game.js), the spot is kept in S.graves: the place, where, how often, who was quicker. A fall within 9 of a cross adds to it; twelve at most, the oldest goes. Each stands in its place (fallThings, with the bundle and the stools in refreshThings): two laths askew on a heap of earth, a notch in the crossbar for each time (fallcross). Its inscription: who was quicker; the second time, again who; from the third, how many times, and that one should keep away from this place, and he does not. Not for a guest (the world is someone else's), not in ultra hardcore (the knight is gone), not indoors. Selftest section falls.

## v1.93 · 2026-11-29

**Für Spieler:** Neben deinem Haus im Krähenhain sitzt eine Krähe auf einem Pfosten. Gib ihr an drei Tagen je einen Fisch, dann gehört sie dir: Sie fliegt mit dir, setzt sich neben dich, wenn du stehen bleibst, krächzt, wenn sich etwas anschleicht, und legt dir manchmal morgens etwas Glänzendes vor die Tür. Grimm weiß, wie sie heißt. Alle Krähen haben jetzt Flügel, die spitz zulaufen und sich beim Sitzen flach an den Leib legen, einen Schnabel, der sich zur Spitze biegt, und schwarzes Gefieder mit blauem Schimmer.

a crow of your own (vault/Fünf Sachen 2.md, the second of five). A wild crow sits on a crooked post by your house in the Crowgrove (crowThings, yard.js). It takes one fish a day, raw or fried; on the third day it is yours and you know its name (Agathe, Kunigunde, Mathilda or Hedwig), and the next letter from Grimm says he knew it once. It flies with you round about you at a few strides (crowTick), lands beside you when you stand still a while, circles over the roof when you are inside, stays out of caves and houses that are other places; when a foe comes within 70 it caws, once for each, and then holds its beak for 20 seconds; of a morning, by the day's number, it now and then leaves silver, a lump of ore or a button on a scrap of cloth before your house (glint). An achievement, Friend of Crows. Found on the way: the post looked for its place with buildFree and stood in its own way, so it moved on at every rebuild; now it does not count itself. And every crow is new: they were built to be seen from above, with wings like boards that hung down when they sat; now the wings are flattened cones, broad at the shoulder and running to a point, upright and flat along the flank when it sits with the tips crossed over the tail (poseWings, Euler order ZYX), a bill bent down at the tip, a darker coat with the blue sheen at the rim. Selftest section crow.

## v1.92 · 2026-11-29

**Für Spieler:** Der Mond schaut zu. Seine Augen folgen dir über das Land, für ein Foto zwinkert er, wenn du fällst, lacht er, und hast du einen seiner Großen erschlagen, zieht er einen Tag lang eine saure Miene.

the moon watches (vault/Fünf Sachen 2.md, the first of five new things in the user's style). Its eyes follow you across the land: the light in each slit moves with where you stand against the place's arrival point, along the face's own axis, and looks down onto the land. In the photo mode it shuts one eye and holds the wink for the picture; when you fall it laughs, eyes squeezed into arches, its mouth gaping, bobbing in the sky; when one of its great ones falls it keeps a sour face for a day of the clock (S.sour), its grin bent into hanging corners with the needles still in it. Sky shader uniforms uMood (look x, y, wink, laugh) and uSour; moonMood (game.js) runs in every mode, the photo mode too. Selftest section moonmood. The big check of the evening: the selftest in all six modes; in the devgame two checks counted costs, which it refills (devFill): they skip it now. The old wishes in the vault checked against the code and ticked.

## v1.91 · 2026-11-29

**Für Spieler:** Bei Gewitter zuckt jetzt ein echter Blitz über den Himmel: ein gezackter, weißer Strahl mit einem Ast und blauem Schein, der hinter den Dächern einschlägt, wenn der Donner kommt.

a bolt in the sky (Video-Inspo V4). In rain the lightning was only light; now the picture view draws a bolt with each flash: a jagged trunk from the clouds to the land and one branch off it (midpoint displacement across the view), 260 to 340 before the eye and within its view, a ribbon turned to the eye, white and added onto the night with a blue glow round it, flickering with the flash and gone with it, made anew each time. The selftest's water check read the shallows 1.74 to 3.1 times the deep over its patch, by what the earlier parts leave behind; its bar is 1.6 now (1.8 was set for the old nine pixels).

## v1.90 · 2026-11-29

**Für Spieler:** Laub liegt jetzt als kleiner Haufen mit verstreuten Blättern im Gras, nicht mehr als flache orange Scheibe.

leaves in a heap, not a disc. leafpile was one sphere pressed to 0.22 of its height: by day an orange disc lying on the grass like a sticker. Now a low heap in two colours with nine single leaves blown off it, lying every which way.

## v1.89 · 2026-11-29

**Für Spieler:** Schneller: Kleine Dinge und solche weit weg werfen keinen Schatten mehr, wo man ihn ohnehin nicht sähe. Im Dorf sind das halb so viele Schatten-Durchgänge und insgesamt ein Drittel weniger Zeichenaufrufe pro Bild. Die Schultern der Leute sind flacher und fallen weicher in die Arme.

shadows only where they show. Measured in the village (picture view, graphics high, M4): 2,138 draws a frame, 1,275 of them in the shadow pass; 2,071 meshes cast, 1,202 of them more than 120 from the player, 586 smaller than radius 2 (a speck of a few texels in a 2048 map over 240 units, for a draw each). shadowLod() decides every tenth frame round the middle of the shadow: only what is radius 0.9 or more and nearer than 90 casts, whatever is bigger than radius 8 always (a house, a cliff); each mesh keeps in userData.cs0 that it was made to cast. After: 1,496 draws (-30 %), the shadow pass 636 (-50 %), 781 casters, 0.3 ms per run; the selftest's light and shade checks unchanged. People's shoulders flatter.

## v1.88 · 2026-11-29

**Für Spieler:** Die Leute sehen nicht mehr aus wie Schaufensterpuppen: Die Schultern fallen rund in die Arme statt als Knauf daneben zu stehen, die Arme hängen am Körper, die Ärmel fallen gerade statt wie zwei Trompeten, und Stoff glänzt nicht mehr wie Plastik. Marktstände haben eine Stoffmarkise, die zwischen schiefen Stangen durchhängt und vorn in Zacken endet, mit einer Laterne darunter. Der Karren rollt auf großen Speichenrädern mit Eisenreif, die Zäune stehen schief mit spitzen Pfosten.

people that are not shop dummies, a market of cloth and spoked wheels (the user, 29.11.: "die modelle bissl mehr mühe bitte"). The arm stood beside a narrow chest with a knob on top: now a shoulder slopes from the chest into the arm (not under pauldrons or plate, not on the starved), the top of the upper arm is flatter, the arms hang closer at rest (0.06 instead of 0.1). Sleeves of cloth flared to 0.78 above and below the elbow, two trumpets stacked: now 0.6; a robe's wide sleeve 0.82 instead of 1.05. Woven cloth shines less (0.12 instead of 0.3; metal and brass keep theirs). The market stall has an awning of cloth in six stripes that sags between crooked poles, the back ones taller so it falls to the front, a row of points hanging from its front edge, a lamp hung under it. The cart rolls on two big wheels with eight spokes, a hub and an iron tyre, its shafts resting on the ground. The fence has pointed posts leaning each its own way and rails sagging between them.

## v1.87 · 2026-11-29

**Für Spieler:** Im Startbild liegt jetzt ein richtiges Gehirn im gespaltenen Schädel: Aus beiden Hälften quillt rosa Masse, durch die sich dunkelrote Furchen winden wie bei einem echten Hirn. Darum die Schädelwand im Schnitt, mit Knochenplatten und rotem Mark, und die Hirnhäute. Die große glühende Kugel in der Wunde ist einer schmalen Glutnaht gewichen, damit man sieht, was im Kopf ist.

a brain in the split head of the title (the user, 29.11.: "die startscreen animation verbessern also das innere vom kopf halt mit dem gehirn genauer"). Made with the project's team-polish skill: a performance-analyst set the budget (at most +6,000 triangles, +6 draws, 8 ms to build, no shadows from the inside), a technical-artist designed the cut faces (the wall of the skull in section: hard plates and red marrow full of pores; a dark red skin of membranes; built per half as grids, one mesh per material, no shadow). Its flat section of the brain lay on its edge from the title's camera and read as stripes, so the brain now swells out of each half: half an egg of it, lifted on the folds and sunk in the furrows, the furrows where a bent field of waves passes nought, pink matter with dark red furrows winding through it. The great glowing ball in the wound became a thin burning seam. Measured on an M4: the fiend +4,552 triangles, 5 ms to build, 4 draw calls fewer per frame (the inside casts no shadow), frame time unchanged (wide 4.8 ms, close 3.3 ms). Leaving the title also clears its layout classes.

## v1.86 · 2026-11-29

**Für Spieler:** Der Startbildschirm ist aufgeräumt: Links steht eine ruhige Spalte mit Weiter, Einzelspieler und Mehrspieler, die Szene in der Mitte bleibt frei. Keine Tasten in Klammern mehr, nichts blinkt, alles ist zum Anklicken. Unter der gewählten Option zieht sich eine goldene Klinge heraus. Das App-Icon ist jetzt der rote Mond mit der Burg aus dem Titel. Auf dem iPhone das Symbol einmal vom Home-Bildschirm entfernen und neu hinzufügen, dann erscheint das neue.

a clean title screen, the red moon as the app icon. The user, 29.11.: "der start screen sieht irgendwie komisch aus mit den ganzen menüs usw mach den clean halt den ganzen optionen zum anklicken" and "das kleine logo anpassen auf den roten kreis". The first screen (body.tmain): on a wide screen a quiet column on the left (the logo smaller, the line under it spaced by the page so the words keep their gaps, CONTINUE in gold with where the knight stands and how far, SINGLE PLAYER, MULTIPLAYER; small below: what's new, leaderboard, full screen, the other language), the scene free in the middle; under the chosen word a thin golden blade draws out (the arrows' mark and the pointer alike; no motion when reduced motion is asked). No keys in brackets any more and nothing blinking anywhere on the title (tkey hides the key, tpick drops the gap after it; the keys still work), the slots numbered softly; the pages under it keep their centred layout with a small logo. Held upright, everything below the scene without the moon and the line; a phone held sideways gets its own small step; the foot is one quiet line each side. The icons (180, 192, 512) are drawn from moonArt() with its gradient, the letters squeezed to the 0.6 width the art is made for; the favicon is the same moon as a vector with the castle in front of it; the links carry ?v=2.

## v1.85 · 2026-11-29

**Für Spieler:** Feuer brennt jetzt wie Feuer: ein kleiner gelbweißer Kern unten, ein oranger Körper, rote Zungen, die zur Spitze hin dunkel werden. Vorher brannte das Lagerfeuer als weißer Kegel mit riesigem Schein. Fackeln haben einen Kopf aus pechgetränkten Lumpen unter einem Eisenband und eine schmale, hohe Flamme.

fire that burns like fire. In the picture view every fire is three billboards added onto each other (render.js FLAME_FS); their colour hung only on how deep inside a point lay, times 1.5, so laid over each other they burnt white from the logs to the tips and the glow made a great white cone of it (the user, 29.11.). Now by height as a fire burns: a small white-yellow heart low in the middle, an orange body, red tongues darkening at their tips, a little breathing; the side tongues weaker (uK 0.62), the middle one a little lower. The torch has a head of rags soaked in pitch under an iron band and a tall narrow flame (it carried a campfire's flame on a stick).

## v1.84 · 2026-11-29

**Für Spieler:** Die Tiere sind neu gebaut: Reh, Fuchs, Hase, Katze, Ziege, Schaf, Moorkuh und Ratte haben jetzt Muskeln an Schulter und Keule, einen Kopf mit Stirn, Schnauze und Ohren, und Hinterbeine mit dem Knick nach hinten. Das Fell glänzt nicht mehr wie Plastik. Der Fuchs trägt eine buschige Lunte mit weißer Spitze, das Schaf ein Vlies aus Locken, die Katze einen Ringelschwanz. Das Aschehuhn steht endlich auf zwei Beinen, mit Kamm und Schwanzfedern.

the animals built anew (the user, 29.11.: "die tiere sehen schlecht aus"). beast() is grown from curves as the horse is: a trunk lofted from rump to chest (closed: the old one showed a hole in its chest), the belly drawn up, shoulder and haunch swelling out of it, a neck from the chest, a skull with brow, cheeks and muzzle, wet eyes, a nose, ears as leaves with a dark hollow, legs with a knee or hock, a thin cannon and a hoof or paw. Standing, the hind legs bend back at the hock (bend -1, a little longer than their reach). A matte coat: texture 22, hair drawn fine and hardly shining (the sleek horse's coat, 19, made glossy toys of them). The fox has a brush with a white tip, the cat a curling tail, the cow a tuft and horns out, the goat horns swept back and a beard, the sheep a fleece of small curls and a dark face, the moor cow is as dark as peat. The ash hen stood on four legs: bird() gives it two, a comb, a wattle, a beak, wings and a fan of tail feathers. The still parts are merged per material (bake): fewer draws than before. The selftest finds the skull by a tag. Its water check measured inside one glyph since the letters grew (v1.82): the same shallows read 30 or 78 by the zoom; now it averages over the patch the water round the point allows.

## v1.83 · 2026-11-29

**Für Spieler:** Wände wie in The Forest: Geh im Haus an eine Wand und mach daraus eine geschlossene Wand, eine Tür oder ein Fenster, an jeder Seite, auch an den Giebeln. Ein Haus hat nur noch eine Tür, wo du sie willst. Die letzte Tür lässt sich nicht zumauern, und wer einen Raum vor die einzige Tür baut oder den Raum mit ihr abreißt, bekommt eine neue. Dein Haus von vorher behält die Tür des ersten Raums. Zwischen zwei Räumen hängt kein Balken mehr in der Luft, die Decke läuft durch, und die Lampe hängt an einem Pfosten statt vor der Tür.

walls as in The Forest. Every side of a room that no other room touches is a wall you walk up to and make closed (1 wood), a door (2 wood) or a window (2 wood, 1 stone) with E, the gable ends too (a door there is turned, its step outside). A house has one door: the last one cannot be walled up, a new room beside others is closed, a room built before the only door gets one itself, and tearing a room down never leaves a house without one (ensureDoor). A house from before is set over once (wallsOnce, S.flags.walls1): the first room keeps its door, the other south sides become wall or window. E measures a wall along its whole length (reach), a little behind anything else in reach. Fixed on the way: the beam and plaster over a door and its stone step sat in roof and floor at the south side only (a north door would have had a hole up to the ceiling), now the door carries them; a beam with a plaster panel hung in the air between joined rooms since v1.71 (a dark stroke from above), gone; the ceiling runs from wall to wall (a slit showed the slate between rooms); the lamp hangs on the north wall's first post (it hung before a door and over the Order's picture, or in the air where rooms meet); the ghost of a room shows closed sides. Selftest house: one door after the change-over, a side door you walk through, the wall beside it solid, the last door stays, windows, tearing down.

## v1.82 · 2026-11-29

**Für Spieler:** Von oben flackert es an der Haustür nicht mehr: Das Dunkel rund ums Haus und der steilere Blick kommen und gehen weich, und erst einen Schritt hinter der Schwelle. Die Kamera von oben steht näher: Auf großen Bildschirmen ist der Ritter jetzt etwa ein Drittel so hoch wie der Bildschirm, am Handy bleibt es wie bisher. Wie nah du es haben willst, merkt sich das Spiel.

no flicker at the house door, a closer camera from above. Loading a knight, the brightness of the view from above stays even frame by frame (measured); the flicker came from the house: since v1.71 the dark round it and the steeper view switched with every little step at the door. Now inside and out have a margin at the walls (in a step inside, out a step outside: houseIn) and are eased over a third of a second (houseK) for the dark, the roof cut and the camera's pitch; the rooms are found with the same margin. The camera from above starts at a zoom fitted to the screen (zoomStart: the knight about a third of the shorter side; on a 1512 x 945 Mac letters 6 pixels wide instead of 3, a phone unchanged), and the zoom you set is kept in the settings. Selftest house: stepping to and fro in the doorway, walking out.

## v1.81 · 2026-11-29

**Für Spieler:** Das Titelmenü passt auf jeden Bildschirm: Am Handy quer steht der neue Ritter neben der Liste, hochkant sind die Zeilen kürzer, und nichts läuft mehr über den Rand oder liegt unter dem Kaffeebecher. Vollbild im Titel zeigt am iPhone, wie es geht: über „Zum Home-Bildschirm“, denn Safari kann eine Seite dort nicht über den ganzen Bildschirm legen.

the title on any screen, full screen on the iPhone. fitTitle measures the title menu after every change (a MutationObserver) and on turning the phone, keeps it above the foot and makes its letters smaller until it fits; a page under the title loses logo and foot on a small screen. The new knight: on a phone held sideways the picture stands beside the list, held upright the four looks take two lines and what a mode means stands under its name. The spaced line under the logo breaks in two on a narrow screen, what is new wraps to the screen. Full screen on the iPhone: the button was there, but its explanation came as a toast, and toasts are hidden on the title, so nothing happened; now a page of the title explains Add to Home Screen. Full screen is only asked for where the page may have it (fullscreenEnabled).

## v1.80 · 2026-11-29

**Für Spieler:** Die Bildansicht läuft leichter: Das Bild wird nur noch so groß nachbearbeitet, wie es gerechnet wird, und der Lichthof kommt aus einem kleinen Zwischenbild. Die Grafikkarte hat pro Bild etwa ein Drittel weniger zu tun. Es fallen kein Schnee und keine Asche mehr, in keiner Ansicht.

a lighter picture view, no snow. Measured on an M4 at 1512 x 945 (2x), graphics high: the GPU spent 10 to 11 ms a frame, 4.6 on the scene and 4.3 on the post pass, 2.4 of those on the glow alone (28 looks into the whole picture for every pixel of the Retina canvas). Now in the picture view (not in the photo mode) the canvas is only as big as the picture is drawn and the browser stretches it (picCanvas, builtPic: resize on a change), and the glow is gathered from a quarter-size picture of the bright parts (glowMat, rtGlow): the post pass takes 1.6 ms, a frame 12.6 instead of 15.2. No ash and no snow fall any more, in any view (the user, 29.11.); snow on the ground stays where it is snowy. The photo mode switches to the full canvas at once (photoStart resizes).

## v1.79 · 2026-11-29

**Für Spieler:** Dein eigenes Haus trägt jetzt das Dach der Dorfhäuser: höher, mit Schindeln und einer Traufe, die ausschwingt. Räume in einer Reihe teilen sich weiter einen geraden First.

your own house under the village's roof (Video-Inspo V3e). The room roof uses the swaying gable's curved slopes with a straight ridge and straight gables (sway's even flag), so rooms in a row still share one roof: shingled whatever its slope, 9.6 high instead of 7.5, the eaves kicking out. It is lifted by its eaves' dip so that its underside lies above the ceiling of boards (it showed through from inside).

## v1.78 · 2026-11-29

**Für Spieler:** Der Nachthimmel dreht sich um den Mond: Die Wolken ziehen in einem großen Wirbel um ihn, wie in den Videos. Unter dem Blutmond bleibt das Land in kaltem Blau, während der Himmel blutrot wirbelt. Gesichter und Stoffe der Leute sind glatter, ohne Gittermuster und Orangenhaut.

the sky turns about the moon, the blood moon in blue and red, smoother people (Video-Inspo V4, V7, V3d). In the picture view the night's clouds circle the moon: the sky's coordinate is turned about the moon's point, most near it, slowly breathing. Under the blood moon the land keeps a cold blue light (ambient and moonlight were reddish) while the sky swirls blood red, as in the first of the videos. On people the relief of skin and cloth is at 40 percent: a face was orange peel and a tunic a wire mesh.

## v1.77 · 2026-11-29

**Für Spieler:** Neue Modelle, zweiter Teil: Brann trägt endlich Bart und Lederschürze, Hedda Hut, Kleid und Schürze, Hamund einen langen weißen Bart. Ihre Kleidung war durch einen Fehler nie zu sehen. Die Kirchenfenster leuchten nachts violett, Fässer sind bauchig mit Eisenreifen, die Hexenhütte ist das schiefste Haus von allen, und kleine Hängelampen haben echtes Lampenglas.

models after the videos, part two. Brann and Hedda never had their looks: their entries in NPC_LOOK stood behind a comment on the same line (a smith without beard or apron, a trader without hat or skirt). Now Brann wears beard, leather apron, bare arms and a belly, Hedda her hat, dress and apron, and Hamund has a look of his own (oilcloth, a long white beard). check.js now also finds table entries behind a comment. The church's glass glows at night (it was a violet too dark to see), barrels are casks that belly out between iron hoops, the witch's hut leans most of all and grows a turret's bent hat, small hanging lamps wear the lamp pane.

## v1.76 · 2026-11-29

**Für Spieler:** Neue Modelle nach den Videos, erster Teil: Die Häuser stehen schief, ihre Dächer schwingen an der Traufe aus und hängen im First durch, Walmdächer sind spitze Hüte mit geknickter Spitze. Die Türme sind rund, aus Feldstein, mit Hexenhut, leuchtenden Fenstern und einer Tür. Laternen hängen in einem Eisenrahmen unter einer spitzen Haube, der Brunnen hat ein geschwungenes Schindeldach, und Baumkronen sind runde Laubmassen statt kantiger Klötze.

models after the videos, part one. Houses: gables sway (the eaves kick out, the ridge sags, the gable peaks rise and lean out, each roof its own way), hipped roofs are pointed hats with drawn-in sides, a brim and a bent tip (45 percent higher than before: a point hides nobody), every roof wears shingles whatever its slope (roofM; a steep one was taken for a wall), the whole house leans by up to four percent, the chimney stands askew with its foot deep in the roof. The tower is round, of field stone, under a witch's hat, with three barred windows winding up it and a door (it was a square shaft with merlons). The lantern hangs in a frame of iron bars under a pointed cap on a leaning post with a stone foot (it was a glowing cube on a stick). The well's roof sways. Foliage is lit as round masses (clump with radial normals; the birch is made of clumps, not twenty-sided balls), and at night leaves are dark and a little blue. Churches and chapels keep their straight roofs.

## v1.75 · 2026-11-29

**Für Spieler:** Nachts liegt der Mond auf den Kanten der Dachschindeln: Die Dächer glänzen leicht lavendel, statt als schwarze Fläche im Himmel zu stehen.

moonlit roofs (Video-Inspo V6b). At night the raised edges of the slate shingles take a lavender-blue gleam (the sky's second colour in it), so a roof reads as rows of shingles instead of a black shape against the sky.

## v1.74 · 2026-11-29

**Für Spieler:** Nachts ist die Wiese dunkelgrün statt grau-blau: das Gras nimmt nur noch ein wenig vom Himmel an, wie in den Videos.

night grass after the videos (Video-Inspo V6a). At night the meadow and its blades take a quarter of the sky's colour instead of a half and keep their green, so the grass is dark green, not grey-blue. Vault: the camera stays at eye height for play (84 degrees upright is already as wide as the videos); low and wide only for shots, if wanted.

## v1.73 · 2026-11-29

**Für Spieler:** Nachts liegt auf den Wegen Kopfsteinpflaster wie aus den Videos: kleinere Steine, gewölbt wie Kissen, lavendelfarben marmoriert, mit nassem Glanz und schwarzen Fugen. Die Häuser in Aschenfurt leuchten: Jedes Fenster glüht gelb in der Mitte und orange am Rand, mit Sprossen in zwei mal drei Scheiben, auch an den Giebelseiten. Wo niemand daheim ist, glimmt nur die Glut des Herdes.

cobbles and windows after the videos (Video-Inspo V2, V3). At night the path stones are smaller (cells of 3.3, not 5), domed like cushions, marbled lavender on indigo, with a wet sheen on the crown and joints near black; the morning keeps its slabs. Every window pane glows yellow in its middle and orange at its rim (material option pane: the glow is measured on each face by its own coordinates, which bake now keeps for windows; merged into a house, the object's middle was the house's), barred into two by three; 86 percent of windows are lit, gable ends have windows too, and an empty home glows orange like a hearth's embers instead of black. The core glow of lanterns no longer adds light to a pane that is dark. Selftest: the coach test takes the best of three moments of the ride (how the rider turns varied the light a run in three); npcs: the ember colour.

## v1.72 · 2026-11-29

**Für Spieler:** Die Nacht in der Bildansicht nach den Videos: dunkel mit leuchtenden Inseln, Schatten in Ultramarin statt Violett, ein weicher Lichthof um alles, was leuchtet, und die Ferne versinkt im Dunkel statt in hellem Dunst. Hof und Aschenfurt haben einen blauen Nachthimmel mit Lavendelwolken.

the night after the videos (Video-Inspo V1). The picture's night tone sinks (gamma, a real black), shadows go to ultramarine instead of violet while lit windows stay orange and grass green, a second wide soft glow rounds everything that shines, the vignette is stronger, the fog at night is dark instead of a pale haze. Home, Ashford, Bellhall, the plain and the moods of chapters 1 and 2 have a blue night sky with lavender clouds; at night the sky's ground takes little of the third colour (blue and teal made azure) and its horizon glow is lavender, not red. Measured in Ashford, upright: median 53 to 20, darkest tenth 27 to 6, saturation .62 to .77. The morning is unchanged. Selftest look: the night rules of the videos (sky 18 to 90, stone bluish) instead of the old ones (sky the brightest thing, stone grey).

## v1.71 · 2026-11-29

**Für Spieler:** Im Haus von oben liegt rundherum wieder alles im Dunkeln, und der Blick ist steiler. Räume, die aneinanderstoßen, haben keine Wand mehr dazwischen, und Möbel lassen sich bündig in die Ecken stellen. Regen und Schnee hängen in der Welt statt vor den Augen. Die Kamera bei Grimms Ankunft bleibt über dem Dach. Das Devgame steht jetzt direkt beim neuen Ritter.

what the user found in the house and the rain. Seen from above inside the house all round it is dark again (houseDark: the rooms you stand in and those joined to them; the letter pass blanks every cell whose world point lies outside, names and sparks out there too), and the angle is steeper (61 degrees, not 47). Rooms that meet have no wall between them. Furniture in a room snaps from the room's middle and stands flush at its walls; the walls and pieces you built are weighed by their own size, not by the grown footprint a walking body needs, so a bed goes into the corner. A shot's camera keeps above every roof along its whole way, not only where it starts (it sank up to six into the roof when Grimm first came). Rain and snow move with the world when you turn (uOff: where last frame's middle went). The devgame stands on the new knight's screen; 6 asks for the workshop's password and starts it. Selftest: house

## v1.70 · 2026-11-29

**Für Spieler:** Für die Fehlersuche gibt es ein Devgame: ein Ritter, dem nichts ausgeht und der nicht fällt. Es steht nur dem Entwickler offen und zählt für keine Bestenliste und keine Auszeichnung.

the devgame. A sixth mode for a new knight, offered only while the workshop is open (at home always, live after its password): every store stays full (silver 9999, the rest 999, spent and back the same moment, devFill), and the knight does not fall (workshop: Unverwundbar, on by default). It goes on no board and earns no marks, and its kills and steps are not counted for the account. The workshop now opens on + # - held together instead of Ctrl + Alt + W; on the title the same keys ask for the password, after which the new knight's screen offers 6. Also: a speedrun knight the workshop was opened with no longer goes on the board (S.dev was set but never read). Selftest: modes

## v1.69 · 2026-11-28

**Für Spieler:** In Aschenfurt sind die Fenster eines Hauses warm, solange jemand daheim ist, und dunkel, solange alle unterwegs sind. Wer abends heimkommt, macht Licht.

warm windows. Every house, hut and windowed room wall has its own window material (ownWin); in Ashford a home's windows are warm while one of its people is inside and dark while all are out, set as they come and go and when you enter (homeLights). Stage 5 is done. Selftest: npcs

## v1.68 · 2026-11-28

**Für Spieler:** Die Felswände und Mauern um die Orte tragen ihren Stein jetzt in richtigen Lagen mit Fugen und Moos, statt in senkrechten Streifen (am deutlichsten am Rabenpass).

walls without stripes. The walls round a place are unit blocks stretched per row, and their texture lay in the block's own space, so a wall twelve high wore its stone stretched twelvefold in vertical stripes (the cliffs at the pass). Walls and their caps now lay their grain by where they stand (material option world, WPW_GLSL); nothing else changes.

## v1.67 · 2026-11-28

**Für Spieler:** Die Hilfe (H) nennt die Fototaste P, und die Infoseiten des Spiels erzählen vom Angeln, vom Dorfleben, den Spielmodi, dem Speedrun und dem Fotomodus.

help and info pages. The help names the photo key P; the German and English info pages tell of fishing, village life, letters and visits, the game modes and speedrun, and the photo mode, and list P among the keys.

## v1.66 · 2026-11-28

**Für Spieler:** Unter dem Blutmond liegt ein roter Rand um das Bild, auch in den Ansichten von oben. Am Handy hochkant passen alle Fenster auf den Schirm, auch der Laden mit roten Preisen und der Hinweis beim ersten Start. Im Mehrspieler: Ein Gast liest nicht die Post des Gastgebers, bekommt keinen eigenen Abendbesuch, und ein Ortswechsel des Gastgebers beendet den Fotomodus sauber. Ein Abendbesuch, der beginnt, während du unterwegs bist, steht trotzdem richtig in deinem Haus.

what the review of v1.55 to v1.65 found. The photo mode ends with any fade or story and its bars are cleared if something else ends it; the browser's own keys pass through; with friends a blow ends it. A co-op guest reads no post at the host's box and sees no visitor of their own. The visitor's spot is found on entering the home (it was measured in whatever place you stood). Only built pieces turned by R swap their footprint (the world's own turned things had changed). A lifted bed does not count as a house. A red rim round the picture under the blood moon, in every view. Upright phones: shop lines with a red price wrap, windows are 12 px under 420 px width, the first-start notice is in short lines. Selftest: photo, house, mail, visit, bloodmoon

## v1.65 · 2026-11-28

**Für Spieler:** Abendbesuch: Hat dein Haus einen Tisch und einen Kamin, kommt an manchen Abenden zwischen sechs und zehn jemand aus Aschenfurt vorbei, Ilsa, Brann, Hedda, Jost, Mila, Fenn oder Torvin, steht bei dir am Tisch, redet ein bisschen und bringt etwas mit. Mila hängt dir ein Bild an die Wand.

evening visits. A house with a table and a hearth: on about every other evening from six to ten someone from Ashford comes by in turn (Ilsa, Brann, Hedda, Jost, Mila, Fenn, Torvin), stands by your table as a figure of their own with the villager's name, colour, voice and look (lookAs), says something of their own and brings something once (a stew, ore, a potion, seeds, Mila's picture of the order on your wall, Fenn's song heals, Torvin's ten silver), and goes home at ten. The last of the five things. Selftest: visit

## v1.64 · 2026-11-28

**Für Spieler:** Briefkasten (im Bauplan unter Hof): Jeden Morgen schreibt dir jemand aus dem Dorf, Grimm, Ilsa, Brann, Morwen, Mila und andere, über das, was du getan hast, manchmal mit einem kleinen Geschenk. Steht das rote Fähnchen, ist Post da.

the letter box. A new piece (yard group, open from the start) with a red flag that is up when post waits. Every morning a letter: first the ones about deeds, each once and in order (Grimm as postman, Ilsa after the first flame with a stew, Brann after fifty slain, Morwen after three falls with a potion, Hedda after five fish, Jost after two rooms with seeds, Sev after the first blood moon, Fenn after Klaus' ballad, Mila after the end), else eight everyday ones in turn; at most five wait, a guest gets none. Selftest: mail

## v1.63 · 2026-11-28

**Für Spieler:** Blutmond: In jeder dritten Nacht färbt sich der Himmel von zehn bis zwei Uhr blutrot, und der Mond zeigt sein rotes Gesicht. Die Wesen der Nacht schlagen härter zu, dafür lassen sie doppelt so viel Silber fallen. Zehn davon zu erschlagen, bringt eine Auszeichnung. Im Fotomodus sind deine Hände nicht mehr im Bild.

the blood moon. Every third night from ten to two (game time), from the first flame until the moon has sunk, outdoors: the sky runs blood red, the moon shows its red face, the light reddens; foes strike a quarter harder and leave double silver; a message as it comes and goes; an achievement for ten slain under it (not needed for Everything). The hands are hidden in the photo mode. Selftest: bloodmoon, photo

## v1.62 · 2026-11-28

**Für Spieler:** Fotomodus: P (am Handy im Menü „Foto“) hält die Welt an, blendet alles aus und legt schwarze Balken mit dem Namen des Ortes darüber. Mit den Pfeiltasten richtest du den Blick aus, Enter speichert das Bild, P beendet den Modus.

the photo mode. P (Photo in the touch menu) stills the world, hides everything and shows the black bars with the place's name; arrows or WASD aim the view, Enter saves a full-size PNG with the bars, the spaced name and the game's address, with a white blink; on a phone a tap takes it and ends. A story's pictures stop when another story begins or the title is called (storyGen), and any scene ends an open photo mode (found by the test: a story chain left by an earlier test section started a shot later). Selftest: photo

## v1.61 · 2026-11-28

**Für Spieler:** Klaus, das Gerippe mit der Laute am Pass, singt dir auf Wunsch eine Ballade über deine eigenen Taten: wie weit du gekommen bist, wie viele Wesen du erschlagen hast, wie oft du gefallen bist, dein Haus und deine Fische. Eine Münze nimmt er gern.

the ballad of you. Klaus, the skeleton with the lute, sings on request a song of your own deeds in two breaths: seven verses chosen by how far the story has come, how many you have slain, how often you fell (S.falls, counted from now on), the rooms of your house and the fish you caught, then he takes a coin. The first of five things in the user's style (vault: Fünf Sachen). Selftest: ballad

## v1.60 · 2026-11-28

**Für Spieler:** Das Gras in der Ego-Sicht steht dichter, jeder Halm ist gebogen und läuft in eine Spitze aus, statt wie ein Splitter auszusehen. Die leuchtenden Pilze haben runde Hüte.

grass that bends. Each tuft has nine blades instead of seven, each a bent strip from its foot through a narrower middle to a tip curling outward (straight triangles looked like splinters close to the eye); measured at Glockenhall, ultra, 2560x1440: 4.3 ms a frame with and without the grass. The glowing mushrooms have round caps.

## v1.59 · 2026-11-28

**Für Spieler:** Lobbys und Freunde stehen als Tabellen da: Name, Gastgeber, Modus, Spieler und die Auszeichnung in eigenen Spalten, darüber Offen, Zuletzt, Markiert, Anfragen und Freunde.

lobbies and friends as tables. Rows in fixed columns (name, host, mode, players, the worn achievement; cut short with an ellipsis, narrower on a phone), the groups as headings instead of choices. Stage 3 is done. Selftest: menus (columns line up, groups are headings)

## v1.58 · 2026-11-28

**Für Spieler:** Bei Brann, Hedda und Wenzel steht ein Preis, den du nicht bezahlen kannst, in Rot, und unten im Fenster, was du im Beutel hast.

the shops. Every ware at Brann's, Hedda's and Wenzel's carries its price (buy); a price you cannot pay is drawn red, and the foot of the window shows what you carry (purse). Selftest: menus (a sword at 60 red with 45 silver, an axe at 40 not, the purse at the foot)

## v1.57 · 2026-11-28

**Für Spieler:** Der Bauplan ist ein Katalog: Haus, Werkstätten, Garten, Hof, am Wasser, Schmuck. Neben jedem Teil sein Bild und wofür es gut ist, was dir an Material fehlt, steht in Rot. Beim Hinstellen dreht R das Teil (am Handy der Trank-Knopf). Unten steht, warum es irgendwo nicht hinpasst. „Etwas verschieben“ hebt ein gebautes Teil auf und setzt es woanders ab, mit allem, was darin liegt.

the building catalog. The plan is grouped (house, workshops, garden, yard, by the water, ornament) under headings, each piece with its picture and purpose and its cost beside the name, what you lack in red; a locked spit says it comes in a bottle while fishing (it named an empty quest). While placing, R turns a piece by quarters (the potion button on a phone); a built piece keeps its turn and its footprint turns with it (blocks, yardRect). Move something lifts a built piece and sets it down elsewhere with all it holds; given up, it stays; a save made while lifted puts it back. The foot line says why a spot will not do. Selftest: house (groups, marks, turn, block, move)

## v1.56 · 2026-11-28

**Für Spieler:** Die Klingen in deiner Hand haben einen harten Grat, eine sichtbare Kehlung und glänzen gleichmäßig statt in Querstreifen. Büsche und Efeu an den Ruinen sind zerzauste Blattmassen statt glatter Kugeln. Rosen und die Blumen in Urnen und Mauern blühen in runden Kelchen mit goldenem Herz.

a blade with a ridge, bushes and blossoms. The blade in the hand is faceted (its diamond section shaded flat, so the ridge is a line of light), its fuller is visible on both faces (it lay inside the blade), and polished steel shines evenly (gloss and mirror no longer follow the brushed grain, which made bands across). Bushes, rose bushes and the ivy on ruin posts, arches, walls and the urn are ragged clumps instead of smooth balls, with as many faces as before. Blossoms are round cups with a golden heart (bloom), set on the leaves.

## v1.55 · 2026-11-28

**Für Spieler:** Ego-Sicht schärfer: Alle gemalten Oberflächen (Stein, Holz, Rinde, Laub, Gras, Stoff, Stahl) haben die doppelte Auflösung. Gemalt wird Schicht für Schicht in ruhigen Momenten, damit nichts ruckelt. Die Bestenliste nimmt deine Zeit mit, wenn du dein Konto umbenennst, und gibt sie frei, wenn du es löschst. Dorfleute bleiben nicht mehr vor einem Hindernis stehen, bis die nächste Stunde schlägt.

painted surfaces at 512, and what the review found. Every layer of the picture view's array texture is 512 texels (strokes and weave stay laid out on a 256 grid, so they keep their size in the world and are only drawn finer); it is painted a layer at a time in idle moments, all at once when the picture view wants it; the shaders read the size from TEX_N. The speedrun board follows a renamed account, forgets a deleted one, hides shut ones and is rate-limited. A villager who comes no nearer to a step of the way for three seconds goes on to the next. A knock's answer comes only while the person is still in the place. The ore tips no longer name a wrong count of blows. Selftest: npcs (a step deep in a wall); mp-test: board after rename and delete

## v1.54 · 2026-11-28

**Für Spieler:** Mit Freunden: Eine Lobby zeigt den Modus ihres Gastgebers. Du gehst nur in Welten, die so hart sind wie deine oder härter. Ein in Ultra-Hardcore gefallener Ritter bleibt auf allen deinen Geräten gefallen. Vier neue Auszeichnungen für das Ende in Light-Hardcore, Hardcore, Ultra-Hardcore und als Speedrun unter zwei Stunden. „Alles“ verlangt sie nicht.

modes with friends and across devices. A lobby carries its host's mode (the server keeps it, the list shows it) and a knight only goes into a world as hard as their own or harder. Fallen in ultra hardcore on one device is fallen on all: the account's fallen save wins over a living one of the same knight. Four achievements for the end in light, hard and ultra hardcore and as a speedrun under two hours, which Everything does not ask for. Prices do not rise with the mode (silver and yield already fall). Stage 6 is done. Selftest: modes, mp-test

## v1.53 · 2026-11-28

**Für Spieler:** Speedrun: Ein neuer Ritter kann auf Zeit spielen. Oben läuft die Uhr des Laufs, jede Hauptquest hält eine Zwischenzeit fest, am Ende der Geschichte bleibt die Uhr stehen. Bist du angemeldet, kommt deine Zeit auf die weltweite Bestenliste. Im Startbildschirm unter B stehen die zwanzig Schnellsten und dein Platz.

the speedrun and its board. A fifth mode for a new knight, as normal but against the clock: the run's time at the head of the screen, a split kept for each main quest, the clock stopped at the end of the story. Logged in, the time goes to the server (action run: from ten minutes to a hundred hours, only one's best counts) and the title shows the twenty fastest and one's own place under B (action board). Selftest: modes watches the split, the clock and its stop; mp-test the board

## v1.52 · 2026-11-28

**Für Spieler:** Die Einstellungen sind in Abschnitte geordnet: Spiel, Bild, Ton und Mehr. Die Marke springt über die Überschriften, die Ziffern zählen nur die Einträge.

the settings in sections. Windows know headings as a kind of line of their own (not a choice: the mark jumps over them, the numbers count only the entries), and the settings are ordered under game, picture, sound and more. Selftest: menus begins on the first real choice

## v1.51 · 2026-11-28

**Für Spieler:** Im Bündel steht links ein Bild der gewählten Sache: Klinge, Werkzeug, Trank, Holz, Stein, Erz, Kristall, Kraut und mehr. Auch Wenzels Waren haben Bilder.

pictures in the bundle. Where the knight of letters stands, the chosen thing's picture when it has one: blades, tools, potion, wood, stone, ore, crystal, herb, mushroom, rose, seeds, roots, the stew, the rod, the can. Wenzel's wares have pictures too.

## v1.50 · 2026-11-28

**Für Spieler:** Das Buch hat ein Blatt „Rüstung“: deine Klingen, Schild, Rüstung und Werkzeug, jeweils mit Bild. Eine Klinge nimmst du dort direkt in die Hand. Ein neuer Ritter wählt sein Aussehen (Gewand, Statur, Haar, Haut) mit Bild, bevor es losgeht. Auch das Fenster „Aussehen“ in den Einstellungen zeigt ein Bild. Im Startbildschirm wanderst du mit den Pfeiltasten und wählst mit Enter. Unter N liest du jederzeit, was neu ist.

the book's gear leaf, a new knight's look, and the title by arrow keys. The book has a leaf Gear: blades (choosing one takes it up), shield, armour, axe, pick and rod, each with its picture and worth. A new knight chooses garb, build, hair and skin with a picture of how they will look, above the choice of mode; the Look window in the settings shows the picture too. On the title the arrows walk over all that can be chosen and Enter takes it, and N shows everything that is new from the first version on. Selftest: menus reads the leaves from the book

## v1.49 · 2026-11-28

**Für Spieler:** Fenster mit Bildern: Im Bauplan, bei Brann, bei Hedda und an der Werkbank zeigt rechts ein Bild, was die gewählte Zeile ist, gezeichnet in der Optik der Bildansicht, darunter was es tut. Die Liste links zeigt nur noch Name und Preis.

windows with pictures. A new file, preview.js, draws each model once, small, in the painted look of the picture view by day (a warm key light, a cold one behind) and keeps it. A window whose lines carry a picture grows a column on the right: the chosen line's picture and what it does, while the list keeps to name and price. In the building plan, at Brann's, at Hedda's and at the workbench. Found on the way: the alpha carries the material's number for the letter view and made wood see-through in a picture. Selftest: pics, 46 pictures, none empty, inside their window

## v1.48 · 2026-11-28

**Für Spieler:** Im Krähenhain halten Morwen und Hanno Stunden: Die Hexe schläft den Vormittag in ihrer Hütte, der Jäger geht früh hinaus und abends in seine Hütte. Wer daheim ist, dem klopfst du an. Sev hält nachts am Feuer bei den Gräbern Wache, Hamund am Leuchtfeuer, Schwester Odila betet Tag und Nacht in der Abtei: Sie sind immer zu finden.

the Crowgrove keeps hours too. Morwen sleeps the morning away in her hut and Hanno goes out at five and home at nine; at their doors you knock. Sev keeps the graves at his fire by night, Hamund the light, Odila prays in the abbey: they stay and can always be found. Stage 5 is done but for windows that warm when someone comes home. Selftest: npcs every hour for Morwen and Hanno

## v1.47 · 2026-11-28

**Für Spieler:** Drei Häuser in Aschenfurt kannst du betreten: Ilsas Haus mit Herd und Bett, Branns Schmiede mit Esse, Amboss und Speerwand, Heddas Laden mit Regalen und Theke. Sie sind aus Räumen gebaut wie dein eigenes, die Tür geht auf, wenn du kommst. Brann schmiedet drinnen, Hedda handelt in ihrem Laden, und nachts findest du die drei in ihren Häusern statt hinter verschlossener Tür. In Räumen wächst kein Gras mehr durch die Dielen.

three houses in Ashford to go into. Where Ilsa's, Brann's and Hedda's houses stood, two rooms each from the room system with one door and an open way between them, and furnished: Ilsa's stove, table, rug, shelf, bed and chest; Brann's forge, anvil, spear rack, barrel, bed and table, and he works at the anvil inside; Hedda's shelves, counter, barrel, bed and chest, and she trades in her shop. At night the three are found inside instead of behind a door. Being inside counts in any place with rooms (no rain, the house's music, the roof over your eyes). No grass through the floorboards, the forge's light softened. Found on the way: furniture blocked doors and beds, the way skipped every other step and so cut corners, villagers stuck to each other at the fire. Selftest: npcs walks into all three

## v1.46 · 2026-11-28

**Für Spieler:** Aschenfurt hält die Stunden: Die Leute gehen morgens aus ihrer Tür zur Arbeit, abends ans Feuer und nachts ins Haus. Sie gehen um die Häuser herum, nicht hindurch. Brann hämmert am Amboss, mit Funken und Klang, Jost hackt sein Feld, Fenn spielt am Feuer, Torvin hält nachts mit seiner Runde Wache und schläft am Tag. Wer zu Hause ist, dem klopfst du an die Tür. Nachts dauert es länger, und man ist verschlafen. Reden und Handeln gehen an der Tür. Bei Jost und Mila öffnet beim nächsten Klopfen der andere. Aus den Schornsteinen der bewohnten Häuser steigt Rauch. Zeichen und Irrlicht zeigen auf die Tür.

Ashford keeps the hours. A new file, village.js: each of seven people has a house and a day by the clock (door, work, the fire in the evening, home at night), and walks there round the houses by a small search on a grid of free ground. Brann hammers at the anvil with sparks and its ring, Jost hoes, Fenn plays at the fire, Mila runs about, Torvin walks the night watch and sleeps by day. At home they are not seen and not in your way: at their door it says knock, they open after a moment (slower and sleepy at night) and talk and trade there; in a house of two the next knock brings the other. Smoke rises from the chimneys where someone is home (houseModel notes where its chimney is), and the marker and the wisp point at the door. Selftest: npcs, every hour of the day, every person

## v1.45 · 2026-11-28

**Für Spieler:** Zehn Leute kennen einen Bauplan und geben ihn dir einmal, im Gespräch: Ilsa den Herd, Brann den Schmelzofen, die Wäscherin den Brunnen, Hamund den Steg, Hanno den Hochstand, Jost die Vogelscheuche, Hedda den Marktstand, Torvin das Banner, Sev die Laterne und Schwester Odila die Statue. Manche wollen Silber dafür. Die Hauptquests öffnen ihre Bauteile weiter wie bisher. Der Bauplan nennt bei Gesperrtem, wer es dir früher zeigen kann.

building plans from people. Ten of them know one and offer it once, as the last choice in a talk, some for silver: Ilsa the stove, Brann the furnace, the washerwoman the well, Hamund the jetty, Hanno the hunting stand, Jost the scarecrow, Hedda the stall, Torvin the banner, Sev the lantern, Sister Odila the statue. The main quests still open their pieces as before, so no save loses anything; for a closed piece the plan names who can show it sooner. Measured: without the hut, fifty rooms fit side by side on the house plot. Stage 4 is done. Selftest: house also asks for plans

## v1.44 · 2026-11-28

**Für Spieler:** Ein neuer Ritter beginnt am Lager: Feuer, Schlafrolle, eine Werkbank auf einem Stumpf und vier Pflöcke, wo ein Haus stehen könnte. Äste und lose Steine hebst du auf, an der Werkbank baust du ein Steinbeil. Der erste Raum kostet 16 Holz und 6 Stein, das erste Bett 6 Holz. Steht beides, fährt Grimms Kutsche die Straße herauf: Er hat vom Berg aus ein neues Dach gesehen und will wissen, was du hier willst. Danach beginnt die Geschichte. Deine alte Hütte zieht in Räume um, an ihrer Stelle, mit allem, was darin stand, auch dem Inhalt der Truhe. Kamin und Werkbank kannst du jetzt auch im Hof bauen. Beim Sammeln steht da, wie viele Schläge dein Werkzeug wirklich braucht.

the hut moves into rooms, and a new knight builds a house before Grimm comes. A knight from before: the first time the Crowgrove is entered, the hut becomes one room (two with the extension or more than three things in it) on the house plot's grid, in the nearest place that touches nothing built; each piece of furniture is asked where it may stand as if built by hand, the bed first, the chest keeps its store, S.houseOld keeps the hut, and if no place is free the hut stays. Waking and a fall without a resting place lead to the bed in the yard (wakeHome); hearth and workbench are pieces of the yard now. A new knight begins at a camp (fire, bedroll, a workbench on a stump, four stakes), without an axe: twigs and loose stones by hand, a stone hatchet at the bench, the first room for 16 wood and 6 stone and the first bed for 6. When a bed stands in a room, Grimm's coach comes up the road from the north-east, he saw a new roof from the mountain and asks what you want here; then the coach stays, Grimm steps down and the story begins as before. The prologue, the first steps and the task say what fits. Gathering labels name the blows the tool in hand really needs. The goblins' spit in the cave had been overwritten by the roasting spit since v1.40 (a key written twice); it is gspit now and check.js finds names written twice. A guest sees the host's camp or house. Selftest: saves moves all six old saves, house moves a full hut and plays a new knight from the camp to Grimm

## v1.43 · 2026-11-28

**Für Spieler:** Deine Räume werden ein Haus: Wo kein Raum anschließt, steht eine Wand statt einer Lücke, und nach draußen führt eine Bohlentür, die aufschwingt, wenn du kommst. Drinnen regnet es nicht mehr, die Hausmusik spielt, und mit eigenen Augen bleibt das Dach über dir, mit einer Bretterdecke und Balken. Truhen nehmen Vorrat auf, im Hof und in der Hütte. „Alles hineinlegen“ lässt Tränke und Proviant bei dir. Was in der Truhe liegt, ist auch in den harten Modi sicher, wenn du fällst.

rooms become a house, and chests keep things. A side of a room with no room beside it is a wall, not a gap; a room with no room in front has a plank door with iron bands that swings open as you come near and closes behind you (its leaf is kept apart when the model is merged). Under your own roof it does not rain and the house's music plays; with your own eyes the roof stays over you, with a ceiling of boards and beams under it. Chests in the yard and in the hut take your stores, 'all in' leaves potions and food on you, and what lies in them is safe from a fall in every mode. Selftest: house

## v1.42 · 2026-11-28

**Für Spieler:** Nach dem Ende der Geschichte zieht die Sonne einen Bogen über den Himmel: Sie geht im Osten auf, steht mittags hoch und sinkt im Westen. Morgens und abends dämmert es über zwei Stunden. Der Horizont glüht rot, die Wolken brennen orange, die Sterne ziehen langsam auf oder verblassen, das Licht wird warm und schwach.

the sun's arc and the twilight. After the end of the story the day is a share (dayNow, 0 to 1) and the sun a direction (sunDirNow) from the clock: it rises from five and stands at seven, sinks from seven in the evening and is gone at nine, crossing from east over the north side of the sky to west. The sky shader blends day and night instead of switching (clouds, the afterglow, stars, the far mountains lit from the sun's side), and DUSK burns the horizon where the sun stands and the clouds orange. Light, its direction and colour (a low sun weaker and redder), the haze, the fog cap, fires and the night of the letter views all glide with it. Selftest: clock watches five, six, seven, noon, seven, eight and nine o'clock

## v1.41 · 2026-11-28

**Für Spieler:** Schlägst du nach einem Baum oder Fels und ist nichts Feindliches in Reichweite, nimmt der Ritter Beil oder Hacke in die Hand statt der Klinge, in allen Ansichten. Steinbeil, Eisenaxt und die drei Hacken sehen verschieden aus.

the tool in the hand. A blow at a tree or a rock with nothing hostile in reach takes up the axe or the pick instead of the blade (toolUp), in first person and from above, and the blade comes back 1.6 seconds after the last such blow. The axe head is a curved blade drawn as a shape, the pick has a point and a back end; stone is lashed on with leather, iron is polished, crystal glows. Selftest: tools also swings at a tree in two views, at a rock, and with a wolf beside you

## v1.40 · 2026-11-28

**Für Spieler:** Angeln. An acht Gewässern steht ein Hocker am Ufer. Die Angel baust du an der Werkbank (4 Holz, 1 Mondkraut). Halten holt zum Wurf aus, Loslassen wirft. Zuckt der Schwimmer nur, wartest du. Taucht er unter, schlägst du an. Beim Einholen achtest du auf die Spannung: zu straff reißt die Schnur, zu locker schüttelt er sich ab, große Fische ziehen in Stößen. Sechzehn Fischarten, dazu alte Stiefel und Flaschen. Jedes Gewässer ist nach ein paar Fängen leer und füllt sich über einen Tag wieder. Das Fangbuch liegt im Buch. Hamund verrät dir den Drehspieß. Bratfisch macht satt und heilt. Das Schild sitzt in der Ego-Sicht wieder an seinem Platz.

fishing. A stool on the shore at eight waters, found by a script that looks in every place for ground you can walk to with open water before it. The rod comes from the workbench. Sitting down opens your eyes in the view you use: the rod in the right hand, the lantern in the left, the float on the water and the line from the rod's tip. Hold to draw back, let go to cast (never over the far shore); the float twitches for nothing now and then, and whoever strikes then scares the fish; 0.6 seconds to strike a bite; reeling in by tension, the line snaps when too tight, the fish shakes free when too slack, big ones pull in bursts. Sixteen kinds in seven waters, boots and bottles, every water empty after a few and full again in a day, a catch book in the book. The roasting spit (Hamund's recipe, or one in a bottle) roasts three fish in twenty seconds and turns them to coal after thirty-five; roast fish fills and heals. The numbers were tried in a model first: thirty seconds a fish for a steady hand. Also: since v1.04 a comment in the middle of a line had swallowed where the shield sits in first person; check.js now looks for such lines itself. Selftest: fish

## v1.39 · 2026-11-28

**Für Spieler:** Ein neuer Ritter wählt, wie hart sein Leben ist: Normal, Light-Hardcore, Hardcore oder Ultra-Hardcore. Das bleibt für immer so. Gegner sind in den harten Modi zäher und schlagen härter, es streunen mehr, die Laterne reicht weniger weit, Silber und Ertrag fallen knapper aus. Fällst du: bei Light liegt alles Getragene als Bündel an der Stelle (einmal abholbar), bei Hardcore ist es fort, bei Ultra ist der Ritter fort und sein Platz wird zur Gedenktafel.

game modes. A new knight chooses how hard a life, on a screen of its own, and it is fixed from then on: normal, light hardcore, hardcore, ultra hardcore; the hard ones ask whether you dare. Foes take 1.25, 1.5 or 1.7 times the blows and deal 1.25, 1.4 or 1.5 times the harm, as many roam as on 'hard' and one or two more, the lantern reaches 90, 75 or 65 per cent, silver and yield come to 85, 70 or 60. A hard game is never played on 'easy'. A fall: in light all that was carried and worn lies in a bundle where you fell, to be fetched once; in hardcore it is gone; in ultra the knight is gone and the slot shows a memorial with level, time, place, share of the story and what slew them. Tools and what the story gave stay in every mode. Selftest: modes

## v1.38 · 2026-11-28

**Für Spieler:** Neues Bauteil: der Kleiderständer. Er trägt die Rüstung, die du gerade nicht trägst. Du tauschst sie dort oder legst sie ganz ab. Nach dem Ende der Geschichte verkauft Brann eine Gießkanne. Ein gegossenes Beet ist in der halben Zeit reif und gibt eins mehr.

the armour stand and the watering can. The stand is a piece of the basic kit: it wears the mail or the order's plate you are not wearing, you swap there or hang yours up and go in rags, and its model shows what hangs on it. After the end of the story Brann sells a watering can: a watered bed is ripe in half the time and gives four instead of three. Selftest: tools also watches both

## v1.37 · 2026-11-28

**Für Spieler:** Werkzeuge in Stufen, ohne Abnutzung: Steinbeil und Eisenaxt für Bäume, Stein-, Eisen- und Kristallhacke für Fels, Erz und Kristall. Bessere Werkzeuge brauchen weniger Schläge. Brann schmiedet die eisernen, die Werkbank baut die steinernen. Bäume und Felsen gibt es in drei echten Größen. Ein großer Baum gibt 8 Holz, ein kleiner 2. Der Stumpf ist so dick wie der Baum, der dort stand. Lose Steine am Boden hebst du mit der Hand auf.

tools. An axe fells trees and a pick breaks rock, each in steps and without wear: stone hatchet and iron axe (five blows, three), stone, iron and crystal pick (five, three, two; ore veins and crystal from the iron one on). The pickaxe of the story is the iron pick. Trees and rocks stand in three true sizes from their seed, in the model, in the ground they block and in the plain trees far off; a tree gives 2, 4 or 8 wood, a rock 1, 3 or 6 stone. A stump is as thick as the trunk that stood there, a birch's in white bark. Loose stones are picked up by hand. The workbench builds the stone tools, Brann forges the iron ones and, from chapter four, the crystal pick. A knight from before gets an axe by how far they are. The bundle lists the tools. Selftest: tools

## v1.36 · 2026-11-28

**Für Spieler:** Nach dem Ende der Geschichte gibt es Tag und Nacht nach der Uhr: Sonne von sechs bis acht Uhr abends, danach eine Sternennacht ohne Mond. Gegner streunen dann nur noch zwischen zehn Uhr abends und fünf Uhr früh. Am Tag ist es friedlich.

day and night after the end of the story. The light of a place is laid by a function of its own (applySky), when you enter and again when the sun rises or sets: after the end the sun is up from six until eight in the evening, the rest is a night of stars without a moon. Foes roam only from ten at night to five. The false morning stays a pale day all through, the long night before it stays night. On a narrow screen the hour stands in the head of your own box, because the map reaches the middle. Selftest: clock also watches noon, eleven at night and six in the morning after the end

## v1.35 · 2026-11-28

**Für Spieler:** Es gibt eine Uhr. Ein Tag dauert 24 Minuten. Mutter Ilsa gibt dir beim ersten Gespräch ihre Taschenuhr, ab dann steht die Zeit oben in der Mitte. Wer schon weiter ist, hat die Uhr bereits. Schlafen springt auf sechs Uhr am nächsten Morgen.

the clock. Game time, one minute to each second of play, a day in 24 minutes, starting at seven in the evening. Mother Ilsa gives her pocket watch at the first talk, with a sentence of its own; from then on the hour stands at the head of the screen. A knight who has spoken with her before has the watch on loading. Sleeping jumps to six the next morning. A guest sees the host's clock. Selftest: clock

## v1.34 · 2026-11-28

**Für Spieler:** In jedem Fenster wandert jetzt eine Auswahl mit den Pfeiltasten oder W und S, E oder Enter nimmt sie. Lange Listen rollen. Bündel, Tagebuch, Karte, Können und Auszeichnungen sind ein Buch mit Reitern: Q und R blättern. Der Startbildschirm hat „Weiter“ für den zuletzt gespielten Ritter. Jeder Ritter zeigt, wie viel der Geschichte er hinter sich hat und wie lange er gespielt wurde.

the windows, first part. In every window a mark wanders with the arrow keys or W and S, and E or Enter takes what it stands on; in a talk it only appears once it is moved, so tapping E through the words never answers a question by accident; a window drawn anew after a choice keeps its mark; long lists roll. Bundle, journal, map, prowess and achievements are the leaves of one book: a row of tabs at the head of each, Q and R turn. The journal tells how much of the main story is behind you, read from the list of the main quests itself. The title has a line to go on with the knight played last (place, share of the story, time played, version), every knight in the list shows share and time, and a knight from before the rebuild who is still at the beginning is told that a new one sees all that is new. The map fits a small window (it ran over the lower rim). Selftest: menus

## v1.33 · 2026-11-28

**Für Spieler:** In keiner Kamerafahrt ist mehr das Ende der Welt zu sehen: Das Land läuft hinter dem Bekannten weiter, an der Küste reicht das Meer bis zum Horizont.

no camera shot shows the end of the world. A new tool, tools/shotaudit.js, plays every shot in the picture view (the first look at each place, every boss, the coach rides, the beacon, the falling stair, the hedge, the gate of the watch, by night and by morning: 52) and reports each frame in which the rim of the ground lies in sight with less than nine tenths of haze on it. Its first run reported 26 shots. The ground is now three times as wide and deep as what is known of the land, and past each edge it goes on as the ground that lies along that edge mostly does. On the coast the wood stood on the water north and south of the map and the sea ended in a ruled line; there the sea goes on as deep sea. Second run: nothing reported

## v1.32 · 2026-11-28

**Für Spieler:** Die Bildansicht hat ihren Dark-Fantasy-Ton zurück, auch am Morgen: violette Schatten, eine goldene Sonne, ein Himmel in Violett mit glühenden Wolken, sattere Farben und eine schärfere Zeichnung. In der Ferne steht jetzt Wald: Jeder Baum des Landes ist bis weit hinaus zu sehen, nichts taucht mehr auf. In der Kutsche flimmert das rote Futter nicht mehr. Holz hat keine Zebrastreifen und keine Astringe auf jedem Brett.

the dark-fantasy tone back, and a wood far off. The morning of the picture view keeps the look of the night: the shade is violet, the sun gold, the sky violet-blue with clouds of rose and gold, the haze lilac, the colours full again; the drawing is crisper by day and by night. Every spruce, oak and birch of a land stands as a plain shape in its own place from where the made ones end out to 420, and where a real tree thins out its shape thins in by the same grid: nothing appears. The coach's red lining stood in the very planes of the boards and the rail and flickered through them; it sits a hand's breadth inside now. Boards carry a fine grain and broad streaks, one knot to four boards without rings, and their relief only hints (it stood out in zebra stripes). Found on the way: a comment in the middle of a line had swallowed the command that hands the haze's colour to the sky, a white band lay on every horizon. Selftest: look also watches that, and the far wood

## v1.31 · 2026-11-28

**Für Spieler:** Tannen sind Fichten mit hängenden, ausgefransten Zweigstufen statt gestapelter Kegel. Laub hat einen unregelmäßigen Rand. Fels hat helle und dunkle Massen statt Kritzel-Rissen. Rüstung an den Armen ist grauer Stahl. Tiere haben ein glattes Fell.

trees, rock, steel, coats. A spruce is nine tiers of hanging boughs, each ragged at its rim, and a leader (six plain cones stood there like a toy); a mass of leaves is a ball with its skin pushed in and out. Rock has light and dark masses and its beds, the cracks fainter (it was one pale tone with lines drawn on it). Polished steel is grey with a light in it, not white. Animals wear a short sleek coat like the horse's, the deer is less orange

## v1.30 · 2026-11-28

**Für Spieler:** Der Morgen in der Bildansicht: Die Sonne scheint von dort, wo sie steht, tief und warm, mit langen Schatten. Die Farben sind ruhiger, das Gras glüht im Gegenlicht. Hinter dem Dunst liegt Landschaft: Der Felsenring um den Krähenhain ist als Fels zu sehen, dahinter Wald, Hügel und ein Gebirge mit Schnee. Ferne Bäume blenden weich ein. Wasser spiegelt den Himmel, Ufer und Wegränder laufen rund statt in Stufen. Das Geweih sitzt am Kopf, das Pferd hat keine Kante mehr, Handschuhe und Klinge sind blanker Stahl. Neu: Dieser Bildschirm. Er zeigt, was seit deiner letzten Version dazukam.

the morning and the land behind it, from the user's pictures of the Crowgrove. The sun of the picture's morning shines from where it stands in the sky, low and warm, the shade takes the blue of the sky, shadows fall long across the meadow (the light came from behind the shoulder and every shadow fell out of sight); fires are small in daylight, the colours calmer, grass glows against the light. The haze takes at most 62 % of what stands high (90 % by night): the ring of cliffs round a land is rock again, not a grey wall; behind it the sky carries two rows of firs, wooded hills and a range with the light on one flank and snow on its heads. What is strewn about thins out between 128 and 166 instead of appearing at 170. Which ground lies where is weighed from the four squares round a point and swayed by a noise: shores and rims run in curves. Water shows its bed from above and mirrors sky and haze seen flat. The deer's antlers grow from its skull (they hung 0.6 above it), the horse's shoulder and haunch lie in the trunk's own curve (balls set into it showed an edge), rock has fine soft cracks instead of a camouflage pattern, gauntlet, vambrace and blade are polished steel, guard and pommel gilt. New: before a knight goes on who was last played in an older version, the title tells what came since. Selftest: news; look also watches the morning's shadows, the cap on the haze and the antlers

## v1.29 · 2026-11-28

**Für Spieler:** Die Bildansicht sieht aus wie die Bilder, nach denen sie gemacht ist: ein heller Sternennebel über dem ganzen Himmel, rotes Glühen am Horizont, Dunst, in dem ferne Bäume zu Schattenrissen werden, grauer Stein statt violetter Klötze. Auf der Wiese steht Gras, das sich im Wind bewegt. Die Klinge ist blanker Stahl, die Laterne leuchtet von innen. Der Morgen nach der Geschichte war überbelichtet. Er hat jetzt einen eigenen Himmel und eigenes Licht.

the picture view after its pictures. The sky is the brightest thing in it: a nebula across the whole of it, curdled into small billows, stars that are round and fine at any size of picture, a red afterglow low over the land. The haze lies on the ground and is laid over the painted surface (it lay under it), so what stands far off is a shape in the haze and the foot of a tree is lost before its top. Light with a form: the moon from behind the left shoulder, a face turned to the eye lighter than the one beside it, what lies open to the sky takes its colour. Stone is grey and dressed smooth, its joints lighter, its blocks smaller; the relief of every surface is taken per pixel (it came in blocks of two by two and made roughcast of every wall). Grass stands on the meadow in tufts and leans in the wind, from the level medium up. Blades are polished steel (they wore the rings of mail), the lantern's panes glow from the flame behind them. The morning after the story has a sky and a light of its own: it was burnt out. The picture is softer, its shadows less violet. Selftest: look, red on v1.28, green now

## v1.28 · 2026-11-28

**Für Spieler:** Die Bildansicht ist schärfer und hat glatte Kanten. Neu gibt es die Grafikstufe „ultra“: jeder Pixel eines Retina-Bildschirms. Wenn es ruckelt, wird zuerst nur die Bildansicht etwas kleiner gerechnet. Die Einstellungen zeigen dann, mit wie viel Prozent sie gerade läuft.

the picture view is drawn sharp, by the graphics level: four levels now (low as before, medium at the screen's own size, high at one and a half times, ultra at every pixel of a Retina screen), high and ultra with smooth edges and textures that stay sharp at a slant, and the sharpening scaled to the size it is drawn at. When frames come slow the picture view is drawn smaller first (down to 60 %), and only then does the level go down; the settings show at what size it runs. The workshop has a measuring run. Selftest: gfx; coach now looks at the darkest cloth and at the light on the rider

## v1.27 · 2026-11-28

**Für Spieler:** In der Kutsche sieht man den Ritter am Fenster jetzt in jeder Rüstung: Eine Lampe hängt drinnen an der Stirnwand, das Innere ist roter Samt, und die Fenster haben ein Bleikreuz. Grimm trägt auf dem Bock kurze Kutscherkragen statt des langen Umhangs, der im Fahrtwind durchs Dach wehte. Bei der Fahrt wachsen Wald und Boden um die Kamera herum mit, der Wald an der Straße steht tiefer, und das Ende der Welt verschwindet im Dunst.

in the coach the one who rides is seen at the window in every armour. The lamp hung above the roof (it was placed without the box's own offset); now it hangs inside at the front wall and lights the faces, the lining is red velvet in its light instead of a glowing panel, coaches at rest have a light inside, and each window has a thin cross of lead set aside from the face. Grimm wears a coachman's short capes on the box; the long cloak blew back through the roof. On the ride wood and ground are made round the camera, not round the knight, the wood along the road stands three times as deep and the haze is a little thicker, so the end of the world is never seen. Selftest: coach, measured on the rider's own pixels

## v1.26 · 2026-11-28

**Für Spieler:** Flaches und tiefes Wasser erkennt man auf einen Blick: Im flachen schimmert türkis der Kiesgrund durch, das tiefe ist dunkel und undurchsichtig, dazwischen geht es stufenlos über. In der Zeichen-Ansicht liegen Kiesel im flachen Wasser, das tiefe bleibt dunkelblau. Auch die Karte unterscheidet beides.

shallow and deep water can be told apart at a glance. In the picture the shallows are teal over a soft bed of pebbles with the light of the ripples on it, the deep is dark and shows nothing, and how deep it is comes from what lies round about, so one runs into the other without a step and without a pale seam. In the letter views the hue tells them apart: pebbles lie in the shallows, the deep stays dark blue with fewer ripples. The map tells them apart too. Selftest: water, measured on the screen in both views

## v1.25 · 2026-11-28

**Für Spieler:** Fest ist nur noch, was wirklich im Weg steht: Bäume blocken mit dem Stamm, nicht mehr mit der ganzen Krone. Im Krähenhain sind damit rund 94 % des Lands begehbar, vorher waren es an manchen Stellen nur 64 %. Büsche sind keine Wand mehr, man streift hindurch und wird etwas langsamer. Umgestürzte Stämme liegen seltener im Weg. Unter niedrigen Dächern, Vordächern und Erkern kann man nicht mehr stehen, der Ritter steckt also nicht mehr im Dach. Fichten haben jetzt einen kahlen Stamm bis über Kopfhöhe.

only what really stands in the way is solid. A thing's footprint is now what it covers between knee and head, cut exactly: a tree blocks with its trunk (a spruce was as wide as a hut, because its lowest boughs were measured as a wall), a roof or a jetty lower than the knight's head blocks, so he no longer stands in a roof. Bushes are no wall, you brush through them a little slower; fallen trunks lie in the way a third as often. The spruce has a bare trunk up past head height, its crown above. Of the land of the Crowgrove 94 % can be walked where it was 64 to 83. The workshop can show the footprints. Selftest: feet, roofs, and in places no pocket nobody can reach and no way much longer than it looks

## v1.24 · 2026-11-28

**Für Spieler:** Das versteckte Werkstatt-Menü ist jetzt mit einem Passwort verschlossen.

the hidden workshop asks for a password now. The server knows it (DEV_PASS in the settings), the code does not; five tries a minute; a knight it was opened with is marked. For search engines: robots.txt, a sitemap, a title and a description that say what the game is, and the game described as a video game in the page. And a list of what is new in the players' words begins (js/news.js); the public changelog is written from it

## v1.23 · 2026-11-28

**Für Spieler:** Die gesprochenen Stimmen ruhen, bis alle Texte und neuen Quests fertig sind. Bis dahin murmeln die Buchstaben wieder, während sie erscheinen.

the spoken voices rest for now. More quests and new words are on their way, and the people of the game will be given their voices again when the words are final; until then the letters murmur as they appear, as they do in English. Nothing was deleted

## v1.22 · 2026-11-28

when the beacon burns, the knight raises the blade into its light, and over the sea a stair of stone comes out of the dark, step by step, cold light on every stone. It hangs a moment, then falls: stone after stone into the sea, the water leaps, the ground shakes, and with the last one the whole sea shudders. What is left is a broad way of stones over the water; at its end you walk on up the stair to the moon

## v1.21 · 2026-11-28

the moon stair can be climbed: it was so narrow that the braziers standing on it closed it, and its last step ended in deep water short of the round at the top. Now it is broad, the fires stand beside it, and it runs on into the round

## v1.20 · 2026-11-28

your knights belong to your account now, not to one browser. Signed in, every save goes to the server too (the explored map packed small), and wherever you sign in they come back. The same knight on two devices: the newer wins. Two different knights in one slot: the one from this device moves to a free slot, none is lost. A knight you let go goes on every device, and the marks you earned are merged

## v1.19 · 2026-11-28

the stone stair over the sea can be stepped on: a thing without a size could never be used (its distance came out as nothing), so the stair at the lighthouse and the way back from the moon stair did nothing. The stair is solid now, you stand before it instead of sinking into its stones. And the quest box no longer says why

## v1.18 · 2026-11-28

the coach has open windows now, and inside, in red velvet under a lamp, you sit at the window and look out (your friends too), no longer a black round shape. The horses wear a short sleek coat instead of a knitted one, and their legs grow out of thigh and forearm instead of being stuck on the body

## v1.17 · 2026-11-28

the stone where you light the beacon lay in deep water beside the lighthouse, out of reach; it lies on the rock before the tower now. And coming back from the moon stair you no longer land inside the tower

## v1.16 · 2026-11-27

lanterns light the lanes of Aschenfurt, one where each lane leaves the square, warm in the night as in the alleys of the old pictures

## v1.15 · 2026-11-27

the big map names the places within a place where you have been: in Glockenhall the graveyard, the gallows hill, the foundry, the square, the church and the brook; on the Violet Plain the star ring and the old observatory; at the Poison Lake the lake and the throne; on the Raven Pass the camp and the gate of the watch. And a name on the map has real gaps between its words, not dots

## v1.14 · 2026-11-27

things no longer stand in one another. One of the goblin cook's shelves stood right on a lever you must pull to open the gate to the throne; it is gone. Paffer's rock covered a crystal, the new waterfall in Glockenhall stood on the foundry's woodpile, and a signpost stood inside a house; all moved. A walk through every place found everything one can use within reach, behind what the story opens

## v1.13 · 2026-11-27

nobody stands inside something any more. A search through every place found the coachman at the abbey standing in a stone and the star wanderer standing in one of the cold torches of his stone ring; nothing grows on the spot where someone stands now, and the wanderer waits a step before the ring

## v1.12 · 2026-11-27

over the Hollow Keep the moon is red, the same grinning face in blood above the black towers. In the west of the Blind Abbey one of the copyists still sits at his desk, bones in a red habit gone to rags, bowed over the open book, his candles burnt down and books heaped round him. And boats and coffins are as solid as they look; a search through every place found nothing else one could walk through

## v1.11 · 2026-11-27

a brook runs through Glockenhall. It falls out of the wood at the north-east edge of the town into a pool, and runs down east of the houses to the south, shallow enough to wade, two stones where the way crosses it

## v1.10 · 2026-11-27

the achievement you wear stands beside your name among your friends and in the list of open lobbies too, not only in your own corner and over your head

## v1.09 · 2026-11-27

the people of the land, closer to the old renders. Their clothes are cloth with a soft sheen now, not a glitter of sequins (and a green coat no longer wears the hide of a beast); a coat has sleeves with some cloth in them, not tubes for arms; skin is fine; and a face no longer reads from afar as a black band across the eyes, the brows thinner, the eyes set in shade instead of black

## v1.08 · 2026-11-27

the sun of the false morning, as in the old renders. When the sun is back it hangs in the sky, across from the moon that still grins: a ball of red-orange crust with flames licking round it, and a face, its eyes half shut under heavy lids, bored, its lips full and red. It gives light and no warmth, and it looks it

## v1.07 · 2026-11-27

the warden of the graves, as in the old renders: a lich. The sinews of the dead have gone teal over his ribs and down his bare arms, his skull grins with all its teeth and cold light in its sockets, a robe of black velvet falls to the ground with bands of gold and gold at its hem, and a round black mantle with a gold rim lies over his shoulders. He still carries the great sword

## v1.06 · 2026-11-27

the bone rider, as in the old renders. He rides a true war horse now, deep violet, in a caparison of dark red whose hem is cut in points like flames, gold at its edges, plates on its neck and its face, instead of a starved four-legged thing. On it a knight of bare bone, his ribs open to the night, red-orange plates on his shoulders, arms and shins, a gold belt, and violet fire flickering off his skull. When he falls, the horse goes down with him

## v1.05 · 2026-11-27

the open wings of the gate on the pass are iron that takes the light; before, they stayed black where no light fell, and an open wing looked like a hole in the wall. Your hut is taller, so a knight with his sword up no longer stands into its eaves. And the woods are less heaped: a floor between the ferns

## v1.04 · 2026-11-27

what you found on the way. In Safari dark rectangles lay in rows over the ground and even over the horse: far out in the grown lands its graphics took the sine of large numbers so roughly that whole blocks of the picture came out alike; the chance in the pictures no longer uses a sine. Whoever got stuck in a wall could walk on through it; now you are set out at the nearest free spot at once. The acid fountain and the wells are as solid as they look. You see your fist on the grip of the shield, and the shield is a shield's size. The way you choose to see stays chosen: after a house, a gate or a shot your own eyes come back. Ivy on the deserted houses climbs in strands instead of standing as a green board. The workshop counts the story's steps right

## v1.03 · 2026-11-27

achievements, as on Steam. Twenty-three marks to earn and keep: the story to its end, every side quest, maxed out, a hundred and a thousand slain, five of the great foes, one, ten and a marathon's 42.2 kilometres on foot, an hour, ten hours and a whole day of play, and more. They are yours across all your knights; when one falls to you it shows in the corner. In the settings you see them all with how far you are, and one of them you may wear: it stands beside your name, and over your head for the friends you play with. And the stones through the shallows to the island in the black lake lie on the ford now, which is wider; before, they led into the deep where you could go no further

## v1.02 · 2026-11-27

the ride in the coach, more like a ride. The horse trots now, as a horse in harness does, two legs and two legs, its back bouncing and its head nodding with each beat, instead of galloping like a toy. The box of the coach hangs on its springs: it pitches with each pull of the horse, rolls and swings out after a pothole and settles again, while wheels and horse keep to the road; Grimm and whoever rides inside sway with it. The close shot before the horse's face is gone for one running beside it, the camera is held by a hand, and no tree stands before the lens any more

## v1.01 · 2026-11-27

the map reaches as far as you have been. It showed only a window about you, and the lands have grown since; now it takes in all you have explored, as fine as still fits, and you stand on it where you are

## v1.00 · 2026-11-27

crows are birds now. On the ground they were two letters and read as nothing at all, in the air as a bat; now each is a black bird with a blue sheen and red eyes, its wings folded along its body, pecking now and then, and when you come near it beats them and goes. And what roams the land grows harder the further the story has gone: a wolf at the pass is no longer the wolf of the first night (the great ones stay as they were made for their place)

## v0.99 · 2026-11-27

no more stutter in a fight. Whenever a tree or a trunk came into sight at the edge of the view, the hunters forgot their whole map of the ground and laid it out again, a fifth of a second each time, and in a fight that is often; now they ask again only where the thing stands, and the first map of a place takes a tenth of the time. The ground before your eye is laid anew only when you would look past its edge. And Grimm the coachman has more to say than where to, horses don't ask

## v0.98 · 2026-11-27

a bed asks each time you come to it whether you have something to plant. Before, it knew only what you carried when the yard was laid out, so night saplings dug up in the wood afterwards could not go into it

## v0.97 · 2026-11-27

what you found on the road. In the picture view the ground now reaches out to where the haze takes it, ahead of you where you look, so the land no longer ends in a band behind the lake. A beast that lies in wait does not give way any more when you walk at it, as if you were pushing it about: it stands its ground, growls, and soon it comes (only a fire still drives it back into the dark). A raised bed and a fallen trunk are as solid as they look, and no trunk lies across a way or at its edge any more, as one did on the way to Morwen

## v0.96 · 2026-11-27

Paffer, as in the old renders. The goblin who smokes in the Crystal Grotto perches now on a slab of rock that falls away before him, his feet lower down on it, his knees up by his chin, a cigar in the corner of his mouth with its end glowing, and the smoke goes up off it in a thin crooked thread. Red eyes, long claws

## v0.95 · 2026-11-27

the goblins' kitchen, as in the old renders. In the Crystal Grotto a pot of black iron stands over the fire, full to the rim with a green that glows, bubbles standing on it, some of it running over the rim into a puddle. Round the walls stand the cook's shelves, crammed: bottles glowing green, blue, amber and violet, jars, mushrooms, skulls, candles burnt down, herbs hung to dry, a copper pipe. At the pot stands Schlotz, the cook: big eyes with slits in them, a mouth of teeth, a leather apron, a ladle as long as himself. He does not fight, he cooks, whoever falls about him; one spoonful of his soup makes you whole

## v0.94 · 2026-11-27

robes are velvet. A robe, its sleeves and what it covers of the chest are one cloth from the collar to the hem, smooth instead of a glitter of grain, and the ridges of its folds light up where they turn away from the eye, as cloth did in the old renders. The sister's cloth over her eyes is cloth too

## v0.93 · 2026-11-27

outside the gate of Ashford a way of stones runs east now, to the coach and on to the fire of the travellers who were not let in, and a signpost stands where it forks

## v0.92 · 2026-11-27

the one by the fire, as in the old renders. Sev the gravedigger wears a mask in the shape of a skull, glazed white and shining: the sockets slant down to the nose under a hard ridge of bone, violet eyes burn deep in them, cheekbones, the hole of the nose, a row of teeth. A robe of dark purple, black hands long in the nail. He sits bent on a log by the fire, the robe over his knees and down to the ground. The bellringer wears such a mask too, and the claws of the hooded ones show now. The Violet Plain is cracked plates lying loose again, not a square laid in rows

## v0.91 · 2026-11-27

the ground is laid in stone as in the old renders. A path is big flat stones laid loose, each more than half a metre across and rounded at its edges; a square or a floor is long slabs in rows, each row shifted against the next. Pale, blue and violet under the moon, the joints between them deep and dark. A stone lies whole or not at all, so a path ends at the edges of its stones and the grass grows in between them

## v0.90 · 2026-11-27

windows and doors have depth. On every house a frame stands out of the wall round each window, a lintel over it and a sill under it, the pane set back behind them and the cross of its bars in front of the light, and here and there the shutters stand open. The doors are planks with two iron bands and a ring, set deep between posts under a heavy lintel

## v0.89 · 2026-11-27

over the Hollow Keep the sky is one of cells now, as over the chain tower in the old renders: dark round clouds packed close together and the red burning in the seams between them, the lights low over the horizon the colour of embers instead of green. When the morning comes, the cells go

## v0.88 · 2026-11-27

a land of its own, the Poison Lake. Once the pass is open, Grimm drives there too: a lake of green poison glowing in a basin of mossy rock under a magenta sky with green lights in it, on its far shore the black castle of a drowned kingdom, its towers spired and a few of its windows still lit. On this shore, on a throne of moss, sits its king: a skeleton in a black coat with a crown of gold and red stones, who still wants someone to kneel to him. Kneel, or do not; he has something for either. People can sit now, on thrones and the like

## v0.87 · 2026-11-27

a land of its own, the Violet Plain. Once the first flame burns, Grimm drives there too: a wide plain of cracked violet stone under a swirling violet sky, low ridges of weathered rock round it, a ring of standing stones in the middle with the sky scratched into its altar, the ruins of an observatory, violet crystals, the dead of the crossing. In the ring an old man in a pointed hat leans on a staff taller than he is, his beard down to his belt, and counts the stars that fall. Three splinters of the one that was the flame lie out on the plain; bring them to him

## v0.86 · 2026-11-27

the dead trees are drawn as the old renders drew them: black, their trunks twisting up out of roots that grip the ground, three to five limbs reaching wide and up like horns and bending in at their tips, thin twigs off them, no two alike. They stand in the haze of every graveyard, moor and pass

## v0.85 · 2026-11-27

the Crystal Grotto and the Blind Abbey grow. The grotto's tunnels and halls are laid out half again as large, and its grating still closes the wider tunnel from rock to rock. The forest of the dead round the abbey is wider, the mist before the abbey stands closer so nothing slips past it, and the crossing of the stone monk still leads back to itself until you follow his gaze. Every place of the land is now laid out larger

## v0.84 · 2026-11-27

in English, for now, nobody speaks aloud: the letters of what is said murmur as they appear, as they did before the voices came, and the pages of the story turn at their own pace. In German the voices speak as before

## v0.83 · 2026-11-27

the Crowgrove grows. The grove round your hut is laid out half again as large: wider meadows, a longer way to the mill, the lake, the hunter's lodge and the farm, more deep wood in the north and more grey heights in the east. What you built stays as you built it: each building plot moves with the land as a whole, the one round the house with the house, rooms stay on their grid and new ones still join the old; older saves move their pieces once when they load and keep the old places beside them. The door in the rock, its warden, the three grove lights, the warden of the wood, the dark of the deep wood, the names of the lands on the map, the picture at the start and the ways out of the house, the cave and the crypt all moved with it. The map of a place you have seen is carried over to its larger size instead of starting empty

## v0.82 · 2026-11-27

Aschenfurt grows. The village is laid out half again as large: more room on the square, between the houses and in the lanes, wider fields and a longer road to the gate. Its wall grows with it, a longer ring of more stretches, closed all round but for the gate where the road goes through

## v0.81 · 2026-11-27

the Fog Moor grows. The moor is laid out half again as large, more black water and reed between the camp, the drowned hamlet, the washerwoman's line and the old stones round the flame. The thorn hedge and the wall of mist still close the wider way from side to side. The coach has its horse again: turned round, it stands towards the path on firm ground instead of over the water

## v0.80 · 2026-11-27

the Hollow Keep grows and shows its face. The keep is laid out half again as large. Over the moat its front rises as the old renders raised such fronts: a wall of dark blocks crowded with pinnacles, two towers with slate spires beside a high gable, and a deep pointed portal of three stepped rings, its door of black iron glowing violet from within, the master's sigil on it, until the bell's clapper strikes it and it rises. Broad stairs lead up to it between parapets and posts carved with faces, and cold fire burns either side. The chain towers at the moat stand tall now, a narrow pointed way through them, a red rose high on their faces, four turrets at their crowns, and their heavy chains swing down to posts at the far end of the bridge; the chain tower on the Raven Pass is built the same

## v0.79 · 2026-11-27

the Raven Pass grows and gets its gatehouse. The pass is laid out half again as large, more snow and rock between the camp, the field of the watch and the chain tower, and a road now runs from the camp straight at the gate and on up to the tower, with a trail to the raven father. Where two pillars stood, a gatehouse stands across the gorge as the old renders built such gates: a steep slate roof over a gable of big blocks with a black cross of beams, a pointed arch in a frame of stone, a deep tunnel with teal fire in its walls, walls of the watch either side into the rock, flagstones before it and through it, and the cold fire of the watch burning before both its faces. The sky over the pass is magenta now. The resting fire in the camp, lost since 0.76, is back

## v0.78 · 2026-11-27

Glockenhall grows. The town is laid out half again as large, with more land between the ruined houses, a wider plaza and a bigger graveyard, and paved roads now lead from the cross in the middle to the clock, to Sev's fire, to the graveyard, to the foundry and to the coach, with trodden paths up the gallows hill and signposts where the ways part. The church is built anew as the old renders built them: a tall tower of big weathered blocks, a pale clock with its ring, its marks and its hands, a louvred bell window, a steep slate spire with a cross, a dark pointed portal, a rose and lancet windows set deep in stone. Over it the sky is violet and magenta. Old saves keep their resting place and start a fresh map of the town

## v0.77 · 2026-11-27

no ride like the last. The camera takes a side of its own each time, and between the start and the run into the dark it chooses three of six shots: low on the road, beside the coach, over Grimm's shoulder, down by the back wheel, a crane from above, close before the horse's head; and sometimes Grimm cracks the whip again on the way. The passengers sit inside their windows and nothing of them shows on the coach's wall. Where the land ends, the picture no longer shows a black hole: the far firs and everything beyond stand in a haze the colour of the horizon

## v0.76 · 2026-11-27

room to pass the coach. The coach and its horse no longer block as one great box: the coach is as wide as it is, the horse between its shafts as narrow as a horse, and a coach turned round knows its horse is on the other side. On the Raven Pass the coach stands against the drop, so the way past it along the rock is one wide way and Wenzel's fire can be reached; in the Fog Moor, where coach and horse fit nowhere, the coach waits without its horse instead of letting it stand out over the edge of the world

## v0.75 · 2026-11-27

nothing holds you any more. A knight who stands inside a trunk, a rock or a thing that appeared where he stood walks out of it, and if he does not, the game sets him free; B does it whenever you are wedged in. The hunters no longer stand trembling between the straight way and the way round: they keep to a detour once they take it, notice when they get no nearer, step aside, and give up when there is no way through. The door warden looks at you, not at the place he once stepped out to. When the first flame burns your eyes open for real: the lids close, open slowly on the world seen as it is, blurred and too bright, then sharp, and a voice tells you what happened. The second armour is a knight's now: blackened mail and a barbute with the T of its slits. Stone is laid in big worn blocks as the old renders lay it, and up close it keeps its grain instead of turning to squares. Graph Pferdinand and his mare stand clear of the coach

## v0.74 · 2026-11-27

the people speak with voices of their own. Every sentence they say was spoken once by a neural voice and comes with the game: Ilsa old and trembling, Brann gruff, Mila a child, Paffer a goblin's squeak, the washerwoman and Elske with the echo of the dead, the stone guardian, the Hollow Knight and the moon deep and ringing as in a hall, in German and in English. What has no recording yet is read by the browser, which now neither swallows a sentence nor stops in the middle, and speaks on an iPhone too. A narrator reads the pages of the story, and the pages wait for him. Robes fall in folds to an uneven hem, and the sleeves hang wide

## v0.73 · 2026-11-27

together all the way. A friend no longer fades into the dark of the moor with only a name left walking: every knight carries a lantern of their own. No two knights look alike, each with their own cloth, build, hair and skin, to be changed in the settings. A journey is made together: the host picks the place at the coach, the others are led there by the will-o'-the-wisp, and when all stand at the coach they ride, each in their own coach with every traveller dark against the lit windows. Friends see what the host sees: the camera's shots, the pages of the story, the great words, the quests and what is said, and the card on the way when they follow through a door. When the host opens a window the world goes on for the others. The ride itself starts from a standstill now: Grimm cracks the whip, the horse throws up its head and neighs, dust flies from the hooves, and the camera looks over Grimm's shoulder down the road. In the picture view the walls of the grotto are rock, figures shine where the lantern falls on them, and what stands close to the light keeps its colour

## v0.72 · 2026-11-27

a horse that is a horse, and a ride worth watching. The coach horse is grown from curves now, a dark bay in black harness with a deep chest, an arched neck and a mane, a long head with blinkers, legs that bend at knee, hock and fetlock, and no holes from any side; and when you travel, the coach takes a night road through the firs at a gallop, the camera low before the horse, beside the wheels, then behind as it runs into the dark. People speak aloud, each in a voice of their own; loudness has real sliders and the music carries over the wind. Ilsa's face looks out of an open hood, Grimm's hat sits on his hair, the lantern hand holds a handle. The water of the moor lies dark and still with a ripple here and there instead of a screen of strokes, and no camera looks through rock any more, the goblin king's least of all. Wild animals notice you before they run: they lift their heads, watch you creep closer, and bolt in their own time, the herd with them. A bug can be reported from the settings with the picture of the game and photos of your own, the play time is counted, and Graph Pferdinand from Bregenz wants to know who brought down his wall. In the picture view every texture is a relief under the moon

## v0.71 · 2026-11-26

each land grows its own. Ferns with arching fronds, fallen leaves and toadstools that glow in the dense wood; ferns, toadstools and old skulls in the deep wood; sharp scree with pale lichen on the Grey Heights; bulrushes with brown heads and reeds along the black lake

## v0.70 · 2026-11-26

Ilsa speaks for herself at every step. Where she used to read out the quest box, she now has her own words for each of eighteen stages, dry and short as she is: who Morwen is, why the hedge must burn, that what waits at the shrine was once one of you, that the clockmaker wrote the hour down because of course he did. And gear you already carry is paid in silver instead of being handed to you twice

## v0.69 · 2026-11-26

the way to the end is marked. From the false morning on, the quest marker shows where Ilsa, Hamund, the Flood Mother, the beacon and the stair are, and on the stair over the sea the will-o'-the-wisp leads up to the moon instead of back down to the shore. Every riddle can wait ("Not now."), Paffer's deal stays open until you answer it, and the last places that still spoke of chapters (the first card, the help, the page's own description) speak of main quests. The self test checks the markers of the last stages

## v0.68 · 2026-11-26

hands for everyone. The people of the villages have four fingers and a thumb, bare, in a leather glove or in a gauntlet, and they hold what they carry. The things that go on all fours were built from men and look it now: the crawler bent over backwards and the fused thing walk on wasted limbs with knobbed knees and elbows, on splayed hands with long fingers and nails, and the legs that never touch the ground end in bare feet. The Flood Mother, grown from the same body, too

## v0.67 · 2026-11-26

the mill wheel turns in its brook, and the village well is a well: two courses of dressed stone under a coping, dark water deep down, two posts with a windlass and its crank, the rope and a bucket, a shingled roof. Each land of the grove has its own ground: the dense wood darker and bluer, the deep wood almost black, the Grey Heights cold and grey, the shore of the black lake olive, and they melt into each other without an edge. The big map names the lands where you have been and shows the building plots, gold when they are yours

## v0.66 · 2026-11-26

four choices in the old chapters, each with a mark it leaves. Brother Aldric's ring: bury him by the flame in the moor (a grave with a candle stays there, and you have ten more life for good) or take the ring to Ilsa (she pays eighty silver and tells you who he was). The goblin brood behind the throne: let it run (goblins in the grove flee from you from then on) or smoke out the nest (no goblin comes to the grove or the grotto again, and the hoard holds sixty silver). Sev and the bell: let it be silent (the graveyard in the grove becomes safe ground) or let it ring every hour (nothing crawls out of the graves of Bellhall any more). The beacon, once the deep wood is done: white (Hamund gives you three potions) or red with the heartwood (the lighthouse glows red and the moon begins the last fight a quarter weaker). A choice closed unanswered waits where it was. The self test plays all eight outcomes

## v0.65 · 2026-11-26

every voice its own, and the things of the night have bodies. Two hundred lines rewritten so that each person sounds like themselves: Ilsa dry and short, Morwen speaking of the knight as if he were not there, Brann in prices, Hedda in offers, Torvin in reports, Jost in his father's sayings; errands say what happened, what is at stake and where to go, and the old contradictions are gone (the Master sits in the Hollow Keep, the king wears the seal round his neck, the clock's hammer strikes the bell). The starved ones keep their bones: thick knees and elbows on wasted limbs, the ribcage wide over a fallen belly, ribs, collarbones and the cords of the neck under the skin, the spine in knobs, cheekbones under empty sockets. Hands with four fingers and a thumb, bare feet with toes, claws at their ends; goblins with blade ears, hooked noses and a pot belly; monsters stand crouched with their claws half raised. The building plots no longer lie over roads, brooks, the lake and the mill pond, and their corner stones stand dry. check.js now refuses a function declared in two files

## v0.64 · 2026-11-26

fixes from a full review, and a real coach. An old save already past the stone door or the deep wood can now finish them: Ilsa takes the tinder and the heartwood whenever you bring them, 'later' means later and not never, and a quest taken up late shows its goal and its marker beside the main line. After the end the grove no longer stumbles when nothing is left to spawn. The new wardens get their own words, their life bar and their name; a co-op guest no longer raises them. The garden wall is a waist-high dry-stone wall you cannot walk through, the ravens' nest lies under its needle of rock, the warden who stays stands on dry ground. The coach stands on spoked wheels with a door, crossed windows, lanterns, a box seat and shafts, and a black horse pulls it. Browsers without WebGL 2 get the message and nothing else; check.js now also compiles the scripts inside index.html

## v0.63 · 2026-11-26

faces, and bodies without stripes. People have eyes now, with whites, an iris and a lid over them, brows of hair, a nose with a ridge, a tip and nostrils, lips and a chin; skin wears skin and hair wears strands in the picture view; locks over the brow and a braid for long hair, never poking through a hat. Every turned part of a body is smooth all round, so arms and coats no longer show in bands. And the self test now measures the cape: walking, running, turning and striking in every armor, no point of it inside the body or in front of it

## v0.62 · 2026-11-26

animals with bodies. The deer, the fox, the hare, the moor cow, the mist sheep and the ash hen are no longer balls on sticks: a trunk turned along the spine with a deep chest, a drawn-in belly and a heavy haunch, a skull drawn out to the muzzle with a nose, brows and lips, legs with a muscled thigh and a lean shank that end in hooves or paws, a fox's brush with a white tip

## v0.61 · 2026-11-26

the cape stays behind you, and people wear what they wear. The cape is no wider than the shoulders and never comes round to the front; its cloth hangs in folds with a hem. A knight in plate wears a harness made like one: a ridged breastplate with brass rims, shoulders of three lames, a skirt of lames, tassets, knee cops with wings, greaves, elbow cops, finger lames, rivets, a great helm with a brass cross. Mail comes with belt, buckle, purse, dagger and bracers; cloth with a cord belt and leg wraps; the tabard has a gold hem and the raven of the order. Bodies are rounder. Paffer sits at the cave mouth once his king is dead, Wenzel's cart stops at your coach after the false morning, the lands of the grove say their names, and Ilsa says less and says it better

## v0.60 · 2026-11-26

ten main quests, and each one changes the Crowgrove. Two of them are new and happen in the grove itself: the stone door in the grey heights (a raven switch torn out, a nest, Brann casts it anew, a warden of stone steps out of the rock, and what becomes of him is yours to say) and the deep wood (Hanno comes along or lends his torch, three grove lights, the grove warden at the gallows tree, the oldest tree: a branch, or all of it). The quest box says which of the ten and why; the journal shows all ten and what each has done. Five building plots open with the quests, sixteen new pieces to build, and after the tenth you build wherever you like. And the people speak: every one in a voice of their own

## v0.59 · 2026-11-26

the picture view in the look of the old dark games. Every surface wears a painted texture now: dressed stone with moss in the joints, cobbles with black gaps, rock, bark, boards, slate, grass, leaves, needles, plate steel that mirrors the sky and glints, mail, cloth, bone, hide; the water glitters, the sky has lit cloud rims, a dust of stars, great stars that glint, and curtains of light. Your own arms are arms: the elbow stays below the edge of sight, the wrist bends, fists with jointed fingers in rags, a glove or a gauntlet, six blades built for the eye, every blow a curve that crosses the middle as it lands. On phones the messages wrap

## v0.58 · 2026-11-26

no more stripes from above. The grass was drawn in rows of fixed height, and where the rows of its six layers met, a dark seam ran across every meadow; now each column of blades has its own offset. Water from above is soft drifting fields of ripples, no rows, no boxes, no darker tiles. The first mushroom, herb, rose, bush, tree or rock of its kind gets a pale ring once, so you know it can be gathered. And a self test that walks every place, model, foe, saved game, view and boss shot

## v0.57 · 2026-11-26

the shots show what they are about. When a boss came into sight, the eyes closed again in the same moment the shot began, so the picture stayed above your head with you in the middle and the Nachzehrer at its edge; now the shot is seen as a picture, the camera steps a little aside, you are hidden whenever you stand between it and what it looks at, and nobody stands right before the lens. From above, water no longer lies in stripes: the kind of ripple changes in patches, and a dim ground of water lies between the letters instead of black

## v0.56 · 2026-11-25

your own hands look like hands. The forearm stays in line with the fist, so however the blade turns in a cut the wrist no longer bends or breaks; the arms come up from below the edge of sight; the lantern hand stands upright round its ring. A blow draws back, then cuts fast along a bow that swings out ahead of you, then comes calmly back. Blocking without a shield holds the blade across before you

## v0.55 · 2026-11-25

the light helps once. Stand near a glowing thing for a few breaths and its ring and arrow go out for good, remembered with your save; from far off it still shows you the way the first time

## v0.54 · 2026-11-25

what the story asks for glows. A gold ring pulses at its foot and a gold arrow turns over it, a thing, a switch, a stone or a person, as long as it is what comes next; what a side errand wants gets only a pale ring. Also the hint to the next lever in the crystal cave points at the lever again (it had been lost with the translation)

## v0.53 · 2026-11-25

back to the title from the game: Settings → Main menu (saves first), and on a phone ≡ → Main menu

## v0.52 · 2026-11-25

the rain falls softer, a bed under the rest instead of a hiss over it. Your name on the title leads to your website. A suspicious player name now sends the admin an email (Resend), once RESEND_API_KEY and ADMIN_EMAIL are set

## v0.51 · 2026-11-25

safer together. A security review of the multiplayer found two serious holes and six lesser ones, all closed: a host could slip markup into a friend's menus through a forged peer id (now every name and id from another browser is plain letters); the admin's name could be taken by anyone first (now reserved, it can only be registered while ADMIN_OPEN=1 is set); old logins outlived a renamed or deleted account (each account now carries a mark its tokens must match); co-op messages are checked and bounded (blows, gifts, positions, gear, monsters, and a broken message is dropped whole instead of freezing the game); ten wrong passwords rest a name for a quarter of an hour; passwords need eight letters; the password hashing no longer blocks the server. A Content-Security-Policy and HSTS guard the page

## v0.50 · 2026-11-25

a puzzle seen close, and your own eyes sooner. In the grey heights a stone door is set in the rock: step before it and your eyes open, the slab right before you, three switches under a moon, a raven and ash; press them with 1, 2, 3, by tapping or with a controller. In the wrong order they all spring back; the cairn beside it says the right one; behind the door waits a niche and what someone hid there. Your own eyes (first person) are yours from the second chapter on, once the first flame burns, no longer only after the end; on a phone the menu has View for it. check.js now also finds a kind placed without its KIND entry

## v0.49 · 2026-11-25

animals of your own. With a night root in your hand the foxes, deer and hares of the Crowgrove let you come close and eat from it: a tamed fox fights at your side, a deer heals you while it walks with you (one of them along, anywhere, a cave too), the hares stay home and bring moonwort every night. Build a pen, and Farmer Jost sells the beasts of the farm as the long night has left them: moor cows with moss on their backs and green glints for eyes, mist sheep, ash hens; they stand in the pen and look well. Two of a kind and two night roots make a young one, grown by morning. What you build clears its ground of trees and bushes

## v0.48 · 2026-11-25

houses worth building. Rooms are timber-framed now: dark beams, light plaster, a plinth of stone, braces, windows with a cross and warm light behind them, a beam over every door, a slate roof with closed gables, a pale ridge and boards along the eaves; inside light planks, a red rug with a gold edge and a lamp on the wall that lights the room. While you choose a place the shadow of what you build stands calm where it fits and flickers where it does not. On a phone every window of talk and every menu breaks its lines instead of shrinking to nothing. The cup of coffee on the title sits bottom left, steaming. The needles of the grey heights stand on dry rock only; rooms show on the map as houses

## v0.47 · 2026-11-25

build your own house. A building plan stands by your hut: rooms that snap side by side and become one house, doors and openings between them, and when you step inside the whole house opens like a doll's house; windows and a picture of the Order for each room; a bed to sleep and save, a chest, a table, a kitchen, a furnace, garden beds, fences, lanterns; tear down and get half back. In the eternal night only night roots grow: find their saplings in the thick wood, plant them, harvest in four minutes; once the sun is back, Hedda sells sun seeds. You get hungry over half an hour and eat on your own from what you carry, no key to press: full you get your breath back sooner, hungry slower. The kitchen makes stew and sun meals, the furnace melts old blades into silver and ore. On the title: a cup of coffee for the maker

## v0.46 · 2026-11-25

the Crowgrove has an end and lands of its own. All round it, past the last trees, rises a wall of rock, higher than any tower in the north and lower in the south, its edges pale in the moonlight, falls coming down it that glow and throw a cold light, foam where they land. In the north-west the wood grows thick: timber. In the north-east lie the grey heights: bare rock, tarns, needles of stone, and ore veins that give two ore each

## v0.45 · 2026-11-25

accounts that can be kept clean. Sign out to switch accounts, change your name, delete your account. Names are checked: slurs, the Nazi words and codes and the worst insults are refused in whatever spelling (digits for letters, signs between, doubled letters), doubtful ones are marked for the admin. The admin (a player name in ADMIN_NAMES in the Vercel settings) sees every name, the marked ones first, and can warn (the player must choose a new name before anything else works, or the account is shut after two days), shut and open accounts. Lobby names are checked too

## v0.44 · 2026-11-25

the title picture reads at a glance. The knight holds the order's blade, bright, with a short guard, so that what comes down is plainly a sword standing upright and not a bar lying across; the thing's head is darker behind it. When the skull parts, each half shows a ring of pale bone, raw flesh, and the brain bulging from the cut with its dark folds

## v0.43 · 2026-11-25

lobbies, friends, giving. Multiplayer on the title asks once who you are (a player name and a password), then which knight. Open a lobby under a name and friends join by that name, from the open lobbies, from the ones they were in last, from the starred ones, or from a friend who is in one; friends are added by name and see who is online and where. Give a friend an old blade, silver, wood, ore or potions. The knight is the same alone and together: what you earn as a guest is yours when you go home. Server: api/mp.js on Upstash Redis (passwords only as scrypt hashes, tries per minute limited, names letters only); until its database is connected the invitation link works as before. tools/mp-test.js checks it without a database

## v0.42 · 2026-11-25

two languages. German, in which the game was written, and English: every text of the game, the story, the people, the menus, about 1,080 of them. The browser's language decides at the first visit; Deutsch · English on the title and Language in the settings switch it. Crowgrove, Ashford, Mistmoor, the Crystal Grotto, Raven Pass, Bellhall, the Hollow Keep. Also the multiplayer server (api/mp.js: accounts, friends, lobbies on Upstash Redis); it waits for its database

## v0.41 · 2026-11-25

ten saves and a new title. The title asks: alone or together; then which of ten knights. A save says which version wrote it: an older one can be carried over (Migrieren) or, from v0.40 on, played in the version it came from (Legacy, kept under legacy/<version>/). Your one save becomes the first slot, the one kept aside the second. In the corner, one above the other: version and beta, the developer, GitHub and Legacy, the very first version of the game, where a wanderer walks a map (rebuilt from the first session). Full screen from the menu on Android and iPad; on the iPhone the game goes on the home screen and starts from there without bars. On a phone the title fits, on its side too

## v0.40 · 2026-11-25

the game says when you could be stronger. The moment something better is within reach (Torvin's sword, a wooden shield, a pickaxe, ore, an iron sword, a mail shirt, an iron shield, the order's plate, the crystal blade) it says so once and who has it; G still tells it at any time

## v0.39 · 2026-11-25

the game fits a phone. Smaller letters, a smaller corner map and the first steps on the left under the menu button; held upright, map and errand stand under the stats, held sideways side by side, and the use button stands beside the blows: nothing covers anything any more. Playing together: the window with the link says at once who has come (it kept saying nobody was there until reopened), the host signs in to the broker again when the page comes back from the messenger, and a friend whose host does not answer is told so after twenty seconds

## v0.38 · 2026-11-25

nothing stands in anything any more. The waterfall is a cliff with the brook coming over it and a pool below; the crystal cave's mouth is a shored-up adit with beams, a lamp, roots, rails and crystal at its lips; mine frames, the high seat, washing lines, the smithy's roof and the hanging rope hang above a man's head. Bats keep their wings off the rock, and with your own eyes crows, names and sparks no longer shine through rock and walls. The cave map lost its "undefined". The world check (audit.js) now measures the real models, and about forty places were moved: trees out of the abbey and the town wall, houses out of each other on the Salt Coast, the crypt's braziers and coffins out of the walls, the brook round the seven stones, braziers out of the sea

## v0.37 · 2026-11-25

water at night no longer shows black bars: between the ripples lies a faint glimmer instead of nothing, and it is a little bluer and brighter. The crystal cave's mouth stands in a dry clearing, without ponds right beside it

## v0.36 · 2026-11-25

together. Options → Mit Freunden spielen gives a link; up to three friends who open it come into your world as knights of their own, in their own armour and with their own blade, their names over their heads. The world, the story and the monsters live in the host's game: friends get the place, the opened gates and the quests, see every monster where it stands, and their blows count. Monsters go for the nearest knight; a friend blocks, parries and rolls in their own game, a friend who falls gets up beside the host. Where the host travels the friends follow; a friend's own save stays untouched and comes back when they go home. Browsers connect directly (WebRTC); PeerJS (MIT, bundled in js/vendor) only lets them find each other through its free broker

## v0.35 · 2026-11-25

in places with walls the camera stops where the walkable ground ends, so the nothing beyond the walls no longer shows as a black band at the top (the throne room of the keep)

## v0.34 · 2026-11-25

the true end. Chapter 7, the false morning: the sun is back but does not warm, and by day the moon still grins over the keep; at the Salt Coast a drowned fishing village, a wreck, the old lighthouse keeper Hamund, and at the foot of his tower the Tide Mother, many bodies pushed into one. Chapter 8, the stair to the moon: the lit beacon shows stones rising out of the sea to a round of stone, and the moon itself as the last foe, calling down rings of cold light and the dead. When it falls it sinks into the sea, the real morning comes, the names roll, and only now are your eyes your own. Every chapter its own air at home and in the village: ash, rain, snow, the green fog of the bell, blood red with crows, rising embers. All quest places reworked in detail: a drowned hamlet and an execution island in the moor, a miners' gallery in the cave, a battlefield in the snow of the pass, a feast never eaten in Glockenhall, the headsman's yard and kneeling knights in the keep, monks' graves at the abbey. A skipped shot still does what it was for; the open gate of the watch no longer blocks the pass

## v0.33 · 2026-11-25

counsel and a light to follow. G (or Rat in the menu) tells you what the story wants next and how to grow stronger where you stand now: where a chain shirt is made, who gives you a sword, who brews potions, what a shield costs. Stuck for three minutes, a will-o'-the-wisp appears and floats ahead of you to the goal, or to the coach when the goal lies elsewhere. The cat keeps the house unless you take her along (options), never stands in your way, and hisses at what lurks in the dark, showing you where it waits. Furniture hangs on the mouse or your finger while you place it, a click sets it down. A shot interrupted by a window no longer leaves its black bars behind

## v0.32 · 2026-11-25

the things in the dark look wrong now. Starved bodies with ribs and spines, limbs too long, grins from ear to ear full of needles, empty sockets with a spark deep inside or too many eyes; they turn their heads too late, stand and stare with their heads slowly tilting, twitch, crawl. Ghouls lie among the dead and get up when you come close. Three new: the tall one in the deep wood that moves only while you look away, the grown-together thing that gallops on four arms, the woman bent backwards who scuttles head first. Blades take arms, legs and heads, which fly and lie bleeding; without its sword arm a thing bites, without a leg it drags itself on. The dead fall for real: away from the blow, to their knees, over their side, a last twitch

## v0.31 · 2026-11-25

the great words. Fallen, the world slows and loses its colour while DU BIST GEFALLEN stands across it in red; a fallen lord gets BEZWUNGEN in gold before his last words; a level reached its own banner. Windows sink away when they close. At the gate of the watch your own hand comes up with the seal and presses it into the hollow

## v0.30 · 2026-11-25

the story told in pictures. A new game opens with the blood moon over the keep, then the camera drifts over your hut into the wood while the words slide in line by line; every chapter begins with a look out over the place you stand in and what lies ahead. A key or a tap goes on, between two pictures a breath of black

## v0.29 · 2026-11-25

the crypt of the watch under the graveyard of Krähenhain, open once the first flame burns again: a corridor of burial niches, a coffin scratched open from inside, the ossuary heaped with bones, and at the end the warden who never lay down. Behind his coffin the iron shield of the order

## v0.28 · 2026-11-25

Krähenhain four times as wide. In the west a black lake, stepping stones through the shallows to an island with a drowned chapel; in the north the deep wood with the hanging tree and a hunter's bag, a high seat at its edge from which you see the whole land; in the east a mill by its brook, the wheel in the water and a book full of grey flour; in the south a walled graveyard with rows of crosses, graves to read and the crypt of the watch; in the south-west a farm burnt to its bones; in the south-east seven standing stones and an altar that takes a rose for your breath. Roads lead to each of them

## v0.27 · 2026-11-25

they think. They see you (better ahead of them, and your lantern gives you away in the dark) and hear you run and fight. Wolves, goblins, imps and wraiths do not come at once: they watch from the edge of the light, keep their distance, follow when you walk on, stand and stare, test you with a rush that breaks off, howl for their kind. Fire keeps wolves and ghouls out. Some come when you look away, all come sooner when you bleed. Goblins and imps run when badly hurt, leaving blood; whoever gets away is remembered, and next time more come. Reeling after a parry they stay open; a foe without its sword arm bites, without a leg it crawls

## v0.26 · 2026-11-25

the fix round. Sound wakes on every touch, key and click (it stayed silent when the first start had no permission); our own music, composed in code, one piece per place, darker when something hunts you, a march when a lord of the place fights; load your own songs (they stay in your browser), the old playlist is recognised by name. Nothing walks through anything any more: no push into trunks or walls, ghosts and animals are bodies, big ones are tested at their sides. The game picks the view: eye-stones open your eyes, shots between black bars at the first sight of every place and every lord, at the thorns and at the gate. The gate of the watch: two iron wings in the pass, the seal pressed into its hollow, the wings swing open and the seal stays. Nothing simply vanishes: thorns burn down, rubble breaks, mist draws back, grilles rise, chains fall. Crystals as clusters that splinter with every blow and leave a stump. The bundle as a window: your knight, every blade you earned (to switch), all you carry. iPad and controller: a thumb stick, buttons, menus by tap. Combat: heavy blow on X, parry at the last moment, a reeling foe takes the blade through the body, blows find arms, legs and necks, slow motion for great moments, blood: full, little, off

## v0.25 · 2026-11-25

the moon as in the new reference: blue, deeply furrowed, narrow eyes with a cold light, a broad nose, a grin from cheek to cheek full of needle teeth; lantern arm comes in from the edge at hand height so the lantern hangs in sight; the rusty sword reads as a blade

## v0.24 · 2026-11-25

the moon smiles like the one in the reference (a face modelled as relief: white eyes, cheeks, nose, a grin full of teeth), shadows deep violet instead of grey, picture sharpened, grey stone blue under the moon, stronger rim light, wider view

## v0.23 · 2026-11-25

you step over what is lower than a knee (fallen trunks, curbs, roots); glow a soft halo instead of a smear; witch's eyes a glint; shield carried small at the side, held weapon and shield softly lit in first person; lantern arm from the side; deer with real branching antlers

## v0.22 · 2026-11-25

six blades earned one after another (Torvin, Brann, the rider on the pass, crystal forged at Brann's, the order's blade from Ilsa); the death blow's charge grows as a glowing beam inside the blade, seen from above and with your own eyes, no bar in the HUD; the gate and the chains on the pass are solid end to end; old saves keep the order's blade

## v0.21 · 2026-11-25

people with real faces, hair, beards and seated hats, shaped bodies without stripes, ribs as ribs; feet no longer slide (humans and four-legged); order's blade only from chapter 5, with a charging death blow; licking flames in the picture view; oaks with roots and full crowns; ASCII first person in full-height letters instead of tube lines

## v0.20 · 2026-11-25

solid things measured from their models, solid bodies, epic windows that close by click or key, real first-person hands with a lantern, painted ground and glow in the picture view, big carriage ride, house interior contrast

## v0.19 · 2026-11-25

A dark-fantasy game drawn entirely in characters: three.js scene, cell shaders,
six chapters, first person through the hero's own eyes from chapter 5 on.

This round: volume channels and graphics levels, darkness with a cone of light,
chapter 5 (the abbey of the blind), varied buildings, market, smithy, crypts,
a brook with a waterfall, detail layer, blood that runs, save protection,
title credits. vercel.json publishes index.html and js only.

