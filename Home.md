## How to build an etherProbe (and why/how to use it)

### Motivation

One of my projects operates several nucleo boards interconnected via an Ethernet LAN. This system is to have hard real time characteristics; so it is instrumental to master scheduling. Hence, one of the aspects was to check what packets were actually present on the network, and when they occurred.

The most sraightforward idea is to connect an oscilloscope probe on the RX and TX twisted pairs via a [network derivation](https://github.com/Art-ut-Kia/EthernetTap/wiki).

Unfortunately, the hobbyist’s oscilloscopes generally haven't enough bandwidth to analyze a [100BASE-TX signal](https://docs.toradex.com/106371-measured-differential-random-signal-100base-tx.png) (please look carefully at the time scale on the linked image!).

A possible workaround should be to detect the signal in the sense of an [RF signal detection](https://analog.intgckts.com/rf-power-detector/diode-detector-2/).

### Engineering

It is important to preserve the galvanic isolation of the bus. Hence the detector schematic:

<p align="center"> 
<img src="https://raw.githubusercontent.com/Art-ut-Kia/etherProbe/master/wikiIllustrations/etherProbe_schematic.png" width = "700">
</p>

One shall notice that most of the available 10/100BASE-T ethernet magnetics have 2 lanes. Considering that we target to analyze both RX and TX of an Ethernet link, this is good news.

Cherry on the cake, why not to layout a 2-sided PCB. The online vendors are so cheap that it would be stupid not to afford a professional device:

<p align="center"> 
<img src="https://raw.githubusercontent.com/Art-ut-Kia/etherProbe/master/wikiIllustrations/etherProbe_Top_JLCPCB.png" width = "250">
</p>
