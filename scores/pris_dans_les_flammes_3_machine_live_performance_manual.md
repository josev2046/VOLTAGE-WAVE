# *Pris dans les flammes* — Three-Machine Live Performance Manual

**Ensemble:** Dolores Decibelios · **Production:** Voltage & Wave Studio, London  
**Tempo & Metre:** $144\text{ BPM}$ · $3/4$ Waltz · **Length:** $96\text{ Bars} + 2\text{-Bar Tail}$ ($02\text{:}02.5$)  
**Hardware Rig:** $2 \times \text{Korg MS2000}$ (Keyboard) $+ 1 \times \text{Korg MS2000R}$ (Rackmount Vocoder / Ensemble)

---

## 1. Rig Topology & Global Setup

Using two keyboard Korg MS2000s alongside a rackmount MS2000R provides $12$ synthesis voices across $5$ active timbres. Offloading the vocoder and ensemble block to the MS2000R frees all $8$ voices on the two keyboard units, preventing voice-stealing and allowing discrete stereo placement across your live mixer.

| Unit | Hardware Role | MIDI Routing | Audio Out & Mixer Pan |
| :--- | :--- | :--- | :--- |
| **MS2000 #1 (Keyboard)** | **T1 (Mono):** $16'/32'$ Sub-Bass<br>**T2 (3-Voice Poly):** $32'$ Kick + White Snare/Hat + Pink Noise | **MIDI Out** $\rightarrow$ **MS2000 #2 MIDI In** *(daisy-chain)*, or **MIDI In** $\leftarrow$ Master Sequencer (Ch $1$ & $2$) | **L/Mono:** Centre ($0$) |
| **MS2000 #2 (Keyboard)** | **T1 (Mono):** MS-10 Martian Lead *(played live)*<br>**T2 (3-Voice Poly):** SQ-10 $4'$ Pulse | **MIDI Thru** $\rightarrow$ **MS2000R MIDI In**, or **MIDI In** $\leftarrow$ Master Sequencer (Ch $3$ & $4$) | **L:** Pan $10\text{ o'clock}$ ($-0.14$)<br>**R:** Pan $2\text{ o'clock}$ ($+0.20$) |
| **MS2000R (Rack)** | **16-Band Vocoder / Ensemble:** Gated chords + `[OOH]` / `[AAH]` / `[EEH]` formants | **MIDI In** $\leftarrow$ MS2000 #2 MIDI Thru, or Master Sequencer (Ch $5$) | **L/R Stereo:** Pan $1\text{ o'clock}$ ($+0.10$) via $208\text{ ms}$ Tape/BBD Echo |

### Global Menu Checklist (All Three Units)
1. Press **GLOBAL** on each synthesiser and use **PAGE ▲/▼** to configure:
   * **MS2000 #1:** `MIDI Ch = 1` (Timbre 2 automatically receives on `Ch 2`), `Clock = Internal` (if acting as master clock at $144.0\text{ BPM}$) or `External`, `Local = On` (zero-MIDI performance) or `Off` (external sequencer).
   * **MS2000 #2:** `MIDI Ch = 3` (Timbre 2 automatically receives on `Ch 4`), `Clock = External`, `Local = On` (so the Martian Lead remains playable live on its keyboard).
   * **MS2000R:** `MIDI Ch = 5`, `Clock = External`.
2. **Voice Mode Selection:**
   * **MS2000 #1 & MS2000 #2:** Press **VOICE MODE** until **Dual** is lit, splitting the $4$ voices across Timbre 1 and Timbre 2.
   * **MS2000R:** Press **VOICE MODE** until **Vocoder** is lit, dedicating all $4$ voices to the 16-band Vocoder engine.

---

## 2. MS2000 #1 (Keyboard) — Rhythm & Sub-Bass Patches

### Timbre 1: `MS10 Sub Bas` (MIDI Ch 1)
Reproduces the diode-overdriven MS-10 $16'$ Square $+ 32'$ Triangle sub-bass (*Book I, Protocol P-01*).

| Section | Parameter | Value / Setting | Performance & Circuit Notes |
| :--- | :--- | :--- | :--- |
| **Voice** | Voice Assign | `Mono` | `Trigger = Single` for clean mono-breath dips between waltz beats |
| | Portamento | `12` ($\approx 15\text{ ms}$) | Subtle analogue pitch slew |
| **Pitch** | Transpose / Tune | `-12` / `0` | Ensures written `A1` MIDI sounds $27.5\text{ Hz}$ fundamental |
| **OSC 1** | Wave | `Square` | $16'$ octave (`Control 1 = 64` / $50\%$ pulse width) |
| **OSC 2** | Wave / Semitone / Tune | `Triangle` / `-12` / `-7` | $32'$ sub-octave ($f/4$) with thermal detune |
| **Mixer** | OSC 1 / OSC 2 / Noise | `105` / `102` / `0` | Balanced fundamental and sub-harmonic weight ($0.66$ / $0.64$) |
| **Filter** | Type | `12dB LPF` | Matches the Korg35 2-pole filter slope |
| | Cutoff / Resonance | `38` ($\approx 320\text{ Hz}$) / `78` | High resonance ($Q \approx 10.7$) without self-oscillation |
| | Filter EG Int / Key Track | `+44` / `+25` | Sweeps $680 \rightarrow 280\text{ Hz}$ per note |
| **Filter EG** | Attack / Decay / Sustain / Release | `0` / `48` / `0` / `28` | Punchy filter pluck on beats $1, 2, 3$ |
| **Amp** | Level / Pan / Distortion | `127` / `Centre` / `On` | **Distortion `On`** replicates Korg35 input overdrive |
| **Amp EG** | Attack / Decay / Sustain / Release | `2` / `64` / `108` / `24` | Turn Release knob up to `56` ($0.65\text{ s}$) at Bar $96$ for the final `A1` fade |
| **Patch 1** | Source $\rightarrow$ Dest / Int | `LFO1` $\rightarrow$ `Pitch` / `+4` | Slow $0.37\text{ Hz}$ analogue VCO drift (`LFO1 = Triangle`, `Freq = 12`) |

---

### Timbre 2: `MS10 Perc Kit` (MIDI Ch 2)
Uses keyboard tracking across a three-note drum map (`C2` = $32'$ Kick, `D2` = White Snare, `F#2` = White Hat) plus swept pink noise gusts in Tableau VI.

* **Trigger Note Map (MIDI Ch 2):**
  * **C2 (MIDI 36):** `MS10 32' Kik` (Beat $1$ every bar from Bar $17$)
  * **D2 (MIDI 38):** `MS10 Wht Snr` (Beats $2$ & $3$ from Bar $33$, plus Beat $2\frac{1}{2}$ every $8\text{th}$ bar)
  * **F#2 (MIDI 42):** `MS10 Wht Hat` ($6$ quaver ticks per bar; accents on $3\text{rd}$ & $5\text{th}$ ticks)

| Section | Parameter | Value / Setting | Performance & Circuit Notes |
| :--- | :--- | :--- | :--- |
| **Voice** | Voice Assign | `Poly` ($3$ voices) | Allows simultaneous kick + hat or snare + hat hits |
| **OSC 1** | Wave | `Triangle` | Core body for $32'$ Kick ($124 \rightarrow 42\text{ Hz}$) and Snare ($245\text{ Hz}$) |
| **OSC 2** | Wave / Semitone | `Square` / `+7` | Adds metallic ring ($390\text{ Hz}$) to snare transients |
| **Mixer** | OSC 1 / OSC 2 / Noise | `75` / `35` / `95` | Balanced triangle thump + white noise burst |
| **Filter** | Type / Cutoff / Resonance | `12dB LPF` / `68` / `82` | High resonance ($Q \approx 14\text{--}16$) for Korg35 snap |
| | Filter EG Int / Key Track | `+52` / `+100` | **Key Track `+100`** opens filter wide on `F#2` hats ($10.7\text{ kHz}$) whilst keeping `C2` kicks dark ($549\text{ Hz}$) |
| **Filter EG** | Attack / Decay / Sustain / Release | `0` / `22` / `0` / `18` | Rapid $55\text{ ms}$ downward filter sweep |
| **Amp** | Level / Pan / Distortion | `118` / `Centre` / `On` | Saturates kick and snare transients |
| **Amp EG** | Attack / Decay / Sustain / Release | `0` / `32` / `0` / `20` | Tight $40\text{--}140\text{ ms}$ percussive decay |
| **Patch 1 & EG 1** | Source $\rightarrow$ Dest / Int | `EG1` $\rightarrow$ `Pitch` / `+48` | Creates the $124 \rightarrow 42\text{ Hz}$ triangle pitch drop (`EG1: A=0, D=16, S=0, R=10`) |

> **Zero-MIDI Workaround (No External Sequencer):** Set `Mod Seq 1` on Timbre 2 to `Dest = Amp Level`, `Step Length = 6`, `Resolution = 1/8`. Because $6$ quavers at $1/8$ resolution equal one exact bar of $3/4$, it loops a rock-steady waltz rhythm without MIDI sync (`Step 1 = 127`, `Step 2 = 55`, `Step 3 = 110`, `Step 4 = 55`, `Step 5 = 115`, `Step 6 = 55`).

---

## 3. MS2000 #2 (Keyboard) — Martian Lead & SQ-10 Pulse

### Timbre 1: `MS10 Martian` (MIDI Ch 3 — Played Live on Keyboard)
Reproduces the cross-modulated MS-10 $8'$ Square lead (*Book I, Protocols P-02 & P-08*).

| Section | Parameter | Value / Setting | Performance & Circuit Notes |
| :--- | :--- | :--- | :--- |
| **Voice** | Voice Assign | `Mono` | `Trigger = Single` for smooth legato glides |
| | Portamento | `32` ($55\text{ ms}$) | Rubbery portamento between waltz intervals |
| **OSC 1** | Wave / Control 1 | `Square` / `64` | Primary $8'$ square carrier |
| **OSC 2** | Wave / OSC Mod | `Saw` / `Cross` | **Cross-Mod (`X-MOD`)** generates alien Martian sidebands |
| | Semitone / Tune | `+7` / `-2` | $1.498f$ fifth ratio for metallic edge |
| **Mixer** | OSC 1 / OSC 2 / Noise | `110` / `52` / `0` | Square dominant ($0.74$) + cross-mod saw ($0.32$) |
| **Filter** | Type | `12dB LPF` | Self-oscillating Korg35 whistle response |
| | Cutoff / Resonance | `64` ($\approx 1750\text{ Hz}$) / `94` | **Resonance `94`** ($Q \approx 12.9$) sits right on self-oscillation edge |
| | Filter EG Int / Key Track | `+48` / `+40` | Sweeps $5200 \rightarrow 1750\text{ Hz}$ ($140\text{ ms}$) per note |
| **Filter EG** | Attack / Decay / Sustain / Release | `0` / `34` / `18` / `36` | Fast vocal attack into resonant whistle |
| **Amp** | Level / Pan / Distortion | `115` / `L46` ($-0.14$) / `On` | Panned slightly left; Distortion `On` |
| **Amp EG** | Attack / Decay / Sustain / Release | `4` ($10\text{ ms}$) / `52` / `88` / `36` | $0.26\text{ s}$ release tail |
| **LFO 1 & 2** | Wave / Frequency | `LFO1 = Tri, 14` ($0.42\text{ Hz}$)<br>`LFO2 = Sine, 56` ($5.4\text{ Hz}$) | Slow cosmic filter wobble + theremin-like hand vibrato |
| **Patch 1 & 2** | Source $\rightarrow$ Dest / Int | `LFO2` $\rightarrow$ `Pitch` (`+14`)<br>`LFO1` $\rightarrow$ `Cutoff` (`+18`) | $\pm 28\text{ cents}$ pitch warble and $\pm 480\text{ Hz}$ filter drift |

---

### Timbre 2: `SQ10 4' Pls` (MIDI Ch 4 — Driven by Sequencer or Arpeggiator)
Reproduces the asymmetric 5-step / 7-step SQ-10 $4'$ pulse ostinato (*Book II, Protocol P-07*).

| Section | Parameter | Value / Setting | Performance & Circuit Notes |
| :--- | :--- | :--- | :--- |
| **Voice** | Voice Assign | `Poly` ($3$ voices) | Allows $0.24\text{ s}$ release tails to overlap without clicking |
| | Portamento | `6` ($8\text{ ms}$) | Tight analogue CV slew |
| **Pitch** | Transpose | `+12` | $4'$ octave register |
| **OSC 1** | Wave | `Square` | Crisp $4'$ pulse carrier |
| **OSC 2** | Wave / OSC Mod | `Triangle` / `Cross` | Sub-octave (`-12`, `Tune +14`) FM chirp ($\text{depth } 24\text{ Hz}$) |
| **Mixer** | OSC 1 / OSC 2 / Noise | `102` / `54` / `0` | $0.68$ square + $0.36$ triangle |
| **Filter** | Type | `12dB LPF` | Resonant Korg35 chime filter |
| | Cutoff / Resonance | `68` ($1950\text{ Hz}$) / `94` | Open Cutoff to `76` ($2550\text{ Hz}$) from Tableau II onward |
| | Filter EG Int / Key Track | `+42` / `+50` | Sweeps $3900 \rightarrow 1950/2550\text{ Hz}$ |
| **Filter EG** | Attack / Decay / Sustain / Release | `0` / `28` / `0` / `32` | Short percussive filter transient |
| **Amp** | Level / Pan / Distortion | `92` / `R48` ($+0.20$) / `On` | Panned slightly right to balance the Martian Lead |
| **Amp EG** | Attack / Decay / Sustain / Release | `4` ($10\text{ ms}$) / `24` / `10` / `34` | $0.24\text{ s}$ release ring |
| **Delay** | Type / Time / Depth | `Cross` / `208 ms` ($1/8$ note) / `36` | Built-in $0.5$-beat stereo tape echo |

> **Zero-MIDI Keyboard Split:** If performing without an external MIDI sequencer, set **Key Zone** on Timbre 2 to `C2–B2` (with **Arp On** + **Latch On**, `Type = Up`, `Resolution = 1/8`) and Timbre 1 to `C3–C6`. Program `Mod Seq 1` (`Dest = Pitch`, `Step Length = 5` for Tableaux I–IV & VI, `Step Length = 7` for Tableau V Sardana) to cycle the polymetric steps hands-free whilst your right hand plays the Lead in the upper octaves.

---

## 4. MS2000R (Rack) — 16-Band Vocoder & Ensemble Setup

Because the MS2000R has no integrated keyboard, trigger it via **MIDI Ch 5** and use **Formant Hold** to freeze the vowel snapshots prior to the performance—eliminating the need for a live vocal microphone on stage.

### Step 1: Pre-Gig Formant Snapshot Capture
1. Connect a dynamic microphone (or audio source playing steady `OOH`, `AAH`, and `EEH` vowels) to **AUDIO IN 1 (MIC)** on the MS2000R.
2. Initialise a **Vocoder** programme, hold an `Am` triad via MIDI, sing/play **"OOH"**, and press **FORMANT HOLD** (lights red to freeze the 16-band spectrum). Write this to **Program A01 (`VC10 OOH`)**.
3. Repeat with **"AAH"** saved to **Program A02 (`VC10 AAH`)** and **"EEH"** saved to **Program A03 (`VC10 EEH`)**.
4. Copy **A01** to **Program A04 (`VC10 Finale Pad`)** and increase **Amp Attack** to `42` ($0.25\text{ s}$) and **Amp Release** to `50` ($0.45\text{ s}$) for Tableau VI.
5. Disconnect the microphone before going on stage; sending MIDI chords on Channel 5 will now articulate the frozen vocal formants cleanly.

### Step 2: MS2000R Vocoder & Carrier Parameters (`A01–A04`)
* **Carrier OSC 1:** `Wave = Saw` | `Level = 127`
* **Carrier OSC 2:** `Wave = Square` | `Semitone = -12` | `Tune = +10` | `Level = 66`
* **Vocoder HPF Gate:** `Off` (`Level = 0`)
* **Direct Level:** `38` (blends raw sawtooth ensemble body with the 16 formant bands, matching the VC-10's $50/50$ Balance control)
* **Formant Shift:** `0` | **FC Offset:** `0` | **Resonance:** `72` ($Q \approx 11.5$)
* **Amp EG (`A01–A03` Stabs):** `Attack = 14` ($45\text{ ms}$) | `Decay = 40` | `Sustain = 95` | `Release = 32` ($0.22\text{ s}$)
* **Mod FX & Delay:** `Mod Type = Ensemble` (`Speed = 38`, `Depth = 65`) | `Delay Type = Cross` (`Time = 208 ms`, `Depth = 36`)

---

## 5. Granular Note & Sequencer Programming Reference

### Harmony Cycle ($2$ Bars per Chord)
* **Tableaux I–IV & VI (Bars $1\text{--}64, 81\text{--}95$):** `Am` $\rightarrow$ `Dm6` $\rightarrow$ `E7` $\rightarrow$ `Am`
* **Tableau V — Sardana (Bars $65\text{--}80$):** `Fmaj7` $\rightarrow$ `C` $\rightarrow$ `Dm7` $\rightarrow$ `G7`
* **Bar $96$ (Final Cadence):** `Am9` held with fermata (`C4–E4–B4` on MS2000R + `A1` on MS2000 #1), followed by **Bars $97\text{--}98$ silent (`tacet`)**.

### Sequencer Note Tables (Per $3/4$ Bar)
1. **`SQ-10 4' Pulse` (MS2000 #2 · Timbre 2 · MIDI Ch 4):**
   * **5-Step Pitch Pools (Tableaux I–IV & VI):**
     * `Am`: `[E6, C6, A5, A5, G5]`
     * `Dm6`: `[B5, A5, F5, A5, G5]`
     * `E7`: `[D6, B5, G#5, A5, G5]`
     * *Note:* Transpose $+1\text{ octave}$ ($+12$) during **Bars $57\text{--}64$** (Tableau IV climax).
   * **7-Step Pitch Pools (Tableau V — Sardana):**
     * `Fmaj7`: `[E6, C6, A5, A5, G5, F5, E5]`
     * `C`: `[E6, C6, G5, A5, G5, F5, E5]`
     * `Dm7`: `[C6, A5, F5, A5, G5, F5, E5]`
     * `G7`: `[F6, B5, G5, A5, G5, F5, E5]`
   * **Rhythm:** Crotchets on Beats $1, 2, 3$ in Tableaux I & VI; quavers ($1, 1\&, 2, 2\&, 3, 3\&$) in Tableaux II–V. Silent in Bars $96\text{--}98$.
2. **`MS-10 Sub-Bass` (MS2000 #1 · Timbre 1 · MIDI Ch 1 — Bars $17\text{--}96$):**
   * Plays `Root` (Beat $1$, $0.72\text{ beat}$) $\rightarrow$ $+12$ octave (Beat $2$, $0.48\text{ beat}$) $\rightarrow$ $+7$ fifth (Beat $3$, $0.52\text{ beat}$):
     * `Am`: `A1–A2–E2` | `Dm6`: `D1–D2–A1` | `E7`: `E1–E2–B1`
     * `Fmaj7`: `F1–F2–C2` | `C`: `C2–C3–G2` | `Dm7`: `D1–D2–A1` | `G7`: `G1–G2–D2`
   * **Bar $96$:** Single `A1` held ($2.85\text{ beats}$).
3. **`VC-10 Ensemble / Pad` (MS2000R · MIDI Ch 5 — Bars $33\text{--}96$):**
   * **Tableaux III–V (Bars $33\text{--}80$):** Stabs on Beats $1, 2, 3$ ($0.72 / 0.56 / 0.56\text{ beats}$), voiced $+1\text{ octave}$ above written:
     * `Am`: `[A4, C5, E5]` | `Dm6`: `[F4, A4, B4]` | `E7`: `[G#4, B4, D5]`
     * `Fmaj7`: `[A4, C5, E5]` | `C`: `[G4, C5, E5]` | `Dm7`: `[F4, A4, C5]` | `G7`: `[G4, B4, F5]`
   * **Tableau VI (Bars $81\text{--}95$):** Tied semibreve pads ($2\text{ bars}$ per chord) using the same voicings.
   * **Bar $96$:** `[C4, E4, B4]` (`Am9` as written, held with fermata).

---

## 6. Live Performance Cue Sheet by Tableau

| Bars | Tableau | MS2000 #1 (Sub-Bass + Perc) | MS2000 #2 (Live Lead + Pulse) | MS2000R (Vocoder / Ensemble) |
| :--- | :--- | :--- | :--- | :--- |
| **1–16** | **I. Boîte à Musique** | **Tacet** (silent) | **T2 Pulse only** (crotchets on Beats $1, 2, 3$; 5-step cycle). Slowly open T2 Cutoff (`68` $\rightarrow$ `76`). | **Tacet** (silent) |
| **17–32** | **II. Petit Piano** | **T1 Sub-Bass:** Waltz bass (`A1–A2–E2`, etc.).<br>**T2 Perc:** Kick (`C2`) on Beat $1$; Hat (`F#2`) on Beats $1, 2, 3$. | **T2 Pulse:** Quavers ($6$ per bar).<br>**T1 Lead (Live — 8-bar theme, twice):**<br>`Am:` `A4`(2) `C5`(1) \| `B4`(1.5) `A4`(1.5)<br>`Dm6:` `G#4`(2) `A4`(1) \| `E4`(3)<br>`E7:` `A4` `B4` `C5` \| `D5`(2) `C5`(1)<br>`Am:` `B4`(1.5) `G#4`(1.5) \| `A4`(3) | **Tacet** (silent) |
| **33–48** | **III. Harmonium** | **T1:** Continue waltz bass.<br>**T2:** Add Snare (`D2`) on Beats $2$ & $3$ + quaver hats ($6$ ticks/bar); extra snare pickup on Beat $2\frac{1}{2}$ at Bars $40$ & $48$. | Repeat 8-bar Lead theme twice whilst T2 pulse continues underneath. | **Enter on Beat 1–2–3 stabs:**<br>**Program Changes:** `A01 (OOH)` Bar $33$ $\rightarrow$ `A02 (AAH)` Bar $37$ $\rightarrow$ `A03 (EEH)` Bar $41$ $\rightarrow$ `A01 (OOH)` Bar $45$. |
| **49–64** | **IV. Syldavie** | Same as Tableau III (snare pickup at Bars $56$ & $64$). | Bars $49\text{--}56$ as written; **Bar $57$: shift right hand $+1\text{ octave}$ (`A5–E6`)** and transpose T2 pulse $+12$. | Same stabs & `A01` $\rightarrow$ `A02` $\rightarrow$ `A03` $\rightarrow$ `A01` cycle (Bars $49, 53, 57, 61$). |
| **65–80** | **V. Sardana** | Bass roots shift to `F1` $\rightarrow$ `C2` $\rightarrow$ `D1` $\rightarrow$ `G1`. | Switch T2 pulse to **7-step cycle**.<br>**T1 Lead (Live F Major theme, twice):**<br>`Fmaj7:` `A4`(2) `C5`(1) \| `D5`(1.5) `E5`(1.5)<br>`C:` `F5`(2) `E5`(1) \| `C5`(3)<br>`Dm7:` `D5` `C5` `A4` \| `G4`(2) `A4`(1)<br>`G7:` `C5`(1.5) `D5`(1.5) \| `C5`(3) | Stabs on `Fmaj7`, `C`, `Dm7`, `G7`.<br>**Programs:** `A01` Bar $65$ $\rightarrow$ `A02` Bar $69$ $\rightarrow$ `A03` Bar $73$ $\rightarrow$ `A01` Bar $77$. |
| **81–98** | **VI. Ressort Finale** | Return to `Am` $\rightarrow$ `Dm6` $\rightarrow$ `E7` $\rightarrow$ `Am`. At **Bar $96$**, play single `A1` + Kick `C2` and fade out. | Return to 5-step pulse (crotchets) and A minor Lead (`A4`). Gradually fade mixer volume ($100\% \rightarrow 35\%$). **Silent Bars $96\text{--}98$.** | Switch to **Program `A04 (Finale Pad)`**: play 2-bar tied chords, resolving to **`Am9` `[C4, E4, B4]` at Bar $96$**, release at **Bar $97$**, silence through **Bar $98$**. |