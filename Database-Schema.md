# Database Schema
## Purpose:
This page details the backend structure used in Reel Radar such as the documents and collections used.

## Database Diagram:
Visual representation of the collections and documents used in Reel Radar.
![Reel Radar Database Diagram](https://github.com/user-attachments/assets/4bc0838b-1863-4417-a710-42fbc45d60b4)

## Collections and Documents
Description of the collections and documents used.
### users
**Purpose:** This collection contains all of the user information required for their account, with each document being for a single user.

**Document ID:** The automatically generated ID for this document.

**Document Structure:** Each document in the users collection represents data relevant to creating and displaying user profiles.

* email: string

* display_Name: string

* photo_URL: image path

* uid: string

* presurvey_searches: integer

**JSON schema:**
``` {
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "User",
  "type": "object",
  "properties": {
    "email": {
      "type": "string",
      "format": "email"
    },
    "display_Name": {
      "type": "string"
    },
    "photo_URL": {
      "type": "string",
      "format": "url"
    },
    "uid": {
      "type": "string"
    },
    "presurvey_searches": {
      "type": "integer"
    }
  },
  "required": ["email", "display_Name", "photo_URL", "uid", "presurvey_searches"]}
```

### savedMovies
**Purpose:** This collection contains all of the information relevant to the movies saved by users.

**Document ID:** The automatically generated ID for this document.

**Document Structure:** Each document in the savedMovies collection represents details about the individual movies saved by users.

* title: string

* movie_poster: image path

* userID: doc reference(users)

**JSON schema:**
```{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Movie",
  "type": "object",
  "properties": {
    "title": {
      "type": "string"
    },
    "movie_poster": {
      "type": "string",
      "format": "url"
    },
    "userID": {
      "type": "string",
      "description": "Reference to a document in the 'users' collection"
    }
  },
  "required": ["title", "movie_poster", "userID"]
}
```
### reviews
**Purpose:** This collection contains the information relevant to user reviews.

**Document ID:** The automatically generated ID for this document.

**Document Structure:** Each document in the reviews collection represents details about the reviews written by users.

* userID: doc reference(users)

* title: string

* poster: image path

* rating: integer

* comment: string

**JSON Schema:**
```{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "UserReview",
  "type": "object",
  "properties": {
    "userID": {
      "type": "string",
      "description": "Reference to a document in the 'users' collection"
    },
    "title": {
      "type": "string"
    },
    "poster": {
      "type": "string",
      "format": "url"
    },
    "rating": {
      "type": "integer"
    },
    "comment": {
      "type": "string"
    }
  },
  "required": ["userID", "title", "poster", "rating", "comment"]
}
```