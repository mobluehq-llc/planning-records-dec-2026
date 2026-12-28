# Planning benchmark solutions, December 2026

Solutions below the best published or listed values for public planning benchmarks: home health care routing (two formulations), hospital timetabling, railway timetabling, passenger-oriented timetabling and project scheduling. Each file can be checked with the benchmark's own validator; the TimPassLib and PSPLIB solutions were checked with our own checkers only (see those sections). The results are by Adam Faust, MOBLUEHQ, Inc. Some of these results were found using AL, the automated learning software developed by MOBLUEHQ; others were found using processes developed for AL. Some were improved starting from solutions in the hhcrsp and UHHC repositories, the R4L3 solution was improved starting from the PESPlib solution by Ramos listed at the time, and the Erding_NDP_S021 solution was improved starting from the TimPassLib timetable by M. Hendriks.

## Home health care routing and scheduling (Mankowska et al. 2014)

36 instances. Cost = (distance + total tardiness + maximum tardiness) / 3, as in the hhcrsp repository (https://github.com/iolab-uniud/hhcrsp). "Best published" is the lowest of three values: the lowest best value in Tables 6 and 7 of Ceschia, Di Gaspero, Rosati and Schaerf, International Transactions in Operational Research 33 (2026) 38-67, https://doi.org/10.1111/itor.13585, which include the authors' own results and those of Mankowska et al. (2014), Lasfargeas et al. (2019) and Kummer et al. (2020, 2024); the best-solutions table in the hhcrsp repository (solutions/mankowska_best.md); and Tables 3 and 4 of Montemanni, Ceschia and Schaerf, EURO Journal on Computational Optimization 13 (2025) 100101, https://doi.org/10.1016/j.ejco.2024.100101, which give one decimal. Their column of repository values repeats the repository's table, rounded; for those we give the repository's fuller value. The "Source" column says which. Instance groups B-G hold 25, 50, 75, 100, 200 and 300 patients.

Solutions are in `hhc_mankowska/solutions/`, in the hhcrsp solution format. `hhc_mankowska/validator_output/` holds the output of the hhcrsp repository's `validator.py` for each one: the validator accepts each solution and reports the total cost shown. Each file holds its full output.

| Instance | File | Best published | Source | This solution |
|---|---|---|---|---|
| C6 | InstanzCPLEX_HCSRP_50_6 | 813.25 | paper | 811.053 |
| D4 | InstanzCPLEX_HCSRP_75_4 | 770.60 | paper | 761.581 |
| D6 | InstanzCPLEX_HCSRP_75_6 | 688.15 | paper | 686.676 |
| D7 | InstanzCPLEX_HCSRP_75_7 | 564.552 | repository | 560.645 |
| D8 | InstanzCPLEX_HCSRP_75_8 | 647.95 | paper | 644.546 |
| D9 | InstanzCPLEX_HCSRP_75_9 | 650.301 | repository | 649.816 |
| D10 | InstanzCPLEX_HCSRP_75_10 | 1152.1 | repository | 1148.598 |
| E1 | InstanzVNS_HCSRP_100_1 | 1255.93 | repository | 1247.417 |
| E2 | InstanzVNS_HCSRP_100_2 | 778.38 | repository | 773.102 |
| E3 | InstanzVNS_HCSRP_100_3 | 757.834 | repository | 740.798 |
| E4 | InstanzVNS_HCSRP_100_4 | 679.57 | paper | 669.614 |
| E5 | InstanzVNS_HCSRP_100_5 | 707.682 | repository | 702.943 |
| E6 | InstanzVNS_HCSRP_100_6 | 748.906 | repository | 738.716 |
| E7 | InstanzVNS_HCSRP_100_7 | 679.048 | repository | 668.730 |
| E8 | InstanzVNS_HCSRP_100_8 | 707.114 | repository | 702.420 |
| E9 | InstanzVNS_HCSRP_100_9 | 840.14 | paper | 825.493 |
| F1 | InstanzVNS_HCSRP_200_1 | 1229.68 | paper | 1209.864 |
| F2 | InstanzVNS_HCSRP_200_2 | 1206.94 | repository | 1166.957 |
| F3 | InstanzVNS_HCSRP_200_3 | 1128.6 | repository | 1098.767 |
| F4 | InstanzVNS_HCSRP_200_4 | 1027.68 | paper | 1025.686 |
| F5 | InstanzVNS_HCSRP_200_5 | 1191.46 | repository | 1185.709 |
| F6 | InstanzVNS_HCSRP_200_6 | 1219.84 | repository | 1188.575 |
| F7 | InstanzVNS_HCSRP_200_7 | 1062.99 | repository | 1023.321 |
| F8 | InstanzVNS_HCSRP_200_8 | 1070.92 | repository | 1047.888 |
| F9 | InstanzVNS_HCSRP_200_9 | 1177.93 | repository | 1144.244 |
| F10 | InstanzVNS_HCSRP_200_10 | 1260.04 | repository | 1241.349 |
| G1 | InstanzVNS_HCSRP_300_1 | 1650.16 | repository | 1584.146 |
| G2 | InstanzVNS_HCSRP_300_2 | 1591.75 | repository | 1523.996 |
| G3 | InstanzVNS_HCSRP_300_3 | 1379.68 | repository | 1348.151 |
| G4 | InstanzVNS_HCSRP_300_4 | 1418.59 | repository | 1361.244 |
| G5 | InstanzVNS_HCSRP_300_5 | 1540.88 | repository | 1486.159 |
| G6 | InstanzVNS_HCSRP_300_6 | 1619.5 | repository | 1559.562 |
| G7 | InstanzVNS_HCSRP_300_7 | 1468.5 | repository | 1406.131 |
| G8 | InstanzVNS_HCSRP_300_8 | 1420.91 | repository | 1375.475 |
| G9 | InstanzVNS_HCSRP_300_9 | 1742.76 | repository | 1675.749 |
| G10 | InstanzVNS_HCSRP_300_10 | 1634.01 | repository | 1572.789 |

Correction: versions 1.0 to 1.18 also listed B6 (440.929), D3 (612.869) and D5 (649.714) as below the best published values. That was wrong. Montemanni, Ceschia and Schaerf (2025, available online 5 December 2024) had already reported 440.9, 612.9 and 649.7 for them. Rounded to one decimal, our values are the same. We had not compared with that paper. The three have been removed.

Version 1.27 replaces the solutions for D8, E3, E8, F5 to F10 and G1 to G10 with cheaper ones; the values they replace were D8 (645.917), E3 (753.206), E8 (706.174), F5 (1190.778), F6 (1216.531), F7 (1038.735), F8 (1056.390), F9 (1177.866), F10 (1256.937), G1 (1641.246), G2 (1566.528), G3 (1377.235), G4 (1414.057), G5 (1521.714), G6 (1599.960), G7 (1466.542), G8 (1413.209), G9 (1736.828), G10 (1630.903). We sent earlier solutions for E1, E4, F1 and G6 to the hhcrsp maintainers, and the version 1.27 solutions on 23 Dec 2026. The D4 solution (761.581) replaces earlier ones (767.714, then 761.919), the D7 solution of version 1.27 (563.008) replaced earlier ones (563.428, then 563.332), the D9 and E9 solutions (649.816, 829.535) replace earlier ones (649.828, 838.623), and the E1 solution (1255.026) replaces an earlier one (1255.196). The F1 solution of version 1.27 (1221.610) replaced an earlier one (1224.479). Version 1.29 replaces D8 (645.869) and F8 (1055.700) with cheaper solutions (644.546 and 1054.146); both were sent to the hhcrsp maintainers on 23 Dec 2026. Version 1.30 replaces D10 (1148.653), E2 (777.748), F9 (1169.550) and G10 (1616.010) with cheaper solutions (1148.598, 777.035, 1168.287 and 1613.753); these four were sent on 23 Dec 2026. Version 1.32 replaces D7 (563.008), E4 (670.839), F1 (1221.610), F2 (1195.234), F3 (1123.270), F10 (1249.709), G1 (1635.738), G2 (1566.261), G3 (1371.599), G4 (1399.980), G5 (1518.618), G6 (1594.618), G7 (1458.564), G9 (1727.121) and G10 (1613.753) with cheaper solutions (the values in the table); these fifteen had not been sent when version 1.32 was released. Version 1.33 replaces E2 (777.035) and G4 (1394.908) with cheaper solutions (776.986 and 1394.828); these two had not been sent when version 1.33 was released. Version 1.34 replaces G4 (1394.828) with a cheaper solution (1390.792), which had not been sent when version 1.34 was released. Version 1.35 replaces E3 (749.923) and F8 (1054.146) with cheaper solutions (749.353 and 1053.529); the two new solutions had not been sent when version 1.35 was released. Version 1.36 replaces G1 (1625.005) and G4 (1390.792) with cheaper solutions (1624.632 and 1384.010); the two new solutions had not been sent when version 1.36 was released. Version 1.38 replaces G8 (1410.291) with a cheaper solution (1410.174), which had not been sent when version 1.38 was released. On 24 Dec 2026 we sent the version 1.38 solutions for D7, E2, E3, E4, F1, F2, F3, F8, F10 and G1 to G10 to the hhcrsp maintainers. Version 1.39 replaces G4 (1384.010) with a cheaper solution (1380.038), which had not been sent when version 1.39 was released. Version 1.40 replaces F1 (1219.866), F6 (1214.107), F8 (1053.529), G3 (1368.996), G6 (1594.364) and G8 (1410.174) with cheaper solutions (1215.946, 1213.860, 1051.022, 1368.961, 1593.151 and 1403.482), which had not been sent when version 1.40 was released. Version 1.41 replaces E3 (749.353), F1 (1215.946), G6 (1593.151) and G8 (1403.482) with cheaper solutions (742.846, 1212.888, 1590.051 and 1403.456), which had not been sent when version 1.41 was released. On 25 Dec 2026 we sent the version 1.41 solutions for E3, F1, F6, F8, G3, G4, G6 and G8 to the maintainers. Version 1.42 replaces G5 (1518.367) and G10 (1607.979) with cheaper solutions (1516.521 and 1607.632), which had not been sent when version 1.42 was released. Version 1.43 replaces G1 (1624.632), G3 (1368.961), G5 (1516.521), G6 (1590.051) and G10 (1607.632) with cheaper solutions (1620.967, 1359.848, 1514.832, 1588.030 and 1604.764), which had not been sent when version 1.43 was released. Version 1.44 replaces G9 (1715.357) with a cheaper solution (1701.776), which had not been sent when version 1.44 was released. On 26 Dec 2026 we sent the version 1.44 solutions for G1, G3, G5, G6, G9 and G10 to the maintainers. Version 1.45 replaces D6 (686.722), D7 (562.620), E1 (1255.026), E2 (776.986), E3 (742.846), E4 (670.133), E6 (740.958), E7 (677.385), E8 (704.600), E9 (829.535), F1 (1212.888), F2 (1193.920), F3 (1121.424), F4 (1026.561), F5 (1188.104), F6 (1213.860), F7 (1033.835), F8 (1051.022), F9 (1168.287), F10 (1248.688), G1 (1620.967), G2 (1564.983), G3 (1359.848), G4 (1380.038), G5 (1514.832), G6 (1588.030), G7 (1456.389), G8 (1403.456), G9 (1701.776) and G10 (1604.764) with cheaper solutions (the values in the table), each improved from our own earlier solution; these thirty had not been sent when version 1.45 was released. Before version 1.27, D8 was 647.733, then 645.917; F7 was 1041.420, then 1038.735; G2 was 1566.994, then 1566.528.

## Unified home health care routing (UHHC): Bazirha et al. (2023a) instances

| Instance | Best published (Ceschia et al. 2027, Table 9) | Lower bound (Table 9) | This solution |
|---|---|---|---|
| K1 | 77 | 38 | 70 |
| K2 | 64.5 | 57.5 | 62.5 |
| K4 | 381 | 84 | 347 |
| K5 | 191.5 | 63 | 180.5 |
| K6 | 219 | 82.5 | 206.5 |
| K7 | 165.5 | 42.5 | 146.5 |
| K8 | 61.5 | 39 | 46 |
| K9 | 98 | 40.5 | 95.5 |
| L1 | 152 | 0 | 105 |
| L2 | 90 | none | 41.5 |
| L3 | 121.5 | none | 48 |
| L4 | 403 | none | 209 |
| L5 | 202 | 0 | 100 |
| L6 | 429 | none | 364 |
| L7 | 183.5 | 0 | 136.5 |
| L8 | 128.5 | 0 | 88 |
| N1001 (Table 9: N 100 p) | 57 | none | 42.5 |
| N2001 (Table 9: N 200 p) | 138 | none | 48.5 |

The solutions, `uhhc/<instance>.sol.json`, are for the instances as translated in the UHHC repository, https://github.com/iolab-uniud/uhhc. The repository's validator accepts each one; its output is in `uhhc/<instance>_validator_output.txt`. The K2, K7, K8, K9, L1, L2, L3 and N1001 files state their cost components, and the validator reports them consistent with its own; the other files leave `cost_components` empty, so the validator's final step (comparing stated costs) has nothing to compare. In every case the totals are the ones the validator computes. As Appendix A of Ceschia, Da Ros, Di Gaspero, Mancini, Maniezzo, Montemanni, Rosati and Schaerf, International Transactions in Operational Research 34 (2027) 1580-1625, https://doi.org/10.1111/itor.70140, explains, the translated objective is doubled, so the validator's total is divided by 2 for comparison with Table 9 (for example, L3: 96 / 2 = 48; K4: 694 / 2 = 347; L8: 176 / 2 = 88). For L2, L3, L4, L6, N 100 p and N 200 p, Table 9 has values from simulated annealing only; neither exact method reports a solution or a lower bound. For L1, L5, L7 and L8, one exact method reports a lower bound of 0 and an upper bound (335.5, 440.5, 291 and 281); the best published values, 152, 202, 183.5 and 128.5, are from simulated annealing. The instances are those of Bazirha, Benmansour and Kadrani, "An efficient two-phase heuristic for the home care routing and scheduling problem", Computers & Industrial Engineering 181 (2023) 109329. The K1, L6 and N2001 solutions were improved starting from solutions in the UHHC repository (CC BY 4.0, by the authors of the 2027 paper). K2, K4, K5, K6, K7, K8, K9, L1, L2, L3, L4, L5, L7, L8 and N1001 were not. The L3 solution (48; validator total 96) replaces earlier ones (91, then 52.5), the L2 solution (41.5; validator total 83) replaces earlier ones (86.5, then 85, then 68.5), and the K6 solution (206.5; validator total 413) replaces the earlier one (217.5); the L4 solution of version 1.32 (240; validator total 480) replaced earlier ones (384.5, then 309, then 277.5), and the L8 solution of version 1.15 (101.5; validator total 203) replaced earlier ones (118, then 111). The K8 solution (46; validator total 92) replaces the earlier one (46.5). The K1 solution (70; validator total 140) replaces the earlier one (75), the K4 solution (347; validator total 694) replaces the earlier one (349), the L1 solution of version 1.31 (115; validator total 230) replaced earlier ones (119, then 118.5, then 117), and the N2001 solution of version 1.32 (59; validator total 118) replaced earlier ones (105, then 78, then 76.5, then 70.5). Version 1.32 adds K7 (validator total 293) and L7 (validator total 305), and replaces the K5 solution (186) with a cheaper one (180.5; validator total 361). Version 1.33 replaces the L7 solution (152.5; validator total 305) with a cheaper one (136.5; validator total 273). Version 1.34 replaces the L1 solution (115; validator total 230) and the N1001 solution (47; validator total 94) with cheaper ones (105 and 45; validator totals 210 and 90). Version 1.35 replaces the L4 solution (240; validator total 480) with a cheaper one (232; validator total 464). Version 1.36 replaces the N1001 solution (45; validator total 90) with a cheaper one (42.5; validator total 85). Version 1.38 replaces the L6 solution (374.5; validator total 749) with a cheaper one (369; validator total 738). Version 1.39 replaces the L4 solution (232; validator total 464) with a cheaper one (218; validator total 436). Version 1.40 replaces the L4 (218), L5 (153), L8 (101.5) and N2001 (59) solutions with cheaper ones (209, 100.5, 95 and 49.5; validator totals 418, 201, 190 and 99). Version 1.41 replaces the L5 (100.5) and N2001 (49.5) solutions with cheaper ones (100 and 48.5; validator totals 200 and 97). Version 1.43 replaces the L6 (369) and L8 (95) solutions with cheaper ones (364 and 88; validator totals 728 and 176).

The repository's validator does not check every rule of the problem's definition: it does not require a patient's services to share one time window or to be given by different caregivers, and its simultaneous-start check cannot fail. We therefore also checked each solution with our own checker (not included here) against the following rules of the problem definition in Ceschia et al. (2027): every required service is delivered exactly once by a qualified caregiver; all services of a patient fall within one of that patient's time windows; a patient's two services are given by two different caregivers, and simultaneous services start together; travel times are respected and each visit lasts exactly its service duration; and every caregiver returns to the depot within the shift.

## Unified home health care routing (UHHC): the new dataset of Ceschia et al. (2027)

| Instance | Best published (Ceschia et al. 2027, Table 10) | Lower bound (Table 10) | This solution, strict lunch | This solution, any lunch the validator accepts |
|---|---|---|---|---|
| i-054 | 65,188 | none | 53,378 | 53,168 |
| i-077 | 16,164 | none | 14,452 | 14,452 |
| i-083 | 12,831 | 7,349 | 10,565 | 10,565 |
| i-100 | 14,744 | 14,538 | 14,676 | 14,676 |
| i-126 | 47,475 | none | 38,303 | 38,303 |
| i-164 | 58,873 | none | 52,947 | 52,069 |
| i-185 | 26,591 | none | 23,814 | 23,814 |
| i-219 | 11,086 | none | 9,871 | 9,871 |
| i-235 | 4,702 | 1,913 | 3,086 | 3,086 |
| i-263 | 36,933 | none | 32,246 | 32,246 |
| i-316 | 10,196 | 9,063 | 9,942 | 9,871 |
| i-360 | 46,205 | none | 39,964 | 39,631 |
| i-369 | 25,225 | 16,402 | 23,292 | 23,292 |
| i-406 | 25,260 (repository) | none | 23,897 | 23,897 |
| i-414 | 33,457 | 24,660 | 29,992 | 29,992 |
| i-446 | 21,463 | 15,965 | 20,318 | 20,318 |

**Two readings of the lunch rule.** The repository's validator accepts a lunch taken at a patient's home either after the visit there or before it. In the solutions the authors published, each lunch comes just before the next visit, at that patient's home. We asked the authors on 24 December 2026 which is intended and have no answer yet, so we give our cheapest solution under each reading. "Strict lunch" means every lunch is placed as in the authors' published solutions. "Any lunch the validator accepts" also allows a lunch just after a visit, which their published solutions never use. Where one solution is the cheapest under both, the two columns show the same value. The strict reading is probably the intended one: the validator also accepts plans for i-116 below the value the paper proves optimal, so we claim nothing for i-116. If it is confirmed, only the strict column stands. All sixteen strict values are below the best published ones.

The solutions are `uhhc/<instance>.sol.json`. For i-054, i-164, i-316 and i-360 that file is the "any lunch" solution, and the strict one is in `uhhc/strict_lunch/`. The validator does not charge waiting that directly follows a lunch taken first thing in a shift: both i-054 solutions have 122 minutes of it, and the strict i-164 solution has 8.

For i-406, the SA best-value cell of Table 10 is misprinted (it shows "b"), so we compare with the authors' simulated annealing solution in their repository, whose stated costs add up to 25,260.

The instances are `instances/validation/<instance>.json` in the UHHC repository; each solution's validator output is next to it, in `<instance>_validator_output.txt`. The repository's validator accepts each solution. The values shown are the validator's totals, on the same scale as Table 10 (no halving, unlike Table 9). As above, the files leave `cost_components` empty. In this formulation lateness, overtime, unvisited optional patients and missed lunch breaks are costs, not violations. We also checked each solution with our own checker (not included here) against the hard rules: every required service of each visited patient is delivered once by a qualified caregiver; travel times are respected and each visit lasts exactly its service duration; all services of a patient start within one of that patient's time windows; where a patient has two services, two different caregivers give them; simultaneous services start together and sequential ones start within their stated gap; lunch breaks start within their window; and each lunch break is taken at a patient that caregiver visits, just before or just after that visit, or at the depot by a caregiver with no visits. The i-235 solution was improved starting from the repository's CP-SAT reference solution (`solutions/cp-sat/i-235.sol.json`, 4,702, the value in Table 10); versions 1.7 to 1.10 wrongly said it was not built from a repository solution. The i-100 solution was improved starting from the repository's CP-SAT reference solution (`solutions/cp-sat/i-100.sol.json`, 14,744, the value in Table 10). Of the other fourteen, the thirteen first published by version 1.41 did not start from a repository solution then; we have not traced the starting plans of the newer solutions, or of i-406. For i-100 and i-235 the best published value is the exact method's (CP-SAT) upper bound; simulated annealing's best values are 15,119 and 6,021. The i-054, i-077, i-083, i-126, i-164, i-219, i-235, i-316, i-360, i-414 and i-446 solutions replace earlier ones (61,620, then 59,301, then 56,890; 15,167; 12,018; 44,594, then 42,279; 56,007, then 55,175, then 53,121; 10,839, then 10,570, then 10,131; 4,156; 9,899; 43,681; 31,110, then 30,162; and 21,037). Version 1.42 adds i-406 and the strict column, and replaces the solutions for i-054 (53,207), i-077 (15,088), i-083 (11,588), i-126 (39,050), i-185 (26,013), i-219 (9,877), i-235 (3,721), i-263 (36,893), i-360 (39,691), i-369 (23,865), i-414 (30,062), i-446 (20,734) with cheaper ones. Version 1.43 replaces the solutions for i-077 (14,724 strict, 14,579 any lunch), i-083 (10,806), i-185 (23,914), i-263 (32,723), i-369 (23,323), i-406 (24,186) and i-446 (20,635 strict, 20,494 any lunch) with cheaper ones; the new i-077 and i-446 solutions are the cheapest we have under both readings. Version 1.45 replaces the solutions for i-077 (14,549), i-083 (10,609), i-263 (32,392), i-369 (23,303) and i-446 (20,442) with cheaper ones, each also the cheapest we have under both readings.

## Hospital timetabling: IHTP (IHTC-2024)

| Instance | Listed best on 15 Dec 2026 | This solution |
|---|---|---|
| i10 | 20,420 | 20,415 |
| i15 | 12,171 | 12,166 |

Both pass the official IHTP_Validator with no violations; its output is in `ihtp/`. The i10 value of 20,420 listed then was our own earlier submission (14 Dec 2026); the i15 value listed then was by Sangyeon Wang (12 Dec 2026). Both were sent to the official board, https://ihtc2024.github.io/ihtp/index.html, on 15 Dec 2026. On 24 Dec 2026 the board listed lower values: 20,400 for i10 and 12,066 for i15. Those solutions are not in this record.

Our i10 and i15 plans were improved starting from plans by Sangyeon Wang, posted on the IHTC 2024 board on 12 December 2026. Both keep every patient's day and room from those plans. The board states no licence for submitted plans. Our CC BY 4.0 licence covers only our own contribution to these files, not Sangyeon Wang's work.

## Railway timetabling: PESPlib

| Instance | Listed best at comparison | This solution | Sent to TimPassLib |
|---|---|---|---|
| R2L2 | 38,783,647 | 38,770,727 | 23 Dec 2026 |
| R3L4 | 31,553,558 | 31,550,230 | 24 Dec 2026 |
| R4L1 | 46,345,944 | 46,345,460 | 19 Dec 2026 |
| R4L2 | 46,062,018 | 46,051,456 | 22 Dec 2026 |
| R4L3 | 43,245,224 | 43,240,650 | 19 Dec 2026 |

`pesplib/<instance>_Timetable.csv` gives a time for each event (4,204 for R2L2, 8,180 for R3L4, 4,932 for R4L1, 5,048 for R4L2, 6,368 for R4L3). PESPlib's verification program (verification.cpp, https://timpasslib.aalto.fi/pesplib.html) reports each feasible with the objective shown; its output is in `pesplib/`. The program reads activity durations, so each timetable was converted to durations, d = L + ((t_j − t_i − L) mod 60), before checking. The R4L3 solution (43,240,650) was improved starting from the listed solution by Ramos (43,245,224). It replaces the 43,243,881 solution of version 1.6; both were sent on 19 Dec 2026, and the earlier one was not listed. The R2L2 solution (38,770,727) was sent on 23 Dec 2026; it replaces the 38,773,694 one in earlier versions, which was sent on 15 Dec 2026 and not listed. The R3L4 solution (31,550,230, new in version 1.37) was sent on 24 Dec 2026; it replaces the 31,551,440 one (sent on 19 Dec 2026; not listed) and, before that, the 31,552,348 one (sent on 15 Dec 2026; not listed). When the PESPlib page was last read, on 24 Dec 2026, none of the solutions here was yet listed. The comparison is with the value listed that day; for each solution it is the same as on the day it was sent. All five listed values are by Ramos.

## Passenger-oriented timetabling: TimPassLib

| Instance | Listed best at comparison | This solution | Sent to TimPassLib |
|---|---|---|---|
| Erding_NDP_S021 (1,132 events) | 12,235,118 | 12,235,019 | 24 Dec 2026 |

`timpasslib/Erding_NDP_S021_Timetable.csv` gives a time for each of the instance's 1,132 events, in TimPassLib's timetable format (https://timpasslib.aalto.fi/format.html). The objective is the passengers' total travel time, with shortest-path routing and the instance's change penalty of 5. It was checked with two checkers we wrote separately, each of which reproduces the listed 12,235,118 timetable's value exactly; TimPassLib's own verification script was not run. The listed value is by M. Hendriks (18 Oct 2026); the comparison is with the value listed on 22 Dec 2026. This solution replaces our 12,235,070 one, which was sent that day, and was improved starting from the timetable by M. Hendriks.

## Project scheduling: PSPLIB

| Instance | Listed best on 25 Dec 2026 | Listed lower bound | This solution |
|---|---|---|---|
| j1206_5 (120 activities) | 125 | 115 | 124 |

This is the resource-constrained project scheduling problem: find the shortest schedule in which every activity waits for its predecessors and no resource is used beyond its capacity. The solution is shorter than the value listed on PSPLIB (https://www.om-db.wi.tum.de/psplib/) on 25 December 2026, which is by D. Sun and S. Zhou (27 June 2007). It is not proven optimal: the best lower bound we found is 117 (Schutt, Feydy and Stuckey, https://arxiv.org/abs/1208.3015, Table 8). We have not searched every paper for better values that were not sent to PSPLIB. `psplib/j1206_5_schedule.csv` gives the start time of each job, numbered 1 to 122 as in the instance file (1 and 122 are the dummy start and end). It was checked with two checkers we wrote separately: all precedence and capacity rules are met and the length is 124.

## Withdrawn

Version 1.2 included a solution for UHHC instance K2. It was withdrawn in version 1.3: for two patients it places the patient's two services in different time windows, which the problem's definition does not allow (all services of a patient must fall within the same time window), although the repository's validator accepted it. The K2 solution added in version 1.14 (62.5; validator total 125) is a different solution, and our checker finds no such violation in it.

## Licence

Our own contribution to the solution files is released under CC BY 4.0. Work by others that we started from stays theirs. Please cite this record or credit "Adam Faust, MOBLUEHQ, Inc."
