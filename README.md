# First Click Hockey: live score check

This repository holds only the scheduler for the live-score check on
[firstclick.ca](https://firstclick.ca). The site's code and data are private.

During game hours the workflow reads the league's public schedule page in one
ordinary browser session and posts the day's scores to firstclick.ca. Live
scores are provisional; the site's daily validated refresh remains the record.

A monthly maintenance workflow keeps the repository active so GitHub does not
suspend its schedule (see `.github/workflows/maintenance.yml`).

Copyright © 2026 First Click Hockey. All rights reserved. No licence is granted
to copy, modify or redistribute the contents of this repository.
