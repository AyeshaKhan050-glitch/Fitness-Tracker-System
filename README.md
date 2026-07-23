FITNESS TRACKER SYSTEM
Object Oriented Programming (OOP) Project Report
Submitted By

GROUP MEMBER:

1. AYESHA SATTAR (071)

Project Title

Fitness Tracker System

Introduction

Good morning everyone.

Today, we are presenting our Object-Oriented Programming (OOP) project named Fitness Tracker System.

This project is developed in Java using important OOP concepts such as:

Classes and Objects
Inheritance
Abstraction
Encapsulation
Polymorphism
Interface
Composition and Aggregation

The purpose of this project is to create an automated fitness system that:

Calculates BMI (Body Mass Index)
Analyzes the user's health condition
Generates a complete fitness report
Provides diet plans, exercise routines, and health suggestions

This system helps users maintain a healthy lifestyle easily and quickly.

1. Problem Statement

Nowadays, many people do not pay proper attention to their health and fitness. Most people do not know:

Whether their weight is healthy or unhealthy
Which diet plan is suitable for them
Which exercises they should follow

Many people also avoid visiting nutritionists because:

It takes time
Appointments are difficult to manage
Nutritionists charge high fees
Busy people cannot visit regularly

Because of these problems, people face:

Obesity
Weakness
Health issues
Lack of fitness awareness

To solve this issue, we developed a Fitness Tracker System that automatically calculates BMI and instantly provides a complete fitness report with suggestions.

2. Objectives of the Project
• BMI Calculation

To calculate the Body Mass Index using height and weight.

• Fitness Analysis

To identify whether the user is Underweight, Normal, Overweight, or Obese.

• Diet Recommendation

To provide suitable diet plans according to BMI category.

• Exercise Suggestions

To recommend exercises and workout routines for better health.

• Save Time and Reduce Cost

Many people do not visit nutritionists regularly because they feel lazy to go again and again, nutritionists charge high fees, and busy people cannot manage time for appointments.

This project provides an automated system that instantly generates a fitness report and gives quick health suggestions without wasting time and money.

• Motivation and Awareness

To encourage users toward a healthy and active lifestyle.

• Practical Implementation of OOP

To apply Java Object-Oriented Programming concepts practically.

3. Working of the System
Step 1:

User enters data such as Name, Age, Gender, Weight, and Height.

Step 2:

The system calculates BMI using the formula:

BMI = Weight (kg) / Height (m)²

Step 3:

The system identifies the BMI category:

Below 18.5 → Underweight
18.5 – 24.9 → Normal
25 – 29.9 → Overweight
30+ → Obese
Step 4:

The system generates a complete fitness report including:

Diet Plan
Exercise Routine
Health Suggestions
Calorie Information
Motivational Tips
4. UML Diagram

The following UML diagram represents the structure of our Fitness Tracker System project.

5. UML Diagram Explanation
(A) FitnessPlan Interface

Defines methods related to fitness planning like diet plans and exercise plans.

(B) Person Class

An abstract class that stores common user information such as name, age, and gender.

(C) User Class

Extends the Person class and performs BMI calculation and category detection.

(D) Height Class

Stores and manages height values in feet and inches.

(E) DietPlan Class

Implements the FitnessPlan interface and provides diet plans according to BMI.

(F) ExerciseRoutine Class

Stores workout routines and exercise duration details.

(G) FitnessTracker Class

Main management class that combines User, DietPlan, and ExerciseRoutine classes.

(H) FitnessTrackerSystem (GUI)

Provides graphical user interaction for entering data and viewing reports.

(I) GraphPanel Class

Displays graphs and visual fitness information.

6. OOP Concepts Used
Class & Object → User, Height, DietPlan
Inheritance → User extends Person
Abstraction → Person abstract class
Interface → FitnessPlan
Encapsulation → Height class
Polymorphism → DietPlan methods
Composition → FitnessTracker contains objects
7. Future Scope
Database Integration
AI-Based Suggestions
Mobile Application
Daily Health Tracking
Advanced Graphs and Reports
Online Trainer Support
Smartwatch Integration
8. Conclusion

In conclusion, our Fitness Tracker System is a useful Java OOP project that helps users calculate BMI, understand their fitness condition, get diet plans, follow exercise routines, and improve health awareness.

This project also helped us understand and apply important OOP concepts practically in Java.<img width="951" height="556" alt="Screenshot 2026-07-23 205852" src="https://github.com/user-attachments/assets/e18103d1-425f-4fc5-baf4-e40554253372" />
<img width="947" height="561" alt="Screenshot 2026-07-23 210002" src="https://github.com/user-attachments/assets/4287832f-0090-4947-aa6d-0ff95d16e4a9" />
<img width="934" height="461" alt="Screenshot 2026-07-23 210028" src="https://github.com/user-attachments/assets/73d16ee5-1d73-4677-8808-a987a132a2fe" />
<img width="953" height="505" alt="Screenshot 2026-07-23 210057" src="https://github.com/user-attachments/assets/c25de287-f1a7-4ec9-9ea9-e18718c43d33" />
<img width="943" height="484" alt="Screenshot 2026-07-23 210118" src="https://github.com/user-attachments/assets/ba0d34ed-4bd3-4896-b441-094a3d84b292" />
<img width="938" height="560" alt="Screenshot 2026-07-23 210140" src="https://github.com/user-attachments/assets/44d3eba3-ea9d-4547-9eb8-a83754f76def" />
# Fitness-Tracker-System
