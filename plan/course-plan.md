# Computational modeling of visual attention: course plan

Dec 14, 2026 @k

## Course overview

A 14-week, 300-level psychology course where students build one working piece of a visual attention system each week, from ion channels up to an oscillatory, attention-driven "cyborg eye".

**Where it sits.** This is the fundamentals course. The three new 400-level courses build on it: representation of concepts in brains and language models, the computational neuroscience of memory, and interpretability of AI models. This course stays out of their territory and gives students the tools they need for them: units, learning rules, dynamics, model comparison and code that runs.

**Lineage.** It follows the shape of Clay Holroyd's computational neuroscience of cognitive control course, built on the PDP tradition: start with neurons and units, build perceptual models, then move to learning and control. This course keeps the build from units to perception and trims control to a short reward signal inside attention. Actor–critic learning is taught in the fourth-year memory course.

**The arc.** Four blocks, each feeding the next:

1. **Neurons (weeks 1–2):** a one-week tour from ion gradients through Hodgkin–Huxley to spiking and rate units.
2. **Early vision (weeks 3–7):** photoreceptors, retina, orientation, contours and colour.
3. **Learning and combining models (weeks 8–9):** learning rules, then pooling and voting across the class's models.
4. **Dynamics and attention (weeks 10–14):** recurrence, alpha oscillations, saliency, alpha-gated attention, and the integrated system.

**Focus.** Vision and perception, with alpha oscillations as the signature theme: the course builds toward models that are oscillatory by nature and use alpha to gate visual processing and attention.

**Performance goal.** The integrated system must process live video in real time, at 30 frames per second, from the robot head's camera. That leaves about 33 ms per frame for the whole pipeline, so every weekly model is built to a speed budget as well as an accuracy target.

**Scope rule.** Every lecture topic must end in something a student can build and submit that week. Topics that cannot become a challenge are cut or moved to a reading.

## Weekly challenge format

Each week, every student submits a small program, an API, that takes the week's shared input data and returns a defined output. There is rarely one right answer; submissions are scored on performance, and the best ones become parts of the class system.

**The contract.** Every challenge uses the same shape, so models can be swapped, compared and combined:

```python
def run(stimulus, params=None) -> dict:
    """stimulus: the week's input (an image, a current trace, ion concentrations)
    returns: a dict with the required output keys, e.g. {"edges": array, "confidence": float}"""
```

Students who are ready can wrap the same function as a small web service (for example with FastAPI), so it can feed the robot head later. Wrapping is optional; the function is required.

**Building with AI.** Students are not taught Python line by line. They learn to describe a network precisely (units, weights, inputs, update rules, outputs), read Python well enough to check it, and direct an AI coding assistant to write the code. The course assumes Google's Antigravity IDE, so every student works in the same environment and the starter templates are set up for it. The skill being graded is specifying, testing and explaining a model, not typing syntax. Each write-up states what the student asked the AI for and how they checked that the code does what the model says.

**Each week runs the same way:**

1. **Release:** the challenge, a starter template, a public sample of the input data and the scoring rule.
2. **Build:** students implement and test locally against the sample.
3. **Submit:** push to the course repo; an autograder runs it on held-out data.
4. **Leaderboard:** a live leaderboard updates as submissions arrive during class (for example: how well does it find contours, how accurately does it separate colours).
5. **Pool:** the instructor combines submissions by voting, averaging or picking the best, and the combined model becomes next week's starting component.

**The 3-hour lab session.** Each week is one 3-hour lab, run like a Hugging Face challenge: the work happens in class, with a live leaderboard on the screen.

| Time | Block | What happens |
| --- | --- | --- |
| 0:00–0:30 | Mini-lecture and release | The week's model in brief; the challenge, data and scoring rule go live |
| 0:30–1:45 | Build sprint | Students build with Antigravity; submissions score live; instructor and TAs circulate; students help each other |
| 1:45–2:00 | Break | Leaderboard keeps running |
| 2:00–2:40 | Show and tell | Leaders and the most interesting approaches present what they have so far |
| 2:40–3:00 | Pool and preview | Combine the class's submissions live; preview next week's challenge |

**Why pooling matters.** Students see that many imperfect models, combined, can beat any single one. Week 9 makes this explicit by teaching ensembles and model comparison, and the integrated system in week 14 is literally built from the class's pooled parts.

**Richer models are welcome.** From week 3 on, students may build their submissions from Hodgkin–Huxley-style units, local reward-based learning or any other mechanism, as long as the code meets the contract. Pooling and the leaderboard then test, with data, whether the extra biological detail actually helps.

**Speed budget.** Each challenge has a time limit per frame, so the pooled pipeline still runs at 30 fps. A submission over its budget still counts, but the leaderboard ranks within budget first. Pooled ensembles must also fit the budget, which makes speed versus accuracy a real trade-off in week 9.

| Stage | Weeks | Budget per frame |
| --- | --- | --- |
| Photoreceptors and retina | 3–4 | 5 ms |
| Orientation and contours | 5–6 | 8 ms |
| Colour | 7 | 4 ms |
| Classifier on retina and V1 features | 8 | 4 ms |
| Alpha gate and dynamics | 10–11 | 3 ms |
| Saliency and alpha-gated attention | 12–13 | 5 ms |
| Margin for camera, pooling and overhead | — | 4 ms |
| **Total** |  | **33 ms (30 fps)** |

**Grading the challenge, not the leaderboard rank.** A working, documented submission earns most of the marks; rank earns a small bonus. This rewards clear thinking about the model over coding skill.

## 14-week schedule

Each row is one week: the topic, the core model or reading, and the challenge students submit. Output from one week feeds a later one.

| Week | Topic | Core models and readings | Challenge (student API) |
| --- | --- | --- | --- |
| 1 | What is a model? Course setup | Marr's three levels; PDP framing; setting up Antigravity; reading Python and directing its agent | Hello pipeline: load an image, return mean luminance and contrast |
| 2 | From ions to units | Demo with your ion, synapse and neuron simulations; Hodgkin–Huxley and why most models simplify it; leaky integrate-and-fire; from spikes to PDP rate units | Given an input current, return a firing rate; scored on matching target rates |
| 3 | Photoreceptors and light adaptation | Phototransduction as a gain control; Weber's law; your retina model | Adaptation API: image sequences in, adapted photoreceptor responses out |
| 4 | Centre–surround and ON/OFF channels | Difference of Gaussians; ON and OFF ganglion cells | Retinal encoder: image in, ganglion-cell responses out |
| 5 | Orientation and V1 | LGN relay; Gabor filters; simple and complex cells | Orientation detector: image in, orientation map out; scored against labelled orientations |
| 6 | Contours | Contour integration; association fields; divisive normalization | Contour detector: image in, contour map out; scored against labelled contours |
| 7 | Colour | Cone fundamentals; opponent channels | Colour processor: image in, opponent-channel maps out; scored on colour segmentation |
| 8 | Learning | Hebbian learning, the perceptron, backpropagation (PDP) | Train a small classifier on the class's retina and V1 features |
| 9 | Pooling models | Ensembles, voting, cross-validation, model comparison (AIC/BIC) | Ensemble API: combine classmates' week 5–8 models and beat the best single one |
| 10 | Recurrence and dynamics | Attractor networks; excitatory–inhibitory (Wilson–Cowan) networks | Build an E–I circuit that produces a stable oscillation at a requested frequency |
| 11 | Alpha oscillations | Alpha as pulsed inhibition and gating; rhythmic sampling of vision | Alpha gate: modulate the visual pipeline's gain by alpha phase and power |
| 12 | Attention | Saliency maps (Itti–Koch); the normalization model of attention | Saliency API: image in, priority map out; scored on predicting fixations |
| 13 | Alpha-gated attention | Alpha lateralization and attentional selection; a short reward signal to motivate what to process | Combine the alpha gate and the priority map so the system boosts attended regions and suppresses the rest |
| 14 | The integrated system | Assembling the pooled class models; robot head demo | Final project presentations and live demo of the class system |

Weeks 7 and 14 double as checkpoints: week 7 assembles the first pooled visual front end, week 14 the full attention system.

## Assessment and final project

Grades rest mostly on the weekly builds, with a final project that extends one part of the class system. Weights below are a starting proposal.

| Component | Weight | What counts |
| --- | --- | --- |
| Weekly challenges (best 11 of 13) | 50% | Runs on held-out data, follows the contract, short write-up explaining the model and how the code was checked |
| Leaderboard and pooling bonus | 5% | Top scores, or a submission chosen for the pooled class model |
| Final project | 30% | Proposal (week 10), working build, 10-minute presentation (week 14) |
| Code review and participation | 15% | Reviewing two classmates' submissions per block; in-class labs |

**Final project.** Each student, or pair, improves or adds one component of the integrated system, for example a better contour detector, an alpha-gated attention module, or a new sense for the robot head. It must plug into the shared contract and be tested in the week 14 demo.

## Infrastructure

The course runs on one shared code repository plus the simulations you already have.

- **Course repo (GitHub template):** one folder per week with the starter template, sample data, scoring script and tests; students fork it or use GitHub Classroom.
- **Autograder and leaderboard:** GitHub Actions runs each submission on held-out data and updates a live class leaderboard, in the style of a Hugging Face competition.
- **Pooling scripts:** instructor code that loads all passing submissions and combines them by voting, averaging or selection.
- **Ion and membrane simulations:** your existing visualizations of ion and electrical gradients at the membrane, synapse and whole-neuron levels anchor the week 2 demo.
- **Retina and early visual system model:** your separate repo supplies the reference model and realistic input for weeks 3–7; a reduced version keeps it runnable on student laptops.
- **Robot head:** used for demos in weeks 12–14 as the body for the attention system; students test against recorded camera input, so no one needs the hardware to complete a challenge.

## Open questions

- [ ] Confirm every student can use Antigravity at no extra cost (through the university's Gemini agreement or a free tier), and what students without access use instead.
- [ ] Python only, or allow other languages behind the same contract?
- [ ] Which input datasets: natural images, a labelled edge set, eye-tracking fixations for week 12?
- [ ] How much of the robot head will be ready by the fall, and which senses beyond vision?
- [ ] Course title and calendar description for the department.
- [ ] Reference hardware and frame size for timing (for example a student laptop at 640 × 480), and whether the robot head runs the pipeline itself or streams to a computer.
