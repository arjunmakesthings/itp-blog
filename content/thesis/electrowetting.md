---
date: 2026-09-11
tags:
  - experiments
noteOrder: "457"
draft: "false"
---
tried in-house electrowetting with a ribbon cable, and 30v. it didn't work. 

spoke with [[deqing-sun]] about it. he recommended i get a boost-converter, and try it with a copper pcb. 

milled a small set of electrodes; checked that they weren't shorting. ordered the converter & teflon-plumbers-tape to act as a hydrophobic surface. 

got boost converter to work: 

![[IMG_8425.webp|258]]

with teflon tape, the water sparked because of micro-holes. 

![[260916_electrowetting.mp4]]

![[260916_2.mp4]]

got it to work! more voltage, cling wrap & olive oil as dielectric layers. 

![[electrowet_260917.mp4]]

---

# conversation with [[matt-griffin]] (260918): 
discussed dielectric layers, and possibilities to get a smooth finish on the bottom layer. he recommended kapton tape (which i later got from phil), mineral spirits or mineral oil (to suspend liquid in; and kindly gave me a petri dish too), glycerin, baby shampoo. and brain slides — although expensive — might be a good dielectric layer (and very regular surface). 

---
# understanding electrowetting: 
watched this lecture by iit-kharagpur: https://www.youtube.com/watch?v=eCxPy8wI_lk

![[Screenshot 2026-09-18 at 13.17.19.webp]]

my notes (i think i understood enough to not have to write it down again): 

![[IMG_8450.webp]]

limitations: 
- if you break the dielectric layer, and current passes, then the ewod is gone (i wonder if that'll destroy my circuit too). ==might have to add a fuse==. 
- 

---

spoke with [[phil]]; who also introduced me to [[greg-shakar]]. 

phil worked with me to break down my build. for the first prototype, we discussed buying a solid copper rod, cutting it & then putting it on tiny pedestals (either 3-d printed or resin-printed). 

- micromark to buy copper. 
- lens coat material / thor labs. he told me to think of the dielectric layer as a coating rather than something i paste (like a spray or something). 

spoke about using the roller or laminator in the design lab. 

---

# 260923: 
failed with all of these settings:

![[IMG_8481.webp|535]]

---

# 260925: 
found [this](https://cmosedu.com/jbaker/papers/2014/A_Fast_Fabricating_Electro_Wetting_Platform_to_Implement_Large_Droplet_Manipulation.pdf) paper, which shows actuation with saran wrap, peanut oil & a 20-30ul droplet. tried finding peanut oil near 370 jay; no luck. i assume i can do the same with olive (that we have in the kitchen). 

burnt my 253v boost converter because i was trying to rush through the experiment. 

![[IMG_8486.webp|367]]

---

# 261007: 
got actuation; 253v; 20ul. used copper sheet, salt-water, olive-oil, cling-film wrap. 

rough setup (except that gaps were the thickness of a utility knife): 

![[Screenshot 2026-10-07 at 23.43.11.webp]]


![[IMG_8531 2.mp4]]


![[IMG_8531.mp4]]

---

# 261011: 
tried various, various actuation experiments. 

received some actuation at 253v, but not reliable since i have to manually move the ground wire from the droplet. 

![[actuation-2_261014 2.mp4]]

also broke the cling film and achieved a zap.

![[zap.mp4]]

spoke with [[nikolai]] about a possible build. 

![[IMG_8566.webp]]

he gave me a conductive ito sheet. 

![[IMG_8564.webp|342]]

![[IMG_8565.webp|340]]

---

[[nikolai]] helped me figure out that for an svg, you want to export it as 'inline style' and not internal css. 

bantam-milled a pcb to test 1-d movement with high-voltage transistors. 

![[IMG_8624.webp|409]]

small build: https://www.youtube.com/watch?v=V_h0AEX9wQo

waiting for my high-voltage transistors to come in on monday.

---

didn't work because the heights were not double of that of the droplet. milled again. 

![[IMG_8658.webp|397]]

![[IMG_8659.webp|399]]

[[david rios]] helped me figure out the electronics. 

got no actuation after multiple attempts. could not figure out why. 

---

[[nikolai]] suggested using an a.i. model to suggest an experiment design ... i had a lot of problems doing that. it kept hallucinating and suggesting more complicated builds. 

---

# 261106: 
i asked claude to read through all of the papers i'd collected, and design an experiment protocol for me. i then followed it to the t. it took me about 12 hours — although in the middle i helped [[gabriel]] mill a pcb during my shop shift. 

it is currently 0206. but i'm happy — i made progress. 

actuation, with oil-suspension: 

![[actuation_261106_0210.mp4]]

longer video: 

<iframe width="560" height="315" src="https://www.youtube.com/embed/iz0Id-YJFns?si=80XvOKTCvUKMkzVi" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

i'm too sleep to document right now, but shall do so tomorrow.

---

my multiple pcb-s: 

![[IMG_8742.webp|396]]

after speaking with [[michael-knox]], who graciously gave time to answer my questions, i redid the math for my transistor setup. i went back to the set-up that they had on *A Fast Fabricating Electro-wetting Platform to Implement Large Droplet Manipulation* (li, et. al), and used the pad to turn the electrode off when the pin was set high. this, to me, has always been coutnerintuitive, but it seems like the best method for now. 

``` txt

since i need very little current across the pad, i got these values with ohm's law: 

r = v of supply / current of pad 

current supplied by the boost-converter is 

255 / 0.25ma (to account for heating for the resistor). 

that's a 1m resistor. 

typical resistors can only handle 200v. so instead of using a 1m resistor, i use 470k resistors in series. 

```

added a [[bleeder-resistor]] as well for safety. 

hand tested all transistors that i had. they all worked. i don't know what the problem was last time. 

there is a voltage drop across the transistors. it drops to 235v, which is lesser than my 253v originally. 

it doesn't drop to 0v with more transistors. goes to 50mv. 

carefully built this out in 10-ish hours. 

![[IMG_8768.webp|495]]

video at 4x speed: 

![[4xspeed_261121_720.mp4]]

[[sofi]] took this picture of me while i worked on this build. 

![[662c6f6e-6781-46e0-8b79-6bd928adf7a3.webp|285]]

---

# 261226: 

[[pedro]] had recommended mg chemicals toning solution (or liquid tin) to prevent copper from oxidizing. 

for parafilm, from udayan's paper, paraphrased by claude: 

> draw on it before you stretch. parafilm's volume stays roughly constant, so the thickness drops by however much the area grows:
>
> thickness ≈ 130 μm ÷ (new area ÷ old area)
>
> to reach ~40 μm, you need about 3.25x the area.
>
> draw a 10 x 10 mm square in the middle of the parafilm with a fine marker.
> stretch slowly and evenly, ideally in both directions.
> stop when the square measures about 18 x 18 mm. if you only pull one way, multiply the two sides: you want about 325 mm².
>
> measure it after you let the film relax a little, or once it's held on a frame or the board, since it springs back a bit.
>
> what it should feel like: it resists at first, then gives and stretches more easily. that's the yield point. past it, the film mostly stays stretched when you ease off. yielding alone doesn't mean you've hit 40 μm, though, so trust the square over the feel.
>
> signs you've gone too far: one patch turns much clearer or thinner than the rest, or you see streaks or pinholes. discard that piece, because a thin spot is where 250v will break through.
>
> to double-check the thickness: cut equal-sized pieces of stretched and unstretched film and weigh them. the stretched one should weigh about 30% as much. calipers also work if you fold it into 8 layers (about 0.32 mm total), but press lightly because parafilm squashes.
>
> you don't need exactly 40 μm. 50 μm only needs about 12% more voltage, so for your first try, an even, hole-free 50 is better than a patchy 40. a square of about 16 x 16 mm gets you there.

[[jeremy]] was kind enough to gift me three 'cartridges' from gaudi labs' electrowetting build, so that i could use it / understand their construction. 

when i studied their construction, it felt like genius. they made a two-layer gap (2mm apart), between a copper substrate (with dielectric) & conductive ito glass. on the sides they had reservoirs. very neat design. 

i took one apart, and decided to use their electrodes for my build. i want to make a stable 5x5 build that i can test things on, before i send a big one out for fabrication. 

![[IMG_8905.webp|412]]

to remove the dielectric coating (ptfe film), i heated it so that the adhesive could come off easily, and then sanded it all off (before cleaning it with isopropyl alcohol). i think they had gold-plated electrodes, which i have now taken off. 

---

# 261228:

made the pcb. was careful to do so in a disciplined fashion, so that i could reuse things in the future. 

![[Screenshot 2026-12-28 at 16.29.49.webp]]
the toughest part was routing — how do i route all of these components, in such a way that i can mill this on the bantam? i had to be generous with sizes (all components are through-hole) & spacing (the smallest bit i can use is 1/64") on a maximum double sided board. 

tried an auto-routing plugin which was a mess. 

![[Screenshot 2026-12-28 at 15.41.15.webp]]
[[kezia]] recommended trying claude for the routing. tried that. 


