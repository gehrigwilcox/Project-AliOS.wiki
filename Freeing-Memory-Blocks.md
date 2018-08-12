## Freeing Memory Blocks

This is how the kernel goes about freeing memory blocks


1. The function `void freeMemoryBlock(void* address)` is called
2. We then access the `memoryHeaderEntry_t` by pointing to `memoryTableOffset + address * headerSize`
3. We then set this entries `isFree` to true
4. Next, we increment the `memoryBlockEntries` counter
5. Then, we look at the memory block entry below us to see if it is free.
6. If the entry **is free** then we call `void combineBlocks(memoryHeaderEntry_t* topHeader, memoryHeaderEntry_t* bottomHeader)`
7. This will combine all the headers into a single group, remove the bottom block from the sizeArray, and decrement the `memoryBlockEntries` counter
8. We repeat steps 5-7 for the memory block entry above us
9. We then update the headers to make sure they are properly formatted.
10. We then call `void memoryTableBinarySearch(memoryHeaderEntry_t* memoryHeader)`
11. This preforms a binary search on the memory table, it will first run through the memory blocks based on size, figuring out where the given block needs to be based on its size
12. Once the size location is found, it will then find where it needs to be stored in the size sub-group based on memory address.
13. Once this is found, it will remove the given memory header from the sizeArray, and inject the given memory header into the new location we found for it.