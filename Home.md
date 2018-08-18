# BINARY SYMMETRIC CHANNEL
## Challenges
<p align="justify">The fundamental problem of communication is that of reproducing at one point either exactly or approximately a message selected at another point. (Claude Shannon, 1948)
Most communication channels are noisy. A telephone line suffers from cross-talk with other lines; the hardware in the line distorts and adds noise to the transmitted signal. A disk drive, which writes a binary digit may later fail to read out the stored binary digit, frames may be either damaged or lost completely in transit.
In all these cases, there is some probability that the received message will not be identical to the transmitted message. We would prefer to have a communication channel for which this probability was zero or so close to zero that for practical purposes it is indistinguishable from zero.</p>

## Case Study
Let's consider a noisy disk drive that transmits each bit correctly with probability (1 - f) and incorrectly with probability f. This model communication channel is known as the binary symmetric channel. As an example, let's imagine that f = 0:1, that is, ten per cent of the bits are flipped. A useful disk drive would flip no bits at all in its entire lifetime. If we expect to read and write a gigabyte per day for ten years, we require a bit error probability of the order of 10-15, or smaller.

To achieve this goal, there are two approaches, the physical solution and the ‘system’ solution. The physical solution is to improve the physical characteristics of the communication channel to reduce its error probability. We could improve our disk drive by using more reliable components in its circuitry or evacuating the air from the disk enclosure so as to eliminate the turbulence that perturbs the reading head from the track.
But with ‘system’ solution, we accept the given noisy channel as it is and add communication systems to it so that we can detect and correct the errors introduced by the channel. 
However, physical solutions give incremental channel improvements only at an ever-increasing cost, system solutions can turn noisy channels into reliable communication channels with the only cost being a computational requirement at the encoder and decoder.

## Objectives
This study aims to achieve the following:
* Demonstrate that, over a noisy channel, error probability can be reduced using repetition codes R3, R5, etc
* Show that using R3 to transmit 10,000 binary sequence over BSC, we only experience at most 3% of the bits flipped.
* Visualize the effect of the bits flipped on a bitmap image when transmitted over the channel.
* Demonstrate the decrease in error probability as the number of repetition increases.

## Methodology
The encoder encodes the source message s into a transmitted message t, adding redundancy to the original message in some way. The channel adds noise to the transmitted message, yielding a received message r. The decoder uses the known redundancy introduced by the encoding system to infer both the original signal s and the added noise.
### Repetition codes
* The idea is to repeat every bit of the message a prearranged number of times, for example three times, We call this repetition code `R3'. Then we use the majority vote algorithm to decode the received vector, three bits at a time.