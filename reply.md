Hi @PinpinSui and @RomeroMatt,

**Usage** and **Example 2** sections on the Wiki have been updated to  introduce the methods for distinguishing between strength-change up and strength-change down TADs.For details, please refer to the following links:

- [`Usage`](https://github.com/Tian-Dechao/diffDomain/wiki/1.1-Usage)
- [`Example 2: Testing TADs on all chromosomes`](https://github.com/Tian-Dechao/diffDomain/wiki/Example2:-Testing-TADs-on-all-chromosomes)

Thank you!

Hi @Nuturetree, the latest diffDomain still retains the normalization steps for cool files (e.g., KR). The generated new files will be saved in the same path as the input cool files, with the new file name being the original file name plus the suffix `{reso/1000}k_{hicnorm}`.cool. For example, if the input file is `A_KR.cool`, the generated new file name will be `A_KR_20k_KR.cool`. Please note that if the input file is `A_KR.cool` and `A_KR_20k_KR.cool` already exists in that path, diffDomain will directly use `A_KR_20k_KR.cool` as input without generating a new one.