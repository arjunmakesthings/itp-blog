---
date: 2026-11-28
tags:
  - experiments
noteOrder: "598"
draft: "false"
---
[[alua]] & i did a bunch of debugging. 

![[Screenshot 2026-11-28 at 13.40.24.webp]]

![[IMG_8798.webp|521]]

![[IMG_8799.webp|522]]

we printed out things at different stages, figured out exactly what port we were accessing, i introduced [[alua]] to vim, and went through many filtered tcpdumps (as suggested by [[tom-igoe]]). 

---

i just wasn't able to connect to the wifi for some reason. 

![[Screenshot 2026-11-30 at 13.58.11.webp|426]]

apparently the address in the example is wrong. i submitted a pull-request for them to correct it. 

after that debacle, 

basic pub-sub model with mosquitto:
![[Screenshot 2026-11-30 at 15.01.28.webp]]

this is what i built: 

it's a 'true-randomness' generator, using a floating pin on an esp-32 being read at a high analog-read resolution. 

![[true-randomness.mp4]]

thought of this while ga-ing for [[daniel shiffman]] in [[ga_ima_creative-computing_log]], as he explained [random.org](https://www.random.org/).