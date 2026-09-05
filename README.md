# ml-physics-research
---
# ML Across the Physical Sciences

I want to tell you about something that bothered me enough to write forty pages about it.

Take three physicists. Put one in a quantum lab, one at a telescope, one in a materials science department. Don't let them talk to each other. Wait ten years. Come back, and all three of them are using neural networks — independently, for what looks like completely different reasons. That should strike you as odd. It struck me as odd. So I went looking for why.

## The actual problem, stated plainly

Physics used to be limited by how much data you could collect. That's not true anymore. LIGO listens to the universe continuously. Telescopes stare at a million stars at once, waiting for one of them to flicker. Quantum processors spit out measurement statistics that grow so fast with system size that no computer, however large, can keep up with them classically. Materials labs generate more candidate compounds in a week than a person could evaluate in a career.

The bottleneck moved. It used to be *collecting* the data. Now it's *reading* it. And reading noisy, high-dimensional data and pulling a clean answer out of it — that happens to be exactly the thing neural networks are good at. So everyone reached for the same tool without checking whether anyone else had.

## Three fields, one recurring shape

In quantum information, the problem is called state tomography: you measure a quantum system and try to reconstruct what state it was actually in. This used to cost you exponentially more measurements as the system grew. Neural networks — first fairly simple ones, later generative models, now transformers — have been quietly reducing that cost, measurement by measurement.

In astrophysics, it's gravitational waves and exoplanets. A convolutional network can now spot a black hole merger in LIGO's strain data in real time, something that used to require sifting through an enormous bank of pre-computed templates. A dimming star, a few hundredths of a percent fainter for a few hours — that's a planet, if you can pull the signal out of the noise, and deep learning turned an inference that took CPU-hours into one that takes seconds.

In condensed matter, the result I find hardest to shrug off: a network shown nothing but raw spin configurations can find a phase transition on its own — no one hands it the order parameter, the quantity a physicist would normally have to derive by hand first. It's not fitting a curve. It's noticing something true about the system that nobody told it to look for.

## Why I think it's one problem wearing three costumes

Once you say it out loud, the pattern is obvious: every one of these is the same inverse problem — recover a high-dimensional object from an indirect, noisy measurement of it. Say it that way, and it stops being surprising that the toolkit converges. Convolutions show up first everywhere, because the raw signals — spin lattices, strain spectrograms, light curves — all have local structure worth exploiting. Generative models show up next, once a single best guess isn't enough and you need a distribution over plausible answers. And transformers have shown up in all three fields within about the same eighteen-month window, apparently without anyone comparing notes.

The failures rhyme too. Nobody can fully explain what these networks learned. Models trained on clean simulations struggle the moment they meet a real, dirty instrument. And the rarest, most scientifically interesting cases — the strangest material, the most unusual gravitational-wave event, the most exotic quantum state — are, by definition, the ones with the least data to train on. That is a genuinely uncomfortable problem, and none of the three fields has solved it alone.

## What I actually want someone to take from this

Three subfields of physics discovered the same solution to the same problem without knowing they were doing it, and to this day they mostly don't cite each other. Somewhere in the gravitational-wave anomaly-detection literature there is very likely an idea that would help someone doing quantum tomography with too few measurements. I'd bet on that gap mattering more than the next clever architecture.

The full survey, with everything cited properly, is here: [`ml_physics_survey.pdf`](./ml_physics_survey.pdf)

— Shivansh, IIT Delhi
