# Probabilistic high school scheduling

Can a school give students more of their first-choice classes by moving sections between periods? I built a scheduler for my high school and tested it with course requests from 21 students.

**In the follow-up run, both schedules I tested from a bank of 10,000 left fewer slots unfilled than the school timetable.** The same placement algorithm left 4 and 5 slots open on the generated timetables and 8 on the 2025–26 school timetable. Each test covered 168 slots.

## Two versions of the project

* **[Science fair project](https://github.com/Blue5GD/Probabilistic-Scheduler/tree/main)** — I generated 1,000 schedules in 12th grade. That work won first place in Mathematics at the Louisiana state competition and third place in Mathematics & Systems Software at the Greater New Orleans regional competition, along with special awards. The original write-up reports 16 and 13 non-requested courses for the two generated schedules, 8 for simulated placement on the school timetable and 33 in the survey.
* **Post-fair follow-up (this branch)** — I corrected request counts and course names, removed double counting of symmetric course conflicts, and fixed backup ranking, paired art courses and full-year request counts. I also fixed how the program loads saved schedules and refreshes seat probabilities. [See the code changes](https://github.com/Blue5GD/Probabilistic-Scheduler/commit/9a10e8db67ad2cc40825a2f8866249e91a7a64f8).

## Corrected results

I selected the minimum and maximum objective from each run before comparing student outcomes. The optimizer **minimizes** a penalty for conflicts and seat shortages. The two extremes show how that penalty relates to student outcomes. They don't tell us how a typical schedule performed.

I reran all five timetables through the corrected survey solver. The original pair comes from seeds 333 and 15 in the [archived bank](https://github.com/Blue5GD/Probabilistic-Scheduler/tree/cb7c8edd511a3eaa90b2c61f79b13a82fe285718/data). The original [schedule report](https://github.com/Blue5GD/Probabilistic-Scheduler/blob/cb7c8edd511a3eaa90b2c61f79b13a82fe285718/data/schedules.txt) identifies them as the minimum and maximum. I kept those selections and recalculated their scores with the corrected matrix.

| Timetable | Seed | Corrected penalty ↓ | Unfilled slots ↓ | First-choice slots ↑ |
|---|---:|---:|---:|---:|
| School, 2025–26 | — | 2,084.40 | 8 | 144 |
| Original bank, minimum | 333 | 1,972.17 | 16 | 138 |
| Original bank, maximum | 15 | 1,999.45 | 13 | 150 |
| Corrected bank, minimum | 8892 | 1,914.95 | **4** | 149 |
| Corrected bank, maximum | 4634 | 2,018.26 | 5 | **153** |

![Comparison of unfilled and first-choice slots across the five timetables](screenshots/corrected-comparison.png)

The new minimum left half as many slots open as the school timetable. The new maximum gave students nine more first-choice slots than the school timetable. One original timetable still delivered one more first-choice slot than the new minimum, 150 versus 149. Reducing the penalty and maximizing first choices can lead to different schedules.

### What the counts mean

Each student has eight slots. I counted empty periods directly and counted a first-choice class in each period it occupied, including both halves of a full-year course. A backup can fill a slot without increasing the first-choice count. This recount can differ from the original report, which listed 139 first choices for one generated schedule.

The survey recorded **33 courses outside students’ requests and 112 first-choice placements**. A real course outside a request list and a simulated empty slot measure different things. The solver places each student independently without competing for seats. School staff may have faced capacity limits, priority rules or other constraints the model omits. That makes a gap between simulated and actual placement a hypothesis to investigate. The results cannot establish how many real assignments would change.

### Paired comparisons

I compared the same 21 students on each pair of timetables using two-sided paired *t*-tests (20 degrees of freedom). These are exploratory, unadjusted p-values.

| Corrected schedule | Comparison | Unfilled slots | First-choice slots |
|---|---|---:|---:|
| Minimum | School | 0.1623 | 0.1710 |
| Maximum | School | 0.3786 | 0.0466 |
| Minimum | Original minimum | 0.0022 | 0.0177 |
| Minimum | Original maximum | 0.0160 | 0.8249 |
| Maximum | Original minimum | 0.0079 | 0.00095 |
| Maximum | Original maximum | 0.0423 | 0.5899 |

None of the four comparisons with the school timetable clears a Bonferroni threshold of 0.0125 for those four tests. The observed differences describe this small group from one school. Changing both the code and the bank size also makes it hard to isolate the effect of the fixes.

The original chi-square tests did not detect a difference between distributions. Large p-values alone cannot establish predictive accuracy. The repository provides only aggregate counts for observed placements, so I couldn't recompute student-level prediction errors or paired tests against observed placements.

## How the scheduler works

1. **Allocate sections.** A Dirichlet-multinomial model varies section counts using a request matrix covering roughly 600 students. A max-flow check tests teacher and section constraints.
2. **Build a timetable.** Simulated annealing moves sections among four fall and four spring periods. This run used 50,000 iterations per sample and minimized conflict energy plus six times the seat shortage.
3. **Place students.** For the comparison above, I used the [survey benchmark](secondary_programs/schedule_benchmark_survey.py) with its default weights and no seat lottery. For each profile, I called `best_student_plan_for_one_schedule`, counted `off_slots` and matched the values in `assignment` to that profile’s first-choice list.
4. **Estimate probabilities.** In a separate Monte Carlo analysis, I sampled the saved bank 20,000 times per profile for each seat model. This report counts distinct first-choice courses, so a full-year class counts once. The lottery approximates seat availability.

## Explore the run

* [10,000 saved schedules](data/schedule_bank.pkl) and [the five lowest and five highest penalties with full timetables](data/schedules.txt)
* [Course demand, capacity and section statistics](data/bank_course_stats.csv) and [availability by period](data/bank_course_period_availability.csv)
* [Monte Carlo results for the 21 profiles](data/monte_carlo_data.txt)

Use Python 3 and load pickle files only from sources you trust.

```bash
python -m pip install -r requirements.txt
python main.py
```

The default runs one example student using the included bank. To regenerate a bank, set `BUILD_SCHEDULE_BANK_ONCE = True` and `BANK_NUM_SAMPLES = 10_000` in `main.py`. Back up the files in `data/` first because generation replaces the bank and CSVs. The saved run used starting seed 7. Parallel generation and random draws can vary between runs.

## Select References

1. Abramson, D. "Constructing School Timetables Using Simulated Annealing: Sequential and Parallel Algorithms." *Management Science*, vol. 37, no. 1, 1991, pp. 98–113.
2. Blei, D. M., Ng, A. Y., & Jordan, M. I. "Latent Dirichlet Allocation." *Journal of Machine Learning Research*, vol. 3, 2003, pp. 993–1022.
3. de Valpine, P., & Harmon-Threatt, A. N. "General Models for Resource Use or Other Compositional Count Data Using the Dirichlet-multinomial Distribution." *Ecology*, vol. 94, no. 12, 2013, pp. 2678–2687.
4. Hao, X., Liu, J., Zhang, Y., & Sanga, G. "Mathematical Model and Simulated Annealing Algorithm for Chinese High School Timetabling Problems under the New Curriculum Innovation." *Frontiers of Computer Science*, vol. 15, no. 1, 2020.
5. Kiyohara, M. "High School Course Scheduling: Student Preferences and Fairness Constraints." *Proceedings of the AAAI Conference on Artificial Intelligence*, vol. 39, no. 28, 2025.
6. Rudová, H., & Murray, K. "University Course Timetabling with Soft Constraints." *Lecture Notes in Computer Science*, 2003.
