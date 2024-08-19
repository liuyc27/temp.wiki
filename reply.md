Hi, @PinpinSui, Example2 on Wiki has updated mathematical definitions of strength-change TAD subtypes. To be specific:

Given a strength-change TAD :

      - m1: Median value of KR-normalized Hi-C contact frequencies within the TAD in condition 1.

      - m2: Median value of KR-normalized Hi-C contact frequencies within the same TAD region in condition 2.

      - s1: Sum of KR-normalized Hi-C contact frequencies across all condition 1 TADs.

      - s2: Sum of KR-normalized Hi-C contact frequencies across all condition 2 TADs.

      If the condition (m1 / m2) * (s1 / s2) < 1 is satisfied, the TAD is classified as a strength-change up TAD. Otherwise, it is classified as a strength-change down TAD.