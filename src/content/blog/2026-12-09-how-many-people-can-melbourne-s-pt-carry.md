---
author: Mohan Wadia
pubDatetime: 2026-12-14
modDatetime: 2026-12-14
title: Built to move? A Week of Melbourne’s PT
slug: capacity
featured: false
draft: false
tags:
  - gtfs
  - gis
description: >-
  When do Melbourne's Trains, Trams, and Buses have the frequency and capacity
  to move people, and when do they fall short?
---
Melbourne's public transport is often judged by mode: trains and trams are good, while buses are bad. 

Frequencies are often absent from route communication in Melbourne, so frequency maps are able to capture the usefulness of a service well at a snapshot in time. [ptmapmelb.com](https://ptmapmelb.com/) is an amazing example of this. 

However, one map cannot show how the network changes over the course of a week, or how many people the service can move. 

So where (and when) is Melbourne's public transport network built to actually move people?

# Counting Trips

I counted the number of trips within seven distinct 3-hour periods across the span of a normal week in December 2026. 

This was done using ArcGIS Pro's GTFS to Public Transit Data Model and Calculate Transit Service Frequency, followed by dissolving the shape class to merge routes that share stop pairs.

![FrequencyWeekdayInterpeak.jpg](/blog/images/FrequencyWeekdayInterpeak-2.jpg)

Trams and high-quality bus routes are high-capacity modes that should not be sharing the same right-of-way with single-occupant cars. Part of making a service more attractive is simplifying it and increasing speeds, and this map helps to identify well-served corridors. 

SmartBus routes often operate at 30-minute frequencies past 9pm and on weekends, not only decreasing the attractiveness of the service, but reducing the chance of the installation of dedicated bus lanes. As some of the [most productive routes in Melbourne](https://mohanwadia.com/blog/posts/patronage-analysis/), reduced frequencies reduce trust in the bus network as a whole. 

![FrequencyWeekdayPMPeak.jpg](/blog/images/FrequencyWeekdayPMPeak-1.jpg)

On weekdays in peak periods, services particularly increase on train routes, while trams and buses are relatively constant. Hoddle Street is an exception, as it particularly comes to life in peak periods, however buses as a whole don't fill a peak-heavy CBD-focused purpose seen in other states.

![FrequencyWeekdayEvening.jpg](/blog/images/FrequencyWeekdayEvening-1.jpg)

In the evenings between 7-10pm, frequencies drop significantly on some train routes and the majority of bus routes, while tram frequencies stay relatively constant.

This is disappointing, as people need to be able to trust PT at all times of day. A route doesn't need to record the highest patronage at extreme hours, and Melbourne does a decent job at this on some routes yet not others. Some bus routes that finish early on weekdays disappear completely as seen above.

![FrequencySundayMidday.jpg](/blog/images/FrequencySundayMidday-2.jpg)

The overall network capacity on weekends is significantly lower, yet [more trips are done at a state level on Saturdays and Sundays.](https://mohanwadia.com/blog/posts/bus-reform/#:~:text=In%2Dfact%20more%20trips%20taken%20on%20the%20average%20weekend%20(17%20million)%20than%20weekday%20(16%20million).) Most routes across all modes start later too.

With the average bus route at less than half the frequency of their weekday timetable, patronage is the true tell of how useful a service is. Often this patronage productivity may increase slightly on weekends, which is a sign that patronage potential is high, as people that want to use the service cannot.

![FrequencyWeekendNight.jpg](/blog/images/FrequencyWeekendNight-1.jpg)

On a positive note, Melbourne operates a solid fleet of late-night public transport on Friday and Saturday nights. As the snapshot was taken from 1AM-4AM, some late trams scheduled that are not part of Night Network were included.

However, I don't believe transit at night should be the priority, as it will likely be low used compared to adding services during the day. For example, Route 693 along Ferntree Gully Rd is extremely productive on weekends, yet [runs at the same frequency](https://ptmapmelb.com/frequencyfinder/?route=693) during the day as it does in the middle of the night.

# Mapping by Capacity

Frequency is one of the most important characteristics in determining if a service is usable or not, while capacity display the corridors where throughput is being prioritized. As an estimation, I set the average capacity per vehicle on each mode as 1200 for metropolitan trains, 300 for V-Line, 100 for trams, and 50 for buses, and mapped it out. 

![CapacityWeekdayInterpeak.jpg](/blog/images/CapacityWeekdayInterpeak.jpg)

The above map also allows us to factor in how SRL East will change the network. For a second, imagine the route from Box Hill to Cheltenham in a thick blue marker, and compare the thickness to the service offered by buses. If we value the project revolutionizing the PT network as a whole, investigating the need for tram extensions and bus frequency improvements will be crucial to SRL's success.

![CapacitySundayMidday.jpg](/blog/images/CapacitySundayMidday-3.jpg)

On Sundays, many train and tram routes continue to operate at close to inter peak weekday frequencies. In comparison, our bus network is synonymous with slowing down and becoming an uncompetitive option for most people. A handful of bus routes with unique coverage even disappear completely on Sundays.

# Which areas are underserviced?

To find out, I downloaded data from the ABS 2021 Census at a mesh-block level to add population density to the map below:

![FrequencyDensitySundayMidday.jpg](/blog/images/FrequencyDensitySundayMidday.jpg)

Partially as a result of the bus service-kilometers [decreasing by 52% on Sundays](https://mohanwadia.com/blog/posts/bus-reform/#:~:text=We%20see%20that%20the%20service%20distance%20dramatically%20decreases%20on%20Saturdays%20(%2D37.2%25)%20and%20Sundays%20(%2D52.0%25)) compared to weekdays, patronage share between PT modes falls 5.8 percentage points from [25.0% to 19.2% in 2025](https://opendata.transport.vic.gov.au/dataset/monthly-average-patronage-by-day-type-and-by-mode), the most of any PT mode. Meanwhile, trams increase 10.7 percentage points from [30.7% to 41.4% in 2025](https://opendata.transport.vic.gov.au/dataset/monthly-average-patronage-by-day-type-and-by-mode) as their high frequencies allow for them to carry more recreational trips.

The local government area of Knox stands out with especially poor train frequencies and a complex, indirect, and infrequent bus service too. Further analysis could be done calculating the amount of service each LGA receives by calculating a service-kilometer per resident metric. 

![CapacityDensityWeekdayInterpeak.jpg](/blog/images/CapacityDensityWeekdayInterpeak.jpg)

We can also use a capacity map to help understand the difference in CBD-focused capacity compared to bus and tram routes operating at the same frequencies on weekdays. The average capacity of a six-car metropolitan train can carry more people than some bus routes achieve all day.

While the Frankston line, Metro Tunnel core, and Sandringham line remain strong, many train lines suffer from up to 30-minute waits during the day. Buses are often tasked with filling in the gaps in the suburbs, and many do visit train stations, however timing bus-train connections continues to be an issue for many stations. 

# Conclusion

Melbourne's train, tram, and bus networks each operate in different stratospheres when it comes to capacity. 

Bus services are easy and cheap to set up, yet don't receive the frequencies necessary to move Melburnians in the same way that a train or light rail system can. 

If we want our city to become less downtown-oriented, PT needs to offer competitive ways to move between suburbs.