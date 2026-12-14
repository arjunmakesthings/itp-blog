---
date: 2026-10-13
tags:
  - experiments
noteOrder: "526"
draft: "false"
---
in spring-26, i built an analog synth wall (see [[ss_final-log]]). 

![[IMG_7900.webp|417]]

this semester (fall-26), [[prisha]] reached out to me about the idea of reviving it, since we both had an interest in analog-circuits for sound / music. 

we discussed funding, and applied to the [nyu-prototyping-fund](https://makerspace.engineering.nyu.edu/funding/prototypingfund/) together, and were accepted.

we applied with the following: 

``` txt
Please describe your proposed project. What do you want to build and why do you want to build it?

The Synth Wall is an educational tool that encourages embodied learning for students in various technology disciplines across sound, electronics, and performance. It’s a modular physical system & performance tool that allows people to plug in sound circuits made on a breadboard, and patch them to one another. We hope that the Synth Wall encourages collaborative performance and electronics learning for beginners. We want to encourage instrument-making and critical thinking around building electronics. 


Many students in technology programs get interested in DIY sound circuits as they’re introduced to electronics. However, to be able to synthesize a complex sound, a person needs to build many small circuits (such as a clock, an oscillator, filters, etc.), which is repetitive, time-consuming, and may deter newcomers from exploring analog audio circuits. Existing synthesizers are large, complex systems that may feel like a black box and difficult to replicate. Our goal is to build a system that can synthesize complex sounds and is also easily understandable.


In Spring 2026, arjun (ITP ‘27) built a successful proof-of-concept. Now, we want to improve upon this work, and explore alternative mechanisms of teaching electronics. 


arjun is a graduate-student at the interactive telecommunications programme at new-york university, interested in the artistic potential of code & electricity. Prisha (ITP ‘26) is a Postdoctoral Fellow at ITP/IMA specializing in sound and electronics. She builds instruments and teaches audio technologies.

-------------------------------------

How will you test your proposed project? 

We want to use it as a performance tool and an educational tool. We plan to use it as an instrument and perform it live at experimental venues and music events. We’d also plan sound circuit workshops open to anyone interested in or already part of the DIY audio community, teaching simple electronics and weaving everyone’s work and sounds together. 


These workshops will also serve as places for musicians to intersect with engineers and collaborate towards a shared understanding. The communal nature of the Synth Wall lends itself to an alternative learning structure that we hope to explore and incorporate into our teaching practices.


performance
workshops to test modularity

-------------------------------------


```

---

we first began by moving it back from the basement onto the floor, and putting circuits in that worked. [[prisha]] built an amplifier that we used as a standard amp for all our circuits.

![[IMG_8646.mp4]]

---
# 261013: 
studied building an inverter using an op-amp: 

![[Screenshot 2026-10-13 at 12.29.15.webp]]

[[pedro]] helped.

---

# 261015: 
from *Design of op amp sine wave oscillators*, By Ron Mancini: 
> Oscillation results from an unstable state; i.e., the feed- back system can’t find a stable state because its transfer function can’t be satisfied. Equation 1 becomes unstable when (1+Aβ) = 0 because A/0 is an undefined state. Thus, the key to designing an oscillator is to insure that Aβ = –1 (called the Barkhausen criterion), or using complex math the equivalent expression is Aβ = 1∠–180°.

another explainer: https://www.youtube.com/watch?v=gbUXbaxvX94

wein bridge oscillator frequency calculation: 

![[Screenshot 2026-10-15 at 11.06.15.webp|571]]

made three oscillators: 

![[IMG_8609.webp]]

---

# 261027: 
chaining 555-s together: 

![[chaining-555-s.webp|555]]

atari punk circuit:

![[atari-punk_555.webp|555]]

source: https://electroidiot.com/idiots-guide-to-the-555-timer-ic/#chaining-555-timers

---

# 261031:
jam -1: 

<iframe width="560" height="315" src="https://www.youtube.com/embed/REOZ9q-hsw4?si=BSak2K48ilMk1RH6" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

---

# 261110: 
did some adventurous re-soldering of all joins on the panel.

![[IMG_8723.webp|315]]

[[prisha]] also changed the jack. 

---

# 261117: 
555 lfo: http://scott.joviansynth.com/fatman/vcolfo1.html

---

# 2612: 
[[prisha]] & i stopped working together, and the project was temporarily abandoned. then, i decided to get back to it, because i needed to complete it, show & document it; so, asked [[aram]] for help. 

he helped me think through the fabrication, and we added wheels, side panels, pegs to hang things on the sides, handles to move it, and printed labels with the help of [[cathy]] at the design-lab. 

![[front.webp|658]]


![[built-by.webp]]


![[handle & labels.webp]]


![[pegs.webp]]

made many more circuits that were chainable.

![[clock-circuit_2612-1.webp]]

oscillator: 

![[osci_gated_2612-1.webp]]



![[clock + osci_separate_2612-1.webp]]



[[matt]], [[craig]], [[nataly]], [[savannah]], [[cody]] helped me move it to the makerspace & back. 

![[IMG_8847.webp|366]]

---

made a demo: 

<iframe width="560" height="315" src="https://www.youtube.com/embed/p4mvRBW7ncc?si=2cUmfbRlqW6kEnN8" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

