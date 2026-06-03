# Project Proposal Summary

## Project

Medical Appointment No-Show Prediction

## Context

The dataset contains 110,527 medical appointments from Brazil. Each record includes patient demographics, appointment details, health and social indicators, and whether the patient missed the appointment.

Missed appointments are a real healthcare scheduling issue because they waste provider time, reduce clinic efficiency, and can delay patient care. This project explores whether patient, health, and appointment features can help predict no-show behavior.

## Key Features

- Patient information: gender, age, handicap status, and neighbourhood
- Appointment information: scheduled date, appointment date, and SMS reminder status
- Health and social information: scholarship, hypertension, diabetes, and alcoholism
- Outcome variable: whether the patient missed the appointment

## Research Questions

1. Can patient demographics, health status, and behavioral factors predict appointment attendance?
2. Which factors have the greatest impact on the likelihood of missing an appointment?
3. How can predictive insights help healthcare providers improve reminder and scheduling strategies?

## Implementation

The final project cleans and analyzes the dataset, creates a waiting-days feature, trains multiple classification models, compares performance, and provides a Streamlit interface for estimating no-show probability from user-entered appointment details.

