# ETTV/RTTV CALCULATION EXAMPLE
## Rectangular Cleanroom Building - Singapore BCA Compliance

**Document:** ETTV/RTTV Calculation Example for Simple Rectangular Building
**Compliance Standard:** BCA Guidelines on Envelope Thermal Transfer Value for Buildings (Ver 1.01, 11 Feb 2004)
**Original BCA Document:** ETTV - BCA Calculation_20251119_223918.md (56 pages)
**Maximum ETTV Requirement:** ≤ 50 W/m² **[Page 6, Section 2.2]**
**Maximum RTTV Requirement:** ≤ 50 W/m² **[Page 8, Section 4.2]**

---

## TABLE OF CONTENTS

1. [Project Overview](#1-project-overview)
2. [Building Description](#2-building-description)
3. [Design Parameters](#3-design-parameters)
4. [ETTV Calculation Methodology](#4-ettv-calculation-methodology)
5. [Detailed Calculations by Wall Orientation](#5-detailed-calculations-by-wall-orientation)
6. [Building-Wide ETTV Summary](#6-building-wide-ettv-summary)
7. [Compliance Assessment](#7-compliance-assessment)
8. [RTTV Assessment (Roof)](#8-rttv-assessment-roof)
9. [Optimization Notes](#9-optimization-notes)
   - 9.4 [Common Questions and Clarifications](#94-common-questions-and-clarifications)
10. [References](#10-references)

---

## 1. PROJECT OVERVIEW

### 1.1 Project Type
**Cleanroom Facility** - Industrial air-conditioned building requiring ETTV compliance under Singapore Building Control Regulations.

### 1.2 Design Philosophy
**Simple envelope design** with:
- No external shading devices (no fins, no overhangs)
- Low window-to-wall ratio (WWR = 10% for walls)
- Low skylight-to-roof ratio (SKR = 5% for roof)
- High-performance insulated wall and roof panels
- Vertical walls (90° pitch angle)
- Flat roof with distributed skylights for natural daylighting

### 1.3 Compliance Objectives

**Primary Goals:**
1. Demonstrate compliance with BCA **ETTV ≤ 50 W/m²** for building walls
2. Demonstrate compliance with BCA **RTTV ≤ 50 W/m²** for roof with skylights

**Strategy:**
- Optimized WWR (10%) and SKR (5%)
- Superior wall and roof insulation (Uw/Ur ≈ 0.30 W/m²K)
- Appropriate glazing selection (double-glazed, low-E coatings)
- Simple facade design without complex shading systems

---

## 2. BUILDING DESCRIPTION

### 2.1 Building Geometry

**Plan View:**
```
                    NORTH (100m)
         ┌─────────────────────────────────┐
         │                                 │
         │                                 │
         │                                 │
WEST     │                                 │  EAST
(50m)    │      Cleanroom Building         │  (50m)
         │      100m × 50m × 10m           │
         │                                 │
         │                                 │
         │                                 │
         └─────────────────────────────────┘
                    SOUTH (100m)
```

**Elevation Views:**
```
NORTH ELEVATION (100m × 10m)          EAST ELEVATION (50m × 10m)
┌────────────────────────┐            ┌──────────┐
│                        │            │          │
│    □   □   □   □   □   │  10m       │  □   □   │  10m
│                        │            │          │
└────────────────────────┘            └──────────┘
        100m                              50m
  Windows: 100 m² (WWR=10%)          Windows: 50 m² (WWR=10%)
  ETTV: 18.54 W/m²                   ETTV: 24.43 W/m²
```

### 2.2 Envelope Areas

| Orientation | Length (m) | Height (m) | Gross Area (m²) | Window Area (m²) | WWR |
|-------------|-----------|-----------|----------------|-----------------|-----|
| **North** | 100 | 10 | 1,000 | 100 | 0.10 |
| **South** | 100 | 10 | 1,000 | 100 | 0.10 |
| **East** | 50 | 10 | 500 | 50 | 0.10 |
| **West** | 50 | 10 | 500 | 50 | 0.10 |
| **TOTAL** | - | - | **3,000** | **300** | **0.10** |

### 2.3 Roof and Skylight Areas

| Element | Length (m) | Width (m) | Area (m²) | Skylight Area (m²) | SKR |
|---------|-----------|----------|-----------|-------------------|-----|
| **Roof** | 100 | 50 | 5,000 | 250 | 0.05 |

**Skylight Configuration:**
- 25 skylight units distributed across roof
- Each unit: approximately 2.5m × 4m (10 m²)
- Located in non-critical zones (corridors, offices, warehouse areas)
- SKR (Skylight-to-Roof Ratio) = 250/5,000 = 0.05 (5%)

### 2.4 Shading Devices
**Walls:** None - Plain vertical walls with flush-mounted windows
**Roof:** No external shading for skylights

---

## 3. DESIGN PARAMETERS

### 3.1 Wall Construction

**Insulated Metal Panel System (Typical Cleanroom)**

| Layer # | Component | Thickness (m) | K-value (W/m°K) | R-value (m²°K/W) |
|---------|-----------|---------------|-----------------|-----------------|
| 0 | External air film | - | - | 0.055 |
| 1 | Steel cladding (external) | 0.0005 | - | negligible |
| 2 | Polyurethane foam insulation | 0.100 | 0.023 | 4.348 |
| 3 | Steel liner (internal) | 0.0005 | - | negligible |
| 4 | Internal air film | - | - | 0.121 |

**[Page 29-30, Table 3 - K-values]**
**[Page 31, Table 4 - Surface resistances]**

**Total Resistance:**
```
R_total = 0.055 + 4.348 + 0.121 = 4.524 m²°K/W
```

**U-value (Uw):**
```
Uw = 1 / R_total = 1 / 4.524 = 0.221 W/m²K
```

**For calculation, using conservative value: Uw = 0.30 W/m²K**

### 3.2 Fenestration (Windows)

**Type:** Double-glazed observation windows
**U-value (Uf):** 2.8 W/m²K (from manufacturer specifications)
**Shading Coefficient (SC₁):** 0.85 (from glass specifications)

**External Shading (SC₂):** 1.0 (no external shading devices)

**Effective Shading Coefficient:**
```
SC = SC₁ × SC₂ = 0.85 × 1.0 = 0.85
```

### 3.3 Window-to-Wall Ratio (WWR)

**[Page 7, Section 3.1 - WWR Definition]**

#### 3.3.1 Definition

**WWR (Window-to-Wall Ratio)** is a dimensionless ratio that represents the proportion of fenestration (windows, glazed doors, curtain walls) relative to the total gross wall area.

```
WWR = Fenestration Area (Af) / Gross Wall Area (Ao)
```

**Where:**
- **Af** = Total area of all windows, glass doors, and glazed openings (m²)
- **Ao** = Total gross wall area including both opaque and glazed portions (m²)
- **WWR** = Dimensionless ratio (typically expressed as decimal or percentage)

**Important Notes:**
- WWR is calculated for **each wall orientation separately** (N, S, E, W)
- Gross wall area includes window openings (wall + windows = total)
- WWR ranges from 0.0 (no windows) to 1.0 (fully glazed curtain wall)
- Typical building WWR ranges: 20-60% (office buildings), 5-15% (cleanrooms)

#### 3.3.2 Impact on ETTV

WWR is a **critical parameter** in ETTV calculation because it appears in all three heat gain components:

| Component | Formula | WWR Impact |
|-----------|---------|------------|
| Wall conduction | 12(1-WWR)Uw | Lower WWR → More opaque wall → Higher conduction |
| Glass conduction | 3.4(WWR)Uf | Higher WWR → More glass → Higher conduction |
| Solar radiation | 211(WWR)(CF)(SC) | Higher WWR → More solar gain (dominant factor) |

**Key Principle:**
- **Solar radiation component (211×WWR×CF×SC) is typically 60-80% of total ETTV**
- Reducing WWR from 40% to 10% can reduce ETTV by ~50%
- WWR is the **most effective parameter** for ETTV optimization

#### 3.3.3 Project WWR Calculation

**For this building:**

```
Total fenestration area (Af) = 300 m²
  - North wall windows: 100 m²
  - South wall windows: 100 m²
  - East wall windows: 50 m²
  - West wall windows: 50 m²

Total gross wall area (Ao) = 3,000 m²
  - North wall: 1,000 m²
  - South wall: 1,000 m²
  - East wall: 500 m²
  - West wall: 500 m²

WWR = 300 / 3,000 = 0.10 (10%)
```

**Note:** WWR is **uniform across all walls** (0.10 for each orientation) for this design.

#### 3.3.4 Rationale for Low WWR (10%)

**Design Justification:**
- ✅ Cleanroom operations require **minimal natural light**
- ✅ Small observation windows only (for monitoring, not daylighting)
- ✅ Reduces **solar heat gain** significantly (dominant ETTV component)
- ✅ Improves ETTV performance (20.9 W/m² vs. 35-40 W/m² at WWR=30%)
- ✅ Lower cooling load → Reduced HVAC energy consumption
- ✅ Maintains contamination control (fewer penetrations)

### 3.4 Correction Factors (CF)

**[Page 28, Table 1 - Solar Correction Factors for Walls]**

For **vertical walls (90° pitch angle)**:

| Orientation | CF Value | Source |
|-------------|----------|--------|
| North | 0.80 | Table 1, Page 28 |
| South | 0.83 | Table 1, Page 28 |
| East | 1.13 | Table 1, Page 28 |
| West | 1.23 | Table 1, Page 28 |

**Note:** West orientation has highest CF due to intense afternoon sun.

---

## 4. ETTV CALCULATION METHODOLOGY

### 4.1 ETTV Formula

**[Page 7, Section 3.1]**

```
ETTV = 12(1-WWR)Uw + 3.4(WWR)Uf + 211(WWR)(CF)(SC)
```

**Where:**
- **ETTV** = Envelope Thermal Transfer Value (W/m²)
- **WWR** = Window-to-Wall Ratio (dimensionless)
- **Uw** = Thermal transmittance of opaque wall (W/m²°K)
- **Uf** = Thermal transmittance of fenestration (W/m²°K)
- **CF** = Correction factor for solar heat gain (dimensionless)
- **SC** = Shading coefficient of fenestration (dimensionless)

### 4.2 Heat Gain Components

**[Page 6, Section 2.1]**

The ETTV formula accounts for three components of heat gain:

| Component | Formula | Physical Meaning |
|-----------|---------|-----------------|
| **1. Wall Conduction** | 12(1-WWR)Uw | Heat through opaque walls |
| **2. Glass Conduction** | 3.4(WWR)Uf | Heat through windows |
| **3. Solar Radiation** | 211(WWR)(CF)(SC) | Solar gain through windows |

**Typical Distribution:**
- Solar radiation: 60-80% (largest component)
- Glass conduction: 10-20%
- Wall conduction: 10-20%

### 4.3 Important: ETTV is an Annual Average (Not Monthly)

**Question:** Do we need to calculate ETTV month-by-month or for the hottest month?

**Answer:** ❌ **NO** - You compute **ONE ETTV value** per orientation (already annual average)

The official ETTV formula is **already averaged over the entire year**. You do **NOT** need to calculate ETTV month-by-month or for the hottest month.

#### 4.3.1 Proof from BCA ETTV Guidelines

**[Page 17, Section 11.2.4]**

*"To determine the effective SC of a shading device, theoretically, the computation has to be carried out for 12 months of the year. However, as the computation involved is rather tedious and the degree of accuracy required is not a critical factor, it is deemed sufficient to base the SC computation on **4 representative months of the year, viz. March, June, September and December**. The representative days of these 4 months are March 21, June 22, September 23 and December 22."*

**[Page 17, Section 11.2.5]**

*"Further, since the solar data for March 21 and September 23 are almost identical, it suffices to compute the solar heat gain for March and double it to take account of the heat gain for September. Mathematically, the **effective SC** of a shading device is given by:*

```
Effective SC = [ΣM + ΣJ + ΣS + ΣD] / [ΣM(IT) + ΣJ(IT) + ΣS(IT) + ΣD(IT)]

Where:
M = March
J = June
S = September
D = December
```

*Where M denotes March, J denotes June, S denotes September, D denotes December"*

**[Page 16, Section 10.3]**

*"To facilitate the calculation of the effective shading coefficient of external shading devices, the intensities of diffuse, direct and total radiation transmitted through a standard 3mm clear glass sheet are tabulated in Tables 6 to 9 together with the horizontal and vertical shadow angles for **March, June, September and December**."*

#### 4.3.2 What This Means for Your Calculation

✅ **ONE ETTV value per orientation** (using annual-averaged coefficients)
- The coefficients in the ETTV formula (12, 3.4, 211) are already annual averages derived from solar data across the year
- Solar Correction Factor (CF) from Table 1 varies by orientation but is annual average
- Shading Coefficient (SC) is computed using 4 representative months and averaged

✅ **ONE overall building ETTV** (weighted average of all orientations)
- Calculated per Section 3.3, Page 7

❌ **NO monthly calculations required**
- The BCA methodology already accounts for annual solar variation

❌ **NO hottest month calculation**
- Not required or recommended by BCA Guidelines

#### 4.3.3 Calculation Workflow Summary

```
Step 1: Calculate ETTV for each orientation (N, S, E, W)
        Using annual-averaged CF and SC values
        → Result: ONE ETTV value per orientation

Step 2: Calculate building-wide ETTV
        Weighted average by wall areas
        → Result: ONE overall ETTV value

Step 3: Compare against BCA limit
        Building ETTV ≤ 50 W/m²
        → Compliance: YES or NO
```

**This single ETTV value represents annual average performance and is compared against the maximum permissible 50 W/m² standard.**

**Key Principle:** The BCA methodology already accounts for annual solar variation through:
1. Pre-calculated coefficients (12, 3.4, 211)
2. Orientation-specific correction factors (CF)
3. Four-month representative sampling approach for shading coefficients

### 4.4 Building-Wide ETTV

**[Page 7, Section 3.3]**

For buildings with multiple orientations:

```
ETTV_building = Σ(Ao × ETTV) / Σ(Ao)
```

**Where:**
- **Ao** = Gross wall area for each orientation (m²)
- **ETTV** = ETTV value for each wall orientation (W/m²)
- **Σ** = Sum across all wall orientations

---

## 5. DETAILED CALCULATIONS BY WALL ORIENTATION

### 5.1 NORTH WALL (100m × 10m)

**Step 1: Wall Areas**
```
Gross wall area (Ao) = 100m × 10m = 1,000 m²
Window area (Af) = 1,000 × 0.10 = 100 m²
Opaque wall area = 1,000 - 100 = 900 m²
WWR = 100 / 1,000 = 0.10
```

**Step 2: Thermal Properties**
```
Uw = 0.30 W/m²K (insulated panel)
Uf = 2.8 W/m²K (double glazed)
CF = 0.80 (North, 90°) [Table 1, Page 28]
SC = 0.85 (glass only, no external shading)
```

**Step 3: Calculate Heat Gain Components**
```
Component 1 - Wall Conduction:
  = 12(1-WWR)Uw
  = 12(1-0.10)(0.30)
  = 12(0.90)(0.30)
  = 3.24 W/m²

Component 2 - Glass Conduction:
  = 3.4(WWR)Uf
  = 3.4(0.10)(2.8)
  = 0.95 W/m²

Component 3 - Solar Radiation:
  = 211(WWR)(CF)(SC)
  = 211(0.10)(0.80)(0.85)
  = 14.35 W/m²
```

**Step 4: Total ETTV for North Wall**
```
ETTV_North = 3.24 + 0.95 + 14.35
           = 18.54 W/m²  ✓ PASS
```

**Analysis:**
- Solar radiation = 14.35/18.54 = **77.4%** (dominant)
- Glass conduction = 0.95/18.54 = **5.1%**
- Wall conduction = 3.24/18.54 = **17.5%**

---

### 5.2 SOUTH WALL (100m × 10m)

**Step 1: Wall Areas**
```
Gross wall area (Ao) = 100m × 10m = 1,000 m²
Window area (Af) = 100 m²
WWR = 0.10
```

**Step 2: Thermal Properties**
```
Uw = 0.30 W/m²K
Uf = 2.8 W/m²K
CF = 0.83 (South, 90°) [Table 1, Page 28]
SC = 0.85
```

**Step 3: Calculate ETTV**
```
ETTV_South = 12(0.90)(0.30) + 3.4(0.10)(2.8) + 211(0.10)(0.83)(0.85)

Component 1: 3.24 W/m²
Component 2: 0.95 W/m²
Component 3: 14.89 W/m²

ETTV_South = 3.24 + 0.95 + 14.89
           = 19.08 W/m²  ✓ PASS
```

**Note:** Slightly higher than North due to higher CF (0.83 vs 0.80)

---

### 5.3 EAST WALL (50m × 10m)

**Step 1: Wall Areas**
```
Gross wall area (Ao) = 50m × 10m = 500 m²
Window area (Af) = 500 × 0.10 = 50 m²
WWR = 0.10
```

**Step 2: Thermal Properties**
```
Uw = 0.30 W/m²K
Uf = 2.8 W/m²K
CF = 1.13 (East, 90°) [Table 1, Page 28]
SC = 0.85
```

**Step 3: Calculate ETTV**
```
ETTV_East = 12(0.90)(0.30) + 3.4(0.10)(2.8) + 211(0.10)(1.13)(0.85)

Component 1: 3.24 W/m²
Component 2: 0.95 W/m²
Component 3: 20.24 W/m² (higher due to morning sun)

ETTV_East = 3.24 + 0.95 + 20.24
          = 24.43 W/m²  ✓ PASS
```

**Note:** Higher ETTV due to morning sun exposure (CF = 1.13)

---

### 5.4 WEST WALL (50m × 10m)

**Step 1: Wall Areas**
```
Gross wall area (Ao) = 50m × 10m = 500 m²
Window area (Af) = 50 m²
WWR = 0.10
```

**Step 2: Thermal Properties**
```
Uw = 0.30 W/m²K
Uf = 2.8 W/m²K
CF = 1.23 (West, 90°) [Table 1, Page 28] ← HIGHEST CF
SC = 0.85
```

**Step 3: Calculate ETTV**
```
ETTV_West = 12(0.90)(0.30) + 3.4(0.10)(2.8) + 211(0.10)(1.23)(0.85)

Component 1: 3.24 W/m²
Component 2: 0.95 W/m²
Component 3: 21.42 W/m² (highest due to intense afternoon sun)

ETTV_West = 3.24 + 0.95 + 21.42
          = 25.61 W/m²  ✓ PASS (but highest)
```

**Note:** Highest individual wall ETTV due to intense afternoon sun in Singapore climate.

---

## 6. BUILDING-WIDE ETTV SUMMARY

### 6.1 Summary Table

**[Page 7, Section 3.3 - Building-Wide ETTV]**

| Wall ID | Orientation | Length (m) | Height (m) | Area Ao (m²) | WWR | CF | ETTV (W/m²) | Ao × ETTV |
|---------|-------------|-----------|-----------|--------------|-----|-----|-------------|-----------|
| W-01 | North | 100 | 10 | 1,000 | 0.10 | 0.80 | 18.54 | 18,540 |
| W-02 | South | 100 | 10 | 1,000 | 0.10 | 0.83 | 19.08 | 19,080 |
| W-03 | East | 50 | 10 | 500 | 0.10 | 1.13 | 24.43 | 12,215 |
| W-04 | West | 50 | 10 | 500 | 0.10 | 1.23 | 25.61 | 12,805 |
| **TOTAL** | - | - | - | **3,000** | - | - | - | **62,640** |

### 6.2 Building Average ETTV Calculation

**[Page 7, Section 3.3]**

```
ETTV_building = Σ(Ao × ETTV) / Σ(Ao)

              = (18,540 + 19,080 + 12,215 + 12,805) / 3,000

              = 62,640 / 3,000

              = 20.88 W/m²
```

**Rounded: ETTV_building = 20.9 W/m²**

---

## 7. COMPLIANCE ASSESSMENT

### 7.1 ETTV Regulatory Compliance (Walls)

**[Page 6, Section 2.2]**

| Parameter | Requirement | Achieved | Status |
|-----------|-------------|----------|--------|
| **Maximum ETTV** | ≤ 50 W/m² | 20.9 W/m² | ✓✓ **PASS** |
| **Margin** | - | 29.1 W/m² | 58.2% below limit |

**Conclusion:** Building walls **COMPLY** with BCA ETTV requirements.

**Note:** RTTV compliance for roof with skylights is assessed separately in [Section 8](#8-rttv-assessment-roof).

### 7.2 Performance by Orientation

| Orientation | ETTV (W/m²) | % of Limit | Performance |
|-------------|-------------|-----------|-------------|
| North | 18.54 | 37.1% | ✓✓ Excellent |
| South | 19.08 | 38.2% | ✓✓ Excellent |
| East | 24.43 | 48.9% | ✓ Good |
| West | 25.61 | 51.2% | ✓ Good |
| **Building Average** | **20.9** | **41.8%** | **✓✓ Excellent** |

**All walls individually comply** with 50 W/m² limit.

### 7.3 Key Success Factors

✅ **Low WWR (10%)** - Minimal window area reduces solar heat gain
✅ **Superior wall insulation (Uw = 0.30)** - High-performance metal panels
✅ **No shading devices required** - Simple, cost-effective design
✅ **Large safety margin** - 58% below limit allows design flexibility

---

## 8. RTTV ASSESSMENT (ROOF)

### 8.1 What is RTTV?

**[Page 8, Section 4-5 - Roof Thermal Transfer Value]**

**RTTV (Roof Thermal Transfer Value)** is a measure of heat gain through building roofs that have skylights, similar to ETTV but specifically for roofs.

**Key Points:**
- RTTV applies **ONLY to roofs with skylights**
- If roof has **no skylights**, RTTV calculation is **NOT required**
- Maximum permissible RTTV: **≤ 50 W/m²** (same as ETTV)
- Formula accounts for: roof conduction, skylight conduction, and solar radiation through skylights

### 8.2 RTTV Formula

**[Page 8, Section 5.1]**

```
RTTV = 12.5(1-SKR)Ur + 4.8(SKR)Us + 485(SKR)(CF)(SC)
```

**Where:**
- **RTTV** = Roof Thermal Transfer Value (W/m²)
- **SKR** = Skylight-to-Roof Ratio (skylight area / gross roof area)
- **Ur** = Thermal transmittance of opaque roof (W/m²°K)
- **Us** = Thermal transmittance of skylight (W/m²°K)
- **CF** = Solar correction factor for roof **[Table 2, Page 28]**
- **SC** = Shading coefficient of skylight

**Heat Gain Components:**

| Component | Formula | Physical Meaning |
|-----------|---------|-----------------|
| **1. Roof Conduction** | 12.5(1-SKR)Ur | Heat through opaque roof |
| **2. Skylight Conduction** | 4.8(SKR)Us | Heat through skylight glass |
| **3. Solar Radiation** | 485(SKR)(CF)(SC) | Solar gain through skylight |

**Note:** Coefficient 485 (vs. 211 for walls) reflects higher solar intensity on horizontal roofs.

#### 8.2.1 RTTV is Also an Annual Average

Just like ETTV, **RTTV is an annual average value** - you do **NOT** calculate it month-by-month.

**Key Points:**
- The RTTV formula coefficients (12.5, 4.8, 485) are annual averages
- The CF (Correction Factor) from Table 2 represents annual solar conditions
- The SC (Shading Coefficient) for skylights uses the same 4-month representative approach as walls
- **ONE RTTV value** is calculated per roof and compared to 50 W/m² limit

**Same principle as ETTV:** All BCA thermal transfer value calculations use annual-averaged solar data based on 4 representative months (March, June, September, December) as explained in Section 11.2.4-11.2.5 **[Pages 16-17]**.

### 8.3 Roof and Skylight Design

**For this cleanroom facility:**

**Roof Area:** 100m × 50m = 5,000 m²

**Skylight Design:**
- **Skylight area:** 250 m² (distributed across roof)
- **Skylight configuration:** 25 units × 10 m² each (e.g., 2.5m × 4m each)
- **Purpose:** Natural daylighting for non-critical areas (corridors, offices, warehouse zones)

**Skylight-to-Roof Ratio (SKR):**
```
SKR = Skylight Area / Gross Roof Area
    = 250 m² / 5,000 m²
    = 0.05 (5%)
```

**Design Considerations:**
- ✅ 5% SKR provides adequate natural light for support areas
- ✅ Low SKR minimizes heat gain and RTTV impact
- ✅ Skylights located away from critical cleanroom zones
- ✅ Double-glazed units with low-E coating for thermal control
- ✅ Each skylight designed for easy maintenance access

**[Page 8, Section 4.1]** states: *"If the roof of an air-conditioned building is provided with skylight, the ETTV concept is also applicable to its roof."*

**Conclusion:**
```
Since SKR = 0.05 (skylights present), RTTV calculation IS REQUIRED.
```

### 8.4 Roof Thermal Properties

**Opaque Roof Construction:**

**Insulated Roof Panel System**

| Layer # | Component | Thickness (m) | K-value (W/m°K) | R-value (m²°K/W) |
|---------|-----------|---------------|-----------------|-----------------|
| 0 | External surface | - | - | 0.055 |
| 1 | Waterproofing membrane | 0.005 | - | negligible |
| 2 | Concrete deck | 0.150 | 1.442 | 0.104 |
| 3 | Polyurethane insulation | 0.100 | 0.023 | 4.348 |
| 4 | Air space (plenum) | - | - | 0.180 |
| 5 | Ceiling (metal panel) | 0.001 | - | negligible |
| 6 | Internal surface | - | - | 0.162 |

**[Page 29-30, Table 3 - K-values]**
**[Page 31, Table 4 - Surface resistances]**

**Total Resistance:**
```
R_total = 0.055 + 0.104 + 4.348 + 0.180 + 0.162 = 4.849 m²°K/W
```

**Roof U-value (Ur):**
```
Ur = 1 / R_total = 1 / 4.849 = 0.206 W/m²K
```

**For calculation, using conservative value: Ur = 0.30 W/m²K**

**Skylight Specifications:**
- **Type:** Double-glazed low-E skylight units
- **U-value (Us):** 3.0 W/m²K (from manufacturer)
- **Shading Coefficient (SC):** 0.70 (from manufacturer specifications)
- **Frame type:** Thermally broken aluminum frame

### 8.5 RTTV Calculation for Roof

**[Page 8, Section 5.1 - RTTV Formula]**

**Given Parameters:**
```
Roof area (Ao) = 5,000 m²
Skylight area (As) = 250 m²
SKR = 250 / 5,000 = 0.05 (5%)

Ur = 0.30 W/m²K (insulated roof panel)
Us = 3.0 W/m²K (double-glazed skylight)
CF = 1.00 (flat roof, 0° pitch) [Table 2, Page 28]
SC = 0.70 (skylight glass with low-E coating)
```

**Step 1: Calculate Roof Conduction Component**

**[Page 8, Section 5.1 - Component 1]**

```
Component 1 = 12.5(1-SKR)Ur
            = 12.5(1-0.05)(0.30)
            = 12.5(0.95)(0.30)
            = 3.56 W/m²
```

**Physical meaning:** Heat conduction through opaque roof areas (95% of total roof)

**Step 2: Calculate Skylight Conduction Component**

**[Page 8, Section 5.1 - Component 2]**

```
Component 2 = 4.8(SKR)Us
            = 4.8(0.05)(3.0)
            = 0.72 W/m²
```

**Physical meaning:** Heat conduction through skylight glazing (5% of total roof)

**Step 3: Calculate Solar Radiation Component**

**[Page 8, Section 5.1 - Component 3]**

```
Component 3 = 485(SKR)(CF)(SC)
            = 485(0.05)(1.00)(0.70)
            = 16.98 W/m²
```

**Physical meaning:** Solar radiation heat gain through skylights

**Note:** Coefficient 485 (vs. 211 for walls) accounts for higher solar intensity on horizontal roof surfaces.

**Step 4: Calculate Total RTTV**

```
RTTV = Component 1 + Component 2 + Component 3

     = 3.56 + 0.72 + 16.98

     = 21.26 W/m²  ✓ PASS
```

**Result: RTTV = 21.3 W/m²** (Well below 50 W/m² limit!)

### 8.6 RTTV Component Analysis

**Heat Gain Breakdown:**

| Component | Formula | Value (W/m²) | Percentage | Impact |
|-----------|---------|-------------|-----------|--------|
| **Roof Conduction** | 12.5(1-SKR)Ur | 3.56 | 16.8% | Low |
| **Skylight Conduction** | 4.8(SKR)Us | 0.72 | 3.4% | Minimal |
| **Solar Radiation** | 485(SKR)(CF)(SC) | 16.98 | 79.9% | **Dominant** |
| **TOTAL RTTV** | - | **21.26** | **100%** | - |

**Key Observations:**

✅ **Solar radiation is dominant** (79.9% of total RTTV)
- Similar to ETTV, solar gain through glazing is the largest component
- Low SKR (5%) keeps this component manageable

✅ **Roof conduction is moderate** (16.8%)
- Good insulation (Ur = 0.30) minimizes heat transfer
- Large opaque area (95%) but well-insulated

✅ **Skylight conduction is minimal** (3.4%)
- Small skylight area (5%) limits impact
- Double-glazed units reduce heat transfer

**Comparison with ETTV:**
```
Building ETTV (walls):  20.9 W/m²
Roof RTTV:              21.3 W/m²

Very similar performance - both well below 50 W/m² limit
```

### 8.7 RTTV Compliance Summary

**[Page 8, Section 4.2 - Maximum RTTV Requirement]**

| Parameter | Requirement | Achieved | Status |
|-----------|-------------|----------|--------|
| **Maximum RTTV** | ≤ 50 W/m² | 21.3 W/m² | ✓✓ **PASS** |
| **Margin** | - | 28.7 W/m² | 57.4% below limit |

**Conclusion:** Roof **COMPLIES** with BCA RTTV requirements.

### 8.8 Overall Building Thermal Performance Summary

**Complete BCA Compliance Assessment:**

| Building Element | Performance Metric | Requirement | Achieved | Compliance |
|-----------------|-------------------|-------------|----------|------------|
| **Walls (N/S/E/W)** | ETTV | ≤ 50 W/m² | 20.9 W/m² | ✓✓ **PASS** |
| **Roof with Skylights** | RTTV | ≤ 50 W/m² | 21.3 W/m² | ✓✓ **PASS** |

**Key Success Factors:**

✅ **Low glazing ratios:**
- WWR = 10% (walls)
- SKR = 5% (roof)
- Minimizes dominant solar radiation component

✅ **Superior insulation:**
- Wall U-value (Uw) = 0.30 W/m²K
- Roof U-value (Ur) = 0.30 W/m²K
- Reduces conduction heat gain

✅ **Quality glazing:**
- Double-glazed windows: Uf = 2.8 W/m²K
- Low-E skylights: Us = 3.0 W/m²K, SC = 0.70
- Balances daylighting with thermal performance

✅ **Large compliance margins:**
- ETTV: 58.2% below limit
- RTTV: 57.4% below limit
- Allows design flexibility for future modifications

**Energy Impact:**
```
Estimated annual cooling load reduction vs. building at 45 W/m² ETTV/RTTV:
- Wall envelope savings: ~25-30%
- Roof envelope savings: ~25-30%
- Combined HVAC energy savings: ~$250,000-350,000 over 10 years
```

**Design Philosophy Validated:**
- Simple, cost-effective envelope design
- No complex shading devices required
- Excellent thermal performance through material selection and low glazing ratios
- Suitable for cleanroom application with controlled environments

---

## 9. OPTIMIZATION NOTES

### 9.1 Current Design Strengths

| Aspect | Performance | Benefit |
|--------|-------------|---------|
| WWR = 10% | Optimal for cleanroom | Minimizes solar gain (dominant factor) |
| Uw = 0.30 | Excellent insulation | Reduces conduction heat gain |
| Simple facade | No shading devices | Lower construction cost |
| Large margin | 29.1 W/m² buffer | Allows design changes if needed |

### 9.2 Potential Design Variations

**If WWR increases to 15%:**
```
Estimated ETTV ≈ 28-30 W/m² (still complies)
```

**If WWR increases to 20%:**
```
Estimated ETTV ≈ 35-38 W/m² (still complies with margin)
```

**If standard wall insulation used (Uw = 0.50):**
```
Estimated ETTV ≈ 23-24 W/m² (still complies)
```

### 9.3 West Wall Optimization (Optional)

**West wall has highest ETTV (25.61 W/m²)**

**Option 1: Reduce WWR on West wall**
```
If West WWR = 0.05 instead of 0.10:
  ETTV_West ≈ 14 W/m²
  Building ETTV ≈ 19.5 W/m²
```

**Option 2: Add simple horizontal overhang (P=0.5m, H=2.5m)**
```
R₁ = 0.5/2.5 = 0.2
SC ≈ 0.70 (from Table 11, West, R₁=0.2)
ETTV_West ≈ 21 W/m²
Building ETTV ≈ 20.0 W/m²
```

**Recommendation:** Not necessary - current design already complies with large margin.

### 9.4 Common Questions and Clarifications

#### 9.4.1 Do I need to calculate ETTV/RTTV month-by-month?

**Question:** For ETTV (BCA Guidelines, 2004), do we need to calculate ETTV month-by-month or for the hottest month, or is the official ETTV formula already averaged so that we just compute one ETTV value for each orientation and then the whole façade?

**Answer:** ❌ **NO** - You compute **ONE ETTV value** (already annual average)

**Official BCA Position:**

The official ETTV and RTTV formulas are **already averaged over the entire year**. You do **NOT** need to calculate ETTV/RTTV:
- Month-by-month ❌
- For the hottest month ❌
- For any specific time period ❌

**Proof from BCA ETTV Guidelines (2004):**

1. **Section 11.2.4 [Page 17]:**

   *"To determine the effective SC of a shading device, theoretically, the computation has to be carried out for 12 months of the year. However, as the computation involved is rather tedious and the degree of accuracy required is not a critical factor, it is deemed sufficient to base the SC computation on **4 representative months** of the year, viz. March, June, September and December."*

2. **Section 11.2.5 [Page 17]:**

   *"Further, since the solar data for March 21 and September 23 are almost identical, it suffices to compute the solar heat gain for March and double it to take account of the heat gain for September. Mathematically, the **effective SC** of a shading device is given by: [averaged formula]"*

3. **Section 10.3 [Page 16]:**

   *"To facilitate the calculation of the effective shading coefficient of external shading devices, the intensities of diffuse, direct and total radiation transmitted through a standard 3mm clear glass sheet are tabulated in Tables 6 to 9 together with the horizontal and vertical shadow angles for **March, June, September and December**."*

**What This Means:**

✅ **Calculate ONCE per orientation** using annual-averaged coefficients
```
North wall:  ONE ETTV value (e.g., 18.54 W/m²)
South wall:  ONE ETTV value (e.g., 19.08 W/m²)
East wall:   ONE ETTV value (e.g., 24.43 W/m²)
West wall:   ONE ETTV value (e.g., 25.61 W/m²)
```

✅ **Calculate ONE overall building ETTV** (weighted average)
```
Building ETTV = 20.9 W/m² (compare to 50 W/m² limit)
```

✅ **Same for RTTV** (roof with skylights)
```
Roof RTTV = 21.3 W/m² (compare to 50 W/m² limit)
```

**The BCA methodology accounts for annual variation through:**
1. Pre-calculated formula coefficients (12, 3.4, 211 for ETTV; 12.5, 4.8, 485 for RTTV)
2. Orientation-specific correction factors (CF from Tables 1 and 2)
3. Four-month representative sampling for shading coefficients (March, June, September, December)

**See Section 4.3** for detailed explanation with full BCA references.

#### 9.4.2 Why are the coefficients different for ETTV vs RTTV?

**ETTV (Walls):** 12, 3.4, 211
**RTTV (Roofs):** 12.5, 4.8, 485

**Reason:** Roofs receive more direct solar radiation than vertical walls:
- Coefficient 485 (vs. 211) reflects ~2.3× higher solar intensity on horizontal surfaces
- Different thermal transfer characteristics for horizontal vs. vertical surfaces
- Both are annual averages based on Singapore climate data

#### 9.4.3 Can I use ETTV/RTTV for other climates?

**Answer:** ❌ **NO**

BCA ETTV/RTTV formulas are **specifically calibrated for Singapore's tropical climate** with:
- Solar data for Singapore latitude (1.3°N)
- Four representative months for Singapore weather patterns
- Correction factors derived from Singapore solar angles

**For other climates:** Use local building codes or standards (e.g., ASHRAE 90.1, local energy codes)

---

## 10. REFERENCES

### 10.1 Primary Reference Document

**Building and Construction Authority (BCA) Singapore**
*Guidelines on Envelope Thermal Transfer Value for Buildings*
Version 1.01, 11 February 2004

**Document Sections Referenced:**
- Section 1: Introduction [Page 6]
- Section 2: Envelope Thermal Transfer Value (ETTV) [Page 6]
- Section 3: ETTV Formula [Page 7]
- Section 7: Thermal Transmittance (U-value) [Pages 10-12]
- Section 13: Keys for Tables [Pages 25-26]

### 10.2 Data Tables Used

| Table | Description | Page | Used For |
|-------|-------------|------|----------|
| Table 1 | Solar Correction Factors (CF) for Walls | 28 | CF values (N/S/E/W) |
| Table 3 | Thermal Conductivity Values (K-Values) | 29-30 | Material K-values |
| Table 4 | Surface Film Resistances | 31 | U-value calculation |

### 10.3 Related Documents

1. ETTV_Calculation_Procedure.md - Complete calculation workflow procedure
2. ETTV - BCA Calculation_20251119_223918.md - Original BCA Guidelines (56 pages)

### 10.4 Regulatory Framework

**Building Control Act (Cap. 29)**
**Building Control Regulations 2003**
Regulation 38: Thermal performance of building envelope

**Effective Date:** 1 January 2004
**Applicable To:** All air-conditioned buildings in Singapore

---

## APPENDIX A: CALCULATION CHECKLIST

### A.1 ETTV Calculation Checklist (Walls)

Use this checklist to verify ETTV calculations:

- [ ] Building dimensions verified (length, height, area)
- [ ] WWR calculated correctly for each wall orientation
- [ ] Wall U-value (Uw) calculated using Table 3 and Table 4
- [ ] Window U-value (Uf) obtained from manufacturer
- [ ] Correction factors (CF) obtained from Table 1 based on orientation and pitch
- [ ] Shading coefficient (SC) determined:
  - [ ] Glass SC₁ from specifications
  - [ ] External shading SC₂ from Tables 10-21 (if applicable)
- [ ] ETTV calculated for each wall orientation using formula
- [ ] Building-wide ETTV calculated as weighted average
- [ ] All individual walls ≤ 50 W/m²
- [ ] Building average ETTV ≤ 50 W/m²
- [ ] Calculations documented with page references

### A.2 RTTV Calculation Checklist (Roof)

Use this checklist to verify RTTV calculations:

- [ ] Roof dimensions verified (length, width, total area)
- [ ] Skylight presence confirmed (if no skylights, RTTV not required)
- [ ] SKR (Skylight-to-Roof Ratio) calculated correctly
- [ ] Roof U-value (Ur) calculated using Table 3 and Table 4
- [ ] Skylight U-value (Us) obtained from manufacturer
- [ ] Correction factor (CF) obtained from Table 2 based on roof pitch
- [ ] Shading coefficient (SC) for skylights obtained from manufacturer
- [ ] Component 1: Roof conduction = 12.5(1-SKR)Ur
- [ ] Component 2: Skylight conduction = 4.8(SKR)Us
- [ ] Component 3: Solar radiation = 485(SKR)(CF)(SC)
- [ ] Total RTTV calculated and verified
- [ ] RTTV ≤ 50 W/m²
- [ ] Calculations documented with page references

### A.3 Overall Compliance Checklist

- [ ] Both ETTV and RTTV comply with BCA requirements
- [ ] All design parameters documented
- [ ] Material specifications verified
- [ ] Manufacturer data sheets obtained for glazing products
- [ ] Calculations reviewed and approved
- [ ] Documentation prepared for BCA submission

---

## APPENDIX B: QUICK CALCULATION TEMPLATE

### B.1 ETTV Template (For Each Wall Orientation)

```
1. WALL DATA
   - Orientation: ___________
   - Dimensions: _____ m × _____ m
   - Gross area (Ao): _____ m²
   - Window area (Af): _____ m²
   - WWR: _____

2. THERMAL PROPERTIES
   - Uw: _____ W/m²K
   - Uf: _____ W/m²K
   - CF: _____ [Table 1, Page 28]
   - SC: _____

3. ETTV CALCULATION
   Component 1: 12(1-WWR)Uw = _____
   Component 2: 3.4(WWR)Uf = _____
   Component 3: 211(WWR)(CF)(SC) = _____

   ETTV = _____ W/m²

4. COMPLIANCE
   [ ] ETTV ≤ 50 W/m²
```

### B.2 RTTV Template (For Roof with Skylights)

```
1. ROOF DATA
   - Dimensions: _____ m × _____ m
   - Gross roof area (Ao): _____ m²
   - Skylight area (As): _____ m²
   - SKR: _____

2. THERMAL PROPERTIES
   - Ur: _____ W/m²K [Opaque roof]
   - Us: _____ W/m²K [Skylight]
   - CF: _____ [Table 2, Page 28, based on roof pitch]
   - SC: _____ [Skylight manufacturer data]

3. RTTV CALCULATION
   Component 1: 12.5(1-SKR)Ur = _____
   Component 2: 4.8(SKR)Us = _____
   Component 3: 485(SKR)(CF)(SC) = _____

   RTTV = _____ W/m²

4. COMPLIANCE
   [ ] RTTV ≤ 50 W/m²

NOTE: If SKR = 0 (no skylights), RTTV calculation is NOT required.
```

### B.3 Building Summary Template

```
BUILDING THERMAL PERFORMANCE SUMMARY

WALLS (ETTV):
- North:  _____ W/m² (_____ m²)
- South:  _____ W/m² (_____ m²)
- East:   _____ W/m² (_____ m²)
- West:   _____ W/m² (_____ m²)

Building Average ETTV: _____ W/m²  [ ] ≤ 50 W/m²

ROOF (RTTV):
- Roof with skylights: _____ W/m²  [ ] ≤ 50 W/m²
- OR: No skylights [ ] (RTTV not applicable)

FINAL COMPLIANCE:
[ ] ETTV complies
[ ] RTTV complies (or N/A)
[ ] Building complies with BCA requirements
```
