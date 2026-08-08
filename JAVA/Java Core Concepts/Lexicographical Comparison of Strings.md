- It is a comparison method for sequences, such as words, strings, or lists, based on the order of their elements similar to how words are ordered in a dictionary.

**Idea:**
- Compare the sequence of elements one by one from left to right until a difference is found.
- The sequence that has the smaller element at the position of difference is considered to be smaller in the lexicographic order.

**Working:**
1. **Compare elements in order:** Start by comparing the first element of both sequences. If the elements are different, the sequence with the smaller element is considered "smaller."
2. **If elements are equal:** If the elements are the same, move to the next element and compare them.
3. **End of one sequence:** If you run out of elements in one sequence before finding a difference (i.e., one sequence is a prefix of the other), the shorter sequence is considered "smaller."
4. **No difference:** If all elements are identical, the sequences are considered equal.

**Usage:** Lexicographical comparison is widely used in sorting algorithms and string matching.
> It is closely tied to the idea of alphabetical or dictionary order.

