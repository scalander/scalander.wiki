# Data Models

## `User` Model
```javascript
{
    name: String,
    emails: String, // PLURAL?? not going to question it but its plural.
    commitments: [Commitments],
    meetingSubscriptions: [UserMeetingSubscription],
}
```

## `Commitment` Model
```javascript
{
    start: Date,
    end: Date,
    isAbsolute: Bool,
}
```

## `Meeting` Model
```javascript
{
    name: String,
    start: Date, // possible RANGE start
    end: Date, // possible RANGE end
    length: Int, // length in minutes
    proposals: [MeetingTimeProposal],
    subscribedUsers: [UserMeetingSubscription],
    lockInDate: Date, // after this date, meeting can't be rescheduled
    // note the actual meeting date is the HIGHEST MeetingTimeProposal optimality
}
```

## `MeetingTimeProposal` Model
```javascript
{
    meeting: Meeting // foreign key
    start: Date, // proposed start time
    end: Date, // proposed end time
    commitedUsers: [UserMeetingSubscription], // commited users
    unavailableUsers: [UserMeetingSubscription], // to nag users
    optimality: int // higher means a better solution
}
```

## `UserMeetingSubscription` Model 
```javascript
{
    // Only included if parent is Meeting
    user: User, // Automatically generated; not accepted as a param for a POST creation
                // request.
                // To associate UserMeetingSubscription with a `User`, add it to
                // the user's meetingSubscriptions field.
    // Only included if parent is User
    meeting: Meeting,

    isCritical: Bool,
    weight: Int, // GREATER WEIGHT GIVES THE USER A HIGHER PRIORITY
}
```

# API

## `thing`s
- `user`
- `commitment`
- `meeting`
- `proposal` (PUT is updated: create a new proposal instead of updating an old one)
- `attendee`  (DEPRECATED: private and shouldn't be edited)
- `attendance` 
- `ics` (`GET` only, uses meeting id)
- `freebusy` (`GET` only, uses user id, JWT in `Authorization` header using `Bearer` type)
- `many-commitments` (`POST` only, takes list of `Commitment`s)

## `POST /api/[thing]/[ID]`
Input is JSON serialization (flat) of the above. Foreign keys are just another ID. Returns id in JSON response.

## `GET /api/[thing]/[ID]`
JSON serialization (flat) of the above. Foreign keys are just another ID.

## `PUT /api/[thing]/[ID]`
JSON serialization (flat) of the above. Foreign keys are just another ID. Returns 204

## `DELETE /api/[thing]/[ID]`
Does not cascade. Returns 204