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
description: Mapping capacity rather than frequency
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

# Peak Patterns

\[show how peak heavy each mode is\]

# Span

\[make point that trams continue to serve people while buses and trains slow down\]

\[On weekends, lots of modes start later\]

# Weekend

\[Compare network capacity across all modes with side by side for weekday vs sunday\]

\[make point that more people travel on weekends than weekdays\]

# Night Network

\[Frequencies are constant across modes except trams\]