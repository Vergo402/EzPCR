# PCR Narrative Standard, Draft v0.45
Cortlandt-Peekskill Regional Paramedic Services, emsCharts, NYS ALS Collaborative Protocols
Author: A. Vergo. Status: working draft, aligned to NYS Collaborative Protocols v26.3 (eff. 12/1/26) and the National Field Triage Red/Yellow criteria. Shell, five dispositions, all 18 blocks, all 6 dedicated templates. Complete first full draft.

Conventions
- `___` = fill in. `[ ]` = pick one or delete. `{ }` = note to self, delete before saving.
- A bracket followed by `{any that apply}` means the options combine (any subset), joined in prose as an Oxford list ("a and b" / "a, b, and c").
- `child:` inside a bracket is the dose choice for a pt who has not reached their 15th birthday. It is offered only when the charted age is under 15; otherwise the adult dose stands alone, and child notes and child-only lines are off the sheet too. The suspected child abuse line is offered for any pt under 18. The word does not print; the dose does. Its note gives the state limit. "Med control" in that note means the dose is not a standing order for a child: get the order and cite it in the Medical control line.
- One standard, two chart levels. §§1–25 are the paramedic wording. §25a says what an EMT chart leaves off and which sentences read differently; every sentence it does not name is shared by both levels. A change to a sentence in §§1–25 is checked against its §25a entry in the same edit.
- Routine data lives in the emsCharts activity log. The narrative restates only values that justify a decision.
- Every blank and choice has a written cue on the builder worksheet that says what to enter. Cues never print. Standard EMS abbreviations are used in cues.
- Directions to the medic ("see ___ block", "switch to ___ template") stay out of the narrative text. A pointer to another part of the same chart ("see above", "see RMA") may stay.
- Protocol names stay out. Cite only medical control contact and any deviation.
- Every block ends with its escalation line. If it fires, stop the block and switch to the dedicated template.
- Withheld treatments are written next to the drug they belong to, with the reason.
- GCS appears only in the Neuro/AMS and Trauma blocks.
- The finished narrative starts from a shell of four paragraphs with the stacked material printed between the third and the fourth: (1) initial — dispatch, primary, mental status/CC/history; (2) vitals; (3) assessment — impression, secondary/exam; then **each block or template as its own paragraph, in the order they were stacked**; then (4) disposition — ongoing/transport and disposition. That is the default order, not a fixed one. Sentences, blocks and whole shell sections (Dispatch, Primary, Mental status, Assessment, Secondary, Ongoing, Disposition) may be rearranged to match the order things actually happened, and the narrative prints in the arranged order. A shell section keeps sharing a paragraph with its neighbor while the two stay together; moved apart, it becomes its own paragraph. Secondary prints with the impression, ahead of the blocks, for as long as it is the next shell section after Assessment. Each block or template is always its own paragraph.
- A sentence that two stacked blocks both carry (analgesia withheld, ASA, NTG, GCS after an escalation) is written once, and no charted answer is left out. The copy that states every answer the others hold is the one that prints. When two copies say the same, the earliest place in the chart prints: the shell for a sentence hoisted there (IV access), otherwise the first stacked block. The other copies leave the worksheet, listed at the foot of their box until the medic shows one. When each copy holds an answer the other lacks, or they answer the same question differently, both print, and Copy asks about it once, because two copies can read as two treatments. A copy that prints nothing (untouched, set to omit, or deleted) does not count as stating it: the next copy in the chart stays in its box and prints. The twin groups are listed in the builder's DOC meta.
- Nothing is written until the medic accepts it, and the copied narrative holds only what was accepted. A proposal the medic has not accepted is copied as `___`, never as its text — including when Copy is forced past open items and when the text is edited by hand (Polish). Picking a disposition puts its sentence in play: every blank or proposal in it is an open item until filled or accepted. Copy is clear only when nothing is left to fill or confirm.
- A sentence with no blank in it ("Obvious death criteria reviewed: not met.") is a proposal like any other. Adding its block or template offers it; it prints once the medic accepts it.
- Return accepts what is there to accept: an answer already given, or a proposal shown as one. Where nothing is proposed, Return picks nothing and moves on. It goes to the next question with no accepted answer, whether or not that question holds up Copy; the optional "+" buttons are left to Tab. ⌘Return goes to the next open item instead.
- A deleted field takes its own words with it (its label, unit, and lead-in) and nothing charted beside it. Where the sentence would then say something different or stop making sense, the place stays as `___`, an open item, until the medic fills it or deletes the sentence.
- Scored fields (GCS, NYS-LAMS) are entered as their components; the builder computes the total. Burn % BSA is typed as one number. In the sentence the total keeps the position the standard prints.
- Two answers that cannot both be right are pointed out, never changed. The builder writes the disagreement under the row and Copy asks once. It checks: an age it cannot read, or may have read wrong ("18 mths" reads as 18 years), because the age also sets the child doses; an RMA type that does not fit the age; one treatment given in one block and withheld in another, or a hidden second copy of a sentence with a different pick or number; a pulse with a strength that is also non-palpable, or an absent pulse that is also palpable or has a rhythm; a pt who is unresponsive, or responds only to pain, with any A&Ox; an unresponsive pt with "- LOC" or who gave the history; a pt under 2 years with any A&Ox or who gave the history; no breathing with clear lung sounds; a number outside its scale (pain 0 to 10, GCS 3 to 15, NYS-LAMS 0 to 6, APGAR 0 to 10, SpO2 0 to 100); "STEMI criteria not met on 12-lead" with no 12-lead charted (paramedic level); a cancelled call with no pt contact that still prints care; a refusal with A&Ox under 4; and a dose charted for an adult when the pt's age is now a child's. Return on the dose's row keeps it and clears the note.
- A fixed sentence the medic accepted stays on the chart when the age becomes a child's and the dose in it no longer fits: that dose becomes `___`, an open item.
- Under 2 years, and on a chart started with "Start newborn narrative" until its age says otherwise, nothing is proposed for A&Ox, for the pulse row (present, rhythm, site), or for who gave the history. The medic answers them, or deletes the field.
- A signed or locked chart is not edited and not deleted. A correction is a late entry, made with the emsCharts addendum feature, that says what changed and why. The late entry carries its own date. It is never backdated.

---

## 1. SHELL (every call)

**Dispatch / Response / Arrival**
35M___ dispatched to ___ for ___. 35M___ responded [emergency / non-emergency]. 35M___ arrived on scene (___ on location) and found ___ yo [M / F / other…] pt ___ {position, location, appearance, scene}. {Infant: chart the age with its unit, "8 mo"; "yo" is then left out.}
{Child only, age under 15; weight, tape color, or both:} Weight ___ kg. Broselow tape color: [grey / pink / red / purple / yellow / white / blue / orange / green / other…].

**Primary**
{traumaGeneral / traumaMinor / burns only — traumaMajor uses its own spinal motion restriction line in §6:} Spinal motion restriction: [c-collar applied and secured to stretcher for ___ {AMS or intoxication, neck/spine pain or tenderness, weakness/tingling/numbness since injury, spinal deformity, distracting injury, high-risk MOI: axial load, high-speed MVC/rollover, ped or bike struck, fall >3 ft/5 steps/pt height, or Red criteria blunt} / not indicated: no AMS, no spine pain or tenderness, no neuro sx, no deformity, no distracting injury, MOI not high-risk {use caution >65}].
Pt [+ / - / other…] patent airway, [+/-] breathing w/ initial L/S [clear bilaterally / other…], [bounding {3+ to 4+} / strong {2+} / weak {1+, thready} / absent {0}], [+ {palpable} / - {non-palpable} / Reg {regular} / IRR {irregularly irregular} / IR {irregular} / Radial / Carotid / Femoral / other…] {any that apply, but "-" rules out "+" and a rhythm, and only one rhythm; prints in full words, and "+" prints only when it is the only one picked: "strong, regular radial pulse"} pulse, skin ___.
{Conditional line, only if something was done before the full assessment:} ___ {e.g. "Pt placed on NRB 15 LPM." "Narcan 4 mg IN administered." "Tourniquet applied R thigh ___." Delete if nothing.}

**Mental status / CC / History**
Pt A&Ox___ (P, P, T, E), [A/V/P/U], [+ LOC ~___ min / - LOC / unknown LOC], and complaining of ___ {onset, duration, in pt's words}. [Pt / bystanders / family / healthcare staff / other…] state ___.
{Delete if none:} Pt's primary language ___, [interpretation by ___ {family: relationship, bilingual crew, PD, language line} / no interpreter available, Hx limited to ___].
Pt PMHx ___. Meds [per list / noncompliant ___ {which meds and why} / other…] {any that apply}. Allergies [NKDA / ___]. {Add: last oral intake, and when relevant: [DNR/MOLST present, and verified / DNR/MOLST reported, not seen / No DNR/MOLST / other…]. Attach a copy to the PCR when you can.}
{Delete if pt consents in the ordinary way:} [Pt unable to consent: ___ {unresponsive, AMS, critical}, treated under implied consent / Consent given by pt's ___ {health care agent, court-appointed guardian} [on scene / by phone] / Pt is a minor, pt's ___ {mother, father, legal guardian} consents [on scene / by phone], pt assents / other…].

**Assessment**
Vitals as noted in emsCharts activity log, [stable / concerning for ___] {restate only the numbers that drive the DDx or a treatment}.
{If a 12-lead was acquired:} 12-lead [acquired: ___ {rhythm, rate, axis, intervals, ST/T changes by lead, or "no acute changes"}, [transmitted / not transmitted] / not indicated: ___].
{If access obtained:} [IV ___g ___ / IO ___] {any that apply}(, second access ___). {The PCR needs every attempt, who made it, the site, and the total fluid. Put them here or in the activity log.}
Working impression ___. DDx ___.

**[BLOCK SLOT]**
{Where the call-type blocks and templates are authored — treatments, withheld treatments with reason, reassessment, escalation line. This marks authoring position, not print position: each stacked block or template prints as its own paragraph AFTER the assessment paragraph (impression, then Secondary below) and before the disposition paragraph, in the order they were stacked.}

**Secondary**
Secondary assessment [focused ___ / head-to-toe exam] [unremarkable / unremarkable except ___].

**Ongoing / Medical control**
Pt reassessed en route: ___ {the load-bearing change: pain 7 to 3, SpO2 88 to 96, rhythm unchanged}. Remaining vitals per activity log.
{Delete if none:} Medical control contacted, Dr. ___ at ___, orders received for ___. {Any protocol deviation named here, plainly.}
{Only if you suspect child abuse, pt under 18:} Observations of concern: ___ {injuries, scene, who was there, exact words in quotes}. ED staff ___ {name and title} notified of concerns and intent to report. {Suspected child abuse, pt under 18. You must also call the NYS register right away, 1-800-635-1522, and send form DSS-2221-A within 48 h. Telling the ED is not enough.}

**Disposition (pick one)**

*1) ALS transport*
Pt txp ALS to ___. Hospital notified via [cell / radio / smartphone app / other…]. [No pt changes throughout txp / other…]. Pt transferred to ED staff, report given to RN. 35M___ returned to service without further incident.

*2) Transport BLS*
Pt assessed, no ALS intervention indicated: ___ {the reason in one clause: 12-lead no acute changes, vitals stable, BGL normal, pain controlled}. Pt released to ___ {agency} BLS crew for txp to ___, report given to EMT. 35M___ returned to service without further incident. {The BLS crew has to agree to take over care.}

*3) 35M# cancelled*
{If an assessment or care is already charted, the builder asks whether there was pt contact. With pt contact, the assessment stays in the narrative.}
35M___ cancelled [en route / on scene / other…] by ___ {agency, unit, or dispatch}. 35M___ returned to service without further incident.

*4) RMA by 35M#*
Pt [refuses transport / refuses assessment / other…] against medical advice. {Chart the pt's own reason for refusing in what pt refuses, or in the mental status line.} Pt A&Ox___ (P, P, T, E) {the same answer as the mental status line; under 4, Copy asks you to check capacity}, [no evidence of AMS, intoxication, head injury, suicidal intent, or irrational behavior / other…], demonstrates capacity by restating in own words the nature of the complaint and the consequences of refusing. Transport to hospital offered. Pt advised that refusing may increase the possibility of serious illness, permanent disability, and death, including ___ {the worst plausible outcome for this complaint}. Pt advised to seek medical attention, follow-up instructions given: ___. Pt confirmed understanding and continues to refuse. Pt advised to call 911 with any return or worsening of symptoms. High-risk refusal [N / Y: ___ {age >65, HR >120 or <50, SBP >200 or <90, RR >29 or <10, CP/SOB/syncope/focal deficit, significant MOI, ALS meds given}, medical control contacted, see above]. RMA signed by pt, witnessed by ___ {PD, family, partner}. Pt left in care of [self / responsible adult ___ / other…]. 35M___ returned to service without further incident. {If an interpreter was used: say that the risks and the restatement went through the interpreter.}

*5) RMA by 35M#, pt under 18*
{Use in place of 4 when the pt is a minor. No parent or guardian reached in person or by phone: pt can't refuse, so this is not an RMA. Treat and transport under implied consent; contact medical control. Emancipated minor (married, a parent, or other legal basis): use disposition 4 and chart the basis and who stated it. If unsure, contact medical control.}
Pt is a minor. Pt's ___ {mother, father, legal guardian} [on scene / reached by phone] [refuses transport / refuses assessment / other…] on pt's behalf against medical advice. Parent/guardian shows [no evidence of AMS, intoxication, or irrational behavior / other…] and demonstrates capacity by restating in own words the nature of the complaint and the consequences of refusing. Transport to hospital offered. Parent/guardian advised that refusing may increase the possibility of serious illness, permanent disability, and death, including ___ {the worst plausible outcome for this complaint}. Parent/guardian advised to seek medical attention for pt, follow-up instructions given: ___. Parent/guardian confirmed understanding and continues to refuse. Parent/guardian advised to call 911 with any return or worsening of symptoms. High-risk refusal [N / Y: ___ {abnormal vitals for age, age <2 months, fever if <8 weeks old, BRUE/ALTE, CP/SOB/syncope/focal deficit, significant MOI, ALS meds given}, medical control contacted, see above]. RMA signed by [parent/guardian / ___ {who signed, or why not signed}], witnessed by ___ {PD, family, partner}. Pt left in care of [parent/guardian / ___]. 35M___ returned to service without further incident. {If an interpreter was used: say that the risks and the restatement went through the interpreter.}

---

## 2. CARDIAC BLOCK
Categories: Cardiac Related Problem, Chest Pain, Heart Problems, Hypertension (symptomatic), Hypotension
Three sub-blocks. Chest pain with a normal rhythm uses 2a only. A rhythm problem without chest pain uses 2b only. Both when both. A VAD or total artificial heart uses 2c; add 2a or 2b for a VAD only.
Escalates to: STEMI template (2a). Cardiac Arrest template if pulses lost (2b). Hypotension with a shock picture: name the etiology in DDx and add the matching block (Tox, Sepsis, Trauma, Allergic).

### 2a. Cardiac / ACS
Pt describes ___ {complaint and location}. Onset [sudden / gradual], [at rest / with exertion / woke pt from sleep / other…]. Provoked by [nothing / exertion / deep breath / movement / palpation / other…] {any that apply}, relieved by [nothing / rest / position change / NTG / other…] {any that apply}. Quality: [pressure / tightness / squeezing / sharp / burning / tearing / dull / other…] {any that apply}. Radiation: [none / L arm / R arm / jaw / neck / back / shoulder / other…] {any that apply}. Severity ___/10. Began ___ {time, or how long ago}, [constant / intermittent]. Associated [none / SOB / diaphoresis / N/V / lightheadedness / syncope / palpitations / other…] {any that apply}. Cardiac risk factors [diabetes mellitus / FHx / HTN / hyperlipidemia / prior MI/CABG/stent / smoker / stimulant use / other…] {any that apply}.
{Inferior changes only:} R-sided 12-lead ___.
ASA 324 mg chewed [administered / withheld: ___ {allergy, unable to chew, active GI bleed}]. {Took ASA before arrival but dose uncertain: give and say why.}
NTG 0.4 mg SL [x___, ___ min apart, pain ___ to ___/10 / withheld: ___ {SBP ≤120 and MAP ≤90, R-sided changes, phosphodiesterase-5 inhibitor within 48h}]. {SBP drops <100 after NTG: supine, NS 500 mL bolus, reassessed ___.}
Fentanyl ___ mcg {adult: 1-1.5 mcg/kg, max 200 mcg total} [IV / IM / IN] for pain ___/10 {before NTG} unrelieved by NTG, pain ___ {just before fentanyl} to ___/10 {after} / withheld: ___ {pain improved, pt declined, SBP, AMS}. {No ketorolac in suspected ACS.}
{Symptomatic HTN only:} BP ___ with ___ {headache, vision change, CP, neuro deficit}. Neuro exam ___. No antihypertensive given.
{Hypotension only:} SBP ___, ___ {skin, mental status, cap refill}. ___ mL NS bolus, reassessed SBP ___.
{Unstable or in pulmonary edema, after the bolus:} Norepi started at ___ {2 mcg/min, up to 20, to MAP >65 / SBP >100} mcg/min, titrated to ___ {final rate} mcg/min, MAP ___ to ___ / not indicated: ___.
{If performed:} Serial 12-lead: [unchanged / other…].
**Escalation line:** STEMI criteria [not met on 12-lead / MET on 12-lead.] {"not met on serial 12-leads" only when the Serial 12-lead sentence is charted. Accept "not met" only with a 12-lead charted.}

### 2b. Cardiac / Dysrhythmia
Monitor: ___ {rhythm, rate, regularity, QRS width, P-wave relationship, block degree and type}. {Print and attach the strip that shows the diagnosis.}
Pt [hemodynamically stable / UNSTABLE: ___ {which of: SBP <90, AMS, ischemic CP, acute CHF, syncope}]. Onset ___ {known time, or "unknown, >48h" for rate-control decisions}. Prior Hx of this rhythm [Y, ___ / N]. Anticoagulated [Y ___ / N].
{If performed:} Pads applied [prophylactically / for pacing / for cardioversion].

{Pick the fork that applies. Delete the rest.}

*Bradycardia:*
{Child, given before atropine:} Epi ___ mg {0.01 mg/kg, max 0.3 mg, q3-5 min} (0.1 mg/mL) IV x___, HR ___ to ___. {Vagal tone, AV block or organophosphate: atropine first.}
Atropine [1 mg / child: ___ mg {0.02 mg/kg, min 0.1 mg, max 1 mg, repeat once in 5 min}] IV, x___, HR ___ to ___, [symptoms resolved / no response] / withheld: ___ {asymptomatic, 2nd-degree type II or 3rd-degree block with poor perfusion went straight to pacing, transplant}. {Adult: every 3 min, max 3 mg total.}
TCP initiated, rate ___, capture at ___ mA confirmed by [palpable pulse / SpO2 pleth / other…]. Sedation: midazolam [2.5 mg IV / 5 mg IM / child: ___ mg [IV / IM / IN] {0.1 mg/kg, max 5 mg, med control}] / withheld: ___ {SBP, AMS}. {Child: pacing is by med control.} {Adult: midazolam may repeat every 5 min if SBP >100 or MAP >65. Fentanyl 1-1.5 mcg/kg, max 200 mcg total, is the other standing order.}
Epi infusion started at ___ {adult: start at 5} mcg/min, titrated to ___ {to MAP >65 or SBP >100} mcg/min, MAP ___ to ___ / not indicated: ___. {Adult units. Child: 0.1-1.5 mcg/kg/min, med control.}

*Narrow-complex tachycardia:*
{Stable, REGULAR. Adult still uncontrolled after adenosine: diltiazem 0.35 mg/kg, max 35 mg, IV over 2 min. Chart it on the irregular line.} Vagal maneuver [modified Valsalva / other…], [converted / no change]. Adenosine [6 mg / child: ___ mg {0.1 mg/kg, max 6 mg, med control}] rapid IV with flush, [converted to ___ / no change / transient block revealing ___]. {Second dose, only if given:} Adenosine [12 mg / child: ___ mg {0.2 mg/kg, max 12 mg, med control}], ___. {Third dose, only if 6 mg and 12 mg did not work; med control order:} Adenosine [12 mg / child: ___ mg {dose per med control}] per Dr. ___, [converted to ___ / no change / transient block revealing ___].
{Stable, IRREGULAR:} [Diltiazem ___ mg IV over 2 min {0.25 mg/kg, max 25 mg} for ___ {A-fib/flutter RVR}, HR ___ to ___, BP ___ to ___ / metoprolol 5 mg IV over 2 min (pt on Rx beta-blocker)] {one, never both on standing order} / withheld: ___ {SBP, WPW, CHF}. {Uncontrolled after 15 min or recurrent, same drug as the first:} Diltiazem ___ mg {0.35 mg/kg, max 35 mg} / second metoprolol 5 mg.
{UNSTABLE, regular or irregular. Adult: midazolam may repeat every 5 min if SBP >100 or MAP >65. Fentanyl 1-1.5 mcg/kg, max 200 mcg total, is the other standing order.} Sedation [midazolam 2.5 mg IV / 5 mg IM / child: ___ mg [IV / IM / IN] {0.1 mg/kg, max 5 mg, med control}] / withheld: ___ {SBP, AMS, time-critical}. Synchronized cardioversion [200 J / child: ___ J {0.5-1 J/kg, med control}], [converted to ___ / repeated at ___ J]. Pt [aware / not aware] during shock. 12-lead post-conversion: ___.

*Wide-complex tachycardia:*
QRS ___ ms. Treated as VT [stable / UNSTABLE].
{Stable:} [Amiodarone 150 mg in 100 mL NS over 10 min / lidocaine ___ mg IV {1.5 mg/kg} / child: amiodarone ___ mg {5 mg/kg, max 150 mg, med control} in 100 mL NS over 20 min / other…] {one}, [converted / no change / other…] / withheld: ___ {unstable, went to cardioversion; polymorphic}.
{UNSTABLE. Adult: midazolam may repeat every 5 min if SBP >100 or MAP >65. Fentanyl 1-1.5 mcg/kg, max 200 mcg total, is the other standing order.} Sedation [midazolam 2.5 mg IV / 5 mg IM / child: ___ mg [IV / IM / IN] {0.1 mg/kg, max 5 mg, med control} / other…] / withheld: ___. Synchronized cardioversion [100 J / child: ___ J {0.5-1 J/kg, med control}] {200 J if irregularly irregular; max 3 attempts}, [converted to ___ / repeated at ___ J(, ___ J), resulting rhythm ___ / other…]. Antiarrhythmic post-conversion per med control: ___.
{Torsades / med control:} Mag 2 g IV over [10 min stable / 2 min unstable] per Dr. ___.

Post-intervention rhythm ___, 12-lead: ___. Pt [symptoms resolved / symptoms unchanged / other…].
**Escalation line:** [Pt [remained [hemodynamically stable / stable after intervention] throughout / became unstable, ___ {intervention} / other…]. Pulses maintained throughout. / Pt lost pulses( after becoming unstable, ___ {intervention}).]

### 2c. VAD / artificial heart
Pt has a [VAD / total artificial heart], ___ {on the controller tag}, managed by ___ {hospital that manages the device}. {Artificial heart: no compressions, AED, monitor, 12-lead, pacing, or pressors. VAD: CPR only if unresponsive, pulseless, and no pump hum.}
Perfusion: mental status ___, cap refill ___, skin ___. Pulse [palpable / not palpable], BP ___ {or "not obtainable"}. {VAD: no pulse and no BP can be normal. Artificial heart: expect a pulse of 120-135 and SBP 90-150.}
Device check: [pump hum heard / no pump hum / artificial heart driver running / artificial heart driver stopped], [no controller alarm / controller alarm: ___], driveline [intact / kinked, straightened / severed / other…], batteries ___ {charge, or changed}. {Never unplug both batteries at once.}
Device coordinator [contacted, ___ {name}, advised ___ / not reached: ___ {why, and who was called instead}]. {The number is on the controller tag. Call early, whatever the complaint. Med control if not reached.}
{If given:} NS ___ {VAD: 500 mL, 1 L max; artificial heart: 250 mL at a time, 1 L max} mL for ___ {poor perfusion; artificial heart: SBP <90}, perfusion [improved / unchanged / worse]. {More than 1 L is by med control. A VAD pt who stays low may get norepi by med control.}
{If given:} NTG 0.4 mg SL x___ {every 5 min while SBP >150} for SBP ___, SBP after ___. {Artificial heart only, SBP >150.}
{If it applies:} Compressions [started: unresponsive, pulseless, no pump hum / not started: total artificial heart]. {VAD with no flow: add the Cardiac Arrest template too.}
Power unit, spare batteries, and [backup controller / backup driver and hand pump] taken with pt. [Trained support person ___ {name, relationship} rode with pt / No trained support person available]. {Go to a hospital that manages the device unless med control says otherwise. Notify it early.}

---

## 3. RESPIRATORY BLOCK
Categories: Breathing Problems, Choking, COVID-19 Related/Potential
Escalates to: Respiratory Arrest template. Allergic block if anaphylaxis is the cause. Cardiac block if CHF from a rhythm or ACS.

Pt [speaking full sentences / ___-word sentences / unable to speak], [tripod / supine / ___], [accessory muscle use / no accessory muscle use], [retractions / nasal flaring / pursed lips / no retractions, nasal flaring, or pursed lips] {any that apply}. RR ___, SpO2 ___% on [RA / ___]. L/S ___ {by field: clear, wheezes, rales, rhonchi, diminished, absent}, ETCO2 ___ with [normal / shark-fin / ___] waveform.
Onset ___ {sudden / gradual over ___}, [exertional / at rest], associated [fever / productive cough ___ / CP / orthopnea / paroxysmal nocturnal dyspnea / leg swelling / recent illness / sick contacts / travel / none]. Hx [asthma / COPD / CHF / PE / smoker ___ packs per day / home O2 ___ LPM / prior intubation for this]. Rescue inhaler used ___ times prior to arrival.

O2 via [NC / NRB / BVM] ___ LPM, SpO2 ___ to ___. {Goal: SpO2 at or just above 92%.}
{Pick the fork that applies. Delete the rest.}

*Reactive airway (asthma / COPD):*
Albuterol 2.5 mg / ipratropium 0.5 mg neb(, repeated, x___ total {max 3 albuterol on standing order}), L/S ___ to ___, RR ___ to ___ / withheld: ___.
Dexamethasone [10 mg {adult, or child ≥2 yo} / child <2 yo: ___ mg {0.6 mg/kg, med control}] [IV / IM / PO] / withheld: ___.
Mag [2 g in 100 mL NS / child: ___ mg {50 mg/kg, max 2 g, med control}] IV over 10 min for asthma not responding to above / withheld: ___. {COPD: med control only, cite.}
Epi [0.3 mg / child: ___ mg {0.01 mg/kg, max 0.3 mg}] (1 mg/mL) IM x___ for severe distress / withheld: ___. {Adult: may repeat in 5 min if severe distress persists.}
CPAP ___ cmH2O {5-10}, tolerated [well / ___], SpO2 ___ to ___ / withheld: ___ {AMS, vomiting, SBP, unable to protect airway}.

*CHF / pulmonary edema:*
CPAP ___ cmH2O {5-10}, tolerated [well / ___], SpO2 ___ to ___, RR ___ to ___ / withheld: ___ {SBP, AMS, vomiting, facial trauma}.
NTG 0.4 mg SL, [1 tab / 2 tabs / 3 tabs] per SBP ___ {SBP 120-160: 1 tab q5; 160-200: 2 tabs q5; >200: 3 tabs q5}, x___ rounds, BP ___ to ___ / withheld: ___ {SBP <120, phosphodiesterase-5 inhibitor}.

*FBAO (Choking):*
[Partial / complete] obstruction, pt [coughing effectively / unable to cough or speak / unresponsive] on arrival. [Back blows and abdominal thrusts {5 and 5, repeated} / Back blows and chest thrusts {late pregnancy, or can't reach around the abdomen} / Abdominal thrusts {only if that is all that was done} / infant <1 yo: Chest thrusts and back blows {5 and 5, alternating; no abdominal thrusts}] x___ by [bystander / crew]. {Only if done:} Laryngoscopy, ___ {object seen or not}, [removed with Magill forceps / not visualized]. Airway [patent after removal / ___]. Post-event L/S ___, SpO2 ___.

*Croup / stridor (child):*
Stridor [at rest / only when agitated], barking cough [Y / N], drooling [Y / N], temp ___. {High fever, muffled voice, tripod or drooling: think epiglottitis. Keep the child calm, limit BP and exam.}
[Epi 3 mg (1 mg/mL) / Racemic epi 2.25% 0.5 mL in 3 mL NS] neb for severe distress, stridor [improved / unchanged] / withheld: ___.
Dexamethasone [10 mg {child ≥2 yo} / child <2 yo: ___ mg {0.6 mg/kg, max 10 mg, med control}] [PO / IM] / withheld: ___.

*Pneumonia / infectious / COVID:*
Temp ___. {Sepsis screen positive: add the Metabolic/Sepsis block.} Isolation precautions ___. Supportive O2 as above.

*Suspected pneumothorax:*
L/S [absent / diminished] ___ side, [tracheal deviation / JVD / subcutaneous emphysema / no tension signs]. {Tension with hemodynamic compromise. Adult needle: 3.25 in or longer, 14 g or larger. May repeat once.} Needle decompression ___ side, ___ ICS ___ line, [rush of air / improvement in ___] / not indicated: ___.

Pt reassessed: [work of breathing improved / unchanged / worsening], RR ___, SpO2 ___, ETCO2 ___, L/S ___.
**Escalation line:** Pt [maintained adequate spontaneous respirations throughout / respirations became inadequate, BVM initiated.]

---

## 4. NEURO / AMS BLOCK
Categories: Altered Mental Status, Dizziness, Headache, Seizure, Syncope (near), Syncope/Fainting, Unconscious/Unresponsive
Escalates to: Stroke/CVA template. Tox block if overdose is the cause. Metabolic block if hypoglycemia or sepsis is the cause and corrected. OB block for seizure in pregnancy or ≤6 wks postpartum.

GCS ___ (E___ V___ M___), pupils ___ {size, equality, reactivity}. Baseline mental status per [family / facility / ___]: ___. Last known well ___ {time and source}.
BGL ___. Temp ___. {SpO2 and ETCO2 per activity log unless abnormal: ___.}
NYS-LAMS: facial droop [absent 0 / present 1], arm drift [absent 0 / drifts 1 / falls rapidly 2], speech [normal 0 / abnormal 1], grip [normal 0 / weak 1 / none 2], total ___/6. [Negative, no deficits / POSITIVE: [[L / R] facial droop / [L / R] arm drift / [L / R] grip weakness / [slurred speech / wrong words / unable to speak / other…]] {any that apply}].
Onset ___ {sudden / gradual}, [witnessed by ___ / unwitnessed, found at ___ {time}]. Associated ___ {headache, worst-ever, neck stiffness, fever, trauma, incontinence, tongue biting, recent illness, new meds, missed meds, ETOH/drug use}. Hx ___ {seizure disorder, prior CVA, dementia, diabetes mellitus, psych, ETOH}. Anticoagulated [Y ___ / N].

{Pick the fork that applies. Delete the rest.}

*Seizure:*
Seizure [witnessed by ___ / reported], type ___ {generalized tonic-clonic, focal, absence}, [single / x___ / continuous on arrival], [<5 min / >5 min, ~___ min / status epilepticus]. Postictal on arrival [Y, GCS ___ / N]. Seizure Hx [Y, typical for pt / Y, atypical: ___ / N, first-time]. Meds [compliant / missed ___]. Injuries from seizure ___.
Midazolam [10 mg IM / 10 mg IN / 5 mg IV / child: ___ mg [IM / IN / IV] {0.2 mg/kg IM or IN, max 10 mg; 0.1 mg/kg IV, max 5 mg}] for [active seizure / recurrent without return to baseline], seizure [stopped / continued, repeat dose ___] / withheld: ___ {self-terminated, postictal only}. {Adult: may repeat once in 5 min. Pregnant or ≤6 wks postpartum: OB block, mag per pre-eclampsia/eclampsia protocol.}
Recovery: GCS ___ to ___.

*Syncope / near-syncope:*
Event [witnessed / unwitnessed], [prodrome ___ / no prodrome], [return to baseline / persistent ___]. Position at onset ___ {standing, seated, exertional, straining}. Orthostatics [___ supine to ___ standing / not obtained: ___]. Injuries from fall ___. {Exertional, cardiac Hx, abnormal 12-lead, or age >65: name it as the reason for ALS.}

*AMS / unresponsive:*
Hypoglycemia [ruled out, BGL ___ / treated]. Opioid toxidrome [absent / present: ___]. Naloxone ___ mg [IN / IM / IV] for RR ___ {only for respiratory insufficiency}, response ___ / withheld: ___ {respirations adequate}. Airway [self-maintained / NPA / OPA / positioned]. Trauma [none evident / ___]. Sepsis screen [negative / positive]. Post-ictal [Y / N]. {If none of the above explains it, say so: "no reversible cause identified in the field."}

*Headache / dizziness:*
Headache: onset ___, [thunderclap / gradual], severity ___/10, [worst of life Y/N], with [visual change / neck stiffness / fever / neuro deficit / none]. BP ___.
Dizziness: [vertigo (spinning) / lightheadedness / disequilibrium], [positional / constant], with [nystagmus / ataxia / dysmetria / diplopia / dysarthria / none] {any of these with a normal stroke screen still gets "posterior circulation not excluded" in DDx}.

Pt reassessed: GCS ___, NYS-LAMS [unchanged ___ / ___].
**Escalation line:** Stroke screen [negative on initial and reassessment, no focal deficit, LKW ___ / POSITIVE, NYS-LAMS ___/6, LKW ___ per ___, stroke alert called to ___. NYS-LAMS 0-3: NYS-designated stroke center ___. NYS-LAMS 4-6: exclusion criteria reviewed ___ {none met, or which one}, routed to thrombectomy-capable center ___. SBP maintained >120 / SBP ___ >220, med control contacted.] {Westchester: passing a stroke center for a thrombectomy center needs NYS-LAMS 4 or higher, no exclusions, and online med control approval (Advisory 24-01). Keep SBP >120 or MAP >90. SBP >220 or DBP >120: call med control.}

---

## 5. TRAUMA GENERAL BLOCK
Categories: Assault, Fall Victim, Industrial Accident, Pain (Traumatic), Traffic Accident
Escalates to: Trauma Major block on any RED criterion, or a discretionary trauma alert. YELLOW criteria alone: pt goes to a trauma center, documented here, block stays General. Cardiac Arrest template (trauma addendum) if pulses lost.

MOI: ___ {fall from ___ ft onto ___, MVC ___ mph, restrained/unrestrained, airbag, intrusion ___, ejection, rollover, windshield/steering wheel deformity, assault with ___ to ___, machinery ___}. [Helmet / seatbelt / PPE] {any that apply} [Y / N / unknown]. Ambulatory on scene [Y / N]. {Elderly, anticoagulated, or intoxicated: say so here, it changes the triage math.} Time of injury ___.
GCS ___ (E___ V___ M___). Pupils ___. Pt [denies / reports] head, neck, or back pain. Distracting injury [Y ___ / N]. Intoxication [Y / N].
[no DCAP-BTLS observed head-to-toe / DCAP-BTLS +]. Injuries found on exam: ___ {by region, head to toe, with side. "Contusion L lateral chest wall, no crepitus, no paradoxical movement." Or "No injuries found."}. Distal PMS [intact x4 / ___].
Hemorrhage control: [none required / direct pressure ___ / pressure dressing / hemostatic gauze packed ___, pressure held ___ min / tourniquet ___ 2-3 in proximal, time written on TQ(, second TQ ___ {site})]. TQ conversion [not attempted / attempted: pressure dressing applied, windlass released, ___ {no rebleed, TQ left in place loose / rebleed, re-tightened}]. Estimated blood loss ___. {Hold packing at least 3 min. No TQ conversion on an amputated limb.}
Splinting: ___ {what, how, PMS before and after} / not indicated.
{Only if there is one:} Amputation: ___ {part, level, side, complete or partial}. Stump elevated and wrapped in a moist sterile dressing under a dry bandage. Amputated part [wrapped in a moist sterile dressing, sealed in a bag, placed on ice, and transported with pt / not found, txp not delayed to search / other…]. {Do not freeze the part. Do not delay txp to look for it. Past the wrist or ankle usually does not need a trauma center. No TQ conversion on an amputated limb.}
Analgesia {one narcotic on standing order. Ibuprofen and ketorolac: not if >60, pregnant, on dialysis, on a blood thinner, actively bleeding, in shock or overdose, allergic to an NSAID or aspirin, or with CP or suspected ACS. Acetaminophen: not if >650 mg in the last 4 h, liver disease or active hepatitis C, shock, or overdose.}: fentanyl ___ mcg {adult: 1-1.5 mcg/kg, max 200 mcg total; child: 1-1.5 mcg/kg, max 100 mcg total} [IV / IM / IN] / morphine ___ mg {adult: 0.05 mg/kg IV or 0.1 mg/kg IM, max 10 mg total; child: 0.05 mg/kg IV or 0.1 mg/kg IM, max 10 mg total} / ketamine [25 mg IV over 5 min / 50 mg IM] {no child dose for pain} / acetaminophen 1000 mg PO / ketorolac 15 mg [IV / IM] / child: acetaminophen ___ mg PO {15 mg/kg, max 1000 mg} / child: ketorolac ___ mg [IV / IM] {0.5 mg/kg, max 15 mg, >2 yo}, pain ___/10 to ___/10 / withheld: ___ {pain controlled, SBP, AMS, pt declined}.
Fluids [none / ___ mL {child: 20 mL/kg} NS for SBP ___, reassessed SBP ___, L/S ___].
Field triage criteria reviewed: RED [none / ___]. YELLOW [none / ___ {high-risk auto crash: ejection, intrusion >12 in occupant or >18 in any site, extrication, death in compartment, telemetry; rider separated with significant impact; ped/bike thrown or run over; child 0-9 unrestrained or in an unsecured seat; fall >10 ft; EMS judgment: low-level fall ≥65 or ≤5 with head impact, anticoagulant use, pregnancy >20 wks, burns with trauma, suspected child abuse, special healthcare needs}].
**Escalation line:** [No RED or YELLOW criteria, trauma alert not indicated, txp to ___ / YELLOW criteria only (___), txp to trauma center ___ / RED criterion MET: ___.] {Discretionary: "Trauma alert called at provider discretion for ___."}

---

## 6. TRAUMA MAJOR BLOCK
Categories: Head Injury, Stab/Gunshot Wound, Traumatic Injury, Hanging/Strangulation/Asphyxiation, plus anything from Trauma General meeting a RED criterion or getting a discretionary alert
Escalates to: Cardiac Arrest template with trauma addendum if pulses lost. Neuro block does not apply; head injury findings live here.
{Order matters in this block: it reads as the MARCH sequence because that's the order you did it in.}

MOI: ___ {as Trauma General, plus for penetrating: weapon, number of wounds, entrance/exit if known; for hanging: ligature type, suspension time, drop height, who cut down}. Time of injury ___.
RED criteria MET: ___ {name them: penetrating head/neck/torso/proximal extremity; skull deformity or suspected fx; spinal injury with new motor/sensory loss; chest wall instability, deformity or flail; suspected pelvic fx; 2+ proximal long bone fx; crushed/degloved/mangled/pulseless extremity; amputation proximal to wrist/ankle; bleeding requiring TQ or packing with continuous pressure; motor GCS <6; RR <10 or >29; respiratory distress or need for respiratory support; RA SpO2 <90%; SBP <70 + (2 x age) (0-9 yo), <90 (10-64 yo) or <110 (≥65); HR > SBP (≥10 yo only); or provider discretion ___}. Trauma alert called to ___.
GCS ___ (E___ V___ M___). {Head injury: repeat GCS ___; any drop of 2 or more gets its own sentence.}

Massive hemorrhage: [none / ___ {site}, controlled with ___ {TQ, time written on TQ, wound packing, pressure dressing, junctional}, estimated blood loss ___]. {Hold packing at least 3 min. No TQ conversion on an amputated limb.}
Airway: [patent, self-maintained / ___ {NPA, OPA, suction for ___, positioned}]. {Advanced airway: device, size, attempts, confirmation by ETCO2 ___ and ___, secured at ___ cm.}
Respirations: L/S ___ {each side}, chest [symmetric / ___ {paradoxical, crepitus, open wound}]. Occlusive dressing to ___. Needle decompression ___ side, ___ ICS ___ line, [rush of air / SBP ___ to ___] / not indicated: ___. {Adult needle: 3.25 in or longer, 14 g or larger. May repeat once.} SpO2 ___, ETCO2 ___.
Circulation: radial pulse [present / absent], SBP ___, MAP ___. NS [500 mL bolus for SBP <100 / MAP <65 / child: ___ mL bolus {20 mL/kg} for ___ {poor perfusion, or SBP <70 (<60 if <2 yo)}], reassessed SBP ___, L/S ___, repeated ___ {to 2 L max while L/S clear, goal SBP ≥100 / MAP ≥65}. {Adult, if your agency carries blood: 1 unit for signs of shock with SBP <100 or MAP <65, and calcium chloride 1 g per 500 mL of whole blood through another line.} TXA 2 g in 100 mL over 10 min for traumatic hemorrhage with SBP <100 / withheld: ___ {SBP ≥100}. Pelvic binder for ___ / not indicated. {Go by the MOI. The exam for an unstable pelvis is not reliable.}
Head/spine: spinal motion restriction via ___. Pupils [PEARL / unequal ___], posturing [none / decorticate / decerebrate]. Signs of basilar skull fx [none / fluid from L ear / fluid from R ear / halo sign / Battle sign / raccoon eyes] {any that apply; none is exclusive by convention}. Anticoagulated [Y ___ / N]. {Herniation signs: hyperventilation to ETCO2 ___, or say not indicated.}
Hypothermia prevention: ___ {blankets, heat on, wet clothing removed}.
Injuries found on exam: ___ {head to toe, by region, with side}. Distal PMS ___.
{Hanging/strangulation add:} Ligature marks ___, petechiae [face / conjunctiva / none], voice change [Y / N], stridor [Y / N], subcutaneous emphysema [Y / N]. C-spine precautions: ___. {Airway swelling is delayed; say you reassessed it.}
{Only if there is one:} Amputation: ___ {part, level, side, complete or partial}. Stump elevated and wrapped in a moist sterile dressing under a dry bandage. Amputated part [wrapped in a moist sterile dressing, sealed in a bag, placed on ice, and transported with pt / not found, txp not delayed to search / other…]. {Do not freeze the part. Do not delay txp to look for it. Past the wrist or ankle usually does not need a trauma center. No TQ conversion on an amputated limb.}
{Crush injury, only if it applies:} Crush injury: ___ {limbs crushed, how much of each} trapped for ___. After release: [limb immobilized / cold packs applied / not elevated / other…] {any that apply}. {VS every 5 min. Repeat 12-lead every 30 min if you can. By med control: calcium 1 g IV for ECG changes of high potassium, albuterol, TQ before release. Long entrapment: ask for an EMS physician.}
{Crush: fluids:} NS ___ {adult: 1 L; child: dose per med control} mL bolus for crush injury, then ___ {adult: 1 L/h; child: rate per med control} mL/h, L/S ___.
{Crush: sodium bicarb:} Sodium bicarb [50 mEq / child: ___ mEq {med control only}] IV given [slow push x___ {every 30 min} while trapped / 1 min before release] {any that apply} / not indicated: ___ {trapped too short a time, only part of one limb}. {Adult: one whole limb crushed 2 h or more, or two limbs 1 h or more. Flush 50 mL NS between bicarb and calcium.}
Splinting ___. Analgesia: fentanyl ___ mcg {adult: 1-1.5 mcg/kg, max 200 mcg total; child: 1-1.5 mcg/kg, max 100 mcg total} [IV / IM / IN] / ketamine ___ mg {no child dose for pain} ___, pain ___ to ___ / withheld: ___ {SBP, GCS, airway}.
Pt reassessed: GCS ___, SBP ___, SpO2 ___, ETCO2 ___, hemorrhage control [bleeding controlled / ___].
Destination ___ {highest-level trauma center available: Level I / II, name}, [by ground / air, ___ requested, landed]. Scene time ___ min {if >10 min, say why in one clause}.
**Escalation line:** Pulses [maintained throughout / LOST.]

---

## 7. TOX BLOCK
Categories: Alcohol Related, CO Poisoning/Hazmat, Drug or Substance Use/Abuse, Ingestion/Poisoning, Overdose, Radiological Injury, Toxic Exposure
Escalates to: Respiratory Arrest or Cardiac Arrest template. Neuro block if AMS persists after reversal with no tox explanation. Behavioral block for intentional ingestion once medically stable.

Substance ___ {name, or "unknown"}, [ingested / injected / inhaled / dermal / ___], amount ___ {count, mL, bags}, time ___ {or "unknown, last seen normal ___"}, [intentional / accidental / recreational / unknown]. Co-ingestants [ETOH ___ / ___ / none reported]. Found on scene: [pill bottles ___ {name, count remaining, fill date} / paraphernalia ___ / none]. {Bring the bottles.}
Toxidrome: [opioid: pinpoint pupils, RR ___, ___ / sympathomimetic: ___ / anticholinergic: ___ / sedative: ___ / cholinergic: ___ / none identified]. GCS ___ (E___ V___ M___), pupils ___, RR ___, SpO2 ___, ETCO2 ___, BGL ___, temp ___.
Airway [self-maintained / NPA / OPA / BVM for RR ___ or ETCO2 ___]. O2 ___.

{Pick the fork that applies. Delete the rest.}

*Opioid:*
Naloxone ___ mg [IN unit dose / IM / IV in ≤0.5 mg increments] by [bystander / PD / VAC / 35M___] for RR ___ {given only for respiratory insufficiency or arrest; max 2 mg/dose IV or IM, 4 mg IN}, response: [RR ___ to ___, GCS ___ to ___ / no response, repeat dose ___ mg] / withheld: ___ {respirations adequate, airway self-maintained}. Titrated to respiratory effort, not wakefulness. Not given after advanced airway placed. Pt [cooperative / agitated / withdrawal sx ___] after reversal. Pt advised naloxone wears off before the opioid does; [accepts txp / see RMA].

*ETOH:*
Pt [ambulatory with assistance / unable to ambulate], speech ___, odor of ETOH [Y / N], last drink ___, [known ETOH Hx / withdrawal Hx / seizure Hx]. Head injury [none evident / present]. BGL ___. {The chart has to show you looked for the thing that isn't ETOH: head injury, hypoglycemia, sepsis, stroke.}

*Sedative / unknown ingestion:*
Supportive care. Airway as above. Poison Control [contacted, ref ___, recommendations ___ / not contacted: ___]. Activated charcoal [not given].

*Tricyclic / wide QRS:*
Signs of tricyclic toxicity: ___ {tachycardia, AMS, seizure, dry skin, dilated pupils}.
Monitor: ___ {rhythm and rate}, QRS ___ ms.
Sodium bicarb ___ {adult: 1 mEq/kg, nearest 50 mEq is fine; child: 1 mEq/kg, max 100 mEq per dose, med control} mEq IV x___ {every 5 min until QRS <120}, QRS after ___ ms / not indicated: ___ {no tachycardia, QRS 120 ms or less}. {Give for tachycardia with QRS >120 ms.}

*Dystonic reaction:*
Dystonic signs: ___ {neck twisting, jaw or face spasm, tongue, extreme restlessness} after ___ {drug, when taken}.
Diphenhydramine [50 mg / child: ___ mg {1 mg/kg, max 50 mg, med control}] [IV / IM] for dystonic reaction, sx [resolved / improved / unchanged] / withheld: ___.

*Sympathomimetic / agitated:*
Agitation: verbal de-escalation attempted, [effective / ineffective], environmental modification ___, danger to [self / crew / public]. BGL ___ {when safe}. Midazolam ___ mg {adult: up to 5 mg, repeat up to 10 mg total; child: 0.1 mg/kg, med control; adolescent: up to 5 mg, repeat up to 10 mg} [IM / IV] / olanzapine [10 mg IM / 5 mg SL / 2.5-5 mg IM if ≥65] {not for a child} / ketamine 250 mg IM for ___ {clinical triad: psychomotor agitation, physiologic excitation, failed de-escalation, with ___ of: unusual strength, no tiring, pain tolerance, tachypnea, diaphoresis, hyperthermia, AMS} / child: ketamine ___ mg {child: 0.5-2 mg/kg, med control; adolescent: 2 mg/kg IM, max 250 mg} [IM / IV] for ___ / withheld: ___. {Olanzapine: once only; use caution if midazolam was given or is likely.} {Second dose, only if given:} Repeat sedation after ___ {5 or more} min: [midazolam ___ {adult: 10 mg total, both doses; child: med control; adolescent: 10 mg total, both doses} mg [IM / IV] / ketamine 250 mg IM / child: ketamine ___ {child: med control; adolescent: 2 mg/kg IM, max 250 mg} mg [IM / IV]], pt [calmer / still agitated / other…]. {Ketamine: one dose 5 min after the first drug if still uncontrolled. Apnea risk is higher after midazolam.} Response: ___. Airway, SpO2, ETCO2 monitored continuously after sedation: ___ {any change or problem}. Temp ___ {hyperthermia treated with ___}. Restraints [none / soft, ___ points, applied by ___, supine, PMS checked q___, reason ___]. Pt not transported prone. PD [on scene / requested]. {In custody or handcuffed: an officer rides in the ambulance.}

*CO / hazmat / inhalation:*
Scene [safe / hazmat staged / ___ metered ___ ppm by ___]. Exposure duration ___, others exposed ___. {If available. No sx, >25%: high-flow O2 and txp. No sx, 12-25%: high-flow O2 for 30 min, then recheck. Any sx or pregnancy: txp. Ask med control about destination for >25%, LOC, AMS, or pregnancy.} SpCO ___%. High-flow O2 NRB 15 LPM. {If requested:} CyanoKit requested from ___ (mutual aid), [5 g IV over 15 min given by [35M___ / mutual aid] for [cardiac arrest / respiratory arrest / seizure / AMS / SBP <80 with hypoperfusion] {any that apply}, response ___ / child: ___ {70 mg/kg, only in cardiac or respiratory arrest} mg IV over 15 min given by [35M___ / mutual aid] for [cardiac arrest / respiratory arrest] {any that apply}, response ___ / not given: ___ {at the hospital first, criteria not met, not available}]. {Not carried; comes by mutual aid. Suspect cyanide after an enclosed-space fire with soot in the nose or mouth and AMS, or low BP with no other cause. Do not delay txp to wait for it; most EDs have it.} Symptoms ___ {headache, N/V, confusion, syncope, CP}. Decon [performed by ___ / not required]. Destination [hyperbaric-capable ___ / ___].

*Cholinergic / organophosphate:*
SLUDGE findings ___. Decon. Atropine ___ mg {adult: 2 mg IV every 3-5 min until secretions dry; child: 1 mg IV q3-5 min} [IV / IM], repeated ___ {how often, how many}, secretions [drying / ___].
{If requested:} CHEMPACK requested, [pralidoxime ___ {moderate 600 mg, severe 1,800 mg} mg [IM / IV] given after atropine / not used: ___ {mild sx, not on scene before txp}]. {Severe signs, more than one pt, or nerve agent. Atropine first. Moderate (SLUDGEM): atropine 4 mg, pralidoxime 600 mg. Severe (plus resp distress, agitation, or confusion): atropine 6 mg, pralidoxime 1,800 mg. Seizing: add midazolam 10 mg IM or 5 mg IV. Child under 8: med control before giving.}

*Radiological:*
Per hazmat/IC direction ___ {what they told you to do}. Decon ___. Contamination survey ___. {If treated:} Treated as trauma/medical per presenting problem. {Add the matching block.}

Pt reassessed: GCS ___, RR ___, SpO2 ___, ETCO2 ___. Police [on scene / notified / not involved].
**Escalation line:** Pt [maintained adequate respirations and pulses throughout / respirations became inadequate, BVM initiated / pulses lost].

---

## 8. METABOLIC / SEPSIS BLOCK
Categories: Diabetic Problem, Fever/Sepsis
Escalates to: Neuro block if AMS persists after glucose corrected. Respiratory block if the source is pulmonary and needs its own treatment.

*Hypoglycemia:*
BGL ___. {Treat below 60 mg/dL.} Pt [responsive, able to swallow / AMS, GCS ___ (E___ V___ M___) / unresponsive]. Last insulin/oral agent ___ {name, dose, time}, [usual regimen / recent change / missed meal / increased activity / ETOH]. Prior episodes [Y / N].
Oral glucose ___ g {15-30 g, able to swallow on command} / D10 ___ mL IV {up to 25 g / 250 mL; child: 5 mL/kg by syringe, not drip} / glucagon 1 mg IM (IV unobtainable x___) / child <20 kg: glucagon 0.5 mg IM (IV unobtainable x___). Repeat BGL ___, GCS ___ to ___. D10 redosed ___ mL {child: med control} for recurrence / not required. {Adult: one redose on standing order, more by med control.}
Pt [ate ___ after recovery / declined food]. Sulfonylurea or long-acting insulin on board [Y ___, recurrence risk explained / N]. {This line is what makes or breaks the RMA on a diabetic.}

*Hyperglycemia / DKA:*
BGL ___ [High (over range)]. Kussmaul respirations [Y / N], fruity odor [Y / N], polyuria/polydipsia ___ days, N/V ___, abd pain ___. Mucous membranes ___. ETCO2 ___. Insulin compliance ___, [pump: ___ / new dx]. NS ___ mL {adult: 500 mL if BGL >400, may repeat once; child: 20 mL/kg if BGL >400 and dehydrated}, reassessed SBP ___, L/S ___.

*Sepsis:*
Suspected source ___ {UTI, pneumonia, skin/wound, indwelling line/catheter, post-op, unknown}. Onset ___. Immunocompromised [Y ___ / N]. Facility/family reports ___.
Sepsis screen: suspected infection [Y / N] with [SBP <100 / AMS / neither]. Indicators: temp ___, HR ___, RR ___, ETCO2 ___, [fever, chills, diaphoresis, new cough, urinary sx, new AMS, flushed, pallor, rash, mottling]. {These also point to infection: HR >90, RR >20, temp >100.4 F.} [Meets septic shock criteria / suspected infection, criteria not met]. Cap refill ___.
NS [500 mL bolus for SBP <100 / MAP <65 / child: ___ mL bolus {20 mL/kg} for ___ {poor perfusion, or SBP <70 (<60 if <2 yo)}], reassessed SBP ___ to ___, MAP ___, L/S ___ {repeat to 2 L while clear, goal SBP >100 / MAP >65; stop and say so if rales develop}, repeated, ___. O2 NRB. Hospital notified of suspected septic shock / not indicated: ___.
Norepi started at ___ {2-20 mcg/min, after ≥1 L in, to MAP >65 / SBP >100} mcg/min, titrated to ___ {final rate} mcg/min, MAP ___ to ___ / not indicated: ___.

Pt reassessed: BGL ___ / SBP ___, MAP ___, GCS ___.
{Closing lines: only for the pathway that was worked.}
**Escalation line:** {Hypoglycemia:} [Hypoglycemia corrected, BGL ___, pt at baseline / BGL corrected but AMS persists, GCS ___, no other cause identified]. {DKA:} Hyperglycemia/DKA: repeat BGL ___, pt [improved / unchanged / worse]. {Sepsis:} [Sepsis screen negative / Sepsis screen POSITIVE, alert called, fluids as above].

---

## 9. GENERALIZED MEDICAL BLOCK
Categories: Abnormal Labs, General Illness/Malaise, Hypertension (a-symptomatic), Sick Person, Unable to Ambulate, Weakness, Fever/High Temperature
This is the block for "nothing specific." Its whole job is to prove the specific things were screened for and were negative. Escalates to whichever block the screen turns up.

Pt reports ___ {in their words: weak, tired, "not right," can't get up}, onset ___ {hours/days}, [gradual / sudden], [progressive / static]. Associated ___ {fever, chills, cough, dysuria, N/V/D, poor PO intake ___ days, falls, dizziness, CP, SOB, new meds, missed meds}. Last seen at baseline ___ per ___. Baseline function ___ {independent, walker, bed-bound}. Living situation ___ {alone, with family, facility}.
Screens: BGL ___. Temp ___. Sepsis screen [negative / positive]. NYS-LAMS [0, no focal deficit / positive]. Orthostatics [___ / not obtained: ___]. Hydration: mucous membranes ___, skin turgor ___, urine output per pt ___.
{Fever/High Temp:} Temp ___, duration ___, [localizing sx ___ / no localizing sx], sick contacts ___, antipyretics taken ___ at ___. Sepsis screen as above.
{If given:} Fever treated with [acetaminophen 1000 mg PO / ibuprofen 400 mg PO / child: acetaminophen ___ {15 mg/kg, max 1000 mg} mg PO / child: ibuprofen ___ {10 mg/kg, max 400 mg, >6 mo} mg PO]. {PO only if pt can swallow. Ibuprofen: not if >60, pregnant, on dialysis, on a blood thinner, actively bleeding, in shock or overdose, allergic to an NSAID or aspirin, or with CP or suspected ACS. Acetaminophen: not if >650 mg in the last 4 h, liver disease or active hepatitis C, shock, or overdose.}
{Asymptomatic HTN:} BP ___ x___ readings, pt denies headache, vision change, CP, SOB, neuro sx. Neuro exam grossly intact. No treatment indicated; pt advised private medical doctor follow-up within ___.
{Abnormal labs:} Sent by ___ {private medical doctor, dialysis, facility} for ___ {lab, value, drawn ___}. Pt [symptomatic ___ / asymptomatic]. Treatment ___ / none indicated in the field.
{Unable to ambulate:} [Weakness / pain ___ / mechanical: ___]. Injuries [none / present]. Lift assist only [Y, pt assessed and at baseline / N]. {Down time >1h:} Skin check [intact / ___]. Creatine kinase-relevant down time ___.
{Hospice, only if it applies:} Pt on hospice with ___ {agency}. Goals of care reviewed with ___ {pt, health care agent, family}: ___ {comfort only, DNR/MOLST, no hospital}. Hospice team [contacted, ___ {name, what they advised} / not reached: ___ {why, and who was called instead}]. Hospital transport [requested by ___ {pt, health care agent} / not requested]. {Hospice: call the hospice team first, med control if not reached. Txp only if the pt or their agent asks. Avoid lights, sirens, and an IV used only for access.}
{Hospice, if given:} Comfort care: [O2 by NC / fan to face / repositioned / gentle suction / other…] {any that apply}. {O2 by NC for SOB: goal RR <20 or SpO2 92% or higher.}
{Hospice, if given:} Comfort med ___ {drug, dose, route} given by [caregiver / 35M___], response ___. {Follow the comfort kit orders. Midazolam IN/IM/IV: 1-2 mg for hallucinations, 2.5 mg for terminal delirium. Pain: usual doses, 30 min between IM doses; opioid-tolerant or cancer pt needs med control for more.}
Fluids ___ {adult with fever: 500 mL, may repeat once if L/S clear} mL NS for ___ / none.
Pt reassessed: ___.
**Escalation line:** Screens negative for hypoglycemia, sepsis, stroke, and acute cardiac cause; pt txp for ___ / [Screen POSITIVE for ___].

---

## 10. ABDOMINAL / GI BLOCK
Categories: Abdominal Pain, GI Bleed, Nausea/Vomiting, Pain (Non-cardiac)
Escalates to: Metabolic/Sepsis block if septic; Cardiac 2a if epigastric pain is cardiac-suspicious (>35 yo, risk factors, diaphoresis); OB block if pregnant; Trauma if traumatic.

Pain: ___ {location by quadrant}. Onset [sudden / gradual], [at rest / with exertion / woke pt from sleep / other…]. Provoked by [nothing / movement / palpation / eating / other…] {any that apply}, relieved by [nothing / lying still / position change / vomiting / BM / other…] {any that apply}. Quality: [cramping / sharp / dull / aching / burning / tearing / other…] {any that apply}. Radiation: [none / back / groin / shoulder / chest / other…] {any that apply}. Severity ___/10. Began ___ {time, or how long ago}, [constant / intermittent]. Associated [N/V ___ episodes / diarrhea / constipation, last BM ___ / fever / urinary sx / melena / hematemesis ___ {coffee-ground, bright red, volume} / hematochezia / none] {any that apply}. Last oral intake ___. {Female of childbearing age: last menstrual period ___, pregnancy [possible / denied].}
Abd exam: [soft / rigid / guarded], [non-tender / tender ___ quadrant], [distended / non-distended], [rebound tenderness / no rebound tenderness], [pulsatile mass / no pulsatile mass]. {>50 with back/abd pain: Bilateral femoral pulses ___, "AAA not excluded" in DDx if any asymmetry or hypotension.}
{GI bleed:} Orthostatics ___, anticoagulated [Y ___ / N], prior GI bleed [Y / N], ETOH Hx [Y / N]. Estimated blood loss per pt/scene ___.
NS ___ {adult, for N/V: 500 mL, may repeat once} mL for ___(, reassessed SBP ___, L/S ___).
Ondansetron ___ mg {adult: 4 mg, may repeat once in 10 min; child: 2 mg IV/IM if ≤25 kg, 4 mg if >25 kg, or 4 mg ODT; none if <2 yo} [ODT / IV / IM] for ___ / isopropyl pad self-inhalation / withheld: ___.
Analgesia: fentanyl ___ mcg {adult: 1-1.5 mcg/kg, max 200 mcg total; child: 1-1.5 mcg/kg, max 100 mcg total} [IV / IM / IN], pain ___ to ___ / withheld: ___ {no ketorolac/ibuprofen for abd pain: bleeding risk}.
**Escalation line:** [No peritoneal signs, hemodynamically stable throughout / Sepsis screen positive / Hypotensive with GI bleed: ___ {fluids, goal}, hospital notified of unstable GI bleed].

---

## 11. ALLERGIC BLOCK
Categories: Allergic Reaction
Escalates to: Respiratory Arrest template. Respiratory block for isolated bronchospasm without systemic signs.

Exposure: ___ {allergen, route, time}. Prior anaphylaxis Hx [Y, to ___ / N]. Epi auto-injector [used prior to arrival at ___ / prescribed, not used / none].
Presentation: [rash/hives ___ distribution / itching / facial or oral edema ___ / stridor / wheezing / resp distress / hypotension SBP ___ / GI sx: N/V, abd pain, diarrhea / ___]. [ANAPHYLAXIS: [severe resp distress / facial/oral edema / hypoperfusion / Hx of anaphylaxis and exposure with [resp distress / hypoperfusion / rash] {any that apply}] {any that apply; only the criteria this pt met} / Allergic reaction, systemic criteria not met].
Epi [0.3 mg / child: ___ mg {0.15 mg if <30 kg, 0.3 mg if ≥30 kg, repeat once in 5 min}] (1 mg/mL) IM x___, response: ___ / withheld: ___ {criteria not met}. {May repeat once if no better in 5 min.}
Albuterol 2.5 mg / ipratropium 0.5 mg neb for wheezing, x___ / withheld: ___. {Max 3 doses.}
NS [500 mL bolus for SBP <100 / MAP <65 / child: ___ mL bolus {20 mL/kg} for ___ {poor perfusion}], reassessed SBP ___, L/S ___(, repeated ___ {to 2 L, L/S clear, goal SBP >100 and MAP >65}).
Diphenhydramine [50 mg / child: ___ mg {1 mg/kg, max 50 mg}] [IV / IM] / withheld: ___. Dexamethasone [10 mg {adult, or child ≥2 yo} / child <2 yo: ___ mg {0.6 mg/kg, med control}] [PO / IM / IV] / withheld: ___.
Epi infusion started at ___ {start 5, titrate to MAP >65 / SBP >100} mcg/min, titrated to ___ {final rate} mcg/min / not indicated. {Adult units. Child: 0.1-1.5 mcg/kg/min, med control.}
Pt reassessed: airway ___, L/S ___, SBP ___, rash ___.
**Escalation line:** [Symptoms improving, airway patent throughout / Airway compromise progressed, ___.] {Epi given + pt wants to refuse: med control per regional procedure, cite above.}

---

## 12. BEHAVIORAL BLOCK
Categories: Anxiety, Psychiatric Problems
Escalates to: Tox block for ingestion; Neuro block if medical cause suspected; the agitated-patient fork in Tox for chemical restraint (same documentation either way).

Presentation: ___ {in pt's words and observed affect/behavior}. [Danger to self: ___ / danger to others: ___ / neither expressed or observed] {any that apply}. SI [denied / expressed: ___ {plan, means}]. Homicidal ideation [denied / expressed: ___].
Medical screen: BGL ___, [no evidence of trauma, intoxication, hypoxia, or acute medical cause / ___]. Psych Hx ___ {dx, meds, compliance ___, prior admissions}. Recent stressors/changes ___.
De-escalation: [verbal effective, pt cooperative / ___]. PD [on scene / requested / not needed]. {Mental Hygiene Law status if applicable: 9.41 by PD, 9.45 by Director of Community Services, or voluntary. Involuntary transport: capacity determination and PD role documented plainly.}
Restraints [none / soft ___ points by ___, supine, PMS q___, reason: ___]. Sedation [none / given {document it in the Tox agitated pathway}].
Pt transported [voluntarily / involuntarily under ___]. {Destination goes in Disposition. Comprehensive Psychiatric Emergency Program-capable ED: say so there if that drove the destination.}
**Escalation line:** Pt remained [calm and cooperative / ___] throughout. Medical causes screened: BGL ___, no acute medical findings / [medical cause suspected: ___].

---

## 13. BURNS / ELECTRICAL BLOCK
Categories: Burns, Electrocution
Escalates to: Trauma Major on any RED criterion (burns + trauma go to trauma center). CO/hazmat fork of Tox for inhalation. Cardiac 2b for post-electrical dysrhythmia. Cardiac Arrest template if pulses lost.

Source: ___ {flame, scald, chemical ___, electrical ___ V AC/DC, contact time ___, lightning}. Enclosed space [Y, duration ___ / N]. Burning stopped by ___ {method}. Scene [safe / utility secured by ___].
Burns: ___ {degree, location, circumferential Y/N}, ___% BSA {number only; leave out first-degree; pt's palm plus fingers is about 1%}. Airway: [no facial burns, singed nasal hair, soot, or voice change / ___: airway burn suspected]. {If CO considered:} CO considered: SpCO ___%.
{If requested:} CyanoKit requested from ___ (mutual aid), [5 g IV over 15 min given by [35M___ / mutual aid] for [cardiac arrest / respiratory arrest / seizure / AMS / SBP <80 with hypoperfusion] {any that apply}, response ___ / child: ___ {70 mg/kg, only in cardiac or respiratory arrest} mg IV over 15 min given by [35M___ / mutual aid] for [cardiac arrest / respiratory arrest] {any that apply}, response ___ / not given: ___ {at the hospital first, criteria not met, not available}]. {Not carried; comes by mutual aid. Suspect cyanide after an enclosed-space fire with soot in the nose or mouth and AMS, or low BP with no other cause. Do not delay txp to wait for it; most EDs have it.}
{Electrical:} Entry ___, exit ___, [LOC / tetany / fall from ___]. Monitor: ___ {rhythm; dysrhythmia → add Cardiac 2b}. {Lightning/high voltage: c-spine per Trauma criteria.}
Rings/constricting items removed. Dressings: [dry sterile / moist sterile (≤10% BSA, for pain)]. {Chemical: flushed ___ {liquid: at least 20} min with ___; dry powder brushed first.} {Eye:} Eye irrigated with NS, copious; tetracaine [2 gtt x___ {affected eye, q5 min as needed for pain} / not given].
NS [500 mL / child: ___ mL {20 mL/kg, repeat once}] bolus, reassessed SBP ___, L/S ___. Hypothermia prevention ___ {>10% BSA: dry dressings only, pt kept warm}.
Analgesia: fentanyl ___ mcg {adult: 1-1.5 mcg/kg, max 200 mcg total; child: 1-1.5 mcg/kg, max 100 mcg total} [IV / IM / IN], pain ___ to ___ / ketamine ___ {no child dose for pain} / withheld: ___.
Destination: [ED ___ / trauma center (burns + trauma) / burn center per med control, cited above].
**Escalation line:** [Airway patent and voice unchanged throughout, rhythm ___ / Airway involvement progressed / Dysrhythmia ___. RED criteria: none / MET ___.]

---

## 14. DOA BLOCK
Categories: DOA (attended), DOA (Unattended)
{A DOA chart is not complete until the determination, the criteria or directive below, is charted.}
No escalation. If criteria are NOT met, this block does not apply: work the arrest on the Cardiac Arrest template.

Found: [in bed / ___], last known alive ___ per ___. Pt pulseless and apneic.
{One or both:} [Obvious death criteria: ___ {ANY one, name what you saw: body decomposition / rigor mortis / dependent lividity / injury incompatible with life: ___ / pulseless + apneic with no organized activity on ECG after significant blunt or penetrating trauma meeting RED criteria / submersion >1 hr} / Valid [MOLST / eMOLST / DNR] presented, verified by ___ {form location, signatures}]. {Severe hypothermia: rigor, lividity, and fixed pupils do not count as obvious death.}
{ALS strip if used:} Monitor applied: [asystole confirmed in ___ leads / no organized activity], strip attached. {Not required for obvious-death criteria; say why no strip if none.}
Resuscitation [not initiated / initiated by ___ and discontinued per criteria above; pads and equipment left in place].
{Hypothermia caveat: criteria differ in severe hypothermia; if cold, say why criteria still applied or why you worked it.}
PD notified, [on scene / ETA ___]. Scene [undisturbed / pt covered / moved to ___ with PD permission]. {Attended:} Pt under care of [hospice ___ / MD ___], contacted at ___ {time} by ___. Family on scene: ___, informed by ___.
35M___ [remained on scene / released by PD]. 35M___ returned to service.
{This block replaces the treatment sections AND the disposition. Nothing else follows it.}

---

## 15. ENVIRONMENTAL BLOCK
Categories: Drowning, Heat/Cold Exposure
Escalates to: Cardiac Arrest template (hypothermic arrest: say resuscitation continued, cold caveats applied). Respiratory block for post-drowning respiratory distress. Trauma if mechanism involved.

Exposure: ___ {environment, temp if known, duration, wet/dry, clothing}. Found by ___.

{Heat, normal mental status:} Skin [elevated temp / normal], clothing loosened, [oral hydration / cold packs to palms, soles, neck, groin, axillae, skin kept wet].
{Heat, AMS:} Elevated skin temp with GCS ___ (E___ V___ M___): active whole-body cooling initiated via ___ {in order of preference: ice/cold water immersion, TACO, cold dousing, cold-soaked towels + ice packs}, continued until mental status returned / continued through txp. {Transport delayed for cooling: say so and why, it's protocol. No way to cool on scene: do not delay txp.} NS [500 mL / child: ___ mL {med control}] bolus, repeated ___ {to 2 L, no pulmonary edema}.
{Cold. Rewarm a frozen part only if >60 min from the hospital, the injury is early or superficial, pt is not hypothermic, and it cannot refreeze. Water 105 F or less.} {If obtained:} Core/axillary temp ___. [Cold stressed: shivering, movement intact, not hypothermic / Mild: shivering, movement impaired / Moderate: ___ {decreased LOC, usually no longer shivering} / Severe: ___ {unconscious, not shivering}]. Wet clothing removed, passive rewarming ___, active rewarming with ___ to axilla, chest and back {moderate or worse: heat source, thin barrier, check skin often}, handled gently {rough handling → VF}. [Localized: part ___, [rewarmed with ___ / not field-rewarmed: refreezing risk], not rubbed].
{Drowning:} Submersion ___ min in ___ {water type/temp}, [witnessed / unwitnessed], extricated by ___ at ___. [Breathing on our arrival / resuscitated by ___]. L/S ___, SpO2 ___, ETCO2 ___. [C-spine per criteria: ___]. {Every symptomatic submersion gets transport advised: delayed pulmonary edema named in the RMA risk line if pt refuses.}
Pt reassessed: GCS ___, temp trend ___, L/S ___.
**Escalation line:** [Stable/improving throughout / Deteriorated: ___.]

---

## 16. NON-CLINICAL BLOCK
Categories: Not Applicable, Not Known, Other, Unknown Problems, Welfare Check
The job of this narrative is to prove there was no patient, or why no assessment happened. Short is correct; missing is not.

35M___ [dispatched for ___ / requested by ___ to stand by at ___].
On arrival: ___ {what was found, in one or two sentences}.
[No patient found after search of ___ with ___ {PD, FD} / Subject ___ located, denies injury or illness, no visible distress, ambulatory, declines assessment: see RMA / No EMS role: ___ {matter handled by PD, lockout, paperwork call} / Staged at ___ from ___ to ___, not committed, no pt contact].
{Welfare check with subject found down or ill: this block does not apply. Use the clinical block for what you found.}
Agencies on scene: ___. {If established:} Command/IC: ___.
{Then pick disposition 3 (cancelled) or RMA.} 35M___ returned to service.

---

## 17. OB BLOCK
Categories: Pregnancy/Childbirth. Cross-reference: Seizure (Neuro) in pregnancy or ≤6 wks postpartum lands here.
Escalates to: Neuro/Seizure for the seizure mechanics; OB Hemorrhagic Shock lines below for postpartum bleeding; Cardiac Arrest template if pulses lost (note leftward uterine displacement during CPR).

G___ P___, ___ wks by [dates / ultrasound / pt report], prenatal care [Y / N]. Complications this pregnancy ___ {HTN, gestational diabetes mellitus, previa, multiples}. {>20 wks: pt positioned left lateral recumbent / uterus manually displaced leftward.}
Presenting: ___ {contractions q___ min x ___ sec since ___, rupture of membranes at ___ [clear / meconium], bleeding ___, urge to push [Y/N], fetal movement ___}. {24-37 wks, preterm labor: NS 500 mL bolus. Mag 4 g in 100 mL over 20 min is by med control.}
{Pre-eclampsia screen, >20 wks to 6 wks postpartum:} BP ___ [≥160/110 / 140-159 or 90-109 with: severe headache / visual changes / RUQ or epigastric pain / none]. [Screen negative / PRE-ECLAMPSIA: mag 4 g in 100 mL IV over 20 min started] {Seizing:} Eclampsia: seizure treated, mag given as documented.
{Delivery imminent: Baby crying with pulse >100: wait at least 1 min to clamp the cord, then baby on mother's bare chest. Not breathing well or pulse <100: stimulate, clear airway, BVM 40-60/min, room air first. Pulse <60: compressions 3:1.} Crowning noted. Delivery: [vertex / ___], nuchal cord [none / reduced x___], newborn [suctioned as needed / stimulated], APGAR ___ at 1 min, ___ at 5 min. Cord clamped and cut. Placenta [delivered, transported / undelivered].
{Postpartum hemorrhage: more than 1 L, up to 24 h after delivery.} estimated blood loss ___, [firm fundus after massage / boggy]. Fundal massage performed. {Per OB Hemorrhagic Shock protocol:} NS bolus ___ {500 mL if SBP <100 or MAP <65} mL(, repeated ___ {to 2 L total, goal SBP ≥100 or MAP ≥65})(, L/S ___ {stop fluids if not clear}). Oxytocin not carried; med control contacted for ___ / TXA [1 g in 100 mL over 10 min / 1 g in 100 mL over 10 min, second 1 g for bleeding continued after 30 min] {standing order if carried and trained: signs of shock, SBP <100, MAP <65}. SBP ___ to ___.
Two patients documented from delivery forward: [newborn assessment in linked PCR ___ / newborn care transferred to ___]. {The newborn's own chart starts with the dispatch details and no OB block, which is the mother's. Its age, sex, and how it was found are blank. Newborn charts are numbered.}
**Escalation line:** [Uncomplicated, mother and newborn stable / Pre-eclampsia treated as above, BP ___ on reassessment / Postpartum hemorrhage: interventions above, hospital notified of unstable OB]. Destination [ED / L&D-capable ___ per ___].

---

## 18. POLICE ASSIST BLOCK
Categories: Blood Draw Request, Law Enforcement Blood Draw, Medication Administration (Assist PD), EMS Requested by Law Enforcement
The chart here is as much legal record as medical record. Times, names, badge numbers, and what was NOT done carry the weight.

Requested by [___ PD, Officer ___, badge ___] for ___.
{LE blood draw:} Draw performed under [pt consent, witnessed by ___ / court order presented, reviewed / NYS EMS Policy Statement 11-01 (VTL §1194) at the request of PD]. Pt [cooperative / ___]. Site ___ cleaned with [non-alcohol prep ___]. Kit: [PD-supplied kit, sealed, lot ___], tubes x___, handed directly to Officer ___, chain of custody form [signed / ___]. No medical complaint voiced; [no obvious need for care, called for blood draw only {Policy 11-01: do not offer care or transport} / assessment offered and declined, see RMA / assessed: ___].
{Medication administration assist:} Medication ___ administered under ___ {standing order / med control Dr. ___}, indication ___, response ___. Custody status ___. Documented assessment before and after: ___.
{EMS requested by LE, subject in custody. In custody or handcuffed: an officer rides in the ambulance.} Subject assessed: ___ {injuries or complaints, or "denies injury or complaint"}. [Tase/OC/restraint exposure: probes removed by ___, sites ___, ___ {condition of the sites}]. [Fit for incarceration NOT determined by EMS; pt advised and PD advised transport available / pt transported / RMA with PD witness ___].
**Escalation line:** [No medical complaint identified, no treatment indicated / Clinical issue found: ___].

---

## 19. TRAUMA MINOR / MUSCULOSKELETAL BLOCK
Categories: Animal Bite, Back Pain, Eye Problem, Foot Injury, Fracture/Dislocation, Hemorrhage/Laceration, Pain (extremities), Soft Tissue Injury
Escalates to: Trauma General/Major if MOI or findings say so (field triage criteria reviewed and negative is the load-bearing line here).
{Spinal motion restriction/c-spine: covered by the shell Primary line for this block.}

MOI: ___ {low-energy, in one clause}. Time of injury ___.
Injury: ___ {what, where, side, size for wounds}. Distal PMS [intact / ___] before and after any splint. [Deformity / swelling / ecchymosis / wound edges ___ / none] {any that apply}.
{Bite:} Animal ___, [provoked / unprovoked], owner ___ {known, vaccination status ___ / unknown/stray}, [animal control / PD] notified. Wound irrigated with ___.
{Eye:} Visual acuity [grossly intact / ___], [no globe injury evident / ___]. Irrigation ___ / tetracaine 2 gtt / not indicated. {Penetrating globe: no pressure, shield, escalate.}
{Back pain, atraumatic red flags screened:} [no saddle anesthesia, no new incontinence/retention, no bilateral leg weakness, no fever, no anticoagulants, no cancer Hx / ___ {escalate DDx}].
Wound care: [irrigated / dressed ___ / bleeding controlled with direct pressure]. Splint: ___ {type, position}, PMS rechecked ___ / not indicated.
Analgesia: [acetaminophen 1000 mg PO / ibuprofen 400 mg PO {not if >60, anticoagulated, renal, pregnant} / ketorolac 15 mg {same limits} / fentanyl ___ mcg {adult: 1-1.5 mcg/kg, max 200 mcg total; child: 1-1.5 mcg/kg, max 100 mcg total} [IV / IM / IN] / child: acetaminophen ___ mg PO {15 mg/kg, max 1000 mg} / child: ibuprofen ___ mg PO {10 mg/kg, max 400 mg, >6 mo} / child: ketorolac ___ mg [IV / IM] {0.5 mg/kg, max 15 mg, >2 yo} / none, pain ___/10, pt declined]. {Ibuprofen and ketorolac: not if >60, pregnant, on dialysis, on a blood thinner, actively bleeding, in shock or overdose, allergic to an NSAID or aspirin, or with CP or suspected ACS. Acetaminophen: not if >650 mg in the last 4 h, liver disease or active hepatitis C, shock, or overdose.}
Field triage criteria reviewed: [no RED or YELLOW criteria].
**Escalation line:** [Isolated ___ injury, no triage criteria met / Criteria MET: ___ {add Trauma General or Major}].

---

# DEDICATED TEMPLATES
Full narratives. The shell's dispatch/arrival opening and disposition close still wrap them; the template replaces everything in between. Doses per v26.3.

## 20. TEMPLATE: CARDIAC ARREST (medical)
{Also the base for Traumatic Arrest: complete this template and add section 20a.}

Arrest [witnessed by ___ at ___ / unwitnessed, last known alive ___ per ___]. Estimated downtime ___. Bystander CPR [by ___, started at ___ {time} / none]. AED [applied by ___, ___ shocks delivered / none] prior to arrival.
Upon 35M___ arrival: pt pulseless, apneic. Obvious death criteria reviewed: not met {if met, this is the DOA block, stop}. [DNR/MOLST: none presented / presented and did not preclude resuscitation: ___].
Compressions [continued / initiated]. Initial rhythm on monitor: [VF / pulseless VT / asystole, confirmed in ___ leads / PEA, rate ___].
CPR per AHA: 100-120/min, rotated q2 min, interruptions minimized, mechanical CPR device [applied by ___, rate set to 30:2 / Continuous]. {Child: 15:2 with two rescuers.}
Defibrillation: ___ J {each shock; child: 4 J/kg, up to 10 J/kg}. {If done:} Vector change to anterior/posterior for refractory VF/VT.
Airway {Max 2 intubation attempts by one provider, 1 more by a second.}: [OPA/NPA + BVM with O2 / iGel ___ / ETT ___, ___ attempts, depth ___ cm], placement confirmed by waveform capnography, ETCO2 ___. After advanced airway: continuous compressions, [8-10 / child: 20-30] breaths/min.
Access: [IV ___g ___ / IO ___]. BGL ___.
Epi [1 mg / child: ___ mg {0.01 mg/kg}] (0.1 mg/mL) IV/IO x___ {q3-5 min, max 5}.
{Shockable. One repeat dose, 5 min after the first, if VF/VT persists.} [Amiodarone 300 mg IV / Amiodarone 300 mg IV, repeat 150 mg / Lidocaine ___ mg IV {1.5 mg/kg}, repeat ___ mg {0.75 mg/kg} / child: Amiodarone ___ mg IV {5 mg/kg, max 300 mg}, repeat ___ mg {max 150 mg}]. {Torsades/hypomag:} Mag [2 g / child: ___ mg {v26.3 gives no child arrest dose; med control}] IV.
NS [500 mL / child: ___ mL {20 mL/kg, max 500 mL, repeat once}] bolus. {Suspected hyperkalemia (dialysis, Hx):} [Sodium bicarb 50 mEq IV, calcium chloride 1 g IV, ≥50 mL NS flushed between / child: Sodium bicarb ___ mEq IV {1 mEq/kg, med control}]. {If requested:} CyanoKit requested from ___ (mutual aid), [5 g IV over 15 min given by [35M___ / mutual aid] / child: ___ {70 mg/kg, only in cardiac or respiratory arrest} mg IV over 15 min given by [35M___ / mutual aid] / not given: ___ {at the hospital first, criteria not met, not available}]. {Not carried; comes by mutual aid. Suspect cyanide after an enclosed-space fire with soot in the nose or mouth and AMS, or low BP with no other cause. Do not delay txp to wait for it; most EDs have it.}
Reversible causes addressed: ___ {H's & T's actually searched: BGL ___, volume ___, hypoxia ___, tension pneumo [decompressed ___ / not suspected], tox ___, hyperK ___}.
Rhythm checks q2 min: ___ {sequence with times, or "per code summary, attached"}. {Monitor data/code summary attached, as with every assessed or treated pt.}

[ROSC: pulses at ___ {time}, rhythm ___, BP ___. 12-lead: ___ {STEMI → PCI-capable destination}, transmitted. NS to maintain SBP >100 / MAP >65: ___ {adult: up to 2 L total, no pulmonary edema} mL, L/S ___. Norepi 2-20 mcg/min started / push-dose epi 10-20 mcg q3-5 / not needed. {Push-dose epi: goal SBP >100.} Sedation for airway per protocol: ___. [Re-arrest none / Re-arrest, resuscitation resumed as above]. Hospital notified of ROSC.]

[No ROSC: TOR criteria: age ≥18 [Y], arrest unwitnessed by bystanders and EMS [Y/N], no bystander CPR [Y/N], no shocks delivered [Y/N], no ROSC at any point [Y/N], ≥20 min resuscitation [Y, ___ min], hypothermia not suspected [Y]. Med control contacted, Dr. ___, criteria reported, orders: [terminate / continue: ___]. {All seven standing-order criteria met and termination on standing order instead: say so.} ETCO2 at termination discussion: ___. Tubes and lines left in place. PD notified. Family present: ___, supported by ___. Pt moved to ___ with PD permission / left in place.]

## 20a. TRAUMATIC ARREST ADDENDUM
MOI: ___ {blunt/penetrating, RED criteria met: ___}. {Blunt or penetrating trauma + no organized activity on ECG = obvious death criterion: if that was the case, DOA block, not this template.}
Organized activity on initial ECG: [Y, rate ___ / N but mechanism inconsistent with traumatic cause, worked as medical].
Trauma-specific interventions, in order done: bilateral chest decompression [___ ICS ___ line R, L, result ___ / not indicated], hemorrhage control ___ {TQ/packing, times}, pelvic binder ___, airway with c-spine ___.
Volume: NS ___ via [IV x2 / IO].
Destination if ROSC: trauma center ___. {TOR: traumatic arrests follow the same criteria as section 20; chart the med control contact there.}

## 21. TEMPLATE: STEMI
{Stacks after Cardiac 2a; anything 2a already stated is not repeated here.}

STEMI criteria on 12-lead: ST elevation ___ mm in ___ {leads}, [reciprocal depression ___ / no reciprocal changes], [new LBBB]. STEMI identified. {Inferior: R-sided 12-lead: [RV involvement ___ / negative].}
STEMI alert called to ___, [confirmed by Dr. ___ / transmitted, unconfirmed].
Destination: ___ {PCI-capable, ETA ___ min from pt contact; <90 min window [met / not met, med control consulted: ___]}.
Defib pads placed. ASA 324 mg chewed / given prior / withheld: ___.
NTG 0.4 mg SL x___ {SBP >120 or MAP >90 required before each; withheld: ___ {SBP, RV involvement, phosphodiesterase-5 inhibitor}}.
{SBP <100: Supine, NS 500 mL, repeated ___ {to 2 L, L/S clear, goal SBP >100}.}
Fentanyl ___ mcg {adult: 1-1.5 mcg/kg, max 200 mcg total} [IV / IM / IN] for pain ___ {before NTG} unrelieved by NTG, ___ {just before fentanyl} to ___ {after} / withheld: ___.
{Med control adds; up to 4 doses:} Metoprolol 5 mg slow IV per Dr. ___ {HR >80 and SBP >120 or MAP >90}.
Serial 12-lead: ___. Reassessed en route q___: pain ___, rhythm ___ {watch for blocks and VF, pads already on}.
Prenote update to ___: ETA ___, [cath lab activated per receiving RN / ___]. {If arrest en route: Cardiac Arrest template from that timestamp.}

## 22. TEMPLATE: RESPIRATORY ARREST / FAILURE
{Apneic or RR <10 / ineffective respirations with a pulse. If pulses lost: Cardiac Arrest template from that timestamp.}

Found: [apneic / RR ___, ineffective: ___ {cyanosis, retractions, AMS}], pulse [present, rate ___]. SpO2 ___, ETCO2 ___.
Airway opened [head-tilt chin-lift / jaw thrust], suctioned ___, [visible obstruction removed: ___ / FBAO suspected, laryngoscopy, Magill, result ___ / clear].
BVM with O2 initiated, [q5-6 sec / child: q3-5 sec], visible chest rise [Y / difficult: ___]. [OPA / NPA] placed.
Suspected cause: ___ {opioid → naloxone ___ per Tox block dosing, response ___ / CHF / COPD / asthma → see block treatments given: ___ / neuro / other}.
[Ventilation effective with BLS airway, advanced airway deferred / Advanced airway: [iGel ___ / ETT ___, ___ attempts, ___ cm], confirmed by waveform capnography ETCO2 ___ and ___ {auscultation, chest rise}, secured, re-verified after every move: ___ {ETCO2 and tube depth}.] {Max 2 intubation attempts by one provider, 1 more by a second.}
Post-airway management {With an advanced airway: goal ETCO2 35-45.}: ventilation rate ___, SpO2 ___ to ___, ETCO2 ___ to ___. Sedation/analgesia for airway tolerance: [midazolam ___ {adult: up to 5 mg IV every 10 min; child: 0.1 mg/kg, max 5 mg, med control} / fentanyl ___ {adult: 100 mcg IV once, then 50 mcg every 5 min; child: 1-1.5 mcg/kg, max 100 mcg, med control} / not required: ___] {per post-intubation protocol}.
Reassessed q___: [spontaneous respirations returned, RR ___, supported with ___ / ventilated throughout]. Pulse [maintained / LOST].
Hospital notified of [ventilated pt / airway in place], RN ___.

## 23. TEMPLATE: STROKE / CVA
{Neuro block fires positive → this.}

LKW ___ per ___ {name/relationship, contact collected: ___}. Symptom onset ___(, witnessed by ___). Onset-to-ED estimate ___ {<3.5 hr → NYS-designated stroke center required}.
Deficits found: ___ {each named: facial droop ___ side, arm drift ___, speech ___, gaze, neglect, visual field}.
NYS-LAMS Score: ___/6 {droop ___, drift ___, speech ___, grip ___}.
BGL ___ {<60 treated per Metabolic block: ___, deficits [resolved → not a stroke alert, chart it / persist]}. Anticoagulated [Y ___ / N]. Recent surgery/trauma/GI bleed [___ / none reported]. Seizure at onset [Y / N].
Stroke alert called to ___ with LKW and NYS-LAMS. Destination: [NYS-LAMS 0-3: ___ {NYS stroke center} / NYS-LAMS 4-6: exclusions reviewed, ___ {thrombectomy-capable}], txp decision per ___ {protocol / med control Dr. ___}. {Westchester: passing a stroke center for a thrombectomy center needs NYS-LAMS 4 or higher, no exclusions, and online med control approval (Advisory 24-01).}
SBP ___ [maintained >120 / >220 or DBP >120: med control, orders ___]. {Keep SBP >120 or MAP >90. SBP >220 or DBP >120: call med control.} Head of stretcher ___. NPO.
Serial neuro: [unchanged / evolving: ___]. {Deficits resolving en route: documented as ___, alert NOT cancelled by EMS.}
Prenote update: ETA, deficits, LKW, family [following / contact ___ given to RN ___].

## 24. TEMPLATE: ACTIVE SHOOTER / VIOLENT INCIDENT
{Operational narrative. Clinical care per patient goes on that patient's PCR with the right block; this template is for the incident-role chart. RTF is regionalized and no county-level plan exists: default posture is staged until PD declares the scene, and this chart documents exactly that.}

35M___ [dispatched / self-dispatched per ___ / other…] to reported active shooter at ___. Staged at ___ {location} per [dispatch / IC / other…]. Scene declared [unsecured / secured / other…] by ___ {PD/IC}.
ICS: incident command ___, 35M___ assigned [staging / casualty collection point at ___ / treatment / transport / other…] by ___. Unified command [Y / N / other…]. MCI [declared, level ___ {add the MCI template} / not declared / other…].
Entry: [remained staged, no pt contact, released / entered warm zone with ___ {LE escort/RTF}, PPE ___].
Care rendered under [TECC/warm zone constraints]: ___ {hemorrhage control, airway positioning, rapid extraction; interventions deliberately deferred to CCP/cold zone: ___}. Pts moved to CCP.
Patients treated/transported by 35M___: ___ {triage tag #s; each gets own PCR, cross-referenced}.
Accountability: both crew accounted for. Released from incident by ___.

## 25. TEMPLATE: MCI
{Incident-role chart. Each transported pt still gets a PCR; abbreviated per MCI standard, cross-referenced by triage tag #.}

MCI declared by ___ for ___ {incident}, estimated ___ pts. Level ___ per ___.
35M___ arrived, assigned [triage / treatment / transport / staging / medical branch] by IC ___.
Triage system: START. Pts triaged by 35M___: ___ {counts by category: Red ___, Yellow ___, Green ___, Black ___}.
{Triage role:} Triage completed, counts reported to ___. No treatment during triage beyond [airway positioning / hemorrhage control] per START: ___ pts.
{Treatment role:} Treatment area, pts received ___, interventions ___ {by tag #}.
{Transport role:} Destinations coordinated with ___ {hospital/MedCom}: ___ {tag # → hospital, ordered by priority}. Hospital capacity confirmed via ___.
Pt(s) transported by 35M___: tag # ___, [category], ___ {one line of clinical course each; full detail in that pt's PCR}.
Documentation standard: abbreviated PCRs per regional MCI procedure, completed [during / after] incident; this narrative cross-references tag #s ___.
Released by ___. Demobilized, returned to service.

---

## 25a. EMT CHART LEVEL
{The builder has one switch at the top: Paramedic or EMT. This section is what the EMT side changes. Source: NYS Statewide BLS Protocols v26.2 and the Collaborative Protocols v26.3. ‡ marks a skill an EMT may use only if the agency is approved for it; the EMT sheet shows all of them. Agency and Westchester regional rules have not been checked against this list.}
{How to read an entry. "Left off" lines are not on the EMT sheet. A sentence written out here replaces the paramedic sentence in the same place. A given / withheld pair is split by a slash. A chart can be switched part way: nothing entered is erased, but a paramedic-only sentence is out of the narrative while the switch is on EMT. The builder shows each accepted sentence that gets other words, old and new, before the switch. Each is a proposal again until the medic accepts it.}

**Shell (§1)**
- Left off: IV access.
- *ALS request (EMT only, optional):* [ALS requested for ___ / ALS requested, not available, BLS txp begun / ALS not requested].
- *12-lead:* 12-lead [acquired and transmitted to ___. [STEMI confirmed by medical control, Dr. ___ / No STEMI per Dr. ___] / not acquired: ___]. {‡ Only if your agency is approved for it. Medical control reads it.}

**Disposition (pick one; replaces 1 and 2, the rest are shared)**
- *1) BLS transport:* Pt txp BLS to ___. Hospital notified via [cell / radio / smartphone app / other…]. [No pt changes throughout txp / other…]. Pt transferred to ED staff, report given to RN. 35M___ returned to service without further incident.
- *2) Transfer to ALS:* Pt care transferred to ___ {agency} ALS at ___ {scene, intercept point}, report given to paramedic. [Pt txp by ALS / ALS rode in with BLS unit / other…]. 35M___ returned to service without further incident.

**CARDIAC BLOCK (§2)**
- {Chest pain and other cardiac complaints. Reading and treating a rhythm is a paramedic skill: chart the pulse in Primary and the ALS request. A VAD or total artificial heart uses 2c.}
- Left off: R-sided 12-lead; Fentanyl; Norepi; Serial 12-lead; all of 2b. Cardiac / Dysrhythmia; in 2c, NS bolus and NTG (artificial heart).
- *NTG SL (own Rx):* Pt assisted with own prescribed NTG 0.4 mg SL x___, SBP ___ before each dose, pain ___ to ___/10. / NTG 0.4 mg SL withheld: ___ {SBP ≤120, no Rx of their own, phosphodiesterase-5 inhibitor within 48h}. {Pt's own Rx only. SBP >120 before each dose, 5 min apart, max 3; more only by medical control.}
- *Hypotension:* SBP ___, ___ {skin, mental status, cap refill}. Reassessed SBP ___.
- *STEMI escalation:* Not fired: No STEMI confirmed by medical control. Fired: STEMI confirmed by medical control on transmitted 12-lead.
- Same sentence, EMT note: *ASA:* {‡ Only if your agency is approved for it. Took ASA before arrival but dose uncertain: give and say why.}

**RESPIRATORY BLOCK (§3)**
- Left off: Dexamethasone; Mag sulfate; NTG; Nebulized epi; Needle decompression.
- *Presentation / vitals:* Pt [speaking full sentences / ___-word sentences / unable to speak], [tripod / supine / other…], [accessory muscle use / no accessory muscle use], [retractions / nasal flaring / pursed lips / no retractions, nasal flaring, or pursed lips] {any that apply}. RR ___, SpO2 ___% on [RA / other…]. L/S ___ {by field: clear, wheezes, rales, rhonchi, diminished, absent}.
- *Assisted with own Rx (EMT only, optional):* Pt assisted with own prescribed ___ {drug, dose, route, e.g. albuterol inhaler}, response ___.
- *Epi IM:* Epi [0.3 mg / child: ___ {0.15 mg if under 30 kg} mg] (1 mg/mL) IM x___ for severe distress per Dr. ___. / Epi withheld: ___. {‡ Medical control order needed for asthma. Child under 30 kg: 0.15 mg.}
- *Choking / airway clearance:* [Partial / complete] obstruction, pt [coughing effectively / unable to cough or speak / unresponsive] on arrival. [Back blows and abdominal thrusts / Back blows and chest thrusts / Abdominal thrusts / infant <1 yo: Chest thrusts and back blows] x___ by [bystander / crew]. Airway [patent after removal / other…]. Post-event L/S ___, SpO2 ___.
- *Reassessment:* Pt reassessed: [work of breathing improved / unchanged / worsening], RR ___, SpO2 ___, L/S ___.
- Same sentence, EMT note: *Albuterol / ipratropium:* {‡ Only if your agency is approved for it. Max 3 doses.} *CPAP:* {‡ Only if your agency is approved for it.} *CPAP:* {‡ Only if your agency is approved for it.}

**NEURO / AMS BLOCK (§4)**
- Left off: Midazolam.
- *Assisted with own Rx (EMT only, optional):* Pt assisted with own prescribed ___ {drug, dose, route, e.g. rectal diazepam}, response ___.
- *Syncope details:* Event [witnessed / unwitnessed], [prodrome ___ / no prodrome], [return to baseline / persistent ___]. Position at onset ___ {standing, seated, exertional, straining}. Orthostatics [___ supine to ___ standing / not obtained: ___]. Injuries from fall ___. {Exertional, cardiac Hx, or age >65: name it as the reason for the ALS request.}
- *Naloxone:* Naloxone ___ mg IN for RR ___ {only for respiratory insufficiency}, response ___. / Naloxone withheld: ___ {respirations adequate}. {‡ Unit dose, up to 4 mg IN. May repeat once after 5 min.}
- *Airway / trauma / sepsis:* Airway [self-maintained / NPA / OPA / positioned] {any that apply}. Trauma [none evident / ___]. Sepsis screen [negative / positive]. Post-ictal [Y / N].
- *Stroke escalation:* Not fired: Stroke screen negative on initial and reassessment, no focal deficit, LKW ___. Fired: Stroke screen POSITIVE, NYS-LAMS ___/6, LKW ___ per ___, stroke alert called to ___. [NYS-LAMS 0-3: NYS-designated stroke center ___. / NYS-LAMS 4-6: exclusion criteria reviewed ___, routed to thrombectomy-capable center ___.] {Westchester: passing a stroke center for a thrombectomy center needs NYS-LAMS 4 or higher, no exclusions, and online med control approval (Advisory 24-01).}
- Same sentence, EMT note: *BGL:* {BGL ‡ only if your agency is approved for it. SpO2 per activity log unless abnormal: ___.}

**TRAUMA GENERAL BLOCK (§5)**
- Left off: Fluids.
- *Analgesia:* Analgesia: [acetaminophen 1000 mg PO / child: acetaminophen ___ {15 mg/kg, max 1000 mg} mg PO], pain ___/10 to ___/10. / Analgesia withheld: ___ {pain controlled, SBP, AMS, pt declined}. {‡ Only if your agency is approved for it. PO only if pt can swallow. Acetaminophen: not if >650 mg in the last 4 h, liver disease or active hepatitis C, shock, or overdose.}

**TRAUMA MAJOR BLOCK (§6)**
- Left off: Needle decompression; NS bolus; TXA; Analgesia; Crush: fluids; Crush: sodium bicarb.
- *SpO2:* SpO2 ___.
- *Reassessment:* Pt reassessed: GCS ___, SBP ___, SpO2 ___, hemorrhage control [bleeding controlled / ___].
- Same sentence, EMT note: *Airway:* paramedic note left off. *Anticoagulated:* paramedic note left off. *Crush injury:* {VS every 5 min. Long entrapment: ask for ALS and an EMS physician. TQ before release is by med control.}

**TOX BLOCK (§7)**
- Left off: Titration principle; Not given after advanced airway; Sedation; Repeat sedation; Monitoring after sedation; CHEMPACK (the EMT sheet has Antidote auto-injectors); in Tricyclic / wide QRS, Monitor and Sodium bicarb; in Dystonic reaction, Diphenhydramine.
- *Vitals:* GCS ___ (E[spontaneous / to voice / to pain / none] V[oriented / confused / inappropriate words / incomprehensible sounds / none] M[obeys commands / localizes pain / withdraws from pain / abnormal flexion / abnormal extension / none]), pupils ___, RR ___, SpO2 ___, BGL ___, temp ___.
- *Airway:* Airway [self-maintained / NPA / OPA / BVM for RR ___].
- *Naloxone:* Naloxone ___ {given only for respiratory insufficiency or arrest; max 4 mg IN} mg IN by [bystander / PD / VAC / 35M___] for RR ___ {given only for respiratory insufficiency or arrest; max 4 mg IN}, response: [RR ___ to ___, GCS ___ to ___ / no response, repeat dose ___ mg]. / Naloxone withheld: ___ {respirations adequate, airway self-maintained}. {‡ Unit dose, up to 4 mg IN. May repeat once after 5 min.}
- *Response:* Response: ___.
- *Antidote auto-injectors:* Atropine ___ mg and pralidoxime ___ mg IM by auto-injector (CHEMPACK), repeated ___, secretions [drying / ___]. {Atropine first. Moderate (SLUDGEM): atropine 4 mg, pralidoxime 600 mg. Severe (plus resp distress, agitation, or confusion): atropine 6 mg, pralidoxime 1,800 mg. Add up the dose of every auto-injector. Child under 8: medical control before giving.}
- *CyanoKit (mutual aid):* CyanoKit requested from ___ (mutual aid), [given by ALS / not given: ___]. {Same note as the paramedic sheet.}
- *Reassessment:* Pt reassessed: GCS ___, RR ___, SpO2 ___.
- Same sentence, EMT note: *SpCO:* {‡ If available. No sx, >25%: high-flow O2 and txp. No sx, 12-25%: high-flow O2 for 30 min, then recheck. Any sx or pregnancy: txp. Ask med control about destination for >25%, LOC, AMS, or pregnancy.}

**METABOLIC / SEPSIS BLOCK (§8)**
- Left off: D10 redosed; ETCO2; NS / reassessed; NS bolus; Norepi.
- *Treatment:* Oral glucose ___ {15-30 g, able to swallow on command} g. {BGL <60, awake and able to swallow: 15-30 g. Not able to swallow: request ALS.}
- *Indicators:* Indicators: temp ___, HR ___, RR ___, [fever / chills / diaphoresis / new cough / urinary sx / new AMS / flushed / pallor / rash / mottling] {any that apply}.
- *Sepsis outcome:* [Sepsis screen negative. / Sepsis screen POSITIVE, alert called.]

**GENERALIZED MEDICAL BLOCK (§9)**
- Left off: Fluids.
- *Screens result:* Not fired: Screens negative for hypoglycemia, sepsis, and stroke; pt txp for ___. Fired: Screen POSITIVE for ___.
- *Hospice: comfort med:* Comfort med ___ given by caregiver, response ___. {The caregiver gives the comfort kit med. Ask for a paramedic if more is needed.}
- Same sentence, EMT note: *Fever med:* {‡ Only if your agency is approved for it. PO only if pt can swallow. Ibuprofen: not if >60, pregnant, on dialysis, on a blood thinner, actively bleeding, in shock or overdose, allergic to an NSAID or aspirin, or with CP or suspected ACS. Acetaminophen: not if >650 mg in the last 4 h, liver disease or active hepatitis C, shock, or overdose.}

**ABDOMINAL / GI BLOCK (§10)**
- Left off: NS bolus; Fentanyl analgesia.
- *Isopropyl pad:* Isopropyl pad self-inhalation for ___. / Isopropyl pad withheld: ___.

**ALLERGIC BLOCK (§11)**
- Left off: NS bolus; Diphenhydramine; Dexamethasone; Epi infusion.
- *Epi IM:* Epi [0.3 mg / child: ___ {0.15 mg if under 30 kg} mg] (1 mg/mL) IM x___, response: ___. / Epi withheld: ___ {criteria not met}. {‡ 0.3 mg, or 0.15 mg under 30 kg. May repeat once after 5 min.}
- *Assisted with own Rx (EMT only, optional):* Pt assisted with own prescribed ___ {drug, dose, route, e.g. epi auto-injector 0.3 mg IM}, response ___.
- Same sentence, EMT note: *Albuterol/ipratropium neb:* {‡ Only if your agency is approved for it. Max 3 doses.}

**BEHAVIORAL BLOCK (§12)**
- *Restraints:* Restraints [none / soft ___ points by ___, supine, PMS q___, reason: ___].

**BURNS / ELECTRICAL BLOCK (§13)**
- *Electrical entry/exit:* Entry ___, exit ___, [LOC / tetany / fall from ___] {any that apply}.
- *Eye irrigation:* Eye irrigated with NS, copious.
- *Hypothermia prevention:* Hypothermia prevention ___ {>10% BSA: dry dressings only, pt kept warm}.
- *PO analgesia:* Analgesia: [acetaminophen 1000 mg PO / ibuprofen 400 mg PO / child: acetaminophen ___ {15 mg/kg, max 1000 mg} mg PO / child: ibuprofen ___ {10 mg/kg, max 400 mg, >6 mo} mg PO], pain ___ to ___. / Analgesia withheld: ___. {‡ Only if your agency is approved for it. PO only if pt can swallow. Ibuprofen: not if >60, pregnant, on dialysis, on a blood thinner, actively bleeding, in shock or overdose, allergic to an NSAID or aspirin, or with CP or suspected ACS. Acetaminophen: not if >650 mg in the last 4 h, liver disease or active hepatitis C, shock, or overdose.}
- *CyanoKit (mutual aid):* CyanoKit requested from ___ (mutual aid), [given by ALS / not given: ___]. {Same note as the paramedic sheet.}
- *Escalation line:* Not fired: Airway patent and voice unchanged throughout. RED criteria: [none / MET ___]. Fired: airway involvement progressed. RED criteria: [none / MET ___].

**DOA BLOCK (§14)**
- Left off: ALS strip if used.
- *Obvious death criteria / MOLST:* [Obvious death criteria: ___ {ANY one, name what you saw: body decomposition / rigor mortis / dependent lividity / injury incompatible with life: ___ / submersion >1 hr} / Valid [MOLST / eMOLST / DNR] presented, verified by ___ {form location, signatures}] {any that apply}.

**ENVIRONMENTAL BLOCK (§15)**
- *Heat, AMS: active cooling:* Elevated skin temp with GCS ___ (E[spontaneous / to voice / to pain / none] V[oriented / confused / inappropriate words / incomprehensible sounds / none] M[obeys commands / localizes pain / withdraws from pain / abnormal flexion / abnormal extension / none]): active whole-body cooling initiated via ___ {in order of preference: ice/cold water immersion, TACO, cold dousing, cold-soaked towels + ice packs}, [continued until mental status returned / continued through txp].
- *Drowning: submersion, extrication, findings:* Submersion ___ min in ___ {water type/temp}, [witnessed / unwitnessed], extricated by ___ at ___. [Breathing on our arrival / resuscitated by ___]. L/S ___, SpO2 ___(. C-spine per criteria: ___).

**OB BLOCK (§17)**
- *Pre-eclampsia screen:* BP ___ [≥160/110 / 140-159 or 90-109 with: [severe headache / visual changes / RUQ or epigastric pain / none] {any that apply}]. [Screen negative / Screen positive for pre-eclampsia, ALS requested](. Eclampsia: pt seizing, ALS requested).
- *Postpartum hemorrhage:* Estimated blood loss ___, [firm fundus after massage / boggy]. Fundal massage performed.( Med control contacted for ___.) SBP ___ to ___.
- *Escalation line:* Not fired: Uncomplicated, mother and newborn stable. Destination [ED / L&D-capable ___ per ___]. Fired: [Postpartum hemorrhage: interventions above, hospital notified of unstable OB / Pre-eclampsia suspected, BP ___ on reassessment]. Destination [ED / L&D-capable ___ per ___].
- Same sentence, EMT note: *Presenting:* paramedic note left off.

**POLICE ASSIST BLOCK (§18)**
- Left off: LE blood draw.

**TRAUMA MINOR / MUSCULOSKELETAL BLOCK (§19)**
- *Eye:* Visual acuity [grossly intact / ___], [no globe injury evident / ___]. [Irrigation ___ / not indicated].
- *Analgesia:* Analgesia: [acetaminophen 1000 mg PO / ibuprofen 400 mg PO / child: acetaminophen ___ {15 mg/kg, max 1000 mg} mg PO / child: ibuprofen ___ {10 mg/kg, max 400 mg, >6 mo} mg PO / none, pain ___/10, pt declined]. {‡ Only if your agency is approved for it. PO only if pt can swallow. Ibuprofen: not if >60, pregnant, on dialysis, on a blood thinner, actively bleeding, in shock or overdose, allergic to an NSAID or aspirin, or with CP or suspected ACS. Acetaminophen: not if >650 mg in the last 4 h, liver disease or active hepatitis C, shock, or overdose.}

**Cardiac Arrest (Medical) (§20)**
- Left off: Defibrillation; Vascular access; Epinephrine doses; Antiarrhythmic (shockable); Magnesium (torsades/hypomag); NS bolus; Hyperkalemia treatment; Post-ROSC fluids; Post-ROSC pressor support; Post-ROSC sedation; ETCO2 at termination discussion.
- *AED:* AED applied, [shock advised, ___ shocks delivered / no shock advised].
- *Vector change:* AED pads moved to anterior/posterior after repeated shocks.
- *Airway management:* Airway: [OPA/NPA + BVM with O2 / iGel ___, placement confirmed by waveform capnography, ETCO2 ___]. {iGel ‡: cardiac arrest only, regionally approved, waveform capnography required.}
- *Post-iGel ventilation:* After iGel: continuous compressions, [8-10 / child: 20-30] breaths/min.
- *Reversible causes (H's & T's):* Reversible causes addressed: ___ {what was actually checked: BGL ___, hypoxia ___, hypothermia ___, tox ___}.
- *CyanoKit (mutual aid):* CyanoKit requested from ___ (mutual aid), [given by ALS / not given: ___]. {Same note as the paramedic sheet.}
- *AED checks q2min:* AED checks q2 min: ___.
- *ROSC pulses/BP:* ROSC: pulses at ___, BP ___.
- *Post-ROSC 12-lead:* 12-lead acquired and transmitted to ___. {‡ Only if your agency is approved for it.}
- *Equipment left in place:* Airway and pads left in place.
- Same sentence, EMT note: *BGL:* {‡ Only if your agency is approved for it.} *Med control TOR contact:* {EMT: termination only on a medical control order.}

**Traumatic Arrest Addendum (§20a)**
- Left off: Organized activity on initial ECG; Volume.
- *Trauma-specific interventions: hemorrhage control, pelvic binder, airway with c-spine:* Trauma-specific interventions, in order done: hemorrhage control ___ {TQ/packing, times}, pelvic binder ___, airway with c-spine ___.
- Same sentence, EMT note: *MOI:* paramedic note left off.

**STEMI (§21)**
- Left off: STEMI criteria; R-sided 12-lead (inferior); Hypotension treatment; Fentanyl for pain; Metoprolol (med control); Serial 12-lead.
- *STEMI alert called:* STEMI alert called to ___, confirmed by Dr. ___.
- *AED pads placed:* AED pads placed.
- *NTG (own Rx):* Pt assisted with own prescribed NTG 0.4 mg SL x___. / NTG withheld: ___ {SBP ≤120, no Rx of their own, phosphodiesterase-5 inhibitor within 48h}. {Pt's own Rx only. SBP >120 before each dose, 5 min apart, max 3; more only by medical control.}
- *Reassessed en route:* Reassessed en route q___: pain ___.
- Same sentence, EMT note: *ASA:* {‡ Only if your agency is approved for it.}

**Respiratory Arrest / Failure (§22)**
- Left off: Advanced airway; Sedation/analgesia for airway tolerance.
- *SpO2:* SpO2 ___.
- *Airway opened:* Airway opened [head-tilt chin-lift / jaw thrust], suctioned ___, [visible obstruction removed: ___ / clear].
- *Ventilation:* Ventilation rate ___, SpO2 ___ to ___. {Paramedic note left off.}

**Stroke / CVA (§23)**
- *SBP management:* SBP ___(, >220 or DBP >120: med control, orders ___). {SBP >220 or DBP >120: call med control.}

**Same at both levels:** NON-CLINICAL BLOCK (§16); Active Shooter / Violent Incident (§24); MCI (§25).

---

## 26. WORKED SAMPLE: 68 yo M chest pain, no STEMI
{Uses shell + 2a. This is what a finished narrative looks like once the notes are deleted.}

35M3 dispatched to a private residence in the Town of Cortlandt for a 68 yo M with chest pain. 35M3 responded emergency. 35M3 arrived on scene (Cortlandt Community VAC on location) and found 68 yo M pt seated on the edge of his bed, diaphoretic, clutching his chest, in moderate distress.
Pt + patent airway, + breathing w/ initial L/S clear bilaterally, strong, regular radial pulse, skin pale, cool, diaphoretic. Pt placed on NC 2 LPM by VAC prior to arrival, SpO2 96%.
Pt A&Ox4 (P, P, T, E), A, - LOC, and complaining of "pressure in the middle of my chest" x 45 min, onset at rest while watching TV. Pt states pain radiates to L arm and jaw, 7/10, worse than anything prior, with nausea and one episode of lightheadedness on standing. Wife states pt "looked gray" and took nothing prior to calling 911.
Pt PMHx HTN, hyperlipidemia, type 2 diabetes mellitus, ex-smoker quit 2015, no prior cardiac Hx. Meds per list, compliant. NKDA. Last oral intake dinner 1900. No MOLST.

Vitals as noted in emsCharts activity log, concerning for initial BP 152/90, HR 88, RR 20, SpO2 96% on 2 LPM, BGL 164.
12-lead acquired: NSR 88, normal axis, intervals WNL, nonspecific T-wave flattening in V5-V6, no ST elevation or depression, no reciprocal changes, transmitted.
IV 18g L AC.

Working impression ACS. DDx unstable angina vs NSTEMI vs aortic dissection vs PE.
Secondary assessment head-to-toe unremarkable except mild diaphoresis, resolved by 2230. Abd soft, non-tender. No pedal edema. Neuro grossly intact.

{The Cardiac block — the only one stacked on this call — is its own paragraph:}
Pt describes substernal chest pain, non-reproducible, non-pleuritic. Onset sudden, at rest. Provoked by nothing, relieved by nothing. Quality: pressure. Radiation: L arm and jaw. Severity 7/10. Began 45 min prior to arrival, constant. Equal radial pulses bilaterally, no calf tenderness, no recent immobility. Associated diaphoresis, N/V, and lightheadedness. Cardiac risk factors HTN, HLD, DM, former smoker, FHx father MI at 62.
ASA 324 mg PO administered at 2216.
NTG 0.4 mg SL x2 at 2217 and 2223, pain 7 to 3/10, BP 138/84 after second dose.
Fentanyl withheld: pain improved to 3/10 with NTG, pt declined further analgesia.
Serial 12-lead at 2228: unchanged.
STEMI criteria not met on serial 12-leads.

Pt reassessed en route at 2236: pain 2/10, skin warm and dry, SpO2 97% on 2 LPM. Remaining vitals per activity log.
Pt txp ALS to NYP-HVHC. Hospital notified via cell at 2233. No pt changes throughout txp. Pt transferred to ED staff, report given to RN ___. 35M3 returned to service without further incident.

---

## 27. OPEN ITEMS
- v0.8 incorporates your v0.7 answers: "Upon 35M# arrival" voice, mechanical CPR device line, NYS-LAMS as the sole documented stroke scale (Neuro block and Stroke template), TOR via med control contact at the ~20-min mark, postpartum hemorrhage line reflects no oxytocin (med control instead), Morgan Lens and oxymetazoline removed, Active Shooter template defaults to staged-until-declared with the no-county-plan reality noted.
- Resolved: START for MCI; monitor data attached for every pt assessed and/or treated (arrest code summary included).
- One caution on NYS-LAMS-only: the protocol names Cincinnati as the required scale, with regional scales in addition. Documenting NYS-LAMS alone still captures the same three findings plus grip, so a reviewer gets everything Cincinnati asks, but if CPRPS QA ever asks "where's the Cincinnati," the answer is "contained within the NYS-LAMS components." Your call stands; just know the argument.
- EMT level (§25a): which ‡ skills the EMTs' agency is approved for, and how an EMT unit writes its number in place of 35M___ (until then, "other…" in the unit list).
- Next: voice-consistency pass, then the quick-reference shift version (skeletons only, notes stripped).

---

## 27a. ABBREVIATIONS

Abbreviations kept in the standard's emitted text, for a reader without EMS background. Field ids and internal identifiers are not covered here — they aren't printed.

- **NYS-LAMS** — New York State Los Angeles Motor Scale (prehospital stroke severity screen)
- **PMS** — pulse, movement, sensation
- **DCAP-BTLS** — deformities, contusions, abrasions, punctures/penetrations, burns, tenderness, lacerations, swelling
- **SLUDGE** — salivation, lacrimation, urination, defecation, GI upset, emesis (cholinergic toxidrome)
- **SLUDGEM** — SLUDGE plus miosis (pinpoint pupils)
- **CHEMPACK** — federal nerve agent antidote stock, placed locally
- **VAD** — ventricular assist device
- **TECC** — Tactical Emergency Casualty Care
- **TOR** — termination of resuscitation
- **TQ** — tourniquet
- **ICS** — Incident Command System
- **RMA** — refusal of medical assistance
- **MOI** — mechanism of injury
- **LKW** — last known well
- **RED / YELLOW** — MCI triage categories (immediate / delayed)
- **START** — Simple Triage and Rapid Treatment (MCI triage method)
- **CCP** — casualty collection point
- **IC** — incident commander
- **MARCH** — massive hemorrhage, airway, respiration, circulation, hypothermia/head injury (trauma assessment sequence)
- **TXA** — tranexamic acid
- **TCP** — transcutaneous pacing
- **PEARL** — pupils equal and reactive to light
- **gtt** — drop/drip (IV flow rate)
- **OPQRST** — onset, provocation, quality, radiation, severity, time
- **NKDA** — no known drug allergies
- **ETCO2** — end-tidal carbon dioxide
- **GCS** — Glasgow Coma Scale
- **AMS** — altered mental status
- **VTL** — New York State Vehicle and Traffic Law

---

## 28. REVISION HISTORY

**v0.10 — 2026-09-03.** Version roll-up of the worksheet-fix pass (builder PRs #16–#20): nothing is written until the medic accepts it; sentences, fields, and blocks can be deleted and restored; grouped rows indent under their first row; twin sentences across stacked blocks are stated once; each block or template prints as its own paragraph; GCS, NYS-LAMS, and burn % BSA are scored components with computed totals; 26 abbreviations spelled out and canonical forms fixed. The dated v0.10 entries below record each ruling. Builder tag and DOC meta read v0.10.

**v0.10 — 2026-09-02.** Block-per-paragraph. The narrative is no longer four paragraphs with every block crowded into the third: the four shell paragraphs stay fixed, and each stacked block or template now prints as its own paragraph between the assessment paragraph and the disposition paragraph, in the order the blocks were stacked. Conventions (§Conventions) and the §1 [BLOCK SLOT] note restated accordingly — the slot marks where block content is authored, not where it prints, so the assessment paragraph now ends with Secondary and the blocks follow it. Worked sample (§26) respaced: the assessment paragraph now ends with Secondary, and the Cardiac block follows it as a paragraph of its own. Paragraph identity in the builder becomes a token rather than a number (`p1`–`p4` for the shell, the owner id for a box), so a sentence or box moved into a block's paragraph stays with that block; the `¶N` badge shows the printed position, and a box — being a paragraph itself — never adopts one when dragged. No version bump: nothing clinical changed.

**v0.9 — 2026-09-01.** Sync pass closing the SYNC DEBT between this MD and the builder's DOC (18 defaults-review changes had been applied to the DOC directly, MD trailing until now — 13 of them needed MD-side sync, listed below), plus three demotion rulings from the same review.
- Meds marked multi-select (`{any that apply}`).
- LOC moved to the shell A&Ox/mental-status sentence with full capture — `[+ LOC ~___ min / - LOC / unknown LOC]`, unconditional for every call type; the traumaGeneral MOI's own `LOC [Y ___ min / N / unknown]` line removed as redundant.
- DCAP-BTLS pill added ahead of the traumaGeneral injuries line.
- Posturing options: `[none / decorticate / decerebrate]`.
- Basilar skull fx signs: named multi-select options (fluid from L/R ear, halo sign, Battle sign, raccoon eyes; none exclusive by convention).
- Hemorrhage control reassessment: "holding" → "bleeding controlled".
- Abdominal exam: "rebound" → "rebound tenderness".
- Pupils: "equal" → "PEARL".
- Terminology: "CMS" → "PMS" (pulse, movement, sensation) at all 7 distal/splint/restraint sites; underlying field ids unchanged.
- Spinal motion restriction moved from Trauma General to the shell Primary line, conditional on traumaGeneral/traumaMinor/burns (Trauma Major keeps its own spinal motion restriction line in §6); Trauma Minor now cross-references the shell line instead of carrying none.
- Seizure duration: free-text minutes → `[<5 min / >5 min, ~___ min / status epilepticus]` pill.
- Seizure line reordered: witnessed, type, pattern, then duration.
- Ruling A (abdominal last oral intake): the block owns it — Abdominal's own last-oral-intake line stays, the shell's last oral intake line no longer auto-expands for abdominal (builder-side condition change; cardiac/metabolic unaffected).
- Ruling B (ACS serial 12-lead): demoted to optional, styled `{If performed:}` after the §2a Symptomatic HTN/Hypotension precedent.
- Ruling C (dysrhythmia pads): split out of the IV line into its own optional `{If performed:}` line; emitted wording unchanged when filled.
- Conventions: added the multi-select notation (`{any that apply}`, applied here and to the five pre-existing multi fields already in the doc) and the four-paragraph structure statement.
- Worked sample (§26): respaced to the four-paragraph model, A&Ox sentence updated to a real emission (`A, - LOC,`), meds sentence simplified to "Meds per list, compliant.", Associated list made a valid Oxford emission ("diaphoresis, N/V, and lightheadedness").

**v0.9 addendum — 2026-09-01.** Chronology ruling: paragraph membership and within-paragraph order are defaults the author may rearrange to match the actual flow of the call (Conventions updated). Builder v1 implements it as drag-and-drop — a grab handle on every sentence and block, per-call arrangement saved with the draft, ¶ badges marking anything moved out of its home paragraph, and a Reset order control restoring the defaults. Block-internal reordering follows the same principle the MARCH note in §6 already states: the narrative reads in the order you did it.

**v0.10 — 2026-09-02.** Twin-sentence ruling: two stacked blocks (or two arms of one fork) can each carry a sentence that says the same thing — analgesia withheld, a 12-lead, IV access, GCS restated after an escalation, an NS bolus, an epi infusion. Rather than print it twice, the first block in the chart states it and later blocks' copies are hidden by default, restorable by the medic if the finding actually differs call to call (Conventions updated). The builder's DOC carries the twin groups as `meta.twins`, keyed by the underlying line ids so the engine can suppress a later block's duplicate render. Grouping was done two ways: identical rendered skeletons (fills/choices replaced with a placeholder) across different blocks/templates, and fields joined by an existing escalation `carry` map (e.g. Trauma General's GCS carrying into Trauma Major's). Twenty-two groups identified this pass (all IV-access sentences form one group, as do all initial 12-lead sentences); two block-internal candidates (CPAP withheld in the Respiratory fork, sedation matched only by its withheld wording in Tox) were checked and excluded — the first because its fork can render only one arm at a time, the second because the matching skeleton was coincidental, not the same clinical sentence.

**v0.10 — 2026-09-02 (2).** Scored-field ruling: GCS (all three lines), NYS-LAMS, and burn % BSA are entered as their components — E/V/M, the four NYS-LAMS findings, and the rule-of-nines regions checked — with the builder computing and printing the total in the position the standard already prints it (Conventions updated). GCS's E/V/M and NYS-LAMS's droop/drift/grip become numbered-pill choices; NYS-LAMS speech stays a plain finding, uncounted, matching the existing total of ___/6. The burns line is reworded to surface the % BSA computed from rule-of-nines regions ahead of the parenthetical instead of a free-text guess by palm method; first-degree exclusion moves from the line's note into a note on the new % BSA total. No wording the standard prints elsewhere changes, and no version bump.

**v0.10 — 2026-09-03.** Abbreviation spell-out pass: 26 abbreviations that weren't self-evident to an outside reader were spelled out in full wherever they appear in emitted text, hints, labels, and notes (LMP, EBL, non-tender for NT, bilaterally for bilat, private medical doctor for PMD, postpartum hemorrhage for PPH, spinal motion restriction for SMR, creatine kinase-relevant, paroxysmal nocturnal dyspnea for PND, packs per day for ppd, phosphodiesterase-5 inhibitor for PDE-5, diabetes mellitus / type 2 diabetes mellitus for DM/DM2, Comprehensive Psychiatric Emergency Program-capable for CPEP-capable, Director of Community Services for DCS, Mental Hygiene Law for MHL, gestational diabetes mellitus for GDM, hyperlipidemia for HLD, last known alive for LKA, musculoskeletal for MSK, rupture of membranes for ROM, skin / mucous membranes for Skin/MM, disorder for d/o, suicidal / homicidal ideation for the SI/HI pairing, and last oral intake for LOI in this section). Behavioral "HI" alone now reads "homicidal ideation" ("SI" stands alone, unchanged); the glucometer over-range option ("BGL ___ [HI]") now reads "BGL ___ [High (over range)]". Four terms were canonicalized to one spelling throughout: LAMS/S-LAMS/NY S-LAMS → NYS-LAMS; lower-case standalone "hx" → "Hx" (PMHx/FHx untouched); "A+Ox"/"AOx" → "A&Ox"; "MOLST/DNR" → "DNR/MOLST"; NYP-Hudson Valley → NYP-HVHC. "II" (Mobitz type II, Level I/II trauma center) and "CMS"/"PMS" needed no change — already in full or already correct per the prior ruling. New §27a Abbreviations appendix added, listing ~25 abbreviations kept as-is with one-line expansions. No wording change beyond these substitutions; no version bump.

**v0.11 — 2026-09-06.** Field Ledger review applied (first pass: shell, cardiac, active shooter, dispositions). 57 blanks removed, almost all intervention timestamps that already live in the emsCharts activity log; with them went three payload-only clauses (ACS suspected etiology, ACS IV fluids/bolus, lidocaine dose). One line removed: last menstrual period. Option lists tightened on 12 choices: "concerning for" → "unstable", "UNSTABLE" → "unstable", "focused" → "focused exam", "head-to-toe" → "head-to-toe exam", "repeated" → "unconverted"; dropped "refuses" (bare), "rate change", "Pt contact made", "warm zone established at ___". Seven fields changed control (free text ↔ pills/chips): card_acs_riskfactors, sh_lung_sounds, sh_pulse_status, sh_molst_detail, card_brady_tcp_confirm, card_narrow_irreg_drug, card_wide_stable_drug. "other…" escape toggled on 26 choices; 7 hints rewritten to Alex's wording. Worksheet-only: question-style labels on 20 fields (`q` property, narrative unaffected) and 22 pre-selected defaults. Version bump to v0.11: structural DOC change.

**v0.12 — 2026-09-06.** Clock-time inputs removed across every remaining category and template: 259 blanks deleted (ids ending `_time`, `_t1`–`_t5`, `_time_val`, and the unmasked epi/defib/ROSC/STEMI-identified/call-time stamps), all timestamps of EMS actions or observations that already live in the emsCharts activity log. Kept: history facts reported by others (last known well, symptom onset, time of injury, exposure time, witnessed-arrest time, "found at," "last seen at baseline," pre-EMS epi-pen/antipyretic use) and durations/intervals (q___ min, ___ min apart, downtime, submersion minutes, LOC minutes, APGAR 1/5). Sentences tidied by dropping the "at ___" phrase; a line whose only blank was the time stays as a fixed sentence (e.g. "ASA 324 mg chewed administered."). Seven lines hand-repaired after the automated pass: ca_tor_medcontrol, sh_medcontrol_line, ob_pph, ob_delivery, doa_found, brn_dressings, brn_eye. 67 option labels regenerated across 47 lines; 6 stale carry entries removed. Builder: HHMM mask and soft clock validation removed. Dose-count blanks added where the removed timestamps carried the count: ca_epi_count, alg_epi_count, resp_ra_epi_count (x___, no default). Version bump to v0.12: structural DOC change.

**v0.13 — 2026-09-06.** Initial 12-lead and IV access hoisted out of per-block sentences into two new optional sentences in the shell Assessment paragraph (vitals paragraph): `sh_12lead_line` and `sh_iv_line`. Neither carries a proposed default — not every pt gets a 12-lead or IV — so an untouched sentence emits nothing and raises no open item, exactly like any other optional line.
- Block copies of the generic 12-lead-acquired sentence removed outright (now redundant with the shell sentence): `resp_chf_12l`, `tox_12lead`, `met_dka_12lead`, `gen_labs_12lead`, `gen_screen_12lead`, `abd_12lead`. `card_acs_12l` keeps only its R-sided-12-lead content, now its own optional sentence ("inferior changes only"); its old "12-lead acquired…transmitted" clause is gone with it.
- Block copies of the generic IV-access sentence removed outright: `card_acs_iv`, `card_dys_iv`, `gen_iv`, `st_iv`, `cva_iv`, `met_sep_iv`, `trm_circ_access`. The same clause trimmed out of lines that combine IV access with block-specific content, leaving the rest of each sentence unchanged: `trg_iv` (now just the Fluids choice, relabeled "Fluids"), `met_dka_iv`, `abd_iv`, `alg_iv`, `brn_iv`, `neur_iv_reassess` (relabeled "Reassessment"). `brn_iv`'s "x [1 / 2]" IV-line-count choice (`brn_iv_lines`) went with it, including its DEFAULTS preselect.
- `card_dys_monitor` drops its "12-lead confirms ___" clause (relabeled "Monitor") — now covered by the shell sentence. `brn_electrical` drops its trailing "12-lead: ___" clause the same way (relabeled "Electrical entry/exit, monitor"); the monitor rhythm stays. Worksheet labels on the trimmed IV lines now name what is left: `met_dka_iv` "NS / reassessed", `abd_iv` and `alg_iv` "NS bolus", `brn_iv` "NS bolus, hypothermia prevention".
- STEMI stacks after Cardiac 2a instead of replacing it from the moment criteria fire (template intro and the matching §21 note reworded). Its initial-12-lead line rewords to "STEMI criteria on 12-lead: …" (relabeled "STEMI criteria"; fields unchanged). The 2a escalation line's fired text drops the criteria detail and alert destination — that's now stated once, in the STEMI template itself — down to "STEMI criteria MET on 12-lead." This is a real behavior change, not just wording: `card_acs_esc`'s carry to `st_alert_dest` is removed, so firing the escalation no longer prefills the STEMI template's alert-destination field.
- Twin groups reshaped for the new shape (Conventions bullet reworded to match — earliest-carrier-states-it, not always "the first block"): `twelve-lead` and `twelve-lead-not-indicated` removed (every member is now either the single shell sentence or deleted outright). `iv` now pairs the shell IV sentence with the Cardiac Arrest template's access line (`sh_iv_line`, `ca_access`). `ntg-withheld` renamed `ntg` and gains `card_acs_ntg` (2a's own NTG line, previously ungrouped). New groups for sentences 2a and STEMI now both carry once STEMI stacks instead of replaces: `rsided-12lead` (`card_acs_12l`, `st_rsided_12lead`), `asa` (`card_acs_asa`, `st_asa`), `hypotension-bolus` (`card_acs_hypo`, `st_hypotension_tx`), `pads` (`card_dys_pads`, `st_pads`), `reassessed-en-route` (`sh_reassess_line`, `st_reassess`).
- Worked sample (§26) respaced: the 12-lead and IV sentences move out of the Cardiac paragraph into the vitals paragraph, phrased per the new shell sentences ("12-lead acquired: …, transmitted." / "IV 18g L AC."); the stale, DOC-unbacked "Fluids none." clause and the "at 2220, saline lock" detail are dropped with the move.
- Builder: the worksheet's twin-suppression rule changes from first-in-chart-wins to claim-by-position, so a sentence hoisted to the shell is unambiguously the earliest carrier regardless of which stacked block a medic fills in first — shipped in the paired engine PR, not this one. Version bump to v0.13: structural DOC change.

**v0.13 — 2026-10-16.** Copy-gate ruling, from a design review that found the builder could show a clean Copy on an incomplete or self-contradicting chart. Three rules (Conventions updated):
- Picking a disposition puts its sentence in play. Its blanks and proposals become open items, so picking ALS transport no longer clears the gate while no disposition sentence prints.
- A proposal the medic has not accepted is copied as `___`, never as its text. This holds when Copy is forced past open items and when the narrative is edited by hand (Polish); Polish starts from the same `___` text and its gate counts what is still blank. The preview may still show the proposal faintly; only the copied text changes.
- A twin is suppressed only while an earlier copy actually prints. An earlier copy that is untouched, set to omit, or deleted no longer claims the sentence, so the later copy stays in its box and prints. This narrows the v0.13 claim-by-position rule (a stacked box no longer claims a sentence the instant it is stacked); order among copies that do print is unchanged.
No DOC data changes and no version bump: these are builder behavior rulings, shipped in the paired engine PR.

**v0.13 — 2026-10-18.** Three builder rulings after the second design review:
- An escalation whose template is already stacked proposes its fired sentence, never the "not met" one, and firing it does not offer to add the template again. Cardiac 2a with STEMI stacked from the menu no longer proposes "STEMI criteria not met on serial 12-leads." next to "STEMI identified." The same holds for every block's escalation line and its template. Nothing prints until the medic accepts it.
- A picked disposition's defaults (notify method "cell", "No pt changes throughout txp") are proposals the medic accepts with Return, like every other default. Only its fields without a default are blanks to fill. This refines the 2026-10-16 disposition-in-play rule: proposals still count as open items until accepted.
- In Polish, Copy also asks first when no disposition is picked, not only when `___` is left in the text.
No DOC data change and no version bump.

**v0.13 — 2026-10-26.** PCR-07: removed a personal name from the §26 worked sample ("report given to RN ___"). Wording-only, no DOC data change and no version bump.

**v0.14 — 2026-12-22.** Four additions after a comparison with an outside documentation study guide ("Bombproof Narratives", SurePush). Ruling by A. Vergo, 2026-12-22: the consent sentence prints only when consent is not ordinary.
- Shell, Mental status / CC / History: new optional language and interpreter sentence after the history sentence (`sh_language_line`).
- Shell, Mental status / CC / History: new optional consent sentence after the allergies sentence, for implied consent, consent by another person, and a minor (`sh_consent_line`). An ordinary consent prints nothing.
- Disposition 5, RMA for a pt under 18 (`rmaMinor`, `d_rmam_line`): the parent or guardian refuses, shows capacity, and signs. Disposition 4 is unchanged except for the interpreter note. The standard now has five dispositions.
- Conventions: late entry rule for a signed or locked chart. Rule only, no builder field.
- Not yet checked against agency policy: the term "health care proxy", the emancipated minor case, the emsCharts name for a late entry, and the high-risk criteria for a minor.

**v0.15 — 2026-12-23.** The four v0.14 items left unchecked, now checked against NYS sources. Ruling by A. Vergo, 2026-12-23. This closes the "Not yet checked" line under v0.14.
- Consent sentence (`sh_consent_line`): "health care proxy" is now "health care agent". The proxy is the document and the agent is the person (Public Health Law §2980; NYS Collaborative Protocols v26.3, Advance Directives). "Guardian" is now "court-appointed guardian". Spouse is removed: the state protocol names only the health care agent for a pt without capacity. With only a spouse present, use the implied consent choice.
- Disposition 5 (`d_rmam_line`), note: an emancipated minor uses disposition 4, with the basis charted (Public Health Law §2504; NYS EMS Policy 99-09). With no guardian reached in person or by phone, the pt can't refuse and is treated and transported under implied consent (v26.3, Refusal of Medical Attention).
- Disposition 5, high-risk criteria: added age <2 months, fever if <8 weeks old, and BRUE/ALTE (v26.3). "Abnormal vitals for age" stays in place of the state list's single set of vital sign limits.
- Conventions: a late entry is made with the emsCharts addendum feature (emsCharts New User Handbook, 2012).
- Closed 2026-12-23 by A. Vergo: "addendum" is the right emsCharts term, used only when addendum paperwork is needed. The checks on minor high-risk criteria and an agency refusal policy for minors were dropped; the wording stays.

**v0.16 — 2026-12-23.** Child doses. Ruling by A. Vergo, 2026-12-23: child choices everywhere the standard prints a fixed adult dose, plus a croup line. Source: NYS Collaborative Protocols v26.3 (eff. 12/1/26), pediatric protocols.
- Conventions: the `child:` choice, for a pt who has not reached their 15th birthday (v26.3, Pediatric Definition). A dose that is not a standing order for a child says "med control" in its note.
- Child choice added next to the adult dose: Cardiac 2b (atropine, adenosine, cardioversion, sedation, amiodarone), Respiratory (epi, dexamethasone, mag), Neuro (midazolam), Trauma General and Minor (acetaminophen, ketorolac, ibuprofen), Trauma Major, Sepsis, Allergic, Burns and Heat (NS bolus), Tox (ketamine), Metabolic (glucagon), Allergic (epi, diphenhydramine, dexamethasone), Cardiac Arrest (epi, amiodarone, NS, ventilation rate), Respiratory Arrest (ventilation rate), Choking (infant technique).
- Child limit added as a note where the dose was already a blank: fentanyl, morphine, D10, ondansetron, atropine for organophosphates, midazolam for agitation, defibrillation, NS for hyperglycemia and trauma, epi infusion, and sedation after an airway.
- New lines: child epi in Bradycardia (`card_brady_child_epi`), and a Croup / stridor pathway in Respiratory (`resp_crp_exam`, `resp_crp_epi`, `resp_crp_dex`).
- Second ruling by A. Vergo, 2026-12-23: child dosing appears only when the age is pediatric, and the weight and/or Broselow tape color is then charted. The builder reads the age blank: under 15 is a child; a blank age is an adult; months, weeks and days are understood.
- Child under 15: child choices, notes and lines appear. The doses that are fixed for an adult become a pick with nothing preselected, and amiodarone is no longer proposed for stable wide-complex tachycardia.
- Everyone else: the sheet and the wording are as in v0.15, with no extra pick. One exception: the arrest NS bolus sentence, which the builder could not print before, now prints once it is added.
- New lines after Dispatch: `sh_child_weight` and `sh_child_broselow`. Weight does not calculate a dose.
- If the age is corrected to 15 or over after a child dose, weight or color was charted, that entry stays until it is cleared.
- "Max" on child acetaminophen, ketorolac and ibuprofen is the adult dose, per the v26.3 rule that the adult dose is the child maximum.
- Still adult only: ACS, STEMI, CHF, diltiazem, metoprolol, norepinephrine, TXA, arrest mag and calcium, and post-ROSC pressors.
- Third ruling by A. Vergo, 2026-12-23: fix all 10 conflicts with v26.3 found in the 2026-12-23 review. The protocol version line moves to v26.3 (eff. 12/1/26). Page numbers are from v26.3.
  1. ACS NTG withheld: SBP ≤120 **and** MAP ≤90, was "or" (p. 58, 64).
  2. ACS hypotension: norepi is a standing order after the bolus if unstable or in pulmonary edema. New line `card_acs_norepi`; the med control note is gone (p. 68).
  3. Postpartum hemorrhage: TXA 1 g over 10 min, second 1 g after 30 min, on standing order (p. 102). `ob_txa_dose` retired for the choice `ob_txa_regimen`.
  4. Stable irregular narrow-complex: diltiazem or metoprolol, pick one (p. 53, 54).
  5. Stable wide-complex: amiodarone or lidocaine, pick one. The lidocaine dose blank is back, 1.5 mg/kg; this replaces its removal in v0.11 (p. 55).
  6. Arrest NS bolus: no longer labeled PEA/asystole only (p. 22, 27). The line id is unchanged.
  7. RED criteria: SBP limit for ages 0-9, HR > SBP from age 10, respiratory distress, chest wall deformity (p. 151).
  8. Cold: the state's four levels, plus active rewarming (p. 75).
  9. Choking: back blows added, per current AHA (p. 31). An adult chart now picks the technique.
  10. Activated charcoal: "given" removed, since v26.3 does not list it.
- Fourth ruling by A. Vergo, 2026-12-23:
  - Optional sentences with no blank now print once added with "+ add detail": `ca_mag`, `ca_hyperk_tx`, `brn_eye`, `gen_fever_sepsis_ref`, `gen_htn_neuro`. Before, the builder could never print them. The sentence's × takes one back off. The eye sentence now opens with "Eye", so it reads alone.
  - Tox: "Pt advised naloxone wears off before the opioid does;" restores the words lost in v0.12.
  - The agency does not carry activated charcoal, so "given" stays out.
- To close two risks from printing those sentences, 2026-12-23. The first follows the ruling that child dosing goes by age; the second was not ruled on by A. Vergo, so change it if you disagree.
  - Arrest hyperkalemia and magnesium: for a child, the adult doses are not offered at all. Hyperkalemia gives a bicarb blank, 1 mEq/kg by med control (v26.3, p. 24; no calcium listed). Magnesium gives a blank by med control, since v26.3 lists no child arrest dose. If the age changes to a child after the adult sentence was added, it comes off the chart.
  - Burns, eye: tetracaine is a choice, given or not given, with neither preselected.
- Still open from the review: the omissions (A-O).

**v0.16 — 2026-12-23 (2).** Spelling fix in the builder: the first DNR/MOLST status option (`sh_molst_detail`) now reads "DNR/MOLST present, and verified". It read "DNR/Moslt present, and verfied" since v0.11. The §1 text names the DNR/MOLST status but does not list the options, so no standard wording changes. No version bump.

**v0.16 — 2026-12-23 (3).** Section order: the shell is a default order, no longer a fixed frame. Asked for by A. Vergo, 2026-12-23. This replaces the part of the v0.10 block-per-paragraph ruling that kept the four shell paragraphs fixed and every block between the third and the fourth.
- Whole shell sections move the way blocks do, Disposition included, and the narrative prints in the new order (Conventions updated).
- A section moved away from the one it shares a paragraph with prints as its own paragraph. Sentences inside a section move with it.
- A block moved above or below a shell section now prints there. Before, it always printed between the assessment and disposition paragraphs.
- Nothing changes on a chart nobody rearranges: same order, same four paragraphs, same wording. Reset order restores the default. No version bump.

**v0.17 — 2026-12-23.** Input cues and print fixes. A. Vergo asked for every input to be read against the sentence it prints, answered 44 questions, and approved 25 print fixes, 2026-12-23.
- Cues: every blank and choice in the builder now has a written cue (Conventions). Before, 43 of 1,319 had one. Cues never print.
- Primary: pulse strength is a choice (bounding, strong, weak, absent). The pulse prints in full words. IRR is irregularly irregular; IR is irregular. Lung sounds read "clear bilaterally".
- History: DNR/MOLST "not present" is now "reported, not seen". Secondary has a "no abnormal findings" choice.
- NTG (ACS, STEMI): the SBP before each dose is no longer in the sentence; it is in the activity log. NTG (CHF): tabs each round, plus number of rounds.
- Norepi and epi infusion: "titrated to" is the final rate, with mcg/min printed.
- Cardiac 2b: the spare blank after the sedation dose is gone. Wide-complex repeat shocks chart the 2nd and 3rd energy and the resulting rhythm. The 12 mg adenosine sentence prints only if given.
- Nebs: the number is the total given.
- NYS-LAMS positive: each deficit is charted on its own, with side, and speech by type.
- Trauma: pupils once in Trauma Major (PEARL or unequal); trauma center once, at the end; C-spine line for hanging is precautions; second TQ has its own site.
- Fluids (Trauma General, DKA, Abdominal, Allergic, Burns): reassessed SBP and L/S, as two blanks.
- Tox: DuoDote/pralidoxime removed, not carried. Monitoring after sedation charts any change or problem.
- Sepsis: the source is asked once. Metabolic closing lines print only for the pathway worked; DKA has its own (`met_dka_outcome`), and so does sepsis (`met_sep_outcome`).
- Anaphylaxis: only the criteria this pt met. Burns: total % BSA is typed, the region list is gone. OB: prenatal care is Y or N.
- DOA: obvious death criteria, a valid directive, or both. Hospice or MD contact has a time and a name.
- Police blood draw: the policy choice cites NYS EMS Policy Statement 11-01 (VTL §1194). Added "no obvious need for care, called for blood draw only", since item 5 of that policy says not to offer care or transport on such a call. Ruling by A. Vergo, 2026-12-23.
- Arrest: bystander CPR start time; ROSC time; unit number in "Upon 35M___ arrival". The TOR sentence in the traumatic addendum is removed.
- Removed as duplicates: the working impression in Generalized Medical, and the typed unit number in Non-clinical.
- Directions to the medic no longer print. The escalation buttons in the builder are unchanged.
- "None" now prints with what is absent. Fentanyl asks the route in every block. Missing periods, stray spaces and lower-case sentence starts are fixed.

**v0.18 — 2026-12-23.** OPQRST split. Asked for by A. Vergo, 2026-12-23: "Break OPQRST into individual sections."
- ACS and Abdominal, the two places that put all of OPQRST in one blank, now ask for each part on its own: onset (sudden or gradual, activity), provoked and relieved, quality, radiation, severity, and time (when it began, constant or intermittent).
- The first blank keeps its id (`card_acs_desc`, `abd_pain_desc`) and now holds the complaint and location only.
- The option lists are Claude's draft; every list but sudden/gradual and constant/intermittent also takes a typed answer.

**v0.19 — 2026-12-23.** Third adenosine dose. Asked for by A. Vergo, 2026-12-23: "There is a 3rd dose, 12mg adenosine if the 6 & 12 does not work."
- Cardiac 2b, stable regular narrow complex: a third dose, 12 mg, with its own result. It prints only if given.
- v26.3 gives 6 mg, then 12 mg, on standing order. "Additional Adenosine" is a medical control option, so the sentence names the ordering physician.

**v0.20 — 2026-12-23.** GCS components. Ruling by A. Vergo, 2026-12-23: "First GCS only."
- The first GCS in Tox (vitals), Metabolic (hypoglycemia, AMS) and Environmental (heat, AMS) is entered as E, V and M, and the total adds itself up, as Neuro and both Trauma blocks already do.
- Rechecks and before/after scores stay one typed number.

**v0.21 — 2026-12-23.** Dispositions. Asked for by A. Vergo in the cue review, 2026-12-23.
- Transport BLS: the "Pt [stable / unchanged] at time of release" sentence is removed (`d_bls_status`).
- Cancelled: the reason and the "No pt contact made" sentence are removed (`d_cxl_reason`, `d_cxl_contact`).
- Cues reworded: ALS "Hospital notified via"; RMA "What assessments or treatments pt refuses".

**v0.22 — 2026-12-24.** EMT chart level. Ruling by A. Vergo: one builder with a switch at the top, no separate EMT file or link. The state protocols decide where the split falls (Statewide BLS v26.2, Collaborative v26.3); it falls inside the blocks, so §25a lists it line by line. Nothing in §§1–25 is reworded and the paramedic chart prints exactly as in v0.21.
- Two dispositions are EMT only: BLS transport, and Transfer to ALS. They replace ALS transport and Transport BLS on the EMT side. Cancelled and both RMAs are shared.
- New EMT-only sentences: ALS request (shell), and "Pt assisted with own prescribed ___" (reactive airway, seizure, allergic), and Fever med (General Medical).
- An EMT chart does not read a 12-lead or a rhythm. The 12-lead is acquired and transmitted, and medical control reads it. The arrest template charts the AED instead of the rhythm and joules, and termination is only on a medical control order.
- ETCO2 blanks are off the EMT sheet except with an iGel.
- Drafting choices, not rulings: every ‡ skill is shown; NYS-LAMS stays the only stroke scale; AEMT and critical care levels are not covered; a new page opens on Paramedic, and New call keeps the level in use.

**v0.23 — 2026-12-24.** Design review of the builder: the 11 findings that could print something the medic did not chart, or lose something the medic did. Ruling by A. Vergo: fix all 11, with these three wordings.
- Fixed sentences (ruling): a sentence with no blank in it waits for the medic's Return like every other proposal. Before, adding a template printed them at once ("Obvious death criteria reviewed: not met."). Charts already open when the page updates keep the ones they were printing.
- RMA (ruling): the sentence prints the A&Ox charted in the mental status line, no longer a fixed "A&Ox4". Under 4, Copy asks once to check capacity.
- Cardiac / ACS escalation (ruling): the not-met wording is "STEMI criteria not met on 12-lead." It reads "on serial 12-leads" only when the Serial 12-lead sentence is charted. The EMT wording in §25a is unchanged.
- Return on a choice with nothing proposed no longer takes the first button (it charted pt sex M, and ALS transport). It leaves the choice open and moves on.
- Deleting a field takes its own label, unit, and lead-in, never a neighbor's. Where no clean cut exists the place stays as `___`.
- Each section and the Copy button show how many questions are not answered. It is a count only; it does not hold up Copy.
- An escalation already answered "not fired" is asked again when its template is added later.
- Changing the category replaces only the block the category brought in. Blocks added by hand stay. If the outgoing block holds answers, the builder asks: cancel, keep both, or replace.
- Polish: when the worksheet changes after the text was edited by hand, the page says so until the text is re-synced, and Copy asks once.
- DOA: with no criteria and no directive charted, the determination is an open item, also in Polish.
- Shift+Backspace in a blank with text in it edits the text. It deletes the field only when the blank is empty.

**v0.24 — 2026-12-24.** Copy, save and New call in the builder (design review items 12 to 20 and 43). Approved by A. Vergo, 2026-12-24. No sentence in this standard changes, and every chart prints as in v0.23.
- Copy does nothing on a chart with no text, and says "Nothing to copy yet". Before, it emptied the clipboard.
- A held Return no longer answers Copy's own "press again" question, and leaving the button resets that question.
- A failed copy stays on the button until the next try or the next edit.
- Polish: one blank line copies as one, not two.
- A refresh keeps the last half second of typing. The browser asks before the page closes or refreshes while a chart is not copied.
- New call names every chart it will wipe and says which are not copied. It keeps the unit number, and the cursor goes to the first field.

**v0.25 — 2026-12-24.** Design review of the builder, second build: answers that disagree (findings 21, 22, 23, 25, 26, 27, 44, 45, 54, 55). Ruling by A. Vergo: build it as planned. The builder flags a conflict and leaves the choice to the medic. No sentence in §§1–25 is reworded.
- Flags, each written under its row and asked about once at Copy: the list is in Conventions.
- Pulse row: picking "-" takes off "+" and the rhythm, and picking "+" or a rhythm takes off "-". Only one rhythm stays. Strength and the pulse row are two questions, so there a conflict is flagged, not changed.
- Cancelled: with an assessment or care already charted, the builder asks "was there pt contact?" before it takes the assessment out.
- A unit set to "other" and left blank prints `___` and is an open item.
- An escalation that fired comes back with its block when the block is taken off and added again.
- Infant charts are "Infant 1", "Infant 2", and each can be removed. They open with the dispatch details and no OB block. The APGAR scores stay in the mother's OB block.
- A final period typed into a blank no longer prints twice.
- Drafting choices, not rulings: disposition 4 with an age under 18 is flagged too, with emancipation named as the exception; blocks that chart a call or a role (Non-Clinical, Police Assist, Active Shooter, MCI) never count as care on a cancelled call.

**v0.26 — 2026-12-24.** Working the sheet in the builder (design review findings 30 to 35, 37, 38, 41, 42, 50 to 53 and 57, and two keyboard leftovers). Approved by A. Vergo, 2026-12-24. No sentence in this standard changes, and every chart prints as in v0.25.
- Undo: Cmd+Z steps back through every change to the chart, and Shift+Cmd+Z goes forward. The steps are kept only while the page is open, are never saved, and New call erases them.
- Copy and the counts stay on screen, also in a narrow window. The top bar no longer covers the narrative, and the block and template menus stay inside the window.
- A row no longer grows under the cursor unless its buttons need a second line. A blank for a sentence takes the whole row.
- A blank not reached yet shows a dash, or `___` where the sentence needs it. Its hint shows when the cursor is on it. The key hints name only keys that work there.
- A letter moves to the button it begins, and M, F, Y and N pick at once. Where a typed answer is allowed, letters that match no button become that answer.
- The open count is a button that goes to the next open item. In Polish it selects the next `___`.
- The block and template menus can be searched by name or by call type, and mark what is already on the chart.
- Changing the worksheet in Polish no longer opens a card. The banner and the Copy button still say the worksheet changed.
- Pop-up questions close on any click outside them, and Tab stays inside them. Typing "other" in the Unit list no longer leaves letters in the unit box.
- Drafting choices, not rulings: the letter keys pick and search as above; a removed infant chart can be brought back with undo, so its question no longer says "cannot be undone".

**v0.28 — 2026-12-24.** Missing protocol lines (Build 3), from the full check against Collaborative v26.3 and Statewide BLS v26.2. Asked for by A. Vergo, 2026-12-24 ("start 3 as well").
- Ruling by A. Vergo: CyanoKit "is available mutual aid". One optional sentence in Tox (CO), Burns, and Cardiac Arrest says it was requested from mutual aid and who gave it. It prints once if two of those are stacked.
- New lines: a repeat amiodarone dose in arrest; repeat sedation; atropine route and CHEMPACK; Tricyclic / wide QRS and Dystonic reaction in Tox; repeat fluids and lung sounds in postpartum hemorrhage; crush injury (three lines); suspected child abuse; 2c VAD / artificial heart; amputation; hospice (three lines).
- Fever med is now on the paramedic sheet too. Before, only the EMT sheet had it.
- Notes only, nothing prints: limits for ibuprofen, ketorolac, and acetaminophen; the Westchester rule for passing a stroke center (Advisory 24-01); and the smaller dose limits and reminders from the check.
- Left out: gap C of the check. Croup (gap N) was already in.
- Claude's choices, not rulings by A. Vergo: the wording of every new sentence; amputation in Trauma General as well as Trauma Major; the child abuse line offered under age 18 (child doses stay under 15); 2c as its own sub-block; the atropine route choice; fever med on both levels.
- Every sentence not named here prints as before.

**v0.29 — 2026-12-24.** Design review of the builder, build 5: colors and screen reader support (findings 46 to 49 and 58 to 64). Approved by A. Vergo, 2026-12-24. No wording, option, or default changes; every chart prints as before.
- Colors: the "withheld" pill, hovered labels, and the green, amber, and red button borders now meet the contrast rules in DESIGN.md. Every color on the page is listed there.
- Screen reader: every field and button has its own name, on/off buttons report their state, and copy results and changes in the open count are read out.
- Escalation card: the arrow keys choose between blocks when there is more than one.
- Finding 56 (focus hidden under the top bar) could not be repeated, so nothing was changed for it.

**v0.30 — 2026-12-24.** Pen blue in the builder. Approved by A. Vergo, 2026-12-24. No wording, option, or default changes; every chart prints as before.
- An accent color is now allowed. Pen blue marks the top bar, section names, accepted answers, picks, the row in use, and Copy. The narrative stays black.
- A fired escalation's sentence is red in the preview, as it already was on the worksheet.
- "+ add detail" is grey, so green text on a sentence means a treatment given.

**v0.31 — 2026-12-24.** Larger type in the builder. Approved by A. Vergo, 2026-12-24. No wording, option, or default changes; every chart prints as before.
- The page uses five text sizes (12, 13, 14, 16, and 20 px) in place of 11. The smallest text goes from 10 to 12 px and the narrative from 14.5 to 16 px.
- The label column is wider, so nearly every label holds one line.

**v0.32 — 2026-12-24.** Shorter worksheet. Approved by A. Vergo, 2026-12-24. No wording, option, or default changes; every chart prints as before.
- An unused optional sentence is one small button with its name ("+ Norepi") in place of a full "+ add detail" row. Neighbors share a line, in chart order. Open one to move or delete it with the mouse; Escape still does both from the keyboard.
- One-line rows are all the same height, and the counts sit beside the section name.

**v0.33 — 2026-12-24.** Half-screen window. Approved by A. Vergo, 2026-12-24. No wording, option, or default changes; every chart prints as before.
- In a window under 1100 px wide, four lines of the narrative stay on screen above Copy and follow the cursor. Before, the narrative was below the worksheet. The top bar there takes two rows in place of three.
- At every width, a long narrative scrolls to keep the cursor's sentence in view.
- The key hints are shorter at every width. The keys that move or delete a sentence show at the bottom right after Escape.

**v0.34 — 2026-12-24.** Facts the builder hid. Asked for by A. Vergo, 2026-12-24. No option or default changes.
- Time of injury prints in Trauma Major. The builder paired it with the MOI sentence, so a charted MOI hid it. In Trauma General, time of injury is now its own sentence, after the MOI details. MOI pairs only with MOI, and time of injury only with time of injury.
- The STEMI reassessment (pain, rhythm) prints with the "Pt reassessed en route" sentence. The two are no longer a pair. This replaces the v0.13 grouping.
- The Metabolic and Generalized Medical reassessments both print when both blocks are on the chart. The two are no longer a pair.

**v0.36 — 2026-12-24.** Facts that repeated the shell (Dispatch through Disposition). Asked for by A. Vergo, 2026-12-24. The shell states each fact once; the block copy is gone.
- Loss of consciousness: Trauma Major loses its LOC sentence. Syncope loses "duration of LOC". Shell: Mental status.
- 12-lead: Syncope and AMS lose the 12-lead blank. Shell: Assessment. The shell 12-lead is optional, so these two no longer show an open blank for it.
- Skin: out of Trauma Major circulation, Tox vitals, DKA, Sepsis and GI bleed. Shell: Primary. Mucous membranes, cap refill and orthostatics stay.
- Working etiology is out of Respiratory. Shell: impression and DDx.
- Tox "Source of Hx" is now "Found on scene", with pill bottles, paraphernalia or none. The choices "pt" and "bystander" are out. Shell: who gave the history.
- "Last meal" is out of Hypoglycemia. The "missed meal" choice stays. Shell: last oral intake, which is optional, so there is no open blank for it.
- BP med compliance is out of Generalized Medical. Shell: Meds.
- Age and sex are out of the DOA "Found" sentence. Shell: Dispatch.
- The destination is out of the Behavioral transport sentence. Shell: Disposition. The Comprehensive Psychiatric Emergency Program note stays with the sentence.
- Deleted blanks in these sentences: the last insulin/oral agent, the DOA location and what persists after a syncope stay as `___` until filled. One orthostatic reading can be deleted and the other still reads true.
- DNR/MOLST on a Cardiac Arrest: the template states it. The shell line is not open there; it is an optional "+ DNR/MOLST status" button. DOA still opens the shell line.

**v0.37 — 2026-12-24.** A paired sentence never hides a charted answer. Approved by A. Vergo, 2026-12-24. No option or default changes.
- The fullest copy prints (Conventions). Naloxone in Neuro and in Tox prints once, from the copy that also says who gave it and the RR and GCS after. This replaces "the earliest copy that prints states it" (v0.13).
- When no copy says it all, or the answers differ, both print and Copy asks: "Same event? Keep one. Two events? Leave both." Before, the later copy stayed hidden, and a different answer was only flagged.
- Trauma General: pupils, the pain screen, distracting injury and intoxication are their own sentence after the GCS. Safety equipment and ambulatory are their own sentence after the MOI. Neuro: temp is its own sentence after the BGL. These questions stay on the sheet when another block has the GCS, MOI or BGL.
- Worksheet cues that asked one question under two names now match (epi drip titrated to, total nebs, pain before and after med, pain just before fentanyl, R-sided 12-lead result, BGL, NYS-LAMS score). Cues never print.
- Safety equipment, when deleted, stays as `___` until filled. Before, the sentence read "Y." alone.

**v0.38 — 2026-12-24.** Builder polish. Approved by A. Vergo, 2026-12-24. No sentence, option or default changes.
- When Copy asks, no button moves. The reason shows in place of the counts ("10 to fill. Press again to copy anyway.") and the button reads "Copy anyway". Before, the button grew over Polish, so a click meant for Polish could copy an unfinished chart. A refused copy reads "Not copied. Press to try again." in the same place.
- The active row has one blue frame. Before, the pills or the blank inside it had a second one.
- Block notes, sub-type pills and sub-block names start in line with the section name. The second-chart button in OB starts at the value column.
- That button now reads "Start newborn narrative", and its charts are "Newborn 1", "Newborn 2". Before, both said "infant". The printed sentences still say "infant".
- A cue that ends in "?" no longer has a colon after it. Cues never print.
- The × buttons and the open count have a 24 px click area.
- The version tag is at the right of the key-hint strip, and is hidden under 860 px wide. With a second chart open the top bar holds one row at 1440 px. Under 1280 px the level switch and New call are beside the name.
- From 1100 px wide the bars and the page have the same side margin.

**v0.39 — 2026-12-25.** In OB, "infant" is now "newborn", at both levels. A newborn is a baby from birth to 28 days. Ruling by A. Vergo, 2026-12-25.
- Printed: the delivery sentence, the two-patient sentence, and "mother and newborn stable". The cues and note for them match.
- The button reads "Start newborn narrative", and its charts are "Newborn 1", "Newborn 2".
- The choking choice stays "infant <1 yo", which is an age group up to one year. The Dispatch age note stays too.

**v0.40 — 2026-12-25.** Builder: keys that skipped or changed what was charted. Rulings by A. Vergo, 2026-12-25, from the design critique (F1, F33, F2, F5). No sentence, option or default changes.
- Return goes to the next unanswered question. Before, it went to the next open item, so it passed over every question that does not hold up Copy: PMHx, the impression, the whole OPQRST line. A question left empty is offered once; after the last one Return comes back only for open items. ⌘Return keeps the jump to the next open item.
- In a pick-several row, a letter and then Space picks the choice with the ring. Before, L and Space at "where it spreads" read as the start of "L arm" and picked nothing, and the next letter turned both into typed text.
- Level switch: an accepted sentence that the other level words differently is a proposal again, and copies as `___` until Return accepts the new words. Before, "NTG 0.4 mg SL" became "Pt assisted with own prescribed NTG" with its check still on. The switch lists each one, old and new, and asks first. An untouched switch back restores what was accepted.
- Level switch: an answer the new level does not have leaves an open blank with no default offered. Before, "BVM for RR 7" at the overdose airway was replaced by a proposed "self-maintained".
- Child doses: a dose charted for an adult, on a pt whose age is then changed to a child's, gets a note under its row and Copy asks once. The dose is never changed. It covers every dose for which the sheet has a child's dose or limit. ASA and NTG have none, so they get no note.
- Child doses: four cardiac arrest sentences (mag, NS bolus, hyperkalemia drugs, breaths per minute) left the narrative without notice when the age became a child's. They stay, with `___` for the child's dose.

**v0.41 — 2026-12-25.** Builder: wrong facts that one Return could chart, and answers that cannot both be right. Rulings by A. Vergo, 2026-12-25, from the design critique (F26, F11, F10). No printed sentence changes.
- Under 2 years, A&Ox, the pulse row (present, rhythm, site) and who gave the history start blank. Before, a few Returns on a newborn chart gave "regular radial pulse", "A&Ox4 (P, P, T, E)" and "Pt state". A chart from "Start newborn narrative" starts that way before its age is typed. The limit of 2 years is a ruling, not a protocol number.
- New disagreements get a note under the row, and Copy asks once: Unresponsive or Pain with any A&Ox; Unresponsive with "- LOC"; Unresponsive with history from the pt; not breathing with clear lung sounds. The builder never changes an answer.
- A pain score, GCS, NYS-LAMS, APGAR or SpO2 outside its scale gets a note too. Only the first number in the blank is read.
- The STEMI escalation row shows the sentence it prints. "Not met on 12-lead" with no 12-lead charted gets a note. A charted 12-lead or serial 12-lead clears it; an R-sided one alone does not. The EMT sentence names no 12-lead, so it has no such check.

**v0.42 — 2026-12-26.** Builder: a note when A&Ox, or history from the pt, is charted for a pt under 2. Ruling by A. Vergo, 2026-12-26. No printed sentence changes.
- v0.41 left both blank under 2 years. An answer accepted before the age was typed or corrected stayed with no note. Now any A&Ox, or "Pt" as who gave the history, gets a note under its row, and Copy asks once. The builder never changes the answer.
- It uses the same test as the blanks: under 2 years, or a chart from "Start newborn narrative" with no age yet.
- The pulse row gets no note. A baby can have a present, regular pulse, so age alone does not make that answer wrong.

**v0.43 — 2026-12-26.** Builder: a suggested answer is light green in the row you are on. Ruling by A. Vergo, 2026-12-26. No sentence, option or default changes.
- The suggested button is light green, still italic with a dashed border. A suggestion inside a blank has green text and a green line. In rows without the cursor a suggestion stays grey italic.
- In the key hints, "↵ accept" is the same light green while Return takes the suggestion, and blue when it takes something else.
- A chosen "given" is solid green with light text, so it does not look like a suggestion.

**Search inside blocks — 2026-12-27.** Builder: "type to find" in the two add menus also finds the words inside each block and template. Ruling by A. Vergo, 2026-12-27. No sentence, option or default changes, and no version bump.
- It looks in the questions, answers, hints and sentence text, not the side notes. "%" finds "Total % BSA" under Burns / Electrical.
- Each block shows up to three matches, then "N more". A block found by its name or call type stays first, so Return still adds it.
- A press on a match adds the block and puts the cursor on that question, or on the nearest question above it when it is not on the sheet yet.
- It finds only what suits the chart's level and the pt's age: an EMT chart does not find fentanyl, and a child's dose needs the age first.

**v0.44 — 2026-12-26.** Builder: a touch layout for a phone and a tablet. Rulings by A. Vergo, 2026-12-26. No sentence, option or default changes, and the Mac layout does not change.
- On a touch screen one tap on an answer charts it and goes to the next question. A pick-several row waits for Next. Back returns to the question just answered.
- A bar at the foot has Back, Accept and Skip. Accept names the answer it takes and is light green, as the Return hint is on the Mac. With no suggestion it reads Next.
- "More" on the row has delete, move and undo. A tap on a section's dots shows its move buttons; a drag still works.
- A phone has one column, and "Menu" holds the level, unit, category, add buttons and New call. "Narrative" opens the text over the worksheet.
- The phone's auto-capital and autocorrect are off in the chart blanks, so a typed drug name stays as typed.
- A chart written on a phone or tablet is pasted into emsCharts on that same device. Nothing moves between devices, and the storage rules do not change.

**v0.45 — 2026-12-27.** Builder: on a phone or tablet a hint too long for its blank shows under it. Ruling by A. Vergo, 2026-12-27. No sentence, option, hint or default changes, and the Mac layout does not change.
- The long hint wraps in small type under the blank and stays there while the blank is typed in. A hint that fits stays in the blank.
- With the phone's keyboard open, the row and the foot bar stay on show above it. On a phone on its side the bar gives its room to the blank, and Return on the keyboard moves on.
