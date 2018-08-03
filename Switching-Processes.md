# Switching Processes
** This is the steps the kernel takes when it switches processes **

1. The Timer interrupts the currently executing code
2. The kernel pushes all processor registers onto the stack
3. The kernel records the stack pointer into `process_t`'s `int* stackPointer`
4. The kernel gets `process_t`'s `process_t* nextProcess`
5. The kernel changes the ASID (If using ARM) and changes the Page Table (If using ARM MMU)
6. The kernel then pops all the registers from the stack
7. The kernel then sets up the timer
8. The new process resumes execution