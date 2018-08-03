# On Startup

## This Explains What Happens on System Boot

1. Set up Kernel Page Table
2. Turn on MMU
3. Fill out used memory locations in memory table
4. Set up interrupt table
5. Enable interrupts
6. Read config file to figure out what application to load
7. Create a new process with PID 0
8. Load in application
9. Create a page table for PID 0
10. Set up processor for next process
11. Set timer to one update cycle divided by how many currently running processes
12. Run next process
13. When timer interrupt happens, save processor state, jump to step 10