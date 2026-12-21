# Hamat
---

## Teams

| #   | Team                                                                                                               | Check-ins Done | Last Check-in | Next Check-in |
| --- | ------------------------------------------------------------------------------------------------------------------ | :------------: | ------------- | ------------- |
| 01  | [[4 Archives/3 Madaar/Hamat/Hamat Monthly Checkins/Teams/01 Digital Twin/01 Digital Twin\|Digital Twin]]                                           |      0/10      | —             | —             |
| 02  | [[4 Archives/3 Madaar/Hamat/Hamat Monthly Checkins/Teams/02 Battery Fleet and Power Equipment/02 Battery Fleet and Power Equipment\|Battery Fleet and Power Equipment]] |      0/10      | —             | —             |
| 03  | [[4 Archives/3 Madaar/Hamat/Hamat Monthly Checkins/Teams/03 Bunyan/03 Bunyan\|Bunyan]]                                                       |      0/10      | —             | —             |
| 04  | [[4 Archives/3 Madaar/Hamat/Hamat Monthly Checkins/Teams/04 Sirius/04 Sirius\|Sirius]]                                                       |      0/10      | —             | —             |
| 05  | [[4 Archives/3 Madaar/Hamat/Hamat Monthly Checkins/Teams/05 Oman Copper Eye/05 Oman Copper Eye\|Oman Copper Eye]]                                     |      0/10      | —             | —             |
| 06  | [[4 Archives/3 Madaar/Hamat/Hamat Monthly Checkins/Teams/06 Prime Team/06 Prime Team\|Prime Team]]                                               |      0/10      | —             | —             |
| 07  | [[4 Archives/3 Madaar/Hamat/Hamat Monthly Checkins/Teams/07 Biza/07 Biza\|Biza]]                                                           |      0/10      | —             | —             |
| 08  | [[4 Archives/3 Madaar/Hamat/Hamat Monthly Checkins/Teams/08 Dhura Al-Ibtikaar/08 Dhura Al-Ibtikaar\|Dhura Al-Ibtikaar]]                                 |      0/10      | —             | —             |
| 09  | [[4 Archives/3 Madaar/Hamat/Hamat Monthly Checkins/Teams/09 Rabt/09 Rabt\|Rabt]]                                                           |      0/10      | —             | —             |

---
Link to monthly check in form: https://docs.google.com/forms/d/e/1FAIpQLSdmasTMdAD2xBmHWZEO5cMVzGqy4N6ojtlNLLzYiNIjbBTHOw/viewform

Response to the form above are here: https://docs.google.com/spreadsheets/d/1up5K9sW9xJMNJjjDb3KR9CdsqDv5f20qLhwQHuK1TbA/edit?usp=sharing

## Progress (live)

```dataview
TABLE WITHOUT ID key AS "Team", length(filter(rows, (r) => r.status = "done")) AS "Done", length(rows) AS "Scheduled", max(map(filter(rows, (r) => r.status = "done"), (r) => r.month)) AS "Last check-in"
FROM #hamat/monthly-checkin
GROUP BY team
SORT key ASC
```
