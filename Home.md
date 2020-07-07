# Diagram
![diagram](https://raw.githubusercontent.com/genmeim/rinnai-serial-decoder/master/Doc/diagram.png)

# Signal timing
## 1 Cycle
INF-1,INF-2 : From Hot Water Unit

SC, BC, MC :  From Remote Controller

D0 : Rx (contains self echo)

D1 : Tx
![1](https://raw.githubusercontent.com/genmeim/rinnai-serial-decoder/master/Doc/Timing%20charts/FRAME%20250ms.png)
## 1 Word
Header + 48 Bits
![2](https://raw.githubusercontent.com/genmeim/rinnai-serial-decoder/master/Doc/Timing%20charts/PACKET%2030ms.png)
## Header
![3](https://raw.githubusercontent.com/genmeim/rinnai-serial-decoder/master/Doc/Timing%20charts/HEAD%20700us.png)
## 1 Bit
![4](https://raw.githubusercontent.com/genmeim/rinnai-serial-decoder/master/Doc/Timing%20charts/BIT%20450us.png)
## Gap
High -> Low : Gapless

High -> Hith, Low -> Low : Gap x1

Low -> High : Gap x2

![5](https://raw.githubusercontent.com/genmeim/rinnai-serial-decoder/master/Doc/Timing%20charts/GAP%20150us.png)
## SC Position
![6](https://raw.githubusercontent.com/genmeim/rinnai-serial-decoder/master/Doc/Timing%20charts/SC%20pkt%20begin%2010ms.png)
## MC Position
![7](https://raw.githubusercontent.com/genmeim/rinnai-serial-decoder/master/Doc/Timing%20charts/MC%20pkt%20begin%2090ms.png)

