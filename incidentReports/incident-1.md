# Incident: 2026-12-02 9-07-30

## Summary

Between the hour of 16:00 and 16:15 UTC on December 2nd, 24 users encounted a bug causing their pizza orders to fail. This was due to testing performed on the service at 16:05 lasting until 16:13. This error came as a result of testing alerts and the contact speed of our employees. This error cause approximately 40 pizza order errors, and was promptly adressed and fixed by engineers.. 

## Detection

This incident was detected when the "pizza creation failures" alert rose above zero and our Engineer was emailed about the incident promptly. They knew it was happening due to the email, and then checking the metrics of the service could see that pizza creation failures spiked up, and pizza orders crashed to zero. One was the engineer could've known sooner is if other alerts hadn't given him false flags like a latency alert that had its threshold set too low. This threshold will be adjusted so real alerts don't get buried.

## Impact

During the period of 16:00 and 16:15AM UTC on 12/02/2026, 24 users were unable to order pizzas due to this bug. Fortunately due to the speed at which this problem was adressed no help tickets were filed and affected users were promptly able to order their pizzas again. But we do apologize for the delay on orders, and are making changes to speed up our timings.


## Timeline

All times are UTC

-_16:00_ - Traffic running normally, average pizza orders of 4.8 pizzas per minute.
-_16:05_ - Pizza orders plummet to 0, and creation failures rise to the same average 4.8
-_16:05_ - An alert email was sent to one of our engineers
-_16:12_ - After digging through the logs the engineer found the root of the cause
-_16:13_ - With the issue alleviated pizza orders once again began to rise.
-_16:15_ - Pizza orders returned to normal counts and order creation failures bottomed out at zero
-_16:16_ - Alert status returned to normal.

## Response

After receiving notice at 16:05 UTC, our engineer cam online at 16:08 UTC and checked the alert notification. From there they went to the metrics to observe the state of pizza orders, noting that the system was down. From there they dug through recent looks finding the root of the problem in a Factory error log and fixing it.

## Root cause

A bug in the factory led to this error, but the alert systems notified the engineer quickly.


## Resolution

Through digging in the logs, the engineer found the error in a factory log entry and traced it resolving the issue. The alert system worked great getting the attention of the engineer but the error would've resolved quicker if the log entries had better sorting capabilities. 

## Prevention

This was the first example of this root cause but we will keep a tab open with the resolution in case anything similar happens again.

## Action items

1. Our engineer who solved this case will be responisble to implement log sorting for the future. 
2. Don't let chaos enter the traffic stream on a day-to-day basis
3. Enable more alerts for other parts of the website just in case an error like this plagues other parts of the site.
