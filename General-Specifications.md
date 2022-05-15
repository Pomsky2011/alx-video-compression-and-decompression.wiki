How this algorithm works is it uses Delta Encoding to make the file simpler,

Ex:

Original:

10101010 10101010

Delta Encoded:

11111111 11111111

then it runs it through LZSS or Quick Ok Value (based off of Quick Ok Image by Dominic Szablewski) based off of which is smaller.

LZSS:

1111111

1111111

Quick OK Value:

Store Directly 11111111

Index 1

11111110 11111111

10000001

LZSS is Smaller

Then it Huffman Codes the data that was received.

11111111 = 1

1

1

After this, The Original file was reduced from 16 bits to only 2. This is a 12.5% Compression Ratio.

Now let's say that this stream comes in.

0101010101010101

It uses a similarity checking method to find similarities between these 2 sequences:

1010101010101010

0101010101010101

And stores it.

00001000 00001000

Then compresses it.

Original:

00001000

Delta Encoded:

00001100

LZSS:

00001100

00001100

QOV:

Store 00001100 as is

Index 1

11111111 00001100

10000001

LZSS is Smaller

00001000 = 1

1

1

Reducing 32 bits of video to 4 bits, or a 12.5% Shrink. With more size the Shrink rate would decrease more you'll find, yet it loses no data.


Decompressing is possible too.

Frame 1:

    1 = 11111111

1 = 11111111

1 = 11111111

Frame 2:

    1 = 00001100

1 = 00001100

1 = 00001100

Delta Decoding:

11111111 = 10101010

11111111 = 10101010

00001100 = 00001000

00001100 = 00001000

Frame 1:

1010101010101010

Frame 2:

0000100000001000

Similarity decoder

00001000 = NOT

NOT 10101010 = 01010101

NOT 10101010 = 01010101

Frame 1:

1010101010101010

Frame 2:

0101010101010101
