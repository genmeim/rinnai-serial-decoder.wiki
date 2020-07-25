# Signal timing
## 1 Cycle
INF-1,INF-2 : Words from Hot Water Unit

SC, BC, MC :  Words from Remote Controller

D0 : [RX](https://github.com/genmeim/rinnai-serial-decoder/blob/master/Doc/pinout.png) (contains self echo)

D1 : [TX](https://github.com/genmeim/rinnai-serial-decoder/blob/master/Doc/pinout.png)
![1](https://raw.githubusercontent.com/genmeim/rinnai-serial-decoder/master/Doc/Timing%20charts/FRAME%20250ms.png)
## 1 Word
Header + 48 Bits
![2](https://raw.githubusercontent.com/genmeim/rinnai-serial-decoder/master/Doc/Timing%20charts/PACKET%2030ms.png)
## Header
![3](https://raw.githubusercontent.com/genmeim/rinnai-serial-decoder/master/Doc/Timing%20charts/HEAD%20700us.png)
## 1 Bit
![4](https://raw.githubusercontent.com/genmeim/rinnai-serial-decoder/master/Doc/Timing%20charts/BIT%20450us.png)
## Gap(s) between Bits
High -> Low : Gapless

High -> High, Low -> Low : Gap x1

Low -> High : Gap x2

![5](https://raw.githubusercontent.com/genmeim/rinnai-serial-decoder/master/Doc/Timing%20charts/GAP%20150us.png)
Interestingly, gaps count is always same in the any word (has same bit length). Try [this](https://github.com/genmeim/rinnai-serial-decoder/blob/master/tools/gaps.py).
## SC Position
![6](https://raw.githubusercontent.com/genmeim/rinnai-serial-decoder/master/Doc/Timing%20charts/SC%20pkt%20begin%2010ms.png)
## MC Position
![7](https://raw.githubusercontent.com/genmeim/rinnai-serial-decoder/master/Doc/Timing%20charts/MC%20pkt%20begin%2090ms.png)

