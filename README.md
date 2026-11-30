# # The Changing Summer of Taiwan

Visualizing the Transformation of Taiwan's Climate Through Data Art

An AI-assisted data art project exploring the transformation of Taiwan's climate through historical meteorological data, statistical analysis, and interactive visualization.

Project Status: Research & Prototype Development  
Last Updated: November 30, 2026

---

## 1. Project Overview

Climate change is transforming the characteristics of seasons around the world. Taiwan is no exception.

The Changing Summer of Taiwan explores how Taiwan's summer has evolved over time, translating long-term climate observations into an interactive data-driven artwork.

Combining statistical research, artificial intelligence, and creative visualization, the project aims to make gradual climatic changes visible and accessible through an immersive visual experience.

Rather than focusing on a predetermined conclusion, the project investigates the extent, patterns, and regional differences of these changes through historical evidence.

## 2. Project Objectives

The project brings together two interconnected disciplines:

### Climate Research
- Investigate long-term changes in Taiwan's temperature patterns and summer characteristics.
- Quantify changes in summer onset, duration, and seasonal boundaries.
- Examine regional differences across Taiwan.
- Maintain statistical transparency and document data limitations.

### Data Art & AI Collaboration
- Transform historical climate data into an interactive visual experience.
- Explore AI-assisted workflows for data processing, statistical analysis, programming, and visualization.
- Investigate how human creativity and AI agents can collaborate to produce sophisticated data-driven artworks.
- Develop a workflow that can be adapted to future data art projects.

## 3. Research Questions

The research focuses on the following questions:

- How have Taiwan's summer characteristics changed over time?
- Have the onset, ending, and duration of summer shifted?
- How have temperature patterns evolved across different regions?
- Are these changes consistent across different locations and summer definitions?

The project aims to quantify these changes while distinguishing observed trends from methodological assumptions and uncertainties.

## 4. Data Sources

### Historical Meteorological Observations

The research initially focuses on six long-running weather stations:

| Location | Station ID |
|---|---:|
| Taipei | 466920 |
| Taichung | 467490 |
| Tainan | 467410 |
| Hengchun | 467590 |
| Taitung | 467660 |
| Hualien | 466990 |

Reference Period: 1961–1990

The current preliminary data exploration uses a third-party historical dataset reconstructed from Taiwan's official meteorological observations.

Official data source:

- Central Weather Administration — CODiS: https://codis.cwa.gov.tw/

The consistency of the third-party dataset with official records is still undergoing verification.

### Spatial Climate Data

Spatial climate datasets from the Taiwan Climate Change Projection Information and Adaptation Knowledge Platform (TCCIP) are being considered for future geographical visualization.

- TCCIP: https://tccip.ncdr.nat.gov.tw/

Dataset selection, temporal coverage, and licensing conditions remain under investigation.

## 5. Research Methodology

The methodology is currently under development and validation.

### Temperature Variables
- Daily mean temperature: primary analytical variable.
- Daily maximum temperature: supplementary variable.
- Daily minimum temperature: supplementary variable.

### Baseline Period

1961–1990 is used as the initial reference period for evaluating historical temperature conditions.

### Summer Definition

A threshold-based approach is being developed to identify summer periods:

- Establish temperature thresholds relative to baseline climate conditions.
- Identify sustained periods that meet the specified temperature criteria.
- Evaluate changes in summer onset, ending, and duration.

Thresholds and consecutive-day requirements will be evaluated through sensitivity analysis.

### Temporal Comparison

Daily temperature anomalies will also be examined through calendar-date comparisons across years, with explicit consideration of leap-day handling.

### Data Quality & Statistical Validation

The research accounts for:
- Missing observations and special missing-value codes.
- Historical weather station relocation and observational consistency.
- Differences between daily mean temperature and the average of daily maximum and minimum temperatures.
- Sensitivity to statistical parameters and summer definitions.

## 6. Preliminary Data Assessment

Initial data coverage scans have identified several issues requiring further investigation:

- Four of the six selected stations have continuous daily records from 1961 to 2025 in the current dataset.
- Tainan has a substantial data gap from May 1998 through December 2001.
- Taipei has a historical station transition involving station IDs 466920 and 466921. Their records appear complementary, but comparability requires further evaluation.
- Certain observations contain special values such as -99.5, whose official interpretation has not yet been confirmed.
- Daily mean temperature calculation definitions require further verification against official records.

These findings are preliminary. The research has not yet established final quantitative conclusions about changes in Taiwan's summer.

## 7. Artistic & Technical Direction

The intended output is an interactive, browser-based data artwork.

The visual concept explores how long-term temperature changes can be translated into spatial and temporal transformations, allowing viewers to observe and interact with the evolution of Taiwan's climate.

Core principles:
- Visual elements must be grounded in actual data.
- Artistic transformations must not misrepresent statistical findings.
- The experience should balance scientific credibility and artistic expression.
- The final artwork should be accessible through mobile browsers.

### Proposed Technical Stack

| Component | Proposed Technology |
|---|---|
| Data processing | Python |
| Computational environment | Google Colab |
| Interactive visualization | JavaScript |
| Initial rendering | HTML Canvas 2D |
| Version control | GitHub |
| Deployment | GitHub Pages or Cloudflare Pages |

The technical stack remains subject to experimentation and evaluation.

## 8. AI-Assisted Development Workflow

This project explores a collaborative model between human creativity and AI agents.

### Human Responsibilities
- Define research questions and artistic concepts.
- Make methodological and creative decisions.
- Evaluate statistical validity and visual quality.
- Review and approve AI-generated outputs.

### AI Agent Responsibilities
- Assist with data research and processing.
- Develop and debug analytical scripts.
- Support statistical exploration and validation.
- Generate visualization prototypes.
- Assist with technical documentation and development.

The objective is to establish a reproducible workflow in which AI accelerates technical execution while human judgment remains central to the research and artistic direction.

## 9. Development Roadmap

| Stage | Description | Status |
|---|---|---|
| 1 | Initial data feasibility assessment | Completed |
| 2 | Extended data validation and technical feasibility | In Progress |
| 3 | Statistical analysis and methodology validation | Pending |
| 4 | Interactive visualization prototype | Pending |
| 5 | Artistic refinement and deployment | Pending |

The current focus is on validating the research foundation and testing the feasibility of the proposed artistic implementation.

## 10. Repository Structure

text taiwan-summer-data-art/ │ ├── README.md ├── PROJECT_CONTEXT.md │ ├── data/             # Data documentation and metadata ├── docs/             # Research and methodology documentation ├── notebooks/        # Data exploration and analysis ├── scripts/          # Data processing and diagnostic scripts └── visualization/    # Interactive visualization development 

The directories above represent the planned structure and will be added as development progresses.

## 11. Project Principles

1. Evidence-based research — Findings must be supported by historical observations and statistical analysis.
2. Data integrity — Visual representations must remain faithful to their underlying data.
3. Methodological transparency — Assumptions, limitations, and uncertainties must be documented.
4. Human-directed creativity — AI supports the process without replacing human artistic judgment.
5. Reproducibility — Research and development should be documented for future examination and verification.

---

The Changing Summer of Taiwan is an ongoing exploration at the intersection of climate research, artificial intelligence, and data-driven art.
