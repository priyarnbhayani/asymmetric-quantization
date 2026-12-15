# Asymmetric quantization

I used five numbers from −1 to 3 to see how much precision I lost when I stored them as integers. A scale sets the gap between values and an offset determines which integer represents zero. Rounding moves a value to the nearest step. Clipping puts it at the edge of the range.

Run `python demo.py` to see the integer codes and the largest error after converting them back. In this example, the maximum error falls from 0.1 with four bits to about 0.0059 with eight bits. The example uses synthetic values and is separate from the coursework spreadsheet.
