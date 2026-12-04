## Robert Wienröder

Data scientist working on machine learning for music and time series.

Before data science I worked as a jazz pianist, composer and music manager
(B.Mus., UdK Berlin), including original music for Netflix's *The Queen's Gambit*
(Emmy-nominated, 2021). That is why I build models musicians can actually steer.

**Current focus:** interpretable generative models for symbolic music. I am building
a melodic VAE whose latent space has named, steerable style axes, so a melody can be
moved along an interpretable direction instead of a black-box vector. First results
are in my ISMIR 2026 late-breaking demo (below).

**Interests:** representation learning, disentanglement, Gaussian processes,
spatiotemporal forecasting.

**Stack:** Python, PyTorch, GPyTorch, Kubernetes.

### Selected work

- **[cannotesalonebejazzy](https://github.com/row56/cannotesalonebejazzy)**: *Can Notes
  Alone Be Jazzy?*, ISMIR 2026 late-breaking demo. A melodic VAE trained on jazz and
  classical melodies; the difference between the two genre centroids in latent space
  works as a jazz axis, and moving a melody along it makes it more or less jazzy.
  [Paper](https://github.com/row56/cannotesalonebejazzy/blob/main/Wienroeder_CanNotesAloneBeJazzy.pdf),
  [audio examples](https://row56.github.io/cannotesalonebejazzy/).
- **[gist](https://github.com/row56/gist)**: groundwater interpolation in space and
  time. Master's thesis: a GRU sequence-to-sequence model forecasts groundwater levels
  per well, and a Gaussian process layer (GPyTorch) carries the forecasts to unmonitored
  wells. The GRU matches a Temporal Fusion Transformer baseline. Trained as Kubernetes jobs.
  Presented at HydroML 2026 (UT Austin) and Groundwater Modeling and More 2026 (Princeton).
  It is a fork because I wrote the thesis within a research group, which owns the original.
- **[routenplaner](https://github.com/row56/routenplaner)**: route optimization for
  many addresses: Nominatim geocoding, real OSRM driving distances, TSP solved with
  Google OR-Tools, web map frontend.
- **[headlinecontext](https://github.com/row56/headlinecontext)**: detecting
  misleading news headlines and generating corrective context. Graduate project for
  INFO 259 at UC Berkeley.

Reach me at kontakt@robert-wienroeder.de.
