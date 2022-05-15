Delta Encoding is a method to make a file simpler for easier compression.

Ex:

    0101101010101101011010

    0111011111111011110111

The first bit in a delta encoded data stream is always the same as the original.

    Original: 0111

    Delta Encoded: (0)100

The sequential bits in the stream depend on the previous one.

The encoded bit is high if this bit is different from the one before it.

The encoded bit is low if this bit is the same as the one before it.

Let's decode this sequence.

    0111011111111011110111

Bit 1 will be 0.

    0---------------------

Bit 2 is set high. NOT 0 = 1. Bit 2 will be 1.

    01--------------------

Bit 3 is set high. NOT 1 = 0. Bit 3 will be 0.

    010-------------------

And rinse and repeat until the entire sequence is decoded.

    0101101010100101001010

Original:

    0101101010101101011010