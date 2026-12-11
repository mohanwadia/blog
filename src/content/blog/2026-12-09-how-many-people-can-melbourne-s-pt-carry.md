---
author: Mohan Wadia
pubDatetime: 2026-12-09
modDatetime: 2026-12-09
title: How many people can Melbourne's PT carry?
slug: capacity
featured: false
draft: false
tags:
  - gtfs
  - gis
---
Frequency maps are amazing. They give you a snapshot how useful a service is at a particular time of day. 

> "The most important factor that determines the usefulness of a public transport service is not whether it's a train, tram or bus but its timetable, route and stops." - Melbourne On Transit

However, at a network level, it will never tell the full story.

# Counting Trips

I counted the number of trips within seven distinct 3-hour periods across the span of a week.

This was done using ArcGIS Pro's GTFS to Public Transit Data Model and Calculate Transit Service Frequency, followed by dissolving the shape class to merge routes that share stop pairs.

![FrequencyWeekdayInterpeak.jpg](/blog/images/FrequencyWeekdayInterpeak-2.jpg)

On weekdays in peak periods, services particularly increase on train routes, while trams and buses are relatively constant. Hoddle Street is an exception, as it particularly comes to life in peak periods, however buses as a whole don't fill a peak-heavy CBD-focused purpose seen in other states. 

Both buses and trams are extremely high-capacity modes that should not be sharing the same right-of-way with single-occupant cars. Part of making a service more attractive is simplifying it and increasing speeds. While the SmartBus network's frequencies aren't good enough to amek a strong case for dedicated bus lanes, there are frequent corridors that exist on our network in the interpeak period too. 

![FrequencyWeekdayPMPeak.jpg](/blog/images/FrequencyWeekdayPMPeak-1.jpg)

In the evenings between 7-10pm, frequencies drops significantly on some train routes and the majority of bus routes, while tram frequencies stay relatively constant.

This is disappointing, as people need to be able to trust PT at all times of day. A route doesn't need to record the highest patronage at extreme hours, and Melbourne does a decent job at this on some routes yet not others. Some bus routes that finish early on weekdays disappear completely as seen above.

![FrequencyWeekdayEvening.jpg](/blog/images/FrequencyWeekdayEvening-1.jpg)

The overall network capacity on weekends is significantly lower on weekends, yet more trips are done at a state level on Saturdays and Sundays. Most routes start later too. 

With the average bus route at less than half the frequency of their weekday timetable, patronage is the true tell of how useful a service is. Often this patronage productivity may increase slightly on weekends, which is a sign that the elasticity of patronage potential is high, as people that want to use the service cannot.

![FrequencySundayMidday.jpg](/blog/images/FrequencySundayMidday-2.jpg)

On a positive note, Melbourne operates a solid fleet of late-night public transport on Friday and Saturday nights. As the snapshot was taken from 1AM-4AM, some late trams scheduled that are not part of Night Network were included.

However, I don't believe transit at night should be the priority, as it will definitively be low-utilized compared to adding services during the day. For example, Route 693 is extremely productive on weekends yet runs at the same frequency during the day as it does in the middle of the night. 

![FrequencyWeekendNight.jpg](/blog/images/FrequencyWeekendNight-1.jpg)

# Mapping by Capacity

![CapacityWeekdayInterpeak.jpg](/blog/images/CapacityWeekdayInterpeak.jpg)

![CapacitySundayMidday.jpg](/blog/images/CapacitySundayMidday-3.jpg)

# Which areas are underserviced?

To find out, I downloaded data from the ABS 2021 Census at a mesh-block level.

![FrequencyDensitySundayMidday.jpg](/blog/images/FrequencyDensitySundayMidday.jpg)

We can also use a capacity map to help understand why the percentage of total PT patronage on trains on weekends is c

![CapacityDensitySundayMidday.jpg](/blog/images/CapacityDensitySundayMidday-2.jpg)

# Conclusion

Melbourne's train, tram, and bus networks each operate in different stratospheres in terms of capacity.