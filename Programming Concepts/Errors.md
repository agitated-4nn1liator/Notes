# Untrapped Errors
* They are runtime errors that are not caught or handled by the program.
* These errors can lead to unspecified behavior making them difficult to debug.
* They can cause the program to enter a problematic undefined state, leading to unpredictable behavior or even crashes.

**Examples of Untrapped Errors:**
1. **Segmentation Faults:** These occur when the program attempts to access the memory which is not allocated to it, causing the program to terminate abruptly.
2. **Null Pointer Exceptions:** It occurs when a program tries to access a null or non-existent object reference. It can lead to unhandled exceptions that may cause the program to crash abruptly.

**Untrapped Error Handling:**
1. **Error Handling Mechanisms:** Implementing the error handling mechanisms such as `try-catch` blocks can help catch and handle the untrapped errors, preventing the programs from crashing.
2. **Runtime Checks:** Performing runtime checks to validate and ensure that operations are performed correctly can prevent untrapped errors from happening in the first place.
3. **Code Reviews and Testing:** Conducting thorough code reviews and testing can identify and fix potential error sources before they become untrapped errors.

