Multi-threaded LZ match finder can be implemented in the following ways:

1. Multi-block compression
2. Single-block incremental compression
3. Block-sorting match finder

# 1. Multi-block compression

## 1.1 Multiple independent blocks

Data are split into, say, 64 MB blocks and every block is compressed independently by its own thread(s). Implemented in lzma2 and 4x4.

## 1.2 Multiple overlapped blocks

Data are split into partially overlapped blocks, say 64 MB including 16 MB overlap with preceding block. Each block is compressed independently, but the overlapped part is used only to build the index. This way compression is only 1.33x slower (actually the difference is even less since we only build index, skipping the remaining compression steps), while compression ratio is pretty close to that of single-block compression because 64 MB dictionary provides only slighlty more compression compared to 16 MB one.

# 2. Single-block incremental compression

M/t match finder distributes the work among multiple threads based on the hash value in each position. Say, if we are search 4+ byte strings, each thread should calculate hash of 4 bytes at each position. Then, if we use N match finding threads, thread #1 should process only positions with hash%N==0, thread #2 - only positions with hash%N==1 and so on. It's also possible that single master thread calculates hash value at every position and then distributes positions among N queues based on their hash value, so that each MF thread reads positions for process from its own queue.

This approach ensures that each thread may find match only among its "own" set of positions, making these threads independent on each other. Another master thread is required to join N queues of found matches into the single position-sorted queue of matches consumed by the next compression steps.

## 2.1 Hash chain m/t match finder (as probably implemented in RAR5)

The master thread goes through all positions, updating head[hash] and saving prev[pos]. At the same time it builds queue for each of N child threads, saving {pos,prev[pos]}. This allows every child thread to search for matches through the prev[] array.

## 2.2 Hash table m/t match finder (as planned for Tornado2)

All positions are distributed between N child threads based on the MOST SIGNIFICANT bits of hash. This means that the entire hash table is split into N segments, each dedicated to its own child thread.

## 2.3 Binary tree m/t match finder (it may be implemented in LZHAM)

The main problem with BT MF as implemented in LZMA is direct correspondence between match position in the input data (dictionary) and node number in the binary tree (actually, it's the same number). This means that approach used for HC/HT match finders will lead to sharing of cache lines between multiple threads (i.e. cores), making such algorithm pretty slow.

So, we need to break this correspondence and use two different numbers for dictionary index and BT node index. While in LZMA each BT node contains only two numbers - indexes in dictionary/BT for left and right subtrees, the m/t algorithm will require three numbers - BT indexes for left and right subtrees and dictionary index corresponding to this BT node.

====================================================================================

# 3. Block-sorting match finders were implemented in the lzma-based Radix compressor, zpaq and IMP from 90's

Block-sorting match finders can be categorized in several ways. First criterion is the sorting key: full string (BWT style), N bytes (ST style), M-byte hash of N bytes, M<=N (HT style). Second criterion is the order of the following dictionary scan: either natural order or by sorted index. And third criterion is partioning - in order to reduce memory usage we can process only subset of all positions on every pass.

## 3.1 Primary sorting

Let's start from the primary sorting stage. We can perform full-string sorting with divsufsort, msufsort or bwtsort from CUDA NVBIO. zpaq employed divsufsort in its LZ match finder, probably other bwt sorting libraries can be modified in the same way.

Alternatively, we can sort by N bytes (either original data or N-byte hash of M bytes) using f.e. radix sort. Every pass of radix sort can process 16-20 bits of key on CPU and 4-5 bits on GPU. Stable radix sort requires two buffers, so overall memory usage is `2*(N+4)*dictsize`, if dictionary position can be stored in 4 bytes. Alternatively, we can use unstable sorting by N+4 bytes (since the last 4 bytes represent unique position in the dictionary). Once sorting is done, we can compact sorted array leaving only 4-byte positions in the dictionary and, optionally, storing a bit flag for the positions where the key value changes.


## 3.2 Scan dictionary in the natural order

So, we got pos[] array of dictionary positions sorted in some way. Now we have two alternatives - scan dictionary in the order provided by this array or build inverse index order[pos] that maps every dictionary position to the corresponding pos[] element and scan dictionary in the natural order. Let's consider the second approach first since it's much more similar to the incremental match finders.

In this approach, we can split order[] into, say, 16 KB segments and process each segment with a separate task (i.e. job for a thread pool). This allows to employ arbitrary amount of threads (even thousands on GPU) while performing greedy, lazy, flexible or optimal match parsing. Moreover, matches found can be immediately compressed and sent to output, so we need only a fixed amount of RAM to hold the partially processed data.

It's interesting to compare this approach to the usual HT-based incremental match finder (as implemented in Tornado). HT MF buckets are based on 20-25 hash bits (for example, 64 MB hash table with 4-byte entries and 16-deep search has 2^20 buckets), while block sorting allows to split data into buckets by the entire key, i.e. 32 or more bits. But this probably doesn't make much difference, since the hash table can store a few bits/bytes of the key to filter out most of collisions. Another difference is that the incremental MF updates the hash table on every search (and optionally between searches, skipping over match bytes), while blocksorting MF only reads pos[]+order[] and just skips match bytes without need of bookeeping operations. This may compensate extra time spent in the sorting stages.

The execution time includes two radix sorts, each N (4..6) bytes deep, so on GPU each sort requires 2N memory passes. Since both array have entries of 8-10 bytes long, sorting every array requires to read 64-80 bytes and write the same amount of data. Both sorts together need to read+write about 300 bytes per one byte of dict, so with GPU memory running at 300 GB/s the sorting stage will process data at ~1 GB/s (i.e. 1 second for every 1 GB of dictionary data).

BWT-sorted index is more unusual. It can find longest match - just find in the pos[] closest entries on the left and on the right with positions preceding to the current one and check matches at both these positions, but i don't see a simple way to find smaller but closer matches using this index. So it looks more useful as fast match finder for lazy parsing, although, backed up by smaller hash for 2-5 byte matches, it may be quite successful even for optimal parsing (in particular for binary files when we need to skip over large runs of rle-compressible data).

So, we can consider 4 approaches: BWT/partial sort and optimal/other parsing. I expect that partial-sort approach has about the same speed as HT-based incremental MF, so the main difference is a memory usage - single-block incremental MF may use hash of any size, even 50% of dictsize. So, for optimal parsing incremental MF seems preferable. But for other parsing styles (that require to skip matched strings) only multi-block incremental appoach is applicable, so the minimal memory usage for N threads is about `1.5*N*dictsize`, while blocksorting approach requires `9*dictsize` space at very least. So the blocksorting approach may be preferrable starting from ~6 threads.

BWT-style sorting allows to find longest match in 4 memory accesses (`pos[]+order[]+2*dict[]`). It's not the ideal match, but combined with low-memory matchfinders for shorter strings (up to 5-6 bytes long) it may be interesting, especially when we can offload slow bwt sorting stage to GPU.



## 3.3 Scan dictionary in the index order

We can skip building of order[] entirely and scan dictionary in the order provided by pos[]. This means that dict[] will be accessed in the random order, but positions with similar strings will be accessed almost simultaneously. Therefore, on CPU, searches of any depth up to ~256 will be served from L1 cache, except for the initial load of dict[order[i]] that's easy to prefetch. Desktop CPU RAM can serve 50-100 millions of prefetches per second, while GeForce 980 Ti can read more 2 billions 128-byte memory lines per second, which are hard limits for this sort of match finder.

Note that we cannot skip match bodies here, so we need to visit every position, storing its match list. Therefore, this approach is more appropriate for optimal match finder and require a lot of memory to store the match list for the entire dictionary - these are main drawbacks of such the method. My experiments show that match list for optimal parsing contains 1.5 entries/position at average, so the memory usage for the match list should be about `8*dictsize`.

Splitting work between multiple threads can be implemented by dividing pos[] into segments of ~16 KB long (w/o breaking the buckets) and assigning each segment to its own task. It should provide enough parallelism for CPU, while GPU may slow down while processing extremely long buckets.

On the good side, there are two interesting ideas - first, we can process the buffer in N passes, collecting on i'th pass only positions with hash%N==i. This allows to reduce memory usage N times, so for example 2 GB dictionary can be processed on GPU with 3 GB VRAM, storing found matches in ~16 GB main memory buffer. The speed should be the same, since the only difference is that we need to scan the dictionary N times prior to sorting operations.

The second neat idea is that we can build any match finder structure inside the current bucket - it may be f.e. the binary tree. Its memory usage doesn't matter (at least for CPU implementation with only a few dozen of threads) and most searches will be performed from CPU cache. So it may be the fastest implementation of maximum LZ compression, may be an order of magnitude faster than existing LZMA match finder. And with multi-pass approach, it will require only `~8*dictsize` bytes to hold matches.

In this approach, matches for position pos can be saved into match[i]...match[i+k] and {pos,i,k} stored in the match_index[]. Finally, the match_index[] is sorted by pos, so that match_index[pos] == {pos,i,k}, providing list of matches found at pos for the following compression steps. Or we can assign match_index[pos] = {i,k} directly, but this requires two more memory operations per dictionary byte.