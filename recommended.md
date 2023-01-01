Euler: CFG 7-9 25 Steps

DDIM, Euler, LMS, Heun, DPM2, LMS Karras, DMP2 Karras: 15-20 steps all resolve same result
DDIM: 10 & 20 s teps image can be different
PLMS: poorly resolved at lower steps counts

Euler a, DPM2 a, DPM adaptive, DPM2 a Karras: 20-50 steps resolve similar images

DPM++, DPM++ SDE, DPM++ 2S a

Optimum strategy: DDIM save at 10 and 20 steps, Euler a save at 20, 30 (and 40 steps?).
