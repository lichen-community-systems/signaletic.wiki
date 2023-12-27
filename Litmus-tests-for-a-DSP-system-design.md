# Litmus tests for the design of a DSP system
Over the years, I've recognized several capabilities that are strongly influenced by a DSP system's design. The implementation of these capabilities in a consistent form represent some of the most challenging problems of DSP system architecture. These include:
* Evaluation rates: mixing block and per-sample graph sections, and the ability to adapt between them
* Multiple sampling rates within a graph, so that some sections can be oversampled to reduce aliasing, and then decimated to match the sample rate of other sections (or vice versa for historical or glitchy effects)
* Live changes to an audio graph
* Composability

## Evaluation Rates (Blocks and Single Samples)
