# Considerations for DSP system design
Over the years, I've recognized several capabilities that are strongly influenced by a DSP system's design, and may be difficult or impossible to implement depending on the nature of the system's architecture. The implementation of these capabilities in a consistent form represent some of the most challenging problems of DSP system architecture. These include:
* Mixed evaluation rates, allowing for some sections of a signal graph to run per-sample while others run at block rate for efficiency
* Mixed sample rates, so that some sections can be oversampled to reduce aliasing yet still be connected to those running at slower rates
* Live changes to an signal graph, supporting a) the prototyping process of quick evaluation and refinement; b) the use of signals for macro-scale controls; and c) algorithmic evolution of an instrument
* First-class composition of signals

