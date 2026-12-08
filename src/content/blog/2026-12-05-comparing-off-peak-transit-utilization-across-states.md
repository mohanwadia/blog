---
author: Mohan Wadia
pubDatetime: 2026-12-05
modDatetime: 2026-12-05
title: How peak-heavy is Public Transport in your state?
featured: false
draft: true
tags:
  - gtfs
---
Entering 2027, does it make sense to have inter-peak, off-peak, and weekend service frequencies operating at a fraction of network capacity, the least expensive time to add services, with the potential for "turn up and go" frequencies to drive all-day use? 

# Comparing modes across states

The amount of trips commenced per 30-minute interval was recorded within five states:

![image.png](/blog/images/image-59.png)

The rankings for number of trips on their train and bus networks are consistently #1 NSW, #2 VIC, and #3 WA. When it comes to trams, as expected no other city can compete: VIC runs \_x as many services as the other four states combined.

# Peak-Heavy

To find which state is the most peak-heavy on weekdays, the vertical axis was normalized as a % of peak capacity. 

![image.png](/blog/images/image-61.png)

VIC has the least peak-heavy bus network, and the most peak-heavy train network. As a result, trains take \_\_% of people into the CBD on weekdays compared to \_\_% of people travelling by bus, as seen in Journey to Work data. 

In comparison, NSW has the least peak-heavy train and tram network. This is a result of consistent frequencies across the day, which is paralleled in VIC for trams but not for trains, where VIC and QLD rank closely as the most peak-heavy on weekdays. 

# Weekend Intensity of Service

Now to compare weekdays to weekends, the vertical axis was normalized as a % of inter-peak services at 12pm. 

![image.png](/blog/images/image-62.png)

Weekend frequencies are below interpeak across all states except for WA trains and SA trams. This is disappointing, as people make significantly more trips on weekends than weekdays around midday according to the Victorian Integrated Survey of Travel Activity. 

SA buses are extremely low, while QLD rates worst for trams and trains.

# Span

\[What chart would fit this best?\]

NSW is also the leader in span of service across all days of the week, followed by VIC.

# Night Network

# normalizing by service km?

# Per State? nah

# Methodology

One week of data was taken. GTFS from each state was downloaded and processed using gtfs-kit. 

MW: Host on github on my website at like [mohanwadia.com/transport/peak](http://mohanwadia.com/transport/peak) or in a github thingy thats not a repo but smaller

# Conclusion