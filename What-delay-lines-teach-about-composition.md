Delay line-based effects, such as reverbs and echoes, provide several of useful lessons about challenging design decisions in a DSP system's architecture.

## Block Sizes Must Be Variable Within a Graph

Block-based evaluation, without the ability to evaluate sections of a graph on a per-sample basis, creates a [class hierarchy](A-class-analysis-of-DSP-system-design) between the users of system-provided building blocks (i.e. unit generators, referred to here as "signals") and implementers of them. For example, in SuperCollider, it is very challenging (or impossible?) to build nested delay effects by composing unit generators together, since single-sample feedback loops can't be expressed in a purely block-based model. Such effects will require a user to leave the affordances of the SuperCollider environment behind and drop down to writing server plugins in C++ instead. When doing so, many of the opportunities for reuse are also taken away, and plugin authors often have to resort to reimplementing or cutting and pasting portion of the implementation of other unit generator plugins. Pure Data, on the other hand, allows users to define sub-patches where the block size and sample rate are customizable—-and these can be interconnected with patches running a different rates/block sizes.


## A Simple Complex Example

In the early 1960s, Manfred Schroeder developed a series of simple reverb topologies that are based on feedback and feedforward delay lines. The most interesting of these topologies, which ended up [influencing the classic commercial reverbs of the 1970 and 80s](https://valhalladsp.com/2009/05/30/schroeder-reverbs-the-forgotten-algorithm/), is Schroeder's second topology described in his 1962 paper, "[Natural-Sounding Reverberation](https://hajim.rochester.edu/ece/sites/zduan/teaching/ece472/reading/Schroeder_1962.pdf)". This reverb consists of a chain of five allpass filters nested within a delay line that also has allpass characteristics:

![image](https://github.com/lichen-community-systems/signaletic/assets/558076/9d0259e2-33bc-4601-974f-54a0a6883e43)

In a DSP system, an all pass filter can be considered to be a fundamental component (i.e. a unit generator, or referred here to as a "signal") or encapsulated building block of signal processing. Such a signal would have three inputs:
1. the source signal
2. the delay time
3. the feedback gain coefficient

The signal would then be responsible for encapsulating the basic delay line and filtering operations, including:
1. reading from the delay line
2. mixing the input with the scaled value read from the delay line, and writing it to the delay line
3. mixing the value read from the delay line with the scaled input value, and outputting it

```
output allpass(struct DelayLine* delayLine, input source, input delayTime, input feedbackGain) {
    float read = readFromDelayLine(delayLine, delayTime);
    float toWrite = source + read * feedbackGain;
    writeToDelayLine(delayLine, toWrite);
    return read + toWrite * -feedbackGain;
}
```

This works fine until a user wants to augment the behaviour of this all pass, for example to insert a series of other allpass filters inside the feedback loop. In this case, the inside of all pass "unit" has to be decomposed into a set of units that can be composed by a user:

```
output delayReader(struct DelayLine* delayLine, input delayTime) {
    return read(delayLine, delayTime);
}

output feedback(input source, input readFromDelayLine, input feedbackGain) {
    return source + readFromDelayLine * feedbackGain;
}

void delayWriter(struct DelayLine* delayLine, input feedback) {
    writeToDelayLine(delayLine, feedback);
}

output wetDryMix(input readFromDelayLine, input writtenToDelayLine, input feedbackGain) {
    return readFromDelayLine + writtenToDelayLine * -feedbackGain;
}

```

With these more decomposed units in place, we can now compose them into a nested all pass reverb like the one suggested by Schroeder:
