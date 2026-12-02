# PLAN — The Steersman Who Feared: Norbert Wiener, Cybernetics, and the Machines That Act

The Wiener piece will live under `writings/wiener_cybernetics/`.

Title: *The Steersman Who Feared* ("cybernetics" comes from the Greek
κυβερνήτης, steersman). Subtitle to be finalized.

I want to write an essay on Norbert Wiener, cybernetics, and what his ideas
say about robots and AI that act in the physical world. It joins the series
that reads a historical figure or text against modern AI (Kolmogorov, Banach,
Sturgeon, cave art). It covers the one subject those pieces leave out:
**control**, the loop between sensing and acting.

Authorial stance, as in the Kolmogorov piece: this is my own reading, from
someone who works in robotics. It is postulation, not formal history of
science or control theory.

Form: long-form (~3500–4500 words), section headers, 2–3 figures (SVG, same
style as earlier pieces), English + Hebrew versions. All dates, quotes, and
biographical facts must be **checked against sources and cited** before
publishing.

## Organizing device
**The feedback loop:** sense → compare to goal → act → sense again. Introduce
it early as a simple diagram and come back to it in every part: the
anti-aircraft gunner, the nervous system, the thermostat, the VLA-driven robot
arm, the surgical robot, and finally the society that automates itself.
Central tension: Wiener understood the loop better than anyone, and that is
why he was afraid of closing it without a human inside.

## Structure

### 0 — Opening
A scene: a 1940s anti-aircraft gunner trying to hit a plane whose pilot is
zig-zagging to avoid being hit. Two control systems, man and machine, each
trying to predict the other. Wiener saw a single mechanism there. Plant the
loop and the authorial stance.

### Part I — The prodigy (biography)
- Born 1894, Columbia, Missouri. His father Leo Wiener, a Harvard professor of
  Slavic languages, drove his education hard. Tufts at 11, Harvard PhD at 18.
- Studied with Russell at Cambridge and Hilbert at Göttingen.
- *Ex-Prodigy* (1953): his own account of what that upbringing cost him.
- MIT from 1919 for the rest of his career. Mathematics first: Brownian motion
  (the Wiener process), generalized harmonic analysis, Tauberian theorems.
  These are the tools of noise and prediction, which matter later.
- The person behind the work: absent-minded, insecure, and generous. Keep it
  short, the way Kolmogorov's biography was.

### Part II — The predictor (WWII)
- The anti-aircraft fire-control project with Julian Bigelow: predict where
  the plane *will be* from noisy observations of where it *was*.
- The classified "yellow peril" report (*Extrapolation, Interpolation, and
  Smoothing of Stationary Time Series*, 1942; published 1949). This became the
  Wiener filter.
- **Link to Kolmogorov:** Kolmogorov solved the discrete-time prediction
  problem independently (1939–41), so the result is now the Wiener–Kolmogorov
  filter. Two minds on opposite sides of the world reached the same equation.
  This is the explicit bridge to *What Kolmogorov Saw*.
- What he took from it: the gunner and the gun together form one feedback
  system, and the human is a component inside it.

### Part III — Cybernetics (the idea)
- "Behavior, Purpose and Teleology" (Rosenblueth, Wiener, Bigelow, 1943):
  purpose recast as negative feedback. Teleology turned into engineering.
- The Macy conferences (1946–53): McCulloch, Pitts, von Neumann, Bateson, Mead.
  The first interdisciplinary meeting on minds and machines.
- *Cybernetics: or Control and Communication in the Animal and the Machine*
  (1948). Its claim: communication and control are one subject, whatever the
  system is made of.
- Figure 1: the feedback loop (sensor, comparator, controller, actuator,
  environment), with the gunner/machine and the animal/nervous-system readings
  side by side.

### Part IV — What became of the loop (modern reading)
- The split after Wiener: "cybernetics" faded as a name. Its parts went to
  control theory, information theory, AI (Dartmouth 1956 chose symbols over
  feedback), and neuroscience.
- Present-day robotics is cybernetics again under a different name: closed-loop
  policies, imitation learning, VLA models, world models that predict the next
  state. Next-token prediction and next-state prediction are both prediction,
  which Wiener would recognize.
- Prediction is not enough without the loop. A language model predicts. A
  robot predicts *and then acts on the world it predicted*. That is where
  Wiener's worries start.
- Figure 2: the same loop as Figure 1, with a learned policy as the
  controller and a surgical or manipulation robot as the actuator.

### Part V — What Wiener feared (four-beat crescendo)
1. **The scientist who refused.** "A Scientist Rebels" (*Atlantic Monthly*,
   1947): he refused to share his work with military projects after Hiroshima.
2. **The letter to the union.** His 1949 letter to Walter Reuther of the UAW,
   warning that automation would do to factory labor what industrial power had
   done to muscle. Connects to *The Transformation of the Social Graph* and
   *The Collapse of the Stack*.
3. **The alignment problem, stated in 1960.** "Some Moral and Technical
   Consequences of Automation" (*Science*, 1960): if we build a machine whose
   operation we cannot effectively interfere with, "we had better be quite sure
   that the purpose put into the machine is the purpose which we really
   desire." The sorcerer's apprentice and the monkey's paw as his parables.
   *God & Golem, Inc.* (1964).
4. **The loop in the operating room (mine).** Medical robotics is where
   Wiener's fears are most concrete, so Part V ends here at length:
   - The closer AI gets to the physical world, the more Wiener matters, because
     a mistake in a physical loop is irreversible. A wrong cut cannot be
     undone the way a wrong token can.
   - The autonomy ladder (from *The Surgeon's New Hands*) read as a question
     of **where the human sits in the loop**: L0–1 the surgeon is the
     controller; L2–3 the surgeon becomes the supervisor who can interrupt; at
     L4–5 the human is outside the loop. Wiener's 1960 condition, that we must
     be able to interfere with the machine fast enough, is exactly the
     boundary between L3 and L4.
   - The purpose put into the machine: in surgery the objective is hard to
     state (a "good" anastomosis, a safe margin). A learned policy optimizes
     what it was shown, not what the surgeon meant. This is the sorcerer's
     apprentice in the OR.
   - The engineering answers that echo Wiener: runtime assurance, bounded
     workspaces, and the human override (link to *Where We Are on Autonomous
     Medical-Robotics Safety*). Haptic boundaries such as Mako's are literally
     a negative-feedback constraint on the robot.
   - The labor beat, as in the Reuther letter: what partial autonomy does to
     surgeons' training, skill, and the geography of expertise.
   - Keep claims general and public; no internal or company-specific detail
     from my own work.
   - End on the steersman: the question was never whether the ship steers
     itself, but who sets the course and who can take the helm back.

### Coda — Cybernetics in the USSR
In the early 1950s Soviet ideology condemned cybernetics as "bourgeois
pseudoscience". It was later rehabilitated, with Kolmogorov among its
defenders, and Wiener was welcomed in Moscow in 1960. A short closing link
back to the Kolmogorov essay.

## Figures
1. The feedback loop, with two readings: machine and animal.
2. The same loop with a learned policy in a modern robot (optional surgical
   variant).
3. (Optional) Timeline: Wiener process 1923 → predictor 1940–42 → 1943 paper →
   *Cybernetics* 1948 → Reuther letter 1949 → *Science* 1960 → death 1964,
   alongside Kolmogorov's matching milestones.
- Public-domain portrait of Wiener if one with clear licensing exists (like the
  Kolmogorov and Banach images).

## Open decisions
- Subtitle.
- Word count; Hebrew version (default yes, as with every other piece).

## To verify before writing (dates and quotes from memory, not yet checked)
- Birth date (26 Nov 1894), Tufts entry age and graduation year (1909),
  Harvard PhD year (1913) and topic.
- Dates and names for the AA-predictor project and Bigelow's role. Whether the
  1942 report was the "yellow peril" and when it was declassified.
- Kolmogorov's prediction papers (1939 / 1941) and exact titles.
- Exact wording and citation of the 1960 *Science* quote.
- Date and content of the Reuther letter (Aug 1949?). Where the text is
  archived (MIT).
- "A Scientist Rebels" date and issue.
- National Medal of Science (1963/64?), *God & Golem, Inc.* publication date
  and National Book Award, date and place of death (Mar 1964, Stockholm).
- Soviet rehabilitation timeline and Kolmogorov's role, and the 1960 Moscow
  visit.

---

# STATUS — written 2026-12-02

Published as `the_steersman_who_feared.html` / `_he.html` (~3900 words EN).

Verified against sources: birth/death, Tufts 1909, Harvard PhD June 1913
(logic, Schröder vs. Whitehead–Russell), Russell/Hardy and Hilbert/Landau 1914,
Aberdeen summer 1918, Kolmogorov 1941 "Stationary sequences in Hilbert space",
1943 paper in *Philosophy of Science*, Macy conferences 1946–53, *Cybernetics*
1948, Reuther letter Aug 13 1949 (quotes from libcom transcription), 1960
*Science* paper (quotes checked against the scanned original), Soviet
denunciation 1950/1953, Sobolev–Lyapunov–Kitov 1955, Moscow IFAC lecture 1960.

Not verified, so left out or softened:
- Kolmogorov's personal role in rehabilitating cybernetics: not confirmed; the
  coda links to him only through the 1941 filter and his 1965 paper.
- "A Scientist Rebels" month: stated only as "early 1947".
- "Yellow peril" nickname: from memory (well known, but no source fetched).
- National Medal of Science: not mentioned in the essay.

Deviation from plan: Figure 2 shows where the surgeon sits in the loop at each
autonomy level (with Wiener's 1960 line between L3 and L4), instead of a generic
learned-policy loop. No portrait: no clearly licensed image was checked.
