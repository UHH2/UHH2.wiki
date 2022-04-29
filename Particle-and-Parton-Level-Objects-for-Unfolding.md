**Work in progress**

So far, UHH2 ntuples only include genparticles (in `event.genparticles`) with the following statusses:

* 21 (initial state, matrix element)
* 22 (intermediate state, matrix element)
* 23 (final state, matrix element)
* 1 (status of particles that will be included in genparticles list if a `core/python/ntuplewriter_mc_*_leadingjetConstits.py` PSet has been used to generate the ntuple)

The first three are official status ids from Pythia, see [1].

# Particle level objects

There is an offical Rivet-based tool provided by the TOP PAG to define gen-level objects for measurements dealing with unfolding to the particle level. This tool is called ParticleLevelProducer [2, 3, 4, 5, 6]. This needs to be implemented into our UHH2 ntuple generator and ntuple writer.

The objects that come out of the tool are:

* Dressed leptons (leptons with photons clustered using AK1 algorithm), can be restricted to prompt-only
* MET = sign-inverted vector sum of pT of all stable particles excluding all neutrinos
* AK4 and AK8 jets, prompt leptons/photons and non-prompt neutrinos can be excluded from clustering; AK4 b jets can be defined as such AK4 jets that have a B hadron clustered into it using the "ghost" method
* Photons, can be restricted to prompt photons
* Neutrinos, can be restricted to prompt neutrinos; can be used as alternative to MET

An easy way to have access to these objects in our ntuples would be to add the objects as GenParticle objects to `event.genparticles`. In order to differentiate these objects from regular genparticles, they should get a custom status id. According to [1], numbers >= 201 can be used for custom status ids. We use **status 900** for particle-level objects!

According to [7] (page 5), some numbers are reserved for MC-interal use, so users can define custom particle ids alongside the offical PDG ids. The following numbers are free to use: 81-100, 901-930, 998-999, 1901-1930, 2901-2930, and 3901-3930. For the objects that come out of the ParticleLevelProducer, we will use the following custom particle ids (**proposal**):

* prompt dressed electrons: 911 (-911 for anti-electrons)
* prompt electron neutrinos: 912 / -912
* prompt dressed muons: 913 (-913 for anti-muons)
* prompt muon neutrinos: 914 / -914
* _prompt dressed taus: 915 (-915 for anti-taus) (are taus a thing on particle level?????)_
* _prompt tau neutrinos: 916 / -916_
* AK4 jets: 901 (set `m_hadronFlavor = 5` if ghost B hadron clustered into it, else `m_hadronFlavor = 0`; `m_hadronFlavor` is member of `GenParticle`'s parent class `FlavorParticle`)
* AK8 jets: 902
* MET: 930
* prompt photons: 922

# Parton level objects

Partons after parton shower but before hadronization should be used. This is not status 23! Several sources say this needs to be status 62 from [1] (i.e. particle's last copy before hadronization).

There is the so-called TopDecaySubset module [8]. Can we use this???

To be expanded...


# References

[1] https://pythia.org/latest-manual/ParticleProperties.html

[2] https://cds.cern.ch/record/2267573/files/NOTE2017_004.pdf **(read this!)**

[3] https://github.com/cms-sw/cmssw/blob/CMSSW_8_0_X/GeneratorInterface/RivetInterface/python/particleLevel_cfi.py (caveat: old CMSSW version!)

[4] https://github.com/cms-sw/cmssw/blob/CMSSW_8_0_X/GeneratorInterface/RivetInterface/interface/RivetAnalysis.h#L71-L160 (caveat: old CMSSW version!)

[5] https://github.com/cms-sw/cmssw/blob/CMSSW_8_0_X/GeneratorInterface/RivetInterface/plugins/ParticleLevelProducer.cc (caveat: old CMSSW version!)

[6] https://gitlab.cern.ch/cms-gen/Rivet/blob/master/GEN/src/ParticleLevelProducerTemplate.cc

[7] https://pdg.lbl.gov/2021/reviews/rpp2021-rev-monte-carlo-numbering.pdf

[8] https://github.com/cms-sw/cmssw/blob/master/TopQuarkAnalysis/TopEventProducers/python/producers/TopDecaySubset_cfi.py