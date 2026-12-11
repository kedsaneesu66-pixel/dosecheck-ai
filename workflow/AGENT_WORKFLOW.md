
# DoseCheck AI - Agentic Workflow

## 1. Workflow Overview

DoseCheck AI uses a structured workflow to assess medication dosage appropriateness based on patient-specific information.

The workflow consists of patient data collection, data validation, medication identification, dose assessment, specialized assessment, result integration, safety verification, and report generation.

## 2. Workflow Architecture

Patient Input
      |
      v
Data Validation
      |
      v
Medication Identification
      |
      v
Standard Dose Assessment
      |
      v
+--------------------------------+
|       Specialized Skills       |
|                                |
|  1. Age Assessment             |
|  2. Weight-Based Dose Skill    |
|  3. Renal Assessment Skill     |
|  4. Hepatic Assessment Skill   |
+--------------------------------+
      |
      v
Result Integration
      |
      v
Safety Verification
      |
      v
Dose Report Skill
      |
      v
Final Assessment Report
      |
      v
Pharmacist Review

## 3. Workflow Steps

### Step 1: Patient Input

Receive patient information and medication details.

Required information includes:

- Age
- Body weight
- Medication name
- Clinical indication
- Prescribed dose
- Route
- Dosing frequency
- Relevant laboratory results

### Step 2: Data Validation

Check whether the required information is complete and valid.

If essential information is missing, request additional information before proceeding with the relevant assessment.

### Step 3: Medication Identification

Identify the medication, dosage form, indication, route of administration, and dosing frequency.

### Step 4: Standard Dose Assessment

Use the Dose Check Skill to retrieve medication-specific dosage recommendations from reliable references.

### Step 5: Specialized Assessment

Select the relevant assessment skills:

- Weight-Based Dose Skill: Evaluate weight-based dosing.
- Renal Assessment Skill: Evaluate renal dose adjustment.
- Hepatic Assessment Skill: Evaluate hepatic precautions and dose adjustment.
- Age-specific assessment: Review age-related dosing recommendations.

### Step 6: Result Integration

Collect and integrate all available assessment findings.

Identify inconsistencies and unresolved questions.

### Step 7: Safety Verification

Verify:

- Calculation accuracy
- Units of measurement
- Reference reliability
- Medication-specific criteria
- Missing information
- Conflicting findings

### Step 8: Report Generation

Use the Dose Report Skill to generate a structured medication assessment report.

### Step 9: Pharmacist Review

Present the report for review by a pharmacist or qualified healthcare professional.

## 4. Decision Rules

1. If essential patient information is missing, request additional information.
2. If a reliable medication reference is unavailable, report that the dose cannot be verified.
3. If a potential dosage problem is identified, highlight it for pharmacist review.
4. If different references provide conflicting recommendations, report the discrepancy.
5. If the assessment is supported by sufficient information, generate the assessment report.

## 5. Expected Output

The workflow should generate:

- Patient information summary
- Medication information summary
- Dose assessment results
- Renal function assessment
- Hepatic function assessment
- Weight-based dose calculation, when applicable
- Identified medication-related problems
- Recommendations
- References

## 6. Safety and Human Oversight

DoseCheck AI provides decision-support information only.

A pharmacist or qualified healthcare professional must verify the findings before any clinical action is taken.
