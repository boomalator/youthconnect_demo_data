Demo Notes

# YouthConnect Demo Dataset - Context for Future Sessions

## Dataset Overview

**YouthConnect** is a fictional Saskatchewan-based youth development program used for data visualization training. The dataset demonstrates data transformation from raw numbers to decision-ready insights.

### Business Context

- **Program:** Youth development for ages 16-21
- **Started:** 2020 (post-COVID)
- **Current Status:** 200 participants at capacity across 5 locations
- **Waitlist:** 198 youth (growing annually)
- **Focus:** College/trade preparation and employment readiness
- **Key Story:** Seeking board approval for $220,000 to expand capacity by 100 slots
- **Impact:** +42 percentage points higher college enrollment vs. regional average (83% vs 41%)

### Dataset Structure

**5 Tables Total:**

1. **locations.csv** (5 rows)
   - Fields: location_id, location_name, neighborhood, city, venue, median_income, youth_pop, capacity
   - 5 locations: Riversdale (Saskatoon), Cathedral (Regina), North Central (Regina), East Hill (Prince Albert), Downtown (Moose Jaw)
2. **participants.csv** (~815 rows)
   - Fields: participant_id, enroll_year, location_id, age_group, attend_rate, completed, outcome, cost_per_part
   - Years: 2020-2024
   - Age groups: 16-18, 19-21
   - Outcomes: college, trade, employed, other
3. **participants_messy.csv** (~150 rows)
   - Same structure as participants.csv but intentionally messy for Power Query demo
   - Issues: spaces in headers, quoted numbers, blank rows, extra whitespace
4. **waitlist.csv** (25 rows)
   - Fields: year, location_id, waitlist_cnt, est_lost_part
   - Shows growing demand over 5 years
5. **regional_bench.csv** (50 rows)
   - Fields: year, neighborhood, city, college_pct, unemp_pct, trade_pct, non_trade_pct
   - 10 neighborhoods (5 with programs, 5 without)
   - Simulates "government statistics"
6. **program_outcomes.csv** (25 rows)
   - Fields: year, neighborhood, city, college_pct, unemp_pct, trade_pct, non_trade_pct
   - Our participants only (shows superior outcomes)

### Data Access

**GitHub (for Power Query web demos):**

```
https://raw.githubusercontent.com/BOOMALATOR/youthconnect-demo-data/main/[filename].csv
```

**Available as:**

- CSV files (local or GitHub)
- SQL Server database (public demo server)
- All files synthetic/fictional

### Key Data Points for Demos

**Growth Story:**

- 2020: 120 participants, $2,800/participant
- 2024: 200 participants, $2,200/participant
- Cost reduction: 21% through economies of scale

**Impact Story:**

- Regional college enrollment: ~40-42%
- Program college enrollment: ~78-83%
- Regional unemployment: ~11-12%
- Program unemployment: ~3-5%

**Demand Story:**

- 2020 waitlist: ~143 total
- 2024 waitlist: ~198 total
- Highest demand in lower-income neighborhoods (North Central, East Hill)

### Presentation Context

**Session Title:** "From Data to Decisions: Do the Numbers Tell Your Story?"

**Target Audience:** Beginners to intermediate Excel/BI users (nonprofit, government, small business)

**Session Flow:**

1. Bad email example (text dump)
2. Good vs Bad visualization principles (Tufte)
3. Why we visualize (Celko DIKW pyramid)
4. Excel Power Query demo (clean messy data)
5. Excel basic charts (bad 3D pie vs good bar chart)
6. Power BI dashboard (optional, connectivity dependent)
7. AI tools (Canva, Claude, etc.)

**Key Teaching Frameworks:**

- **DIKW Pyramid:** Data → Information → Knowledge → Wisdom
- **Tufte's Principles:** Show the data, maximize data-ink ratio, encourage comparison, serve clear purpose
- **Dashboard Rules:** 1 primary metric, 2-3 supporting metrics, clear hierarchy

### Demo Artifacts Created

**Bad Visualization Examples:**

- 3D pie chart with gradients
- Overloaded clustered column chart
- Rainbow-colored dashboard with 8+ competing metrics

**Good Visualization Examples:**

- Simple horizontal bar chart (sorted, one color, no gridlines)
- Clean dashboard with primary metric (+42pp impact) and 3 supporting metrics
- Focused comparison chart (program vs regional, 2 datasets only)

### Terrible Email Example

The "before" state - vague, passive, data-dumping email:

*Subject: YouthConnect numbers for planning*

*I've compiled the latest figures for YouthConnect as part of the upcoming planning discussions. We're holding steady across all locations with participation now at 200 (Riversdale 45, Cathedral 40, North Central 50, East Hill 35, Moose Jaw 30). Waitlist totals have continued to rise — 143, 159, 164, 184, 198 over the past five years. Cost per participant has gone from $2800 to $2200 over that same period. Attendance averages around 81.7% and completions remain consistent.*

*Across regions, indicators are generally stable with some movement year to year in both college enrollment and unemployment figures. We've now got 815 participant records overall from 2020 through 2024, and it all says the same thing!*

*Let's revisit the current structure, especially given the sustained demand and utilization levels, but I think it depends on how we want to approach next year's planning in relation to capacity and existing commitments. If adjustments are being considered, it would probably be helpful to look at what that means within the existing funding framework. We should probably look at adding more slots given the waitlist situation.*

### Technical Notes

**Field Name Convention:**

- All lowercase, underscores for spaces
- Max 20 characters for Power BI compatibility
- Examples: participant_id, enroll_year, attend_rate, cost_per_part

**SQL Schema:**

- All tables have proper primary/foreign keys
- Includes constraints and indexes
- CREATE and INSERT scripts available

**Power Query Demo Steps:**

1. Remove quotes from numbers (Transform → Replace Values)
2. Change data types (Participant ID to Whole Number)
3. Remove blank rows (Home → Remove Rows → Remove Blank Rows)
4. Rename columns (remove spaces)
5. Trim whitespace (Transform → Format → Trim)

------

## Prompt for Next Session

*"I'm preparing a data visualization training session called 'From Data to Decisions: Do the Numbers Tell Your Story.' I have a complete session script and the YouthConnect demo dataset (see project knowledge). I need step-by-step demonstration instructions for [specific demo section]. The audience is beginners to intermediate users working with Excel/Power BI. Provide clear, click-by-click instructions assuming the presenter is experienced but wants a reliable script to follow."*

------

**This context document contains:**

- Complete dataset structure and story
- Key data points and teaching frameworks
- Demo artifacts and examples created
- Technical specifications
- Access methods (GitHub URLs, SQL, local CSV)
- The "terrible email" example for opening

**Ready for import to project knowledge or use as prompt context in new chat.**