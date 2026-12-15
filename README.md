# Planning benchmark solutions, December 2026

Solutions below the best published or listed values for three public planning benchmarks: home health care routing, hospital timetabling and railway timetabling. Each file can be checked with the benchmark's own validator. The results are by Adam Faust, MOBLUEHQ, Inc. They were found with AL, the automated learning software developed by MOBLUEHQ, using stock solvers. Some were improved starting from solutions in the hhcrsp repository.

## Home health care routing and scheduling (Mankowska et al. 2014)

38 instances. Cost = (distance + total tardiness + maximum tardiness) / 3, as in the hhcrsp repository (https://github.com/iolab-uniud/hhcrsp). "Best published" is the lowest best value reported in Tables 6 and 7 of Ceschia, Di Gaspero, Rosati and Schaerf, International Transactions in Operational Research 33 (2026) 38-67, https://doi.org/10.1111/itor.13585. Those tables include the authors' own results and those of Mankowska et al. (2014), Lasfargeas et al. (2019) and Kummer et al. (2020, 2024). Instance groups B-G hold 25, 50, 75, 100, 200 and 300 patients.

Solutions are in `hhc_mankowska/solutions/`, in the hhcrsp solution format. `hhc_mankowska/validator_output/` holds the output of the hhcrsp repository's `validator.py` for each one: the validator accepts each solution and reports the total cost shown.

| Instance | File | Best published | This solution |
|---|---|---|---|
| B6 | InstanzCPLEX_HCSRP_25_6 | 447.8 | 440.929 |
| D3 | InstanzCPLEX_HCSRP_75_3 | 613.12 | 612.869 |
| D4 | InstanzCPLEX_HCSRP_75_4 | 770.60 | 767.714 |
| D5 | InstanzCPLEX_HCSRP_75_5 | 651.65 | 649.714 |
| D6 | InstanzCPLEX_HCSRP_75_6 | 688.15 | 686.722 |
| D7 | InstanzCPLEX_HCSRP_75_7 | 565.78 | 563.716 |
| D8 | InstanzCPLEX_HCSRP_75_8 | 647.95 | 647.733 |
| D9 | InstanzCPLEX_HCSRP_75_9 | 651.10 | 649.828 |
| D10 | InstanzCPLEX_HCSRP_75_10 | 1155.89 | 1148.653 |
| E1 | InstanzVNS_HCSRP_100_1 | 1257.71 | 1255.196 |
| E2 | InstanzVNS_HCSRP_100_2 | 780.57 | 777.748 |
| E3 | InstanzVNS_HCSRP_100_3 | 758.24 | 753.206 |
| E4 | InstanzVNS_HCSRP_100_4 | 679.57 | 670.839 |
| E5 | InstanzVNS_HCSRP_100_5 | 714.00 | 702.943 |
| E6 | InstanzVNS_HCSRP_100_6 | 751.26 | 740.958 |
| E7 | InstanzVNS_HCSRP_100_7 | 680.55 | 677.385 |
| E8 | InstanzVNS_HCSRP_100_8 | 708.08 | 706.174 |
| E9 | InstanzVNS_HCSRP_100_9 | 840.14 | 838.623 |
| F1 | InstanzVNS_HCSRP_200_1 | 1229.68 | 1224.479 |
| F2 | InstanzVNS_HCSRP_200_2 | 1214.39 | 1195.234 |
| F3 | InstanzVNS_HCSRP_200_3 | 1136.95 | 1123.270 |
| F4 | InstanzVNS_HCSRP_200_4 | 1027.68 | 1026.561 |
| F5 | InstanzVNS_HCSRP_200_5 | 1214.61 | 1190.778 |
| F6 | InstanzVNS_HCSRP_200_6 | 1231.47 | 1216.531 |
| F7 | InstanzVNS_HCSRP_200_7 | 1063.33 | 1041.420 |
| F8 | InstanzVNS_HCSRP_200_8 | 1077.12 | 1056.390 |
| F9 | InstanzVNS_HCSRP_200_9 | 1183.69 | 1177.866 |
| F10 | InstanzVNS_HCSRP_200_10 | 1274.71 | 1256.937 |
| G1 | InstanzVNS_HCSRP_300_1 | 1668.14 | 1641.246 |
| G2 | InstanzVNS_HCSRP_300_2 | 1633.70 | 1566.994 |
| G3 | InstanzVNS_HCSRP_300_3 | 1387.44 | 1377.235 |
| G4 | InstanzVNS_HCSRP_300_4 | 1448.65 | 1414.057 |
| G5 | InstanzVNS_HCSRP_300_5 | 1547.88 | 1521.714 |
| G6 | InstanzVNS_HCSRP_300_6 | 1630.98 | 1599.960 |
| G7 | InstanzVNS_HCSRP_300_7 | 1494.00 | 1466.542 |
| G8 | InstanzVNS_HCSRP_300_8 | 1444.88 | 1413.209 |
| G9 | InstanzVNS_HCSRP_300_9 | 1762.51 | 1736.828 |
| G10 | InstanzVNS_HCSRP_300_10 | 1664.70 | 1630.903 |

We have sent four of these (E1, E4, F1, G6) to the hhcrsp maintainers.

## Hospital timetabling: IHTP (IHTC-2024)

| Instance | Listed best on 15 Dec 2026 | This solution |
|---|---|---|
| i10 | 20,420 | 20,415 |
| i15 | 12,171 | 12,166 |

Both pass the official IHTP_Validator with no violations; its output is in `ihtp/`. The listed i10 value of 20,420 is our own earlier submission (14 Dec 2026); the listed i15 value is by Sangyeon Wang (12 Dec 2026). Both were sent to the official board, https://ihtc2024.github.io/ihtp/index.html, on 15 Dec 2026.

## Railway timetabling: PESPlib

| Instance | Listed best on 15 Dec 2026 | This solution |
|---|---|---|
| R2L2 | 38,783,647 | 38,773,694 |

`pesplib/R2L2_Timetable.csv` gives a time for each of the 4,204 events. PESPlib's verification program (verification.cpp) reports it feasible with objective 38,773,694; its output is in `pesplib/`. It was sent to TimPassLib, https://timpasslib.aalto.fi/pesplib.html, on 15 Dec 2026.

## Licence

The solution files are released under CC BY 4.0. Please cite this record or credit "Adam Faust, MOBLUEHQ, Inc."
