
# DoseCheck AI

**AI Agent for Medication Dosage Assessment**

## 1. Project Overview

DoseCheck AI is an AI Agent prototype designed to support medication dosage assessment based on patient-specific factors, including age, body weight, renal function, and hepatic function.

The system aims to assist pharmacists and pharmacy students in identifying potential medication-related problems and organizing medication review processes.

## 2. Problem Statement

Medication dosage must be individualized according to patient characteristics and clinical conditions.

Inappropriate medication doses may lead to reduced treatment effectiveness or increased risk of adverse drug events.

Therefore, a systematic medication dosage assessment process is important to support medication safety.

## 3. Project Objectives

1. Assess medication dosage appropriateness.
2. Evaluate age-related dosage considerations.
3. Assess weight-based medication dosing.
4. Evaluate renal dose adjustment requirements.
5. Evaluate hepatic dosage precautions.
6. Generate structured medication assessment reports.

## 4. Agent Skills

DoseCheck AI consists of five specialized skills:

| Skill | Main Function |
|---|---|
| Dose Check | General medication dosage assessment |
| Renal Assessment | Renal function and dose adjustment evaluation |
| Hepatic Assessment | Hepatic function and medication precautions |
| Weight-Based Dose | Weight-based dose calculation |
| Dose Report | Medication assessment report generation |

## 5. Agent Workflow

1. Receive patient and medication information.
2. Validate the completeness of the data.
3. Identify the medication and clinical indication.
4. Retrieve relevant dosage references.
5. Perform patient-specific assessments.
6. Integrate assessment results.
7. Verify calculations and references.
8. Generate a structured report.
9. Require pharmacist review.

## 6. Repository Structure

- `skills/` - Agent skill instructions
- `workflow/` - Agent workflow documentation
- `knowledge/` - Medication reference guide
- `examples/` - Use case demonstrations

## 7. Expected Benefits

- Supports systematic medication dosage assessment.
- Helps identify potential medication-related problems.
- Organizes patient-specific dosage considerations.
- Provides structured assessment reports.
- Supports pharmacy education and medication safety.

## 8. Safety and Limitations

DoseCheck AI is an educational prototype and is not intended to replace professional clinical judgment.

All medication dosage recommendations must be verified using reliable references and reviewed by a qualified healthcare professional before clinical application.

## 9. Project Status

Prototype documentation and skill development.

## 10. Target Users

- Pharmacists
- Pharmacy Students
- Healthcare Professionals
