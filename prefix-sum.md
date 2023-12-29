We compared our implementation of the prefix sum algorithm in Vulkan with that of mitsuba's implementation in CUDA.

The comparisons where performed on a RTX3070 laptop graphics card.
ALl elements of the input array where initialized with $1$, and the datatype was a `uint32` in both cases.

[[figures/hephaestus/prefix_sum_u32.svg]]

[[figures/mitsuba/prefix_sum_u32.svg]]
