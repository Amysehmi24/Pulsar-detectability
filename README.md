# Pulsar-detectability: A simulation study
Monte Carlo simulation of how weak a pulsar signal can be detected with the Z² statistic
## Motivation
A pulsar is a highly magnetized, rapidly spinning neutron star that shoots beams of electromagnetic radiation out of its magnetic poles,but  their signal in X-ray data is hidden among other background photons.I want to find out how weak a flash from a pulsar can be before it gets undetectable and preparation for analysing real time data from pulsars like crab pulsar.
## Question
 how does the weakest detectable signal depend on the number of photons and on the width of the flash?
 ## Method
 1. Simulated photon arrival times with a chosen pulsed fraction.
 2. Scored each data set with the Z² statistic.
 3. Set the cutoff from noise-only data sets.
 4. Repeated many times to get a detection probability.
## Results
- With 1,000 photons, the pulse is detected half the time at a pulsed fraction of about 5.7%. With 3,000 photons it is about 3.2%, and with    10,000 photons about 1.8%.
- This roughly follows 1/√(number of photons)
- As the flash gets broader, it becomes harder to detect, because the same flash photons are spread over more of the spin and stand out less from the background photons. 
## Limitations
- Simulation only, no real data yet.
- Spin frequency assumed known.
- Simple pulse shape.
## Next steps
- Add real Astrosat data
- Add a frequency search
