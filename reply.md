Hi, @PinpinSui, Usage and Example 2 on Wiki has updated the method to distinguish between strength-change up and strength-change down TADs. The command is as follows.

`python diffdomain-py3/subdivide_strength_change.py -f <result_of_classification.py> -h1 <hic_file_of_Condition1> -h2 <hic_file_of_Condition2> -t1 <tadlist_of_hic1> -t2 <tadlist_of_hic2>`

Here, `<result_of_classification.py>` is the output from the classification method, `<hic_file_of_Condition1> `refers to the Hi-C file for biological condition 1, `<hic_file_of_Condition2>` refers to the Hi-C file for biological condition 2,  `<tadlist_of_hic1> `and `<tadlist_of_hic2>` represent the lists of TADs identified in Condition 1 and Condition 2, respectively.