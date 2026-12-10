---
author: Mohan Wadia
pubDatetime: 2026-12-09
modDatetime: 2026-12-09
title: How many people can Melbourne's PT carry?
featured: false
draft: true
tags:
  - gtfs
  - gis
---
Frequency maps are amazing.

They give you an amazing snapshot how useful a service is at a particular time of day.

\[ptmapmelb\]

> "The most important factor that determines the usefulness of a public transport service is not whether it's a train, tram or bus but its timetable, route and stops." - Melbourne On Transit

However, at a network level, it will never tell the full story.

# Counting Trips

I counted the number of trips within seven distinct 3-hour periods across the span of a week.

This was done using ArcGIS Pro's GTFS to Public Transit Data Model and Calculate Transit Service Frequency, followed by dissolving the shape class to merge routes that share stop pairs.

\[Weekday Midday Map\]

![FrequencyWeekdayInterpeak.jpg](/blog/images/FrequencyWeekdayInterpeak.jpg)

# Peak Patterns

\[show how peak heavy each mode is\]

# Span

\[make point that trams continue to serve people while buses and trains slow down\]

\[On weekends, lots of modes start later\]

People need to be able to trust PT at all times of day. A route doesn't need to record the highest patronage at extreme hours, and Melbourne does a decent job at this on some routes yet not others. 

During Night Network, 

\[Night Network Map\]

# Weekend

\[Compare network capacity across all modes with side by side for weekday vs sunday\]

\[make point that more people travel on weekends than weekdays\]

With the average bus route at less than half the frequency of their weekday timetable, patronage is the true tell of how useful a service is. Often this patronage productivity may increase slightly on weekends. This is a sign that the elasticity of patronage potential is high, as people that want to use the service cannot.

# Separating PT from other modes

Both buses and trams are extremely high-capacity modes that should not be sharing the same right-of-way with single-occupant cars. 

Part of making a service more attractive is simplifying it and increasing speeds. 

15-minute bus frequencies, typical of the SmartBus network, aren't good enough to make a strong case for dedicated bus lanes. There are frequent corridors that exist on our network that do make a strong case. 

# Mapping by Capacity

# Which areas are underserviced?

To find out, I downloaded data from the ABS 2021 Census at a mesh-block level.

# Conclusion

Melbourne's train, tram, and bus networks each operate in different stratospheres in terms of capacity.

Tram frequencies and larger vehicles