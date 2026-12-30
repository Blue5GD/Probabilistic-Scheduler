# Probabilistic Scheduler · Corrected results

[Original science fair README](https://github.com/Blue5GD/Probabilistic-Scheduler/blob/main/README.md) · [10,000-schedule report](data/schedules.txt)

## What changed

I corrected course names and request counts, stopped counting some course conflicts twice, and fixed how the simulator ranks backups, handles paired art classes and counts full-year courses. It now refreshes seat probabilities when loading a saved schedule bank.

## Corrected results

I used the same placement rules for 21 students on the school timetable and the two extremes from [10,000 generated schedules](data/schedule_bank.pkl).

| Timetable | Unfilled slots ↓ | First-choice slots ↑ |
|---|---:|---:|
| School, 2025–26 | 8 | 144 |
| Lowest penalty | **4** | 149 |
| Highest penalty | 5 | **153** |

![Unfilled and first-choice slots on the school timetable and both extremes from each run](screenshots/corrected-comparison.png)

The lowest penalty halved unfilled slots compared with the school timetable. The highest penalty gave students the most first choices. Optimizing for fewer conflicts and seat shortages can miss that second goal.

The simulation placed students independently without competition for seats. None of the four differences against the school timetable reached statistical significance after Bonferroni correction.
