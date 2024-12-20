Thank you for your data. However, there is an issue with the bed file. Please check the "2. Input format" section in the wiki to ensure the bed file is correct. It should have these columns with a header, no matter what the column names are:

- **chr1**: Chromosome name
- **x1**: TAD start point
- **x2**: TAD end point

Please ensure that the chromosome names in the **chr1** column match those in your cool file. You can use the following code to check the chromosome names in the cool file:

```python
import cooler

# Load .cool file
cool_file = cooler.Cooler('A_10dpa_20000.matrix.cool')

# Get chromosome information
chromosomes = cool_file.chroms()

# Get chromosome names
chromosome_names = list(chromosomes)
# Print chromosome names
print("Chromosomes:", chromosome_names)
```

If you encounter an "unknown label A01" error, follow these steps:

1. Check if the chromosome names in the bed file's **chr1** column match those in the cool file (`A_10dpa_20000.matrix_20k_KR.cool`). This error may occur because when you load the cool file, diffdomain generates a new cool file with resolution and normalization information in the filename suffix. The **chr1** names in the bed file must match the new cool file.
2. If they do not match, modify the **chr1** column in the bed file to match the cool file.

If you have any other questions, feel free to contact us.