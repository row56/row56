## Robert Wienröder

Data scientist working on machine learning for music and time series.

Before data science I spent 13 years as a jazz pianist, composer and music manager
(B.Mus., UdK Berlin), including original music for Netflix's *The Queen's Gambit*
(Emmy-nominated, 2021). That is why I build models musicians can actually steer.

**Current focus:** interpretable generative models for symbolic music. I am building
a melodic VAE whose latent space has named, steerable style axes, so a melody can be
moved along an interpretable direction instead of a black-box vector.

**Interests:** representation learning, disentanglement, Gaussian processes,
spatiotemporal forecasting.

**Stack:** Python, PyTorch, GPyTorch, Kubernetes.

### Selected work

- **[gist](https://github.com/row56/gist)**: groundwater interpolation in space and
  time. Master's thesis: a GRU sequence-to-sequence model forecasts groundwater levels
  per well, and a Gaussian process layer (GPyTorch) carries the forecasts to unmonitored
  wells. The GRU matches a Temporal Fusion Transformer baseline. Trained as Kubernetes jobs.
  It is a fork because I wrote the thesis within a research group, which owns the original.
- **[routenplaner](https://github.com/row56/routenplaner)**: route optimization for
  many addresses: Nominatim geocoding, real OSRM driving distances, TSP solved with
  Google OR-Tools, web map frontend.
- **[headlinecontext](https://github.com/row56/headlinecontext)**: detecting
  misleading news headlines and generating corrective context. Graduate project for
  INFO 259 at UC Berkeley.

Reach me at robertwienroeder@berkeley.edu.
