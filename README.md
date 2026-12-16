# openGym pull requests

These two proposed changes target [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) on `main`. Each link opens a prefilled pull request form. Review the diff and select **Create pull request** once per branch. The second branch includes the first commit.

## 1. Add optional advanced body metrics to individual weigh-ins

[Open prefilled pull request 1](https://github.com/DuarteSantos8/openGym/compare/main...xOscarCodes:feat/advanced-body-metrics?expand=1&title=Add+optional+advanced+body+metrics+to+individual+weigh-ins&body=%23%23%23+What+and+why%0A%0AA+smart+scale+can+give+several+readings+at+once.+People+can+now+save+any+of+them+with+the+corresponding+weigh-in.+The+extra+fields+stay+collapsed+by+default%2C+and+Quick+check-in+still+asks+only+for+weight.%0A%0A%3C%21--+before-and-after%3Astart+--%3E%0A%7C+Before+%7C+After+%7C%0A%7C%3A---%3A%7C%3A---%3A%7C%0A%7C+%21%5BBefore%5D%28https%3A%2F%2Fraw.githubusercontent.com%2FxOscarCodes%2FopenGym%2F09a7970e3b30373108b3453cadc426e44c092ec9%2Fcaptures%2Fweight-before.png%29+%7C+%21%5BAfter%5D%28https%3A%2F%2Fraw.githubusercontent.com%2FxOscarCodes%2FopenGym%2F09a7970e3b30373108b3453cadc426e44c092ec9%2Fcaptures%2Fweight-after.png%29+%7C%0A%0A%3Cdetails%3E%0A%3Csummary%3EExpanded+form+with+sample+readings%3C%2Fsummary%3E%0A%0A%7C+Preview+%28Sample+scale+readings%29+%7C%0A%7C%3A---%3A%7C%0A%7C+%21%5BPreview%5D%28https%3A%2F%2Fraw.githubusercontent.com%2FxOscarCodes%2FopenGym%2F09a7970e3b30373108b3453cadc426e44c092ec9%2Fcaptures%2Fweight-form.png%29+%7C%0A%0A%3C%2Fdetails%3E%0A%0A%3C%21--+before-and-after%3Aend+--%3E%0A%0A%23%23%23+How+to+try+it%0A%0A1.+Go+to+%2A%2AStats+%E2%86%92+Body+%E2%86%92+Log%2A%2A+and+expand+%2A%2AAdvanced+metrics%2A%2A.%0A2.+Enter+any+combination+of+body+fat%2C+muscle+mass%2C+visceral+fat+level%2C+subcutaneous+fat%2C+skeletal+muscle+mass%2C+bone+mass%2C+body+water%2C+body+protein%2C+BMI%2C+BMR+and+metabolic+age.+The+mass+fields+use+kg.+All+values+come+from+the+person+or+their+scale.%0A3.+Save+the+entry%2C+then+tap+it+under+%2A%2ARecent+weigh-ins%2A%2A+to+edit+or+clear+a+value.+Each+weigh-in+retains+its+own+readings%2C+including+multiple+entries+on+the+same+day.%0A%0A%23%23%23+Where+did+you+try+it%3F%0A%0A-+%5Bx%5D+Web+app+in+Chromium+at+412+%C3%97+915+with+demo+data.+I+saved+and+reopened+all+11+readings%2C+then+started+a+workout+through+Quick+check-in.%0A%0A%23%23%23+Checklist%0A%0A-+%5Bx%5D+203+focused+frontend+tests+passed%2C+including+weigh-in+editing%2C+validation%2C+merging+and+daily+weight+calculations.%0A-+%5Bx%5D+Production+build%2C+TypeScript+and+all+29+locale+checks+passed.%0A-+%5Bx%5D+Screenshots+use+openGym+demo+data.%0A-+%5B+%5D+Contributor+license+agreement%2C+if+required.%0A%0APorted+from+XQuestCode%2Fliftboard%238+onto+openGym+main.)

Branch [`feat/advanced-body-metrics`](https://github.com/xOscarCodes/openGym/tree/feat/advanced-body-metrics)

<details>
<summary>Preview description</summary>

### What and why

A smart scale can give several readings at once. People can now save any of them with the corresponding weigh-in. The extra fields stay collapsed by default, and Quick check-in still asks only for weight.

<!-- before-and-after:start -->
| Before | After |
|:---:|:---:|
| ![Before](https://raw.githubusercontent.com/xOscarCodes/openGym/09a7970e3b30373108b3453cadc426e44c092ec9/captures/weight-before.png) | ![After](https://raw.githubusercontent.com/xOscarCodes/openGym/09a7970e3b30373108b3453cadc426e44c092ec9/captures/weight-after.png) |

<details>
<summary>Expanded form with sample readings</summary>

| Preview (Sample scale readings) |
|:---:|
| ![Preview](https://raw.githubusercontent.com/xOscarCodes/openGym/09a7970e3b30373108b3453cadc426e44c092ec9/captures/weight-form.png) |

</details>

<!-- before-and-after:end -->

### How to try it

1. Go to **Stats → Body → Log** and expand **Advanced metrics**.
2. Enter any combination of body fat, muscle mass, visceral fat level, subcutaneous fat, skeletal muscle mass, bone mass, body water, body protein, BMI, BMR and metabolic age. The mass fields use kg. All values come from the person or their scale.
3. Save the entry, then tap it under **Recent weigh-ins** to edit or clear a value. Each weigh-in retains its own readings, including multiple entries on the same day.

### Where did you try it?

- [x] Web app in Chromium at 412 × 915 with demo data. I saved and reopened all 11 readings, then started a workout through Quick check-in.

### Checklist

- [x] 203 focused frontend tests passed, including weigh-in editing, validation, merging and daily weight calculations.
- [x] Production build, TypeScript and all 29 locale checks passed.
- [x] Screenshots use openGym demo data.
- [ ] Contributor license agreement, if required.

Ported from XQuestCode/liftboard#8 onto openGym main.

</details>

## 2. Track daily habits and editable challenges in Home, Calendar, Stats and MCP

[Open prefilled pull request 2](https://github.com/DuarteSantos8/openGym/compare/main...xOscarCodes:feat/habit-metrics-integrations?expand=1&title=Track+daily+habits+and+editable+challenges+in+Home%2C+Calendar%2C+Stats+and+MCP&body=%23%23%23+What+and+why%0A%0APeople+can+check+off+daily+habits+alongside+workouts%2C+correct+past+days+and+review+progress.+Each+habit+repeats+from+its+start+date.+Existing+workout+streaks+and+monthly+training+challenges+remain+separate.%0A%0AThis+branch+includes+%5Bthe+optional+weigh-in+metrics+commit%5D%28https%3A%2F%2Fgithub.com%2FxOscarCodes%2FopenGym%2Fcommit%2Fcc3a63055f3f388ec8deadcd14918f9804598184%29+for+MCP+and+PDF+support.+%5BReview+the+habit+and+integration+changes+alone%5D%28https%3A%2F%2Fgithub.com%2FxOscarCodes%2FopenGym%2Fcompare%2Fcc3a63055f3f388ec8deadcd14918f9804598184...bd76736d42e01029ca1f93065d5240c5470d2334%29.%0A%0A%3C%21--+before-and-after%3Astart+--%3E%0A%7C+Before+%28Home%29+%7C+After+%28Home%29+%7C%0A%7C%3A---%3A%7C%3A---%3A%7C%0A%7C+%21%5BBefore%5D%28https%3A%2F%2Fraw.githubusercontent.com%2FxOscarCodes%2FopenGym%2F09a7970e3b30373108b3453cadc426e44c092ec9%2Fcaptures%2Fhome-before.png%29+%7C+%21%5BAfter%5D%28https%3A%2F%2Fraw.githubusercontent.com%2FxOscarCodes%2FopenGym%2F09a7970e3b30373108b3453cadc426e44c092ec9%2Fcaptures%2Fhome-after.png%29+%7C%0A%0A%7C+Before+%28Calendar%29+%7C+After+%28Calendar%29+%7C%0A%7C%3A---%3A%7C%3A---%3A%7C%0A%7C+%21%5BBefore%5D%28https%3A%2F%2Fraw.githubusercontent.com%2FxOscarCodes%2FopenGym%2F09a7970e3b30373108b3453cadc426e44c092ec9%2Fcaptures%2Fcalendar-before.png%29+%7C+%21%5BAfter%5D%28https%3A%2F%2Fraw.githubusercontent.com%2FxOscarCodes%2FopenGym%2F09a7970e3b30373108b3453cadc426e44c092ec9%2Fcaptures%2Fcalendar-after.png%29+%7C%0A%0A%3Cdetails%3E%0A%3Csummary%3EDefault+habits%2C+challenge+editing+and+monthly+report%3C%2Fsummary%3E%0A%0A%7C+Preview+%28Default+habits%29+%7C%0A%7C%3A---%3A%7C%0A%7C+%21%5BPreview%5D%28https%3A%2F%2Fraw.githubusercontent.com%2FxOscarCodes%2FopenGym%2F09a7970e3b30373108b3453cadc426e44c092ec9%2Fcaptures%2Fdefault-habits.png%29+%7C%0A%0A%7C+Preview+%28Edit+challenge%29+%7C%0A%7C%3A---%3A%7C%0A%7C+%21%5BPreview%5D%28https%3A%2F%2Fraw.githubusercontent.com%2FxOscarCodes%2FopenGym%2F09a7970e3b30373108b3453cadc426e44c092ec9%2Fcaptures%2Fedit-challenge.png%29+%7C%0A%0A%7C+Preview+%28Monthly+report%29+%7C%0A%7C%3A---%3A%7C%0A%7C+%21%5BPreview%5D%28https%3A%2F%2Fraw.githubusercontent.com%2FxOscarCodes%2FopenGym%2F09a7970e3b30373108b3453cadc426e44c092ec9%2Fcaptures%2Fmonth-report.png%29+%7C%0A%0A%3C%2Fdetails%3E%0A%0A%3C%21--+before-and-after%3Aend+--%3E%0A%0A%23%23%23+How+to+try+it%0A%0A1.+Open+%2A%2AHome+%E2%86%92+Habits%2A%2A.+Brush+teeth+and+Shower+start+enabled.+Under+%2A%2ADefault+habits%2A%2A%2C+choose+which+habits+to+keep+or+enable+Floss%2C+Stretch%2C+Read+and+Meditate.+Pausing+preserves+past+checks.%0A2.+Open+%2A%2AStats+%E2%86%92+Calendar+%E2%86%92+Habits%2A%2A.+Select+a+date+and+add+a+daily+habit.+Check+it+off+and+verify+the+progress+ring+on+Home.%0A3.+Start+a+%2A%2A21-day+challenge%2A%2A+for+one+habit+or+all+habits.+Edit+the+target%2C+start+date+or+duration+%281%E2%80%93365+days%29.+The+score+recalculates+from+existing+checks.%0A4.+Review+weekly%2C+monthly+and+yearly+progress+under+%2A%2AStats+%E2%86%92+Habit+report%2A%2A.+In+%2A%2APerformance+report%2A%2A%2C+choose+whether+to+include+habit+results%2C+challenges+or+advanced+body+metrics.%0A%0A%23%23%23+Permissions%0A%0AThe+new+Habits+permission+starts+off%2C+even+when+a+connector+requests+it.+%2A%2ASee%2A%2A+allows+checklist+and+report+queries.+%2A%2AChange+directly%2A%2A+allows+habit%2C+check-in+and+challenge+writes.+Advanced+metrics+use+the+Body+weight+permission.+The+API+checks+permissions+independently+of+MCP.%0A%0A%23%23%23+Where+did+you+try+it%3F%0A%0A-+%5Bx%5D+Web+app+in+Chromium+at+412+%C3%97+915+with+demo+data.+I+checked+off+a+habit%2C+edited+a+challenge+from+21+to+30+days%2C+reloaded+to+confirm+progress%2C+checked+the+report+options+and+started+a+workout.%0A%0A%23%23%23+Checklist%0A%0A-+%5Bx%5D+452+focused+frontend+tests%2C+68+API+tests+and+all+223+MCP+tests+passed.%0A-+%5Bx%5D+Production+build%2C+TypeScript%2C+MCP+module+loading+and+all+29+locale+checks+passed.%0A-+%5Bx%5D+Screenshots+use+openGym+demo+data.%0A-+%5B+%5D+Contributor+license+agreement%2C+if+required.%0A%0APorted+from+XQuestCode%2Fliftboard%239+onto+openGym+main.)

Branch [`feat/habit-metrics-integrations`](https://github.com/xOscarCodes/openGym/tree/feat/habit-metrics-integrations)

<details>
<summary>Preview description</summary>

### What and why

People can check off daily habits alongside workouts, correct past days and review progress. Each habit repeats from its start date. Existing workout streaks and monthly training challenges remain separate.

This branch includes [the optional weigh-in metrics commit](https://github.com/xOscarCodes/openGym/commit/cc3a63055f3f388ec8deadcd14918f9804598184) for MCP and PDF support. [Review the habit and integration changes alone](https://github.com/xOscarCodes/openGym/compare/cc3a63055f3f388ec8deadcd14918f9804598184...bd76736d42e01029ca1f93065d5240c5470d2334).

<!-- before-and-after:start -->
| Before (Home) | After (Home) |
|:---:|:---:|
| ![Before](https://raw.githubusercontent.com/xOscarCodes/openGym/09a7970e3b30373108b3453cadc426e44c092ec9/captures/home-before.png) | ![After](https://raw.githubusercontent.com/xOscarCodes/openGym/09a7970e3b30373108b3453cadc426e44c092ec9/captures/home-after.png) |

| Before (Calendar) | After (Calendar) |
|:---:|:---:|
| ![Before](https://raw.githubusercontent.com/xOscarCodes/openGym/09a7970e3b30373108b3453cadc426e44c092ec9/captures/calendar-before.png) | ![After](https://raw.githubusercontent.com/xOscarCodes/openGym/09a7970e3b30373108b3453cadc426e44c092ec9/captures/calendar-after.png) |

<details>
<summary>Default habits, challenge editing and monthly report</summary>

| Preview (Default habits) |
|:---:|
| ![Preview](https://raw.githubusercontent.com/xOscarCodes/openGym/09a7970e3b30373108b3453cadc426e44c092ec9/captures/default-habits.png) |

| Preview (Edit challenge) |
|:---:|
| ![Preview](https://raw.githubusercontent.com/xOscarCodes/openGym/09a7970e3b30373108b3453cadc426e44c092ec9/captures/edit-challenge.png) |

| Preview (Monthly report) |
|:---:|
| ![Preview](https://raw.githubusercontent.com/xOscarCodes/openGym/09a7970e3b30373108b3453cadc426e44c092ec9/captures/month-report.png) |

</details>

<!-- before-and-after:end -->

### How to try it

1. Open **Home → Habits**. Brush teeth and Shower start enabled. Under **Default habits**, choose which habits to keep or enable Floss, Stretch, Read and Meditate. Pausing preserves past checks.
2. Open **Stats → Calendar → Habits**. Select a date and add a daily habit. Check it off and verify the progress ring on Home.
3. Start a **21-day challenge** for one habit or all habits. Edit the target, start date or duration (1–365 days). The score recalculates from existing checks.
4. Review weekly, monthly and yearly progress under **Stats → Habit report**. In **Performance report**, choose whether to include habit results, challenges or advanced body metrics.

### Permissions

The new Habits permission starts off, even when a connector requests it. **See** allows checklist and report queries. **Change directly** allows habit, check-in and challenge writes. Advanced metrics use the Body weight permission. The API checks permissions independently of MCP.

### Where did you try it?

- [x] Web app in Chromium at 412 × 915 with demo data. I checked off a habit, edited a challenge from 21 to 30 days, reloaded to confirm progress, checked the report options and started a workout.

### Checklist

- [x] 452 focused frontend tests, 68 API tests and all 223 MCP tests passed.
- [x] Production build, TypeScript, MCP module loading and all 29 locale checks passed.
- [x] Screenshots use openGym demo data.
- [ ] Contributor license agreement, if required.

Ported from XQuestCode/liftboard#9 onto openGym main.

</details>
