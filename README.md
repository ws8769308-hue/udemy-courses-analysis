# Udemy Courses Analysis

A four-page Power BI report on a snapshot of the Udemy catalogue: 3,676 unique courses published between July 2011 and July 2017, with subject, price, level, lectures, reviews and subscribers for each course.

## Dataset

`udemy-courses.csv` holds one row per course: 3,682 rows covering 3,676 unique course IDs (the snapshot repeats six courses). Columns: `course_id`, `course_title`, `is_paid`, `price`, `num_subscribers`, `num_reviews`, `num_lectures`, `level`, `content_duration`, `published_timestamp`, `subject`.

The snapshot stops on 6 July 2017, so 2017 totals cover only about half a year.

## What I did

- Cleaned the raw export in Excel: removed the six duplicate rows, standardised price and duration values, and normalised level and subject into consistent categories.
- Built a four-page Power BI report:
  - **Home Page**: cover and navigation.
  - **Overview**: catalogue size, subscribers, reviews, paid against free, and the subject mix.
  - **Price**: price bands and how price relates to enrolment.
  - **Details**: course-level table with filters on subject, level and price.

## Key findings

- 3,676 courses, 147K lectures, 574K reviews and 11.7M subscribers.
- 92% of the catalogue is paid. The average price across all courses is $66 ($72 among paid courses only), and the maximum is $200.
- Free courses are 8% of the catalogue but pull 30% of subscribers: about 11.5K subscribers per free course against 2.4K per paid course.
- Web Development alone accounts for 68% of all subscribers (8.0M of 11.7M) across 1,200 courses.
- Courses priced above $100 attract as many learners as free ones, about 3.6M each.
- The top 10 courses take 10.5% of all subscribers.
- Roughly 5 reviews per 100 subscribers.
- 2017 is a partial year in this data, so its lower counts are not a decline.

## Files

- `udemy-courses.csv`: the cleaned dataset, in this repository.
- [udemy-project.pbix](https://github.com/ws8769308-hue/udemy-courses-analysis/releases/download/v1.0/udemy-project.pbix): the Power BI report. The data model is embedded, so no connection setup is needed.
- [udemy-project-walkthrough.mp4](https://github.com/ws8769308-hue/udemy-courses-analysis/releases/download/v1.0/udemy-project-walkthrough.mp4): a 59-second walkthrough of the four pages and the filters.

The two large files are attached to the [v1.0 release](https://github.com/ws8769308-hue/udemy-courses-analysis/releases/tag/v1.0).

## How to open the report

1. Install Power BI Desktop (free, Windows).
2. Open `udemy-project.pbix`.
3. Use the subject, level and price slicers on each page. Clearing them returns the report to the full catalogue.
