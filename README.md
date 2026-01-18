# Service Reliability Analysis: VIA Metropolitan Transit High-Frequency Routes
**Real-Time Vehicle Position Data Analysis | November 2025 - January 2026**

---

## Executive Summary

VIA Metropolitan Transit operates six high-frequency bus routes designed to provide service every 7-10 minutes during peak periods. This analysis evaluated whether actual service delivery matches these promised frequencies by analyzing 71.6 million real-time vehicle positions collected over 63 days.

**Key Finding:** Service gaps—not bus bunching—represent the primary reliability challenge. While buses bunch together only 11.5% of the time, they arrive with excessive spacing (gapping) 58% of the time. Route 100 experienced the most severe issues, with 76-81% of headways exceeding acceptable thresholds. Actual service operates at roughly double the scheduled frequency across most routes.

**Business Impact:** Passengers waiting for a bus scheduled every 7 minutes are actually experiencing 14-16 minute waits. This doubles effective wait times and likely drives ridership losses. The findings suggest either unrealistic schedule design or systematic operational constraints preventing delivery of promised service levels.

---

## Problem Statement

### The Challenge
High-frequency transit service depends on consistent, predictable bus spacing. When buses arrive irregularly, passengers face:
- Longer average wait times
- Crowded buses (when buses bunch together)
- Extended waits (when large gaps appear)
- Reduced confidence in the service

### Research Questions
1. How consistently do VIA's high-frequency routes maintain scheduled headways?
2. What percentage of service experiences bunching versus gapping?
3. Do reliability issues vary by route, time of day, or location along the corridor?
4. Where in the system should interventions be prioritized?

### Routes Analyzed
Six routes with high-frequency service (average scheduled headways under 10 minutes):

| Route | Name | Avg Scheduled Headway* | Service Type |
|-------|------|------------------------|--------------|
| 100 | Primo Fredericksburg Road | 7.0 minutes | Rapid transit |
| 103 | Primo Zarzamora | 6.75 minutes | Rapid transit |
| 102 | Primo Military | 7.47 minutes | Rapid transit |
| 552 | Loop 410/W.W. White Skip | 8.72 minutes | Express |
| 68 | Guadalupe Frequent | 9.17 minutes | Frequent local |
| 20 | New Braunfels Frequent | 9.41 minutes | Frequent local |

*Average headway calculated from GTFS schedule data during peak service hours

---

## Methodology

### Data Collection
**Source:** VIA Metropolitan Transit GTFS-Realtime vehicle position feed  
**Period:** November 15, 2025 through January 16, 2026 (63 days)  
**Volume:** 71,608,344 vehicle position observations  
**Frequency:** Approximately 30-second intervals

An automated collector captured vehicle positions including GPS coordinates, vehicle identifiers, route assignments, and stop information. Data was stored in a structured database enabling temporal and spatial analysis.

### Measurement Approach
The analysis focused on **headway consistency**—the time interval between consecutive bus arrivals at the same stop. This passenger-centric metric directly reflects rider experience regardless of whether buses match published schedules.

**Key Definitions:**
- **Headway:** Time between consecutive bus arrivals at the same stop, same direction
- **Scheduled Headway:** Average interval calculated from GTFS static schedule files during peak service hours
- **Bunching:** Headway less than 50% of scheduled interval (buses too close together)
- **Gapping:** Headway exceeds 150% of scheduled interval (excessive spacing)

### Analysis Locations
Eight major timepoint stops were selected based on:
- Highest observation density (17,000-140,000 records per stop)
- All route trips pass through these locations
- Major passenger boarding/transfer points

Key locations included STMC Transit Center (139,997 observations), Ellis Alley Park & Ride (110,450 observations), and Crossroads Station (26,261 observations).

### Analytical Framework
For each route, direction, and time period, the analysis calculated:
- **Bunching Rate:** Percentage of headways under 50% of scheduled
- **Gapping Rate:** Percentage of headways over 150% of scheduled
- **Mean and Median Headways:** Central tendency measures
- **Coefficient of Variation:** Measure of consistency (lower is better)

Analysis was stratified by:
- **Time of day:** AM Peak, Midday, PM Peak, Evening
- **Day type:** Weekdays, Saturdays, Sundays
- **Location:** Beginning, middle, and end of route
- **Direction:** Inbound versus outbound

### Data Limitations
The analysis encountered a significant data quality issue: operational trip identifiers in real-time feeds did not correspond to trip identifiers in published schedules. This prevented direct schedule adherence analysis (measuring early/late arrivals by specific trip). The methodology therefore focused on headway consistency, which measures service regularity from the passenger perspective independent of schedule matching requirements.

---

## Results

### Overall System Performance

**Bunching versus Gapping:**
- Average bunching rate: 11.5% across all routes
- Average gapping rate: 58.0% across all routes
- **Finding:** Service gaps are 5x more prevalent than bunching

**Actual versus Scheduled Headways:**
Across all analyzed routes, actual mean headways ranged from 11-17 minutes while scheduled headways ranged from 6.75-9.4 minutes. This represents a consistent pattern of actual service operating at approximately **2x the scheduled frequency**.

### Route-Specific Findings

**Route Performance Summary (PM Peak Period, 3-7pm):**

**Lowest Gapping (Best Performance):**
- Route 103 (Primo Zarzamora): 40-42% gapping rate
  - Scheduled: 6.75 min | Actual: 11.6-11.9 min
  - Bunching: 8-12.5%

**Moderate Gapping:**
- Route 102 (Primo Military): 46-61% gapping rate
  - Scheduled: 7.47 min | Actual: 11.8-12.6 min
  - Bunching: 8.7-15.4%

- Route 68 (Guadalupe Frequent): 52-59% gapping rate
  - Scheduled: 9.17 min | Actual: 14.0-17.4 min
  - Bunching: 23.5-23.8% (highest bunching in system)

**Highest Gapping (Worst Performance):**
- Route 100 (Primo Fredericksburg Road): 76-81% gapping rate
  - Scheduled: 7.0 min | Actual: 14.4-14.9 min
  - Bunching: 9.5-14.3%

- Route 552 (Loop 410/W.W. White Skip): 64-65% gapping rate
  - Scheduled: 8.72 min | Actual: 14.0-15.1 min
  - Bunching: 0% (excellent spacing control when service operates)

### Spatial Patterns

Analysis of Route 100 at three locations along the corridor revealed progressive service degradation:

- **Crossroads Station (route start):** 14.9 min mean headway, 21% bunching
- **STMC Transit Center (early/mid-route):** 14.4-14.9 min mean headway, 45% bunching
- **Ellis Alley Park & Ride (mid-route):** 7.3 min mean headway, 52% bunching

Bunching accumulates as buses progress along routes, indicating that delays compound during revenue service rather than being reset at timepoints. Buses departing transit centers with relatively consistent spacing gradually develop irregular headways by mid-route locations.

### Temporal Patterns

Multi-day analysis at STMC Transit Center for Route 100 (PM Peak, 3-7pm) showed:
- Daily bunching rates varied from 0% to 14.3%
- Mean headways remained consistently at 14-16 minutes across all days
- Most days exhibited 0-5% bunching despite doubled headways

This pattern suggests operational consistency in maintaining spacing between vehicles that do run, but systematic inability to provide scheduled service frequency.

---

## Conclusions

### Primary Findings

1. **Service gaps, not bunching, drive unreliability.** While 58% of observed headways exceed acceptable thresholds, only 11.5% show bunching. The system demonstrates reasonable ability to space vehicles that operate, but fails to deliver promised service frequency.

2. **Actual service operates at 2x scheduled frequency system-wide.** Routes scheduled for 7-10 minute service consistently deliver 14-17 minute actual headways during peak periods.

3. **Route 100 requires immediate attention.** With 76-81% gapping rates and doubled headways, this route shows the largest gap between promised and delivered service.

4. **Service degrades along corridors.** Bunching accumulates from 21% at route start to 52% mid-route, indicating that operational issues compound rather than self-correct.

### Operational Implications

The consistent pattern of doubled headways suggests one or more systemic issues:
- **Insufficient vehicle/operator capacity** to run scheduled service
- **Unrealistic schedule design** not accounting for traffic, dwell times, or layover requirements
- **High trip cancellation rates** due to mechanical issues or operator availability
- **Traffic congestion** systematically delaying vehicles beyond schedule recovery ability

The fact that bunching rates remain low (11.5%) while gapping is high (58%) indicates the system maintains reasonable vehicle spacing control but cannot sustain planned service frequency. This suggests capacity constraints rather than operational control issues.

### Recommendations for Action

**Immediate (0-6 months):**
- Adjust published schedules on Route 100 to reflect actual 14-15 minute achievable headways
- Implement real-time passenger information showing actual arrival predictions, not schedules
- Investigate specific causes of Route 100 service gaps through operational data review

**Medium-term (6-12 months):**
- Conduct scheduling analysis to determine realistic headways given current resources
- Evaluate whether service frequency targets require additional vehicles or operators
- Implement headway management strategies at mid-route locations where bunching develops

**Long-term (12+ months):**
- Consider transit priority treatments (signal priority, queue jumps, dedicated lanes) on corridors with highest service degradation
- Evaluate demand patterns to determine if frequency targets match ridership needs
- Implement automated vehicle location (AVL)-based dispatch controls to maintain headways

### Research Value

This analysis demonstrates that existing real-time vehicle tracking data—already collected by modern transit systems—contains actionable intelligence about service reliability. Transit agencies can leverage this data to:
- Identify specific routes and corridors requiring operational intervention
- Measure service quality from the passenger perspective
- Make evidence-based decisions about schedule design and resource allocation
- Prioritize infrastructure investments in locations with greatest service degradation

The methodology proves effective even when data integration challenges prevent traditional schedule adherence analysis, focusing instead on the passenger-centric metric of headway consistency.

---

## Appendix: Data Quality Notes

**Trip Identifier Mismatch:** Real-time operational trip identifiers did not correspond to published schedule trip identifiers, preventing trip-level schedule adherence analysis. This data integration issue is common in transit systems where operational dispatch systems and public-facing schedule systems operate independently. The analysis methodology compensates by measuring headway consistency, which does not require trip-level matching.

**Temporal Coverage:** Data spans November 2025 through January 2026, capturing fall and winter service patterns. Analysis may not represent summer operations, special events, or weather impacts outside this period.

**Spatial Coverage:** Analysis focused on eight major timepoint stops with highest observation density. Mid-route patterns between timepoints may differ from findings at these key locations.

**GPS Accuracy:** Vehicle positions reflect GPS accuracy of approximately 5-10 meters, which may occasionally misidentify vehicle proximity to specific stops.
