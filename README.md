# Ceas cu afișaje cu 7 segmente — ATmega164A @ 20 MHz

Acest repository conține codul **original** pentru un proiect pe AVR (ATmega164A) cu infrastructură de:
- UART (USART0) cu buffer circular și ISR-uri,
- Timer1 (COMPA) pentru „heartbeat” (LED blink) — util ca bază pentru multiplexare 7-seg,
- buton `SW1` cu debounce,
- pin de test `TESTP` pentru impulsuri de 1 µs (măsurabile la osciloscop).

> 🔒 **Logica programului a rămas neschimbată**; am adăugat doar comentarii explicative în `main.c`.
> Multe detalii hardware (maparea pinilor, segmentele, multiplexarea) sunt în `defs.h` din proiectul tău local.

## Cum funcționează (overview)

- **Init_initController()** (în `defs.h`): configurează ceasul MCU, GPIO, timer-e, UART, watchdog etc.
- **USART0**
  - RX ISR: pune octeți într-un buffer circular.
  - TX ISR: scoate octeți din buffer la fiecare transmisie încheiată.
  - În bucla principală: dacă primește `?`, răspunde cu `SwVersion:x.y`; altfel face eco „+1” (`'a'->'b'`).
- **Timer1 COMPA**
  - ISR-ul schimbă starea `LED1` (blink). Poți înlocui LED-ul cu **tick** pentru multiplexarea afișajelor.
- **Buton SW1**
  - Debounce 30 ms, apoi comută două valori pentru OCR1A → blink rapid/lent (util pentru test).
- **TESTP**
  - Emite 3 impulsuri de ~1 µs în fiecare buclă → verificare temporizare pe osciloscop.

## Integrare cu afișaje 7-seg (ghid rapid)

1. **Multiplexare**: folosește un timer (ex. **Timer0** sau **Timer2**) la ~1–2 kHz pentru a comuta cifrele.
2. **Mapare segmente**: definește în `defs.h` masca pentru segmente `a–g` (și `dp`) și liniile de selecție cifre.
3. **Rutina ISR** (ex. `TIMER0_COMPA`): 
   - stinge toate cifrele,
   - setează segmentele pentru cifra curentă,
   - aprinde cifra selectată,
   - treci la următoarea cifră.
4. **RTC software** (simplu): incrementează secunde/minute pe baza unui tick de 1 Hz (poți împărți o bază de timp mai mare dintr-un timer).

## Build

### CVAVR 2.x
- Chip: **ATmega164A**
- Frecvență: **20 MHz**
- Enable: UART0, Timer1, watchdog conform `defs.h`

### avr-gcc
```bash
avr-gcc -mmcu=atmega164a -DF_CPU=20000000UL -Os -o main.elf main.c
avr-objcopy -O ihex -R .eeprom main.elf main.hex
```

## Serial (exemplu)
- Trimite `?` → primești `SwVersion:x.y`.
- Trimite orice alt caracter → primești caracterul + 1.

## Fișiere
- `main.c` — codul principal (comentat).
- `defs.h` — **neinclus aici**; conține definiții de pini/macro-uri (LED1, SW1, TESTP, OCR1A etc.).

---

✍️ Comentarii adăugate: 2025-10-16
