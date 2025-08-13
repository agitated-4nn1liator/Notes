#bit-manipulation

- A bitmask is a sequence of bits that is used to manipulate or query specific bits within a binary number.
- It is a fundamental concept in the context of bitwise operations and data representation.
- It serves as a filter or a tool for performing specific operations on individual bits of data.
- It allows developers to set, clear, or toggle individual bits in a byte, word or any other data type.
- It is particularly useful for representing multiple boolean flags compactly within a single variable.

> To represent a decimal value 'n' in binary, we need at least `log2(n) + 1` bits.

**How bitmask operates:**
Bitmask operates using basic binary operations:
- AND: Used to check if specific bits are set.
- OR: Used to set specific bits to 1.
- XOR: Used to toggle specific bits.
- NOT: Used to invert the bits.

**Applications:**
- **Flags:** To represent multiple boolean options compactly.
- **Sets:** To efficiently represent a subset of item, where each bit represents the presence or absence of item in the set.
- **Performance Optimization:** Using bitmasks can lead to faster algorithms by reducing overhead associate with more complex data structures.

**For example:**
```xml
Consider that you want to check whether a number is odd or even.
We can do so with bit manipulation. First let's see the representation of various integers in binary.

0 = 000  -> Even
1 = 001
2 = 010  -> Even
3 = 011
4 = 100  -> Even
5 = 101
6 = 110  -> Even
7 = 111

> The LSB for every even number is 0.
> If somehow we can find out what the LSB of the number is, we can easily tell if the number is odd or even.

To do so, we can use bitmask.
- We can perform a bitwise AND (&) opeartion on the number and 1.
- That would change every other bit to 0 except for the LSB, conserving the actual value of the LSB.
- After that we can perform simple check with if-else condition to tell if the number is odd.

**For example:**
number = 6
binary representation of 6 = 110
binary representation of 1 = 001
after performing (number & 1) = 000
decimal value of 000 = 0

> Since the value is 0, the number is 0dd.
> Here, 1 was the bitmask and the operator that we used to perform the bitmask operation was bitwise AND(&).
```
# Get i-th Bit
To get the LSB, we used the following formula:
`number & 1`
To generalize the formula, we used the following method:
- `bitmask = 1 << 0`
- `number & bitmask`

We can use the above formula to get any i-th bit:
- `bitmask = 1 << i`
- `number & bitmask`

> Here, bitmask affects the i-th bit. The bitmask will have the i-th bit set and every other bit will be clear.
# Set i-th Bit
To set the i-th bit, use the following formula:
- `bitmask = 1 << i`
- `number | bitmask`
# Clear i-th Bit
To clear the i-th bit, use the following formula:
- `bitmask = ~(1 << i)`
- `number & bitmask`
# Update i-th Bit
There are 2 methods to update i-th bit:
**Method 1:**
- If new bit is 1, then set the i-th bit.
- If new bit is 0, then clear the i-th bit.

**Method 2:**
- Clear i-th bit of the number by `num = clearBit(num, i)`
- `bitmask = newBit << i`
- `num | bitmask`
# Clear last i Bits
To clear the last i-bits, do the following:
- `bitmask = (~0) << i`
- `num & bitmask`
# Clear Range of Bits
To clear the range of bits from i-th position to j-th position, we need to follow the following steps:
- `a = (~0) << (j + 1)`
- `b = (1 << i) - 1`
- `bitmask = a | b`
- `number & bitmask`
