# Metrics Description - HEART Framework

The HEART framework includes a set of metrics that are important to improving the user experience, focusing on: **Happiness, Engagement, Adoption, Retention,** and **Task Success.** 

## Happiness

Measures user satisfaction and perceived attitude.

### Key Metrics

* Net Promoter Score(NPS)
* App ratings

### Metric Collection
* **Net Promoter Score(NPS):** Use an in-app survey to get a star rating then convert the rating into a percentage. 
* **App ratings:** Use an in-app survey to get a star rating. Use these ratings to gauge user happiness.

## Engagement

Gauges an app's average user involvement and level of interaction.

### Key Metrics

* Daily Active Users(DAU)

### Metric Collection
* **Daily Active Users:** Use Firebase Analytics to view the number of daily active users.

## Adoption

Uses the number of new users to determine an app's initial user experience.

### Key Metrics

* Click Through Rate(CTR)
* Number of new accounts

### Metric Collection
* **Click Through Rate(CTR):** Use a custom event to track the number of times the movie generation button is clicked, indicating completion of the golden path.
* **Number of new accounts:** Use Firebase Analytics to track the number of accounts created.

## Retention

Tracks the continued use of an app.

### Key Metrics

*User Retention

### Metric Collection
* **User Retention:** Use Firebase Analytics to view retention data.

## Task Success

Measures user ability to complete certain in-app tasks.

### Key Metrics

* Click Through Rate(CTR)
* Items Saved to Backlog

### Metric Collection
* **Click Through Rate(CTR):** Use a custom event to track the number of times the movie generation button is clicked, indicating completion of the golden path.
* **Items Saved to Backlog:** Tracks the number of times the saved to backlog button is pressed on a generated recommendation.
