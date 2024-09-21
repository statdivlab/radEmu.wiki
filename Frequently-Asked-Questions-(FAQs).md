Welcome to the radEmu wiki! This is a living document where we will be collecting great questions from users. 

## Abundance filtering

Q: Would be appropriate to perform any sort of abundance filtering prior to running radEmu?

A: Practical answer -- we recommend against abundance filtering... but we definitely recommend filtering out chimeras and contaminants according to best practices.

One of the reasons why we recommend against abundance filtering is that while restricting to a prespecified subcomposition (e.g., "I only want to look at fold changes in Bifidobacteria") is absolutely fine, restricting to a data-driven subcomposition (via abundance filtering) is a fairly complex conditioning process that radEmu's p-values don't account for. Hence our recommendation against this practice 😊

Fun fact -- at the time of writing, we don't know of any differential abundance methods that account for the impact of abundance filtering on  the distribution of test statistics either... but we know of *many* methods that perform abundance filtering as part of DA, even though they don't account for its impact! 🐈‍⬛ Just one more reason to consider `radEmu`...    