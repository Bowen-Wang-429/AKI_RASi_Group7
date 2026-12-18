# Research Protocol: Kidney Recovery after Acute Kidney Injury — Continuing versus Stopping Renin–Angiotensin System Inhibitors at Hospital Discharge

**Version 0.1.0 · 18-Dec-2026** · OHDSI network study, Group 7 (Johns Hopkins University)

> This Markdown file is generated from [`Documents/Protocol.Rmd`](../Documents/Protocol.Rmd) so it can be read directly on GitHub. Edit the `.Rmd`, not this file.

## Contents

- [1 List of Abbreviations](#1-list-of-abbreviations)
- [Responsible Parties](#responsible-parties)
  - [Investigators](#investigators)
  - [Disclosures](#disclosures)
- [2 Abstract](#2-abstract)
- [3 Amendments and Updates](#3-amendments-and-updates)
- [4 Milestones](#4-milestones)
- [5 Rationale and Background](#5-rationale-and-background)
- [6 Study Objectives](#6-study-objectives)
  - [6.1 Primary Hypotheses](#61-primary-hypotheses)
  - [6.2 Secondary Hypotheses](#62-secondary-hypotheses)
  - [6.3 Primary Objectives](#63-primary-objectives)
  - [6.4 Secondary Objectives](#64-secondary-objectives)
- [7 Research Methods](#7-research-methods)
  - [7.1 Study Design](#71-study-design)
  - [7.2 Data Source(s)](#72-data-sources)
  - [7.3 Study population](#73-study-population)
  - [7.4 Exposures](#74-exposures)
  - [7.5 Outcomes](#75-outcomes)
  - [7.6 Covariates](#76-covariates)
- [8 Data Analysis Plan](#8-data-analysis-plan)
  - [8.1 Calculation of time-at-risk](#81-calculation-of-time-at-risk)
  - [8.2 Model Specification](#82-model-specification)
  - [8.3 Pooling effect estimates across
    databases](#83-pooling-effect-estimates-across-databases)
  - [8.4 Analyses to perform](#84-analyses-to-perform)
  - [8.5 Output](#85-output)
  - [8.6 Evidence Evaluation](#86-evidence-evaluation)
- [9 Study Diagnostics](#9-study-diagnostics)
  - [9.1 Sample Size and Study Power](#91-sample-size-and-study-power)
  - [9.2 Cohort Comparability](#92-cohort-comparability)
  - [9.3 Systematic Error Assessment](#93-systematic-error-assessment)
- [10 Strengths and Limitations of the Research
  Methods](#10-strengths-and-limitations-of-the-research-methods)
  - [10.1 Strengths](#101-strengths)
  - [10.2 Limitations](#102-limitations)
- [11 Protection of Human Subjects](#11-protection-of-human-subjects)
- [12 Management and Reporting of Adverse Events and Adverse
  Reactions](#12-management-and-reporting-of-adverse-events-and-adverse-reactions)
- [13 Plans for Disseminating and Communicating Study
  Results](#13-plans-for-disseminating-and-communicating-study-results)
- [14 Appendix: Negative Controls](#negative-controls)
- [Appendix: Cohort Definitions](#appendix-cohort-definitions)
  - [Study population (ATLAS 1538)](#study-population-atlas-1538)
  - [Concept sets used in ATLAS 1538](#concept-sets-used-in-atlas-1538)
  - [Draft cohorts in development](#draft-cohorts-in-development)
- [References](#references)

# 1 List of Abbreviations

| Abbreviation | Definition                                                        |
|:-------------|:------------------------------------------------------------------|
| ACEi         | Angiotensin-converting enzyme inhibitor                           |
| ADQI         | Acute Disease Quality Initiative                                  |
| AKD          | Acute kidney disease                                              |
| AKI          | Acute kidney injury                                               |
| ARB          | Angiotensin II receptor blocker                                   |
| ARNI         | Angiotensin receptor–neprilysin inhibitor (sacubitril/valsartan)  |
| ATLAS        | OHDSI web application for cohort definition and analysis design   |
| CDM          | Common Data Model                                                 |
| CI           | Confidence interval                                               |
| CKD          | Chronic kidney disease                                            |
| EASE         | Expected absolute systematic error                                |
| eGFR         | Estimated glomerular filtration rate                              |
| EHR          | Electronic health record                                          |
| ESKD         | End-stage kidney disease                                          |
| HADES        | Health Analytics Data-to-Evidence Suite (OHDSI R packages)        |
| HFrEF        | Heart failure with reduced ejection fraction                      |
| HR           | Hazard ratio                                                      |
| IRB          | Institutional review board                                        |
| ITT          | Intention to treat                                                |
| KDIGO        | Kidney Disease: Improving Global Outcomes                         |
| MAKE90       | Major adverse kidney events within 90 days                        |
| MDRR         | Minimum detectable relative risk                                  |
| MRA          | Mineralocorticoid receptor antagonist                             |
| OHDSI        | Observational Health Data Sciences and Informatics                |
| OMOP         | Observational Medical Outcomes Partnership                        |
| OR           | Odds ratio                                                        |
| PS           | Propensity score                                                  |
| RAS          | Renin–angiotensin system                                          |
| RASi         | Renin–angiotensin system inhibitor (ACEi or ARB in this protocol) |
| SCr          | Serum creatinine                                                  |
| SDM          | Standardized difference of the mean                               |
| SGLT2i       | Sodium–glucose cotransporter 2 inhibitor                          |
| TAR          | Time at risk                                                      |
| UACR         | Urine albumin-to-creatinine ratio                                 |

# Responsible Parties

## Investigators

| Investigator    | Role                                  | Institution/Affiliation                                                                                  |
|:----------------|:--------------------------------------|:---------------------------------------------------------------------------------------------------------|
| Andrea Lin      | Study team (Group 7)                  | Biomedical Informatics and Data Science, Johns Hopkins University School of Medicine, Baltimore, MD, USA |
| Bowen Wang      | Study team (Group 7)                  | Biomedical Informatics and Data Science, Johns Hopkins University School of Medicine, Baltimore, MD, USA |
| Ziad Alahmadi   | Clinical project contact (Nephrology) | Johns Hopkins University, Baltimore, MD, USA                                                             |
| To be confirmed | Study lead                            | \-                                                                                                       |

## Disclosures

This study is undertaken within Observational Health Data Sciences and
Informatics (OHDSI), an open collaboration \[[1](#ref-Hripcsak2015)\].
It was developed as a network study protocol for a Johns Hopkins
University health informatics course. The investigators report no
conflicts of interest related to this protocol.

# 2 Abstract

**Background and Significance**: Acute kidney injury (AKI) is common in
hospitalized adults and is followed by higher risks of chronic kidney
disease, kidney failure and death
\[[2](#ref-Chawla2017),[3](#ref-Coca2012)\]. Angiotensin-converting
enzyme inhibitors (ACEi) and angiotensin II receptor blockers (ARB) are
usually held during AKI. Many patients with a strong indication for
these drugs, such as heart failure with reduced ejection fraction
(HFrEF) or albuminuric chronic kidney disease (CKD), leave hospital
without them. Observational studies suggest that use after AKI is
associated with lower mortality, without a clear increase in recurrent
AKI \[[4](#ref-Brar2018)–[9](#ref-Chen2024)\]. Few studies have measured
early kidney recovery as the primary outcome, and no randomized trial
has tested continuation at discharge.

**Study Aims**: To estimate, among adults hospitalized with AKI who
previously used an ACEi or ARB and have a documented indication, the
association between continuing or resuming the drug at discharge,
compared with stopping or withholding it, and kidney recovery within 90
days. Secondary aims are to estimate associations with worsening kidney
function, hyperkalemia, heart failure hospitalization and death, and to
describe post-discharge restart patterns.

**Study Description**:

- **Population**: Adults (≥18 years) discharged alive from a
  hospitalization with AKI, who had ACEi or ARB exposure overlapping
  admission and a documented indication (HFrEF, or CKD with
  albuminuria), and who were not receiving maintenance dialysis.

- **Comparators**: Target: ACEi or ARB continued or resumed at
  discharge. Comparator: ACEi or ARB stopped or withheld at discharge.

- **Outcomes**: Primary: kidney recovery by day 90, defined as a serum
  creatinine (SCr) below 1.5 times the pre-admission baseline in the day
  60–120 window, in a patient who is alive and dialysis-free. Secondary:
  major adverse kidney events within 90 days (MAKE90), recurrent
  hospitalized AKI, new dialysis or ESKD, hyperkalemia, heart failure
  hospitalization and all-cause death.

- **Design**: Retrospective comparative cohort study that emulates a
  target trial of two treatment strategies at discharge
  \[[10](#ref-Hernan2016)\]. It uses large-scale propensity score
  adjustment, negative control outcomes for empirical calibration, and
  meta-analysis across a network of OMOP CDM databases
  \[[11](#ref-Schuemie2020legend)\].

- **Timeframe**: Index hospitalizations with discharge from 1 October
  2015 (after the US transition to ICD-10-CM) to the latest available
  data at each site, with 90 days of follow-up after discharge.

# 3 Amendments and Updates

| Number | Date        | Section of study protocol    | Amendment or update | Reason                                                                                                                                                                                                                                                                                                          |
|-------:|:------------|:-----------------------------|:--------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|      1 | 18-Nov-2026 | Research question, Exposures | Amendment           | After review with the clinical project contact, the question changed from the timing of restart within 30 days (early vs deferred) among patients whose ACEi/ARB was still held at discharge, to continuing or resuming vs stopping or withholding at discharge among prior users with a documented indication. |
|      2 | 18-Dec-2026 | All                          | Update              | First complete protocol draft (version 0.1.0).                                                                                                                                                                                                                                                                  |

# 4 Milestones

| Milestone                                                  | Planned / actual date     |
|:-----------------------------------------------------------|---------------------------|
| Study question defined with clinical project contact       | Oct-2026 / Oct-2026       |
| Revised comparison (continue vs stop at discharge)         | 18-Nov-2026 / 18-Nov-2026 |
| Initial ATLAS phenotypes (1538–1543) and feasibility count | Nov-2026 / Nov-2026       |
| Protocol version 0.1.0                                     | Dec-2026 / 18-Dec-2026    |
| Finalize exposure (1543) and outcome (1542) definitions    | Feb-2027                  |
| CohortDiagnostics at JHM and first network sites           | Mar-2027                  |
| Study package (Strategus) released on GitHub               | Apr-2027                  |
| Network execution and result submission                    | May–Jun-2027              |
| Results explorer (Shiny) and manuscript                    | Q3-2027                   |

# 5 Rationale and Background

**AKI and its after-effects.** KDIGO defines AKI by an increase in SCr
of at least 0.3 mg/dL within 48 hours, an increase to at least 1.5 times
baseline within 7 days, or reduced urine output
\[[12](#ref-KDIGO2012)\]. The period of 7 to 90 days after an AKI
episode, during which kidney dysfunction may persist, is called acute
kidney disease (AKD). Recovery during this window is a recognized
prognostic milestone \[[2](#ref-Chawla2017)\]. Patients who survive AKI
are at higher risk of incident and progressive CKD, kidney failure and
death \[[3](#ref-Coca2012)\]. How medications are managed at discharge
is one of the few factors clinicians can change during this period.

**Why ACEi and ARB are stopped.** ACEi and ARB reduce glomerular
filtration pressure and can raise SCr and potassium, especially when
patients are volume-depleted or hypotensive. They are therefore commonly
held during AKI. The decision to restart is often deferred, and in
practice many previous users are not restarted. In English primary care,
over half of patients with recent ACEi/ARB use had no prescription
within 30 days of AKI discharge, and in a Swedish cohort the proportion
was higher \[[5](#ref-Bidulka2020)\].

**Why stopping may cause harm.** For patients with HFrEF, ACEi and ARB
are guideline-directed therapy that reduces hospitalization and death
\[[13](#ref-Heidenreich2022)\]. For patients with CKD and albuminuria,
they are recommended to slow kidney disease progression
\[[14](#ref-KDIGO2024CKD)\]. In advanced CKD, a randomized trial found
that stopping RAS inhibitors did not improve the long-term rate of eGFR
decline \[[15](#ref-Bhandari2022)\]. Stopping these drugs after AKI
therefore removes a known benefit in exchange for an uncertain
short-term kidney safety gain.

**Existing evidence and gaps.**

- In an Alberta cohort of 46,253 adults with AKI, ACEi/ARB use within 6
  months after discharge was associated with lower 2-year mortality but
  a higher risk of hospitalization for a renal cause
  \[[4](#ref-Brar2018)\].
- In a cohort without prior use or heart failure, new ACEi/ARB use after
  AKI was not associated with more recurrent AKI \[[6](#ref-Hsu2020)\].
  The prospective ASSESS-AKI study reported similar findings
  \[[7](#ref-Brar2021)\].
- English and Swedish cohorts found that continuing previous users after
  AKI did not increase heart failure or recurrent AKI admissions
  compared with stopping \[[5](#ref-Bidulka2020)\].
- In US veterans with diabetes and proteinuria, ACEi/ARB use after AKI
  was associated with lower mortality regardless of recovery, with
  stronger associations for earlier use \[[8](#ref-Murphy2023)\].
- A Taiwanese target trial emulation found that earlier resumption was
  associated with lower mortality and fewer adverse cardiovascular and
  kidney events \[[9](#ref-Chen2024)\].

These studies focus mainly on mortality, long-term kidney failure and
recurrent AKI. They use single data sources, varied definitions of the
exposure window, and inconsistent approaches to baseline SCr
\[[16](#ref-Siew2012)\]. The early kidney question that drives the
bedside decision has not been studied directly in a multi-database
network with a prespecified, reproducible design: does continuing a RAS
inhibitor at discharge delay or prevent recovery?

**Contribution of this study.** The OHDSI network allows the same design
to be applied across many electronic health record (EHR) databases
mapped to the OMOP CDM. Results can then be pooled, with systematic
error assessed through negative control outcomes and empirical
calibration \[[17](#ref-OHDSI2019)–[19](#ref-Schuemie2018-zi)\]. The
study restricts to patients with a documented indication, for whom the
decision matters most. The goal is evidence that nephrologists,
hospitalists and cardiologists can use when deciding whether to send a
patient home on an ACEi or ARB.

# 6 Study Objectives

## 6.1 Primary Hypotheses

Among adults discharged after AKI who used an ACEi or ARB before
admission and have a documented indication, continuing or resuming
ACEi/ARB at discharge is **not associated** with a different probability
of kidney recovery by day 90 compared with stopping or withholding it
(null hypothesis H<sub>0</sub>: OR = 1).

## 6.2 Secondary Hypotheses

1.  Continuing or resuming at discharge is not associated with a higher
    risk of MAKE90, recurrent hospitalized AKI, or new dialysis or ESKD
    within 90 days.
2.  Continuing or resuming at discharge is associated with a higher risk
    of hyperkalemia within 90 days.
3.  Continuing or resuming at discharge is associated with a lower risk
    of heart failure hospitalization and all-cause death within 90 days,
    particularly among patients with HFrEF.
4.  Associations do not differ by drug class (ACEi vs ARB), indication
    (HFrEF vs albuminuric CKD), AKI severity or baseline eGFR.

## 6.3 Primary Objectives

To estimate the association between continuing or resuming versus
stopping or withholding ACEi/ARB at hospital discharge and kidney
recovery by day 90. Estimates are calibrated odds ratios from each
database and pooled across the network.

## 6.4 Secondary Objectives

1.  To estimate associations with MAKE90, recurrent hospitalized AKI,
    new dialysis or ESKD, hyperkalemia, heart failure hospitalization
    and all-cause death within 90 days. These are reported as calibrated
    hazard ratios, or odds ratios for MAKE90.
2.  To estimate these associations within subgroups defined by drug
    class, indication, KDIGO AKI stage and baseline eGFR category.
3.  **Characterization:** to describe which ACEi/ARB agents are used
    before admission and at discharge, and which agents are restarted
    (and in what sequence) within 30 days of discharge among patients
    stopped at discharge.
4.  **Data completeness:** to describe how often discharge medication
    records, baseline SCr and follow-up SCr are available, so that
    outcome ascertainment and selection bias can be assessed in each
    database.

# 7 Research Methods

## 7.1 Study Design

This is a retrospective, comparative cohort study of prevalent ACEi/ARB
users. It is designed as an emulation of a pragmatic target trial in
which, at discharge, patients would be randomized to either continue or
resume their ACEi/ARB, or to stop or withhold it
\[[10](#ref-Hernan2016)\]. Table <a href="#tab:targetTrial">7.1</a>
lists the target trial components and how each is emulated.

| Component            | Target trial                                                                                                        | Emulation in OMOP CDM data                                                                                         |
|:---------------------|:--------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------|
| Eligibility          | Adults discharged alive after AKI, with prior ACEi/ARB use and a documented indication, not on maintenance dialysis | Cohort 1538 rules plus additional exclusions (Study Population)                                                    |
| Treatment strategies | Continue or resume ACEi/ARB at discharge, versus stop or withhold ACEi/ARB at discharge                             | Discharge medication or post-discharge prescription or dispensing records within the assignment window (Exposures) |
| Assignment           | Randomized at discharge                                                                                             | Non-random; confounding addressed with large-scale propensity scores                                               |
| Time zero            | Hospital discharge                                                                                                  | Discharge date (visit end date) of the index AKI hospitalization                                                   |
| Outcomes             | Kidney recovery by day 90; secondary safety and effectiveness outcomes                                              | SCr-based and code-based outcome definitions (Outcomes)                                                            |
| Follow-up            | 90 days after discharge                                                                                             | Day 1 to day 90 after discharge (day 15 to day 90 for grace-period analyses)                                       |
| Causal contrast      | Intention-to-treat                                                                                                  | Intention-to-treat (primary), on-treatment (sensitivity)                                                           |
| Analysis             | Comparison of outcome risks                                                                                         | PS-matched logistic and Cox models, empirical calibration, meta-analysis                                           |

<span id="tab:targetTrial"></span>Table 7.1: Target trial specification
and its emulation.

The index date (time zero) is the hospital discharge date. The current
ATLAS drafts enter at admission. Before execution they will be
re-anchored to the visit end date, using the same inclusion rules
(Section <a href="#study-population">7.3</a>). Figure
<a href="#fig:schematic">7.1</a> shows the time windows used relative to
admission and discharge.

<div class="figure">

<img src="Protocol_files/figure-gfm/schematic-1.png" alt="Study schematic. Day 0 is the discharge date; the hospitalization is drawn with an illustrative 30-day length and the pre-admission period is compressed."  />

<p class="caption">

<span id="fig:schematic"></span>Figure 7.1: Study schematic. Day 0 is
the discharge date; the hospitalization is drawn with an illustrative
30-day length and the pre-admission period is compressed.

</p>

</div>

Analyses will be specified in ATLAS and R and executed with HADES
packages orchestrated by Strategus. These are CohortGenerator,
CohortDiagnostics, FeatureExtraction, CohortMethod, Characterization,
EmpiricalCalibration and EvidenceSynthesis
\[[17](#ref-OHDSI2019),[20](#ref-Schuemie2020-fa)\]. Each site will run
the same package and share only aggregate results.

## 7.2 Data Source(s)

The study is designed for EHR-derived databases converted to the OMOP
CDM (version 5.3 or later). The outcomes require laboratory values, so a
database is eligible only if it has all of the following:

- inpatient visits with admission and discharge dates;
- ACEi/ARB records that distinguish outpatient prescriptions or
  dispensings from inpatient administrations (ideally including
  discharge prescriptions);
- SCr results with units in the MEASUREMENT table, before admission and
  after discharge;
- at least 365 days of observation before admission for most patients.

Administrative claims databases usually lack SCr values. They will be
considered only for the secondary code-based outcomes, if at all.

| Data source                                                         | Country         | Type                           | Status                                | Notes                                                                                               |
|:--------------------------------------------------------------------|:----------------|:-------------------------------|:--------------------------------------|:----------------------------------------------------------------------------------------------------|
| Johns Hopkins Medicine OMOP CDM (JHM_OMOP_NoId, course environment) | USA             | EHR (inpatient and outpatient) | Phenotype development and feasibility | De-identified research instance; 6,050 persons in draft cohort 1538 (exploratory count)             |
| Additional OHDSI network EHR databases                              | To be confirmed | EHR with laboratory data       | Recruitment not yet open              | Sites will be recruited through OHDSI community calls and forums once the study package is released |

<span id="tab:dataSources"></span>Table 7.2: Data sources.

Each site will run the Data Quality Dashboard and Achilles before
execution. Sites will report their CDM and vocabulary versions and
whether discharge medication records are present.

## 7.3 Study population

The study population is defined in ATLAS cohort 1538 (exported JSON in
`CohortDefinitions/`). Rules marked *planned* are not yet in the ATLAS
draft and will be added before execution.

| \#  | Criterion                                              | Definition                                                                                                                                                                                                                                 | Status                                                       |
|:----|:-------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------|
| 1   | Index hospitalization                                  | Inpatient visit (Inpatient Visit concept and descendants). Index date = discharge date                                                                                                                                                     | In 1538 (entry currently at admission; re-anchoring planned) |
| 2   | AKI during the hospitalization                         | At least one condition occurrence of Acute kidney injury (SNOMED 197320 and descendants) during the visit. Concept selection informed by OHDSI Phenotype Library cohort 269                                                                | In 1538                                                      |
| 3   | First qualifying hospitalization                       | Earliest qualifying hospitalization per person                                                                                                                                                                                             | In 1538                                                      |
| 4   | Age                                                    | 18 years or older at admission                                                                                                                                                                                                             | In 1538                                                      |
| 5   | Prior observation                                      | At least 365 days of continuous observation before admission                                                                                                                                                                               | Planned                                                      |
| 6   | Preadmission ACEi/ARB use                              | ACEi (10 ingredients) or ARB (8 ingredients) exposure that starts before admission and ends on or after the admission date. Includes all strengths, brands and combination products, so sacubitril/valsartan is captured through valsartan | In 1538                                                      |
| 7   | Documented indication                                  | HFrEF or systolic heart failure recorded any time up to discharge; OR CKD recorded before admission AND albuminuria recorded before admission                                                                                              | In 1538 (albuminuria by diagnosis code)                      |
| 7b  | Albuminuria by laboratory value                        | UACR ≥ 30 mg/g in the 365 days before admission, as an alternative to an albuminuria diagnosis code                                                                                                                                        | Planned                                                      |
| 8   | No maintenance dialysis                                | No record of dependence on renal dialysis in the 365 days before admission                                                                                                                                                                 | In 1538                                                      |
| 8b  | Expanded kidney failure exclusion                      | No outpatient dialysis procedures, ESKD diagnosis or kidney transplant status any time before admission                                                                                                                                    | Planned                                                      |
| 9   | Alive at discharge                                     | No death on or before the discharge date                                                                                                                                                                                                   | In 1538                                                      |
| 10  | No dialysis at discharge                               | No dialysis procedure in the last 3 days of the hospitalization                                                                                                                                                                            | Planned                                                      |
| 11  | Baseline SCr available (primary outcome analyses only) | At least one outpatient SCr 7–365 days before admission                                                                                                                                                                                    | Planned                                                      |

<span id="tab:population"></span>Table 7.3: Eligibility criteria for the
study population.

**Feasibility.** In the course JHM database, draft cohort 1538 included
6,050 persons. This count does not yet apply criteria 5, 7b, 8b, 10 or
11 and is not a validated study size. The albuminuria diagnosis concept
set returned no records in this source, so the CKD pathway currently
contributes few patients. This is why criterion 7b is planned.

## 7.4 Exposures

Treatment status is assigned at discharge, using ACEi/ARB records from
the same concept sets used for preadmission use.

| Cohort                          | Definition                                                                                                                                                                                                    | Assignment window                              |
|:--------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------|
| Target: continued or resumed    | At least one ACEi or ARB record with start date in the assignment window, from an outpatient prescription, discharge prescription or pharmacy dispensing. Inpatient administration records alone do not count | Primary: day -1 to day 0 relative to discharge |
| Comparator: stopped or withheld | No qualifying ACEi or ARB record in the assignment window                                                                                                                                                     | Same window as the target                      |
| Unclear status (excluded)       | Database lacks drug type information that separates inpatient administration from outpatient or discharge prescribing for the patient’s records                                                               | Not applicable                                 |

<span id="tab:exposures"></span>Table 7.4: Target and comparator
definitions (ATLAS draft 1543).

- **Discharge medication data.** Discharge prescriptions are recorded
  differently across databases. Each site will therefore report the
  distribution of `drug_type_concept_id` for ACEi/ARB records around
  discharge during feasibility.
- **Grace-period definition.** If a database has no identifiable
  discharge prescriptions, treatment status will be assigned using a
  grace period: any prescription or dispensing within 14 days of
  discharge, or 30 days in a sensitivity analysis matching prior work
  \[[5](#ref-Bidulka2020)\]. To avoid immortal time bias, follow-up for
  grace-period analyses starts at the end of the grace period (a
  landmark design). Patients with an outcome, death or loss to follow-up
  during the grace period are excluded from both groups.
- **Agent switching.** A patient who switches agent or class (for
  example from an ACEi to an ARB) at discharge is classified as
  continued.
- **ARNI.** Continuation through sacubitril/valsartan is captured
  because these products are descendants of valsartan. The clinical
  project contact will confirm whether ARNI and other RAS-acting classes
  (aliskiren, MRAs) should be added. MRAs will otherwise be included as
  covariates.

## 7.5 Outcomes

**Baseline SCr.** The baseline is the most recent outpatient SCr
measured 7–365 days before admission. If there are several values, the
median of those within 7–365 days is used in a sensitivity analysis
\[[16](#ref-Siew2012)\]. SCr values reported in µmol/L are converted to
mg/dL by dividing by 88.4. Values outside 0.2–20 mg/dL are treated as
implausible and excluded. eGFR is calculated with the 2021 race-free
CKD-EPI creatinine equation \[[21](#ref-Inker2021)\].

**Outcome cohorts.** ATLAS cannot compare a measurement with a
person-specific baseline. Outcome cohorts based on SCr ratios will
therefore be generated by parameterized SQL in the study package.
Outcomes based only on codes will be defined in ATLAS.

| Outcome                       | Type                                                 | Definition                                                                                                                                                                       | Window                             |
|:------------------------------|:-----------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------|
| Kidney recovery (primary)     | Binary                                               | Alive, dialysis-free, and SCr closest to day 90 is below 1.5 × baseline, consistent with no longer meeting the KDIGO relative SCr criterion and with the ADQI recovery framework | SCr in days 60–120 after discharge |
| Persistent dysfunction        | Binary (complement of recovery among those assessed) | SCr closest to day 90 ≥ 1.5 × baseline, without dialysis                                                                                                                         | Days 60–120                        |
| MAKE90                        | Binary composite                                     | Death, new dialysis, or persistent dysfunction by day 90                                                                                                                         | Days 1–120                         |
| Recurrent hospitalized AKI    | Time to event                                        | New inpatient visit with an AKI diagnosis code, or an inpatient SCr ≥ 1.5 × baseline                                                                                             | Days 1–90                          |
| New dialysis or ESKD          | Time to event                                        | Dialysis procedure or ESKD diagnosis code after discharge                                                                                                                        | Days 1–90                          |
| Hyperkalemia                  | Time to event                                        | Serum potassium \> 5.5 mmol/L or hyperkalemia diagnosis                                                                                                                          | Days 1–90                          |
| Heart failure hospitalization | Time to event                                        | Inpatient visit with a primary or any heart failure diagnosis                                                                                                                    | Days 1–90                          |
| All-cause death               | Time to event                                        | Death record                                                                                                                                                                     | Days 1–90                          |

<span id="tab:outcomes"></span>Table 7.5: Primary and secondary
outcomes.

**Missing follow-up SCr and death.** Some patients will have no SCr in
the day 60–120 window, and whether a test is done depends on clinical
status, so this is not random. These patients are classified as
*unascertained* and reported separately by treatment group.

- The **primary analysis** of recovery includes patients who are alive
  at day 90 and have an SCr in the window, or who reached dialysis
  (counted as not recovered).
- Death before day 90 is a competing event and is analyzed through
  MAKE90 and the all-cause death outcome.
- **Sensitivity analyses** will (a) weight by the inverse probability of
  having a follow-up SCr, estimated from baseline covariates and
  treatment, and (b) treat unascertained patients as not recovered and,
  separately, as recovered (bounding analyses).

## 7.6 Covariates

**Large-scale covariates.** Baseline covariates for the propensity score
model are constructed with FeatureExtraction \[[22](#ref-Tian2018)\].
They include:

- age group, sex, index year and month;
- all condition, drug ingredient, procedure and measurement concepts,
  plus condition and drug groups, in the 365 days and 30 days before
  admission;
- conditions, drugs and procedures recorded during the index
  hospitalization;
- Charlson, DCSI and CHADS2-VASc comorbidity indices.

ACEi and ARB ingredient concepts and their descendants are excluded from
the propensity score model because they define the exposure.

**Prespecified clinical covariates.** The following are added as custom
covariates because they are likely to drive both the discharge decision
and kidney outcomes:

| Domain                               | Covariate                                                                                           |
|:-------------------------------------|:----------------------------------------------------------------------------------------------------|
| AKI severity                         | Peak in-hospital SCr / baseline SCr ratio (KDIGO stage 1, 2, 3); dialysis during the stay; ICU stay |
| Kidney function at discharge         | Last in-hospital SCr and ratio to baseline; baseline eGFR category (≥60, 45–59, 30–44, 15–29)       |
| Electrolytes and hemodynamics        | Last in-hospital potassium (≤5.0, 5.1–5.5, \>5.5 mmol/L); hypotension or shock during the stay      |
| Indication                           | HFrEF pathway vs CKD with albuminuria pathway vs both                                               |
| Concomitant medications at discharge | Loop and thiazide diuretics, MRAs, SGLT2 inhibitors, beta-blockers, NSAIDs, potassium binders       |
| AKI context                          | Sepsis, cardiac surgery, iodinated contrast exposure, heart failure decompensation during the stay  |
| Hospitalization                      | Length of stay; discharge to a skilled nursing facility                                             |

<span id="tab:covariates"></span>Table 7.6: Prespecified clinical
covariates.

These covariates and the concept sets used to build them will be added
to the study package and listed in the final protocol version.

# 8 Data Analysis Plan

## 8.1 Calculation of time-at-risk

- **Primary binary outcome (recovery).** The outcome is assessed in a
  fixed window: the SCr closest to day 90 within days 60–120 after
  discharge. Patients are classified by their treatment strategy at
  discharge, regardless of later changes (intention to treat).
- **Secondary time-to-event outcomes.** Time at risk starts on day 1
  after discharge and ends at the earliest of: the outcome, day 90,
  death, or the end of observation.
- **Grace-period analyses.** Time at risk starts on the day after the
  grace period ends (day 15 or day 31).
- **On-treatment sensitivity analysis.** Follow-up is additionally
  censored at the end of continuous ACEi/ARB exposure for the target
  group (allowing a 30-day gap between exposures), and at the first
  ACEi/ARB prescription or dispensing for the comparator group.

## 8.2 Model Specification

- **Propensity score model.** For each database, a propensity score is
  fitted by L1-regularized logistic regression with the large-scale and
  prespecified covariates. The regularization hyperparameter is chosen
  by 10-fold cross-validation (Cyclops via CohortMethod)
  \[[20](#ref-Schuemie2020-fa),[22](#ref-Tian2018)\].
- **Matching (primary).** Patients are matched 1:1 on the logit of the
  propensity score, with a caliper of 0.2 standard deviations.
- **Stratification (sensitivity).** Patients are divided into 5
  propensity score strata instead of matching.
- **Binary outcomes** (recovery, MAKE90) are analyzed with conditional
  logistic regression on the matched sets, giving an odds ratio (OR).
- **Time-to-event outcomes** are analyzed with Cox proportional hazards
  models stratified by matched set, giving a hazard ratio (HR). Death is
  treated as a competing event: cause-specific hazards are estimated,
  and cumulative incidence is shown in plots.
- **Covariates in outcome models.** The treatment indicator is the only
  covariate. Confounding is addressed in the design through matching and
  stratification.

## 8.3 Pooling effect estimates across databases

Estimates from databases that pass all diagnostics (Study Diagnostics)
are combined with Bayesian random-effects meta-analysis in
EvidenceSynthesis. This method uses non-normal approximations of each
site’s likelihood, which keeps estimates valid when some sites have
small or zero event counts \[[23](#ref-Schuemie2022)\]. Heterogeneity is
summarized by the between-database standard deviation (τ). Calibrated
and uncalibrated pooled estimates will both be reported.

## 8.4 Analyses to perform

| Analysis     | Description                                                                                                                                                  | Purpose                                          |
|:-------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------|
| A1 (primary) | Discharge window day -1 to 0; 1:1 PS matching; ITT; baseline = most recent value; recovery threshold \< 1.5 × baseline                                       | Primary estimate                                 |
| A2           | As A1 with PS stratification (5 strata)                                                                                                                      | Sensitivity to adjustment method                 |
| A3           | Grace period 14 days with landmark at day 15                                                                                                                 | Databases without discharge prescription records |
| A4           | Grace period 30 days with landmark at day 31                                                                                                                 | Comparability with earlier studies               |
| A5           | Stricter recovery thresholds (≤ 1.25 × and ≤ 1.10 × baseline)                                                                                                | Sensitivity to the recovery definition           |
| A6           | Baseline = median of SCr values 7–365 days before admission                                                                                                  | Sensitivity to the baseline definition           |
| A7           | Inverse probability of follow-up SCr weighting; bounding analyses for unascertained recovery                                                                 | Missing outcome data                             |
| A8           | On-treatment time at risk                                                                                                                                    | Effect of adherence after discharge              |
| A9           | AKI confirmed by SCr (KDIGO criterion within the stay) in addition to diagnosis code                                                                         | Sensitivity to AKI phenotype misclassification   |
| S1–S4        | Subgroups: ACEi vs ARB; HFrEF vs CKD pathway; KDIGO stage 1 vs 2–3; baseline eGFR ≥ 45 vs \< 45                                                              | Effect modification (descriptive)                |
| C1           | Characterization of agents before admission, at discharge, and restart sequence within 30 days among stopped patients (Characterization / TreatmentPatterns) | Secondary objective 3                            |

<span id="tab:analyses"></span>Table 8.1: Planned analyses.

Each analysis is run for every outcome in the Outcomes table and for all
negative control outcomes (Appendix). The study team will not see effect
estimates for the outcomes of interest until the diagnostics in Section
<a href="#study-diagnostics">9</a> have been reviewed (blinded
diagnostics review).

## 8.5 Output

For each database and analysis, the study package will produce:

- attrition diagrams;
- baseline characteristics of the target and comparator groups before
  and after propensity score adjustment;
- propensity score and preference score distributions;
- covariate balance plots;
- the number of patients, outcomes and person-time per group;
- Kaplan–Meier or cumulative incidence plots;
- uncalibrated and calibrated effect estimates with 95% CIs and
  p-values;
- negative control estimates with systematic error models;
- MDRR.

Results will be stored in the OHDSI results data model and shown in a
Shiny results explorer. Counts below each site’s minimum cell size (by
default 5) will be suppressed.

## 8.6 Evidence Evaluation

An estimate is reported as evidence only if its database passes all
prespecified diagnostics (Study Diagnostics). For estimates that pass:

- calibrated confidence intervals and p-values are the primary results;
- the direction, magnitude and precision of the pooled estimate are
  interpreted together with heterogeneity across databases and agreement
  among sensitivity analyses;
- a null pooled result for recovery with a narrow calibrated CI is
  interpreted as evidence against a meaningful harmful effect of
  continuation on early recovery, not as proof of equivalence.

Results will be interpreted together with the clinical project contact
before dissemination.

# 9 Study Diagnostics

## 9.1 Sample Size and Study Power

Sample size is fixed by the available data, so power is described by the
minimum detectable relative risk (MDRR) at α = 0.05 and 80% power. It is
computed from the number of outcome events after matching. The MDRR will
be reported for every database, analysis and outcome. Analyses with an
MDRR above 10 fail diagnostics.

Table <a href="#tab:mdrr">9.1</a> gives illustrative MDRRs for 1:1
matched groups. It uses the Schoenfeld approximation that CohortMethod
applies, and shows how event counts translate into detectable effects.

| Total outcome events (both groups) | MDRR (relative increase) | Detectable protective ratio |
|-----------------------------------:|:-------------------------|:----------------------------|
|                                 25 | 3.07                     | 0.33                        |
|                                 50 | 2.21                     | 0.45                        |
|                                100 | 1.75                     | 0.57                        |
|                                200 | 1.49                     | 0.67                        |
|                                400 | 1.32                     | 0.76                        |
|                                800 | 1.22                     | 0.82                        |

<span id="tab:mdrr"></span>Table 9.1: Illustrative minimum detectable
relative risk by number of outcome events (alpha = 0.05, power = 0.80,
1:1 matching).

For example, if 2,000 patients were matched per group and 30% did not
recover, there would be about 1,200 non-recovery events. Under this
approximation, relative differences of about 18% in either direction
would be detectable. Rarer secondary outcomes, such as new dialysis,
will be less precise.

## 9.2 Cohort Comparability

- **Equipoise.** The overlap of the preference score distributions
  \[[24](#ref-Walker2013)\] must be adequate: at least 20% of patients
  in each database must have a preference score between 0.3 and 0.7.
- **Covariate balance.** After propensity score adjustment, the absolute
  standardized difference of the mean (SDM) must be ≤ 0.1 for every
  covariate \[[25](#ref-Austin2009)\]. Covariates with larger SDMs will
  be listed.
- **Generalizability.** Characteristics of the matched population will
  be compared with the full target and comparator cohorts, so that
  differences in who is analyzed are visible.

## 9.3 Systematic Error Assessment

- **Negative control outcomes.** Negative controls are outcomes believed
  not to be caused or prevented by continuing ACEi/ARB at discharge
  (Appendix). They are run through every analysis.
- **Empirical calibration.** The distribution of negative control
  estimates is used to fit an empirical null distribution. P-values and
  confidence intervals are then calibrated
  \[[18](#ref-Schuemie2018pnas),[19](#ref-Schuemie2018-zi)\]. The
  expected absolute systematic error (EASE) must be ≤ 0.25.
- **Positive controls.** Synthetic positive controls (injected effects
  of 1.5, 2 and 4) may be added when event counts allow, to evaluate
  coverage of calibrated confidence intervals.
- **Phenotype evaluation.** Cohorts are evaluated with CohortDiagnostics
  before analysis, covering incidence rates, index event breakdown,
  visit context, temporal characterization and overlap.
- **Database exclusion.** A database that fails any diagnostic for a
  given analysis–outcome pair does not contribute that estimate to the
  meta-analysis. The failure is reported.

# 10 Strengths and Limitations of the Research Methods

## 10.1 Strengths

- The design emulates a clinically relevant target trial with a clear
  time zero (discharge). This avoids immortal time bias in the primary
  analysis and handles it explicitly, with landmarks, in grace-period
  analyses.
- The population is restricted to patients with a documented indication
  for ACEi/ARB, for whom the continuation decision has real clinical
  stakes.
- Kidney recovery is defined from laboratory values relative to a
  prespecified baseline, consistent with KDIGO and ADQI concepts, rather
  than from diagnosis codes alone.
- Large-scale propensity scores, prespecified diagnostics, negative
  control outcomes and empirical calibration reduce and quantify
  residual confounding and systematic error.
- A standardized OMOP CDM analysis package and public protocol allow
  reproducible execution across a network of databases, with results
  shared transparently.

## 10.2 Limitations

- **Exposure misclassification.** Discharge prescriptions are not
  consistently recorded across EHRs. Prescriptions do not guarantee that
  a drug was dispensed or taken. Medications filled outside the health
  system may be missed.
- **Residual confounding by indication.** Clinicians stop ACEi/ARB in
  patients with hypotension, hyperkalemia or more severe AKI. Some of
  this information, such as volume status and clinical judgement, is not
  captured in structured data.
- **Outcome ascertainment.** Follow-up SCr is measured at the
  clinician’s discretion. Patients who are sicker, or who continue
  ACEi/ARB, may be tested more often. Missing follow-up SCr and death
  before day 90 are handled with sensitivity analyses but may still bias
  the recovery estimate.
- **Baseline SCr.** Baseline SCr is unavailable for some patients.
  Restricting to patients with a baseline may reduce generalizability,
  and the choice of baseline definition affects AKI staging and recovery
  classification \[[16](#ref-Siew2012)\].
- **AKI phenotype.** AKI diagnosis codes have imperfect sensitivity
  \[[26](#ref-Tomlinson2013)\]. Indication codes, especially albuminuria
  diagnoses, are under-recorded (no records were found in the course
  database). A laboratory-based alternative is planned.
- **Short follow-up.** The 90-day window yields few events for negative
  control outcomes, which may limit empirical calibration.
- **Generalizability.** EHR databases with linked laboratory data are
  concentrated in academic health systems, which may limit applicability
  to other settings.

# 11 Protection of Human Subjects

This study uses previously collected, de-identified or limited data in
OMOP CDM databases. There is no contact with patients and no
intervention. At each site:

- patient-level data remain behind the site’s firewall;
- the study package returns only aggregate statistics, with counts below
  a minimum cell size (default 5) suppressed;
- local IRB review or exemption, and any data governance approvals, are
  obtained according to the site’s requirements before execution.

The Johns Hopkins course database (JHM_OMOP_NoId) is a de-identified
research instance used for phenotype development only.

# 12 Management and Reporting of Adverse Events and Adverse Reactions

This is a secondary analysis of existing data. According to applicable
guidance for non-interventional studies, no expedited reporting of
individual adverse events is required. Any safety findings, such as an
association between continuation and hyperkalemia, will be reported only
in aggregate in the study results.

# 13 Plans for Disseminating and Communicating Study Results

- **Open materials.** The protocol, cohort definitions (ATLAS JSON),
  analysis code and study package will be publicly available in the
  study’s GitHub repository in the OHDSI-JHU organization.
- **Results explorer.** Aggregate results from all databases, including
  diagnostics, will be shown in an interactive Shiny application. This
  allows readers to see all results, not only those selected for
  publication.
- **Scientific communication.** Results will be presented at OHDSI
  community calls and, if appropriate, at the OHDSI Global Symposium or
  a nephrology meeting. A manuscript will be submitted to a
  peer-reviewed journal regardless of the direction of the findings.
  Authorship will follow ICMJE criteria.
- **Clinical audience.** A plain-language summary will be prepared with
  the clinical project contact for clinicians who manage patients after
  AKI.

# 14 Appendix: Negative Controls

Negative control outcomes were chosen as conditions that are unlikely to
be caused or prevented by continuing versus stopping ACEi/ARB in the 90
days after discharge. They were also chosen to be recorded in EHR data
with reasonable frequency. Known or plausible effects of RAS inhibition
were excluded, including:

- cough, angioedema, hypotension, syncope, falls and dizziness;
- hyperkalemia, kidney outcomes and cardiovascular outcomes;
- any condition plausibly linked to AKI severity or volume status.

The final list will be mapped to standard SNOMED concepts in ATLAS,
reviewed by the clinical project contact, and evaluated for adequate
event counts. Candidates with fewer than 5 events in a database will not
contribute to the empirical null distribution for that database.

|  \# | Candidate negative control outcome (condition) |
|----:|:-----------------------------------------------|
|   1 | Ingrowing nail                                 |
|   2 | Onychomycosis                                  |
|   3 | Tinea pedis                                    |
|   4 | Viral warts                                    |
|   5 | Seborrheic keratosis                           |
|   6 | Actinic keratosis                              |
|   7 | Lipoma                                         |
|   8 | Epidermoid (sebaceous) cyst                    |
|   9 | Contact dermatitis                             |
|  10 | Otitis externa                                 |
|  11 | Impacted cerumen                               |
|  12 | Hordeolum                                      |
|  13 | Allergic rhinitis                              |
|  14 | Dental caries                                  |
|  15 | Plantar fasciitis                              |
|  16 | Lateral epicondylitis                          |
|  17 | Ganglion cyst                                  |
|  18 | Trigger finger                                 |
|  19 | Dupuytren’s contracture                        |
|  20 | Carpal tunnel syndrome                         |
|  21 | Rotator cuff syndrome                          |
|  22 | Ankle sprain                                   |
|  23 | Bursitis                                       |
|  24 | Pterygium                                      |
|  25 | Presbyopia                                     |

<span id="tab:negativeControls"></span>Table 14.1: Candidate negative
control outcomes.

# Appendix: Cohort Definitions

## Study population (ATLAS 1538)

The full computable definition is stored in
`CohortDefinitions/1538_combined_study_population.json`. The
human-readable description exported from ATLAS follows.

``` text
G7 – AKI hospitalization – RASi study
Initial medication scope includes ACE inhibitors and ARBs. Additional RAS inhibitor classes may be added after discussion with the project contact.
Cohort Entry Events
People may enter the cohort when observing any of the following:

visit occurrences of 'G7 – Inpatient hospital visits'.
Inclusion Criteria
1. AKI during the index hospitalization
Entry events having at least 1 condition occurrence of 'G7 – Acute kidney injury diagnoses', at same visit as cohort entry.

2. Age 18 years or older
Entry events with the following event criteria: who are >= 18 years old.

3. Preadmission ACEi or ARB use
Entry events with any of the following criteria:

1. having at least 1 drug exposure of 'G7 – ACE inhibitors', starting anytime prior to cohort entry start date and ending between 0 days before and all days after cohort entry start date.
2. having at least 1 drug exposure of 'G7 – ARBs', starting anytime prior to cohort entry start date and ending between 0 days before and all days after cohort entry start date.
4. Documented indication for ACEi/ARB therapy
Entry events with any of the following criteria:

1. having at least 1 condition occurrence of 'G7 – Heart failure with reduced ejection fraction', starting anytime on or before cohort entry end date.

2. with all of the following criteria:

    1. having at least 1 condition occurrence of 'G7 – Chronic kidney disease', starting anytime prior to cohort entry start date.
    2. having at least 1 condition occurrence of 'G7 – Albuminuria diagnoses', starting anytime prior to cohort entry start date.
5. No documented dialysis dependence before admission: Preliminary exclusion based on recorded dialysis dependence during the preceding year. Absence of a code does not establish absence of maintenance dialysis.
Entry events having no observations of 'G7 – Maintenance dialysis status', starting in the 365 days prior to cohort entry start date.

6. No recorded death on or before discharge
Entry events having no death of any form, starting anytime on or before cohort entry end date; allow events outside observation period.

Limit qualifying entry events to the earliest event per person.

Cohort Exit
The cohort end date will be offset from index event's end date plus 0 days.

Cohort Eras
Remaining events will be combined into cohort eras if they are within 0 days of each other.
```

## Concept sets used in ATLAS 1538

| Concept ID | Concept name        | Vocabulary | Excluded | Descendants |
|-----------:|:--------------------|:-----------|:---------|:------------|
|     197320 | Acute kidney injury | SNOMED     | No       | Yes         |

<span id="tab:conceptSet1"></span>Table 14.2: G7 – Acute kidney injury
diagnoses

| Concept ID | Concept name    | Vocabulary | Excluded | Descendants |
|-----------:|:----------------|:-----------|:---------|:------------|
|       9201 | Inpatient Visit | Visit      | No       | Yes         |

<span id="tab:conceptSet2"></span>Table 14.3: G7 – Inpatient hospital
visits

| Concept ID | Concept name | Vocabulary | Excluded | Descendants |
|-----------:|:-------------|:-----------|:---------|:------------|
|    1308216 | lisinopril   | RxNorm     | No       | Yes         |
|    1341927 | enalapril    | RxNorm     | No       | Yes         |
|    1335471 | benazepril   | RxNorm     | No       | Yes         |
|    1340128 | captopril    | RxNorm     | No       | Yes         |
|    1363749 | fosinopril   | RxNorm     | No       | Yes         |
|    1310756 | moexipril    | RxNorm     | No       | Yes         |
|    1373225 | perindopril  | RxNorm     | No       | Yes         |
|    1331235 | quinapril    | RxNorm     | No       | Yes         |
|    1334456 | ramipril     | RxNorm     | No       | Yes         |
|    1342439 | trandolapril | RxNorm     | No       | Yes         |

<span id="tab:conceptSet3"></span>Table 14.4: G7 – ACE inhibitors

| Concept ID | Concept name | Vocabulary | Excluded | Descendants |
|-----------:|:-------------|:-----------|:---------|:------------|
|    1367500 | losartan     | RxNorm     | No       | Yes         |
|    1308842 | valsartan    | RxNorm     | No       | Yes         |
|    1351557 | candesartan  | RxNorm     | No       | Yes         |
|    1347384 | irbesartan   | RxNorm     | No       | Yes         |
|   40226742 | olmesartan   | RxNorm     | No       | Yes         |
|    1317640 | telmisartan  | RxNorm     | No       | Yes         |
|    1346686 | eprosartan   | RxNorm     | No       | Yes         |
|   40235485 | azilsartan   | RxNorm     | No       | Yes         |

<span id="tab:conceptSet4"></span>Table 14.5: G7 – ARBs

| Concept ID | Concept name                                 | Vocabulary | Excluded | Descendants |
|------------|:---------------------------------------------|:-----------|:---------|:------------|
| 45766164   | Heart failure with reduced ejection fraction | SNOMED     | No       | Yes         |
| 443580     | Systolic heart failure                       | SNOMED     | No       | Yes         |

<span id="tab:conceptSet5"></span>Table 14.6: G7 – Heart failure with
reduced ejection fraction

| Concept ID | Concept name           | Vocabulary | Excluded | Descendants |
|-----------:|:-----------------------|:-----------|:---------|:------------|
|   46271022 | Chronic kidney disease | SNOMED     | No       | Yes         |

<span id="tab:conceptSet6"></span>Table 14.7: G7 – Chronic kidney
disease

| Concept ID | Concept name                               | Vocabulary | Excluded | Descendants |
|------------|:-------------------------------------------|:-----------|:---------|:------------|
| 4168705    | Albuminuria                                | SNOMED     | No       | Yes         |
| 42689513   | Exercise induced microalbuminuria          | SNOMED     | Yes      | Yes         |
| 35624707   | Exercise induced moderate microalbuminuria | SNOMED     | Yes      | Yes         |

<span id="tab:conceptSet7"></span>Table 14.8: G7 – Albuminuria diagnoses

| Concept ID | Concept name                   | Vocabulary | Excluded | Descendants |
|-----------:|:-------------------------------|:-----------|:---------|:------------|
|    3001802 | Microalbumin/Creatinine $$Mass 
              Ratio$$ in Urine                | LOINC      | No       | Yes         |

<span id="tab:conceptSet8"></span>Table 14.9: G7 – Urine
albumin-to-creatinine ratio

| Concept ID | Concept name                 | Vocabulary | Excluded | Descendants |
|------------|:-----------------------------|:-----------|:---------|:------------|
| 4019967    | Dependence on renal dialysis | SNOMED     | No       | No          |

<span id="tab:conceptSet9"></span>Table 14.10: G7 – Maintenance dialysis
status

## Draft cohorts in development

| ATLAS ID | Cohort                                                       | Status                                                                                                       |
|---------:|:-------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------|
|     1539 | Adult AKI hospitalization (component phenotype)              | Draft                                                                                                        |
|     1540 | Preadmission ACEi or ARB use (component phenotype)           | Draft                                                                                                        |
|     1541 | Documented ACEi/ARB indication (component phenotype)         | Draft                                                                                                        |
|     1542 | Kidney recovery or worsening after AKI (outcome)             | Draft: currently identifies SCr measurements; ratio-to-baseline logic to be implemented in study package SQL |
|     1543 | RAS inhibitor treatment at discharge (target and comparator) | Draft: continued/resumed vs stopped/withheld split pending confirmation of discharge medication data         |

# References

<div id="refs" class="references csl-bib-body">

<div id="ref-Hripcsak2015" class="csl-entry">

<span class="csl-left-margin">1
</span><span class="csl-right-inline">Hripcsak G, Duke JD, Shah NH, *et
al.* Observational health data sciences and informatics (OHDSI):
Opportunities for observational researchers. *Studies in Health
Technology and Informatics* 2015;**216**:574–8.</span>

</div>

<div id="ref-Chawla2017" class="csl-entry">

<span class="csl-left-margin">2
</span><span class="csl-right-inline">Chawla LS, Bellomo R, Bihorac A,
*et al.* Acute kidney disease and renal recovery: Consensus report of
the acute disease quality initiative (ADQI) 16 workgroup. *Nature
Reviews Nephrology* 2017;**13**:241–57.
doi:[10.1038/nrneph.2017.2](https://doi.org/10.1038/nrneph.2017.2)</span>

</div>

<div id="ref-Coca2012" class="csl-entry">

<span class="csl-left-margin">3
</span><span class="csl-right-inline">Coca SG, Singanamala S, Parikh CR.
Chronic kidney disease after acute kidney injury: A systematic review
and meta-analysis. *Kidney International* 2012;**81**:442–8.</span>

</div>

<div id="ref-Brar2018" class="csl-entry">

<span class="csl-left-margin">4
</span><span class="csl-right-inline">Brar S, Ye F, James MT, *et al.*
Association of angiotensin-converting enzyme inhibitor or angiotensin
receptor blocker use with outcomes after acute kidney injury. *JAMA
Internal Medicine* 2018;**178**:1681–90.
doi:[10.1001/jamainternmed.2018.4749](https://doi.org/10.1001/jamainternmed.2018.4749)</span>

</div>

<div id="ref-Bidulka2020" class="csl-entry">

<span class="csl-left-margin">5
</span><span class="csl-right-inline">Bidulka P, Fu EL, Leyrat C, *et
al.* Stopping renin-angiotensin system blockers after acute kidney
injury and risk of adverse outcomes: Parallel population-based cohort
studies in english and swedish routine care. *BMC Medicine*
2020;**18**:195.
doi:[10.1186/s12916-020-01659-x](https://doi.org/10.1186/s12916-020-01659-x)</span>

</div>

<div id="ref-Hsu2020" class="csl-entry">

<span class="csl-left-margin">6
</span><span class="csl-right-inline">Hsu C, Liu KD, Yang J, *et al.*
Renin-angiotensin system blockade after acute kidney injury (AKI) and
risk of recurrent AKI. *Clinical Journal of the American Society of
Nephrology* 2020;**15**:26–34.</span>

</div>

<div id="ref-Brar2021" class="csl-entry">

<span class="csl-left-margin">7
</span><span class="csl-right-inline">Brar S, Liu KD, Go AS, *et al.*
Prospective cohort study of renin-angiotensin system blocker usage after
hospitalized acute kidney injury. *Clinical Journal of the American
Society of Nephrology* 2021;**16**:26–36.
doi:[10.2215/CJN.10840720](https://doi.org/10.2215/CJN.10840720)</span>

</div>

<div id="ref-Murphy2023" class="csl-entry">

<span class="csl-left-margin">8
</span><span class="csl-right-inline">Murphy DP *et al.*
Renin-angiotensin-aldosterone system blockade after AKI with or without
recovery among US veterans with diabetic kidney disease. *Journal of the
American Society of Nephrology* 2023;**34**:1721–32.</span>

</div>

<div id="ref-Chen2024" class="csl-entry">

<span class="csl-left-margin">9
</span><span class="csl-right-inline">Chen J-J, Lee C-C, Yen C-L, *et
al.* Impact of different angiotensin-converting enzyme inhibitors or
angiotensin receptor blocker resumption timing on post acute kidney
injury outcomes. *Kidney International Reports* 2024;**9**:3290–300.
doi:[10.1016/j.ekir.2024.08.027](https://doi.org/10.1016/j.ekir.2024.08.027)</span>

</div>

<div id="ref-Hernan2016" class="csl-entry">

<span class="csl-left-margin">10
</span><span class="csl-right-inline">Hernán MA, Robins JM. Using big
data to emulate a target trial when a randomized trial is not available.
*American Journal of Epidemiology* 2016;**183**:758–64.</span>

</div>

<div id="ref-Schuemie2020legend" class="csl-entry">

<span class="csl-left-margin">11
</span><span class="csl-right-inline">Schuemie MJ, Ryan PB, Pratt N, *et
al.* Principles of large-scale evidence generation and evaluation across
a network of databases (LEGEND). *Journal of the American Medical
Informatics Association* 2020;**27**:1331–7.</span>

</div>

<div id="ref-KDIGO2012" class="csl-entry">

<span class="csl-left-margin">12
</span><span class="csl-right-inline">Kidney Disease: Improving Global
Outcomes (KDIGO) Acute Kidney Injury Work Group. KDIGO clinical practice
guideline for acute kidney injury. *Kidney International Supplements*
2012;**2**:1–138.</span>

</div>

<div id="ref-Heidenreich2022" class="csl-entry">

<span class="csl-left-margin">13
</span><span class="csl-right-inline">Heidenreich PA, Bozkurt B, Aguilar
D, *et al.* 2022 AHA/ACC/HFSA guideline for the management of heart
failure. *Circulation* 2022;**145**:e895–1032.</span>

</div>

<div id="ref-KDIGO2024CKD" class="csl-entry">

<span class="csl-left-margin">14
</span><span class="csl-right-inline">Kidney Disease: Improving Global
Outcomes (KDIGO) CKD Work Group. KDIGO 2024 clinical practice guideline
for the evaluation and management of chronic kidney disease. *Kidney
International* 2024;**105**:S117–314.</span>

</div>

<div id="ref-Bhandari2022" class="csl-entry">

<span class="csl-left-margin">15
</span><span class="csl-right-inline">Bhandari S, Mehta S, Khwaja A, *et
al.* Renin-angiotensin system inhibition in advanced chronic kidney
disease. *New England Journal of Medicine* 2022;**387**:2021–32.
doi:[10.1056/NEJMoa2210639](https://doi.org/10.1056/NEJMoa2210639)</span>

</div>

<div id="ref-Siew2012" class="csl-entry">

<span class="csl-left-margin">16
</span><span class="csl-right-inline">Siew ED, Ikizler TA, Matheny ME,
*et al.* Estimating baseline kidney function in hospitalized patients
with impaired kidney function. *Clinical Journal of the American Society
of Nephrology* 2012;**7**:712–9.
doi:[10.2215/CJN.10821011](https://doi.org/10.2215/CJN.10821011)</span>

</div>

<div id="ref-OHDSI2019" class="csl-entry">

<span class="csl-left-margin">17
</span><span class="csl-right-inline">Observational Health Data Sciences
and Informatics. *The book of OHDSI*. OHDSI 2019.
<https://ohdsi.github.io/TheBookOfOhdsi/></span>

</div>

<div id="ref-Schuemie2018pnas" class="csl-entry">

<span class="csl-left-margin">18
</span><span class="csl-right-inline">Schuemie MJ, Hripcsak G, Ryan PB,
*et al.* Empirical confidence interval calibration for population-level
effect estimation studies in observational healthcare data. *Proceedings
of the National Academy of Sciences* 2018;**115**:2571–7.</span>

</div>

<div id="ref-Schuemie2018-zi" class="csl-entry">

<span class="csl-left-margin">19
</span><span class="csl-right-inline">Schuemie MJ, Ryan PB, Hripcsak G,
*et al.* Improving reproducibility by using high-throughput
observational studies with empirical calibration. *Philosophical
Transactions Series A, Mathematical, Physical, and Engineering Sciences*
2018;**376**.</span>

</div>

<div id="ref-Schuemie2020-fa" class="csl-entry">

<span class="csl-left-margin">20
</span><span class="csl-right-inline">Schuemie M, Suchard M, Ryan P.
CohortMethod: New-user cohort method with large scale propensity and
outcome models. 2020.</span>

</div>

<div id="ref-Inker2021" class="csl-entry">

<span class="csl-left-margin">21
</span><span class="csl-right-inline">Inker LA, Eneanya ND, Coresh J,
*et al.* New creatinine- and cystatin C-based equations to estimate GFR
without race. *New England Journal of Medicine*
2021;**385**:1737–49.</span>

</div>

<div id="ref-Tian2018" class="csl-entry">

<span class="csl-left-margin">22
</span><span class="csl-right-inline">Tian Y, Schuemie MJ, Suchard MA.
Evaluating large-scale propensity score performance through real-world
and synthetic data experiments. *International Journal of Epidemiology*
2018;**47**:2005–14.</span>

</div>

<div id="ref-Schuemie2022" class="csl-entry">

<span class="csl-left-margin">23
</span><span class="csl-right-inline">Schuemie MJ, Chen Y, Madigan D,
*et al.* Combining cox regressions across a heterogeneous distributed
research network facing small and zero counts. *Statistical Methods in
Medical Research* 2022;**31**:438–50.</span>

</div>

<div id="ref-Walker2013" class="csl-entry">

<span class="csl-left-margin">24
</span><span class="csl-right-inline">Walker AM, Patrick AR, Lauer MS,
*et al.* A tool for assessing the feasibility of comparative
effectiveness research. *Comparative Effectiveness Research*
2013;**3**:11–20.</span>

</div>

<div id="ref-Austin2009" class="csl-entry">

<span class="csl-left-margin">25
</span><span class="csl-right-inline">Austin PC. Balance diagnostics for
comparing the distribution of baseline covariates between treatment
groups in propensity-score matched samples. *Statistics in Medicine*
2009;**28**:3083–107.</span>

</div>

<div id="ref-Tomlinson2013" class="csl-entry">

<span class="csl-left-margin">26
</span><span class="csl-right-inline">Tomlinson LA, Riding AM, Payne RA,
*et al.* The accuracy of diagnostic coding for acute kidney injury in
england – a single centre study. *BMC Nephrology* 2013;**14**:58.</span>

</div>

</div>
