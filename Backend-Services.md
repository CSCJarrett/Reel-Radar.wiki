# Purpose

This page covers the backend features and services implemented by Reel Radar.

# Authentication

**Purpose:** Manages the methods of user authentication in our app. We use authentication to verify credentials during the sign up process.

## Authentication Methods

- Email/Password

## Custom Authentication Rules

There are no custom rules used by Reel Radar.

# Cloud Functions

There are no cloud functions used by Reel Radar.

# Database Security

The database security rules are set by Firebase and Flutterflow.
- Read/write access
- Delete/create access

# Metrics/Analytics

**Purpose:** This section covers the how we collect our metrics using backend services.

Metric #1 - **Net Promoter Score** - Create an in-app survey and use Google Analytics to collect responses in custom events.

Metric #2 - **Login Rate** - Use Google Analytics to track user logins.

Metric #3 - **Registration Rate** - Use Google Analytics to track the number of new accounts created.

Metric #4 - **Daily Active Users** - Use Firebase to measure DAU.

Metric #5 - **Click Through Rate** - Use Google Analytics custom events to track the number of times the generation button is clicked.

Metric #6 - **Number of Saved Movies** - Use a custom event to track the average number of movies saved by users using Google Analytics.

# Remote Configuration

Reel Radar uses remote configuration to run our A/B tests.

## A/B Testing

Reel Radar uses A/B testing on the app's background color. It gauges whether having a gray vs white background has an impact on user retention. There is a 50 percent chance that a given user sees each variant.



