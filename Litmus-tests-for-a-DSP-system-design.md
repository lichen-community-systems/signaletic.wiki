# Some litmus tests for the design of a DSP system
Over the years, I've developed a set of heuristics for understanding the capabilities of a DSP system's architecture and design. The implementation of these capabilities in a consistent form represent the most challenging problems of DSP system architecture. These include:
* Block and per-sample graph sections, and the ability to adapt between them
* Mixed sampling rates, so that sections can be oversampled to reduce aliasing, and then decimated to match the sample rate of other sections
* Live graph mutation
* Composability
