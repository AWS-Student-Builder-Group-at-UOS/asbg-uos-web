> The day all 19 members of our first cohort wrapped up the semester together

On December 22, we held the last session of ASBG UOS's first cohort. Instead of building one more new service, we reviewed what we had learned over the semester and celebrated completing it together. We started with a talk on certification, looked back on the cohort, solved AWS problems in teams, and finished with a closing ceremony.

## 01. Conquering CLF-C02!

First up was a talk on AWS Certified Cloud Practitioner (CLF-C02). It's an entry-level certification that many people new to AWS go for, and it covers four areas: cloud concepts, security, technology, and billing.

The talk introduced a way to approach the questions: read the question, find the keywords, then pick the service that fits. For example, if you see "doesn't want to manage servers" or "runs code only when a request comes in," you think of AWS Lambda. We went through Regions and Availability Zones, the shared responsibility model, and services that are easy to mix up because their names are so similar, then summed it all up in 20 keywords. We also set aside time to work through 20 official practice questions so everyone could put it to use right away.

## 02. Looking back on our first cohort

We then looked back on the path our first cohort took from the kickoff to the closing ceremony. In Session 02 we drew our first architecture with EC2 and VPC, and in Session 03 we built a serverless service with Lambda. At EC2 Night in Session 04, we met SBG leaders from other campuses.

We also shared what will change in the second cohort. Members will form study groups around the careers they're interested in, then present what they learn there at our sessions. If the first cohort learned together by listening to talks, everyone in the second cohort will get a turn to give one.

## 03. Solving AWS troubleshooting problems as teams

Next, we split into four teams for a round of AWS problems we called "Asseun's Plan." Each problem imagined that something had gone wrong with the ASBG website, and teams talked it over to choose the best fix. Teams could bet chips depending on how confident they were in their answer, so everyone gave it serious thought.

- **What if images load slowly overseas?** Connect CloudFront and serve the images from edge locations close to users.
- **What if traffic suddenly grows tenfold?** Use EC2 Auto Scaling to adjust the number of servers to match the traffic.
- **What if you raise Lambda's concurrency limit and get even more errors?** The database is running out of connections, so use RDS Proxy to pool and reuse them.
- **What if you delete data by mistake?** The deletion carries over to the replicas too, so use point-in-time recovery (PITR) to restore the data from just before the deletion to a new database.

All four problems grew out of the web servers, serverless, and databases we covered this semester. After each one, we also went over why that solution was the right fit.

## 04. The closing ceremony

Finally, we handed out certificates and took a group photo. In all, 19 members completed the first cohort.

![Group photo at the first cohort's closing ceremony](img/photo-group.webp)

This was our very first cohort and not everything was perfect, but we made it through the semester thanks to everyone who stayed with us to the end. Great work, everyone in Cohort 1. See you again in Cohort 2!
