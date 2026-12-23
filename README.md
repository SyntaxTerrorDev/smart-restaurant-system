# Smart Restaurant System

A computer vision project that uses restaurant CCTV footage to answer two questions.
Which occupied tables might still be waiting for service? Which tables do guests use most often?

**Status** — Planning and prototyping. Our first milestone is to detect when guests sit down
and leave a single table in a recorded sample clip. Live camera support and notifications
are planned for later.

## First milestone

We'll start with a fixed camera and a table whose seats are clearly visible.

1. Mark the seating area and record arrival and departure times by hand.
2. Use OpenCV and a pretrained YOLO model to detect and track people in the clip.
3. Distinguish seated guests from people walking past the table.
4. Compare the predicted events with the manual timestamps. Count missed visits,
   false occupancy alerts, and timing errors.

We'll use the video's timestamps so replay speed won't affect the timers.

## Planned service alerts

Each table will have a seating area for guests and a nearby service area for staff.
We'll use uniform detection to help distinguish staff from guests.

| Observation | Proposed response |
| --- | --- |
| A guest sits at an empty table | Notify the assigned waiter and start the wait timer. |
| Staff walk past or stop for 15 seconds or less | Keep the timer running. |
| Four minutes pass without a qualifying staff visit | Send one follow-up alert for that visit. |
| A staff member stays in the service area for more than 15 continuous seconds | Mark the table as likely attended and stop the timer. |
| The guests leave | Record the visit duration and reset the table for the next group. |

A staff member standing nearby may be serving another table. We'll check the timing
rules against manually reviewed footage before relying on them for live alerts.

## Table usage and layout

We'll compare tables over the same service periods using three measures.

- **Occupancy rate** measures the share of observable service time a table was occupied.
- **Turnover** counts separate groups seated at a table during a service period.
- **Time to first staff visit** measures the delay from seating to the start of the first qualifying visit.

A table occupied by one group for two hours can have the same occupancy rate as a table
used by four groups in that time. Tracking both occupancy and turnover helps distinguish
long stays from frequent use.

Our longer-term goal is to recommend seating layouts for new restaurants. We'll need to
account for floor dimensions, table capacity, location, available alternatives, and whether
guests chose their seats or a host assigned them.

## Working with footage

Use sample footage we have permission to process. Keep videos, identifiable frames,
camera URLs, and credentials out of the repository. For analytics, we plan to store
table IDs and event timestamps without identifying individual guests.