# Service Orchestration 
* Frontend: 8080
* Storage: 8082

# Data Models

## `User` Model
```javascript
{
    name: String,
    email: String,

    // the following are fake properties that can't be POST or PUT'd but
    // are returned on GET. IDs only.
    subscriptions: [UUID(UserMeetingSubscription)]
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
    lockInDate: Date, // after this date, meeting can't be rescheduled
    // note the actual meeting date is the HIGHEST MeetingTimeProposal optimality

    // the following are fake properties that can't be POST or PUT'd but
    // are returned on GET. IDs only.
    proposals: [MeetingTimeProposal], // NOTE! proposals are actually fetched
                                      // instead of being cached for UUID
    subscribedUsers: [UUID(UserMeetingSubscription)],
}
```

## `MeetingTimeProposal` Model
```javascript
{
    meeting: Meeting // foreign key
    start: Date, // proposed start time
    end: Date, // proposed end time
    commitedUsers: [UUID(UserMeetingSubscription)], // commited users
    unavailableUsers: [UUID(UserMeetingSubscription)], // to nag users
    optimality: int // higher means a better solution
}
```

## `UserMeetingSubscription` Model 
```javascript
{
    user: UUID(User),
    meeting: UUID(Meeting),
    isCritical: Bool,
    weight: Int, // GREATER WEIGHT GIVES THE USER A HIGHER PRIORITY
}
```

# API

## `thing`s
- `user`
- `commitment`
- `meeting`
- `proposal` (no `PUT`: please create/delete proposals, don't update them)
- `attendance` (this is equivalent to a `UserMeetingSubscription`)
- `ics` (`GET` only, uses meeting id)
- `freebusy` (`GET` only, uses user id, JWT in `Authorization` header using `Bearer` type)
- `many-commitments` (`POST` only, takes list of `Commitment`s and batch creates them)

## `POST /api/[thing]/[ID]`
Input is JSON serialization (flat) of the above. Foreign keys are just another ID. Returns new id in JSON response.

## `GET /api/[thing]/[ID]`
JSON serialization (flat) of the above. Foreign keys are just another ID (UUID).

## `PUT /api/[thing]/[ID]`
JSON serialization (flat) of the above. Foreign keys are just another ID (UUID). Returns 204

## `DELETE /api/[thing]/[ID]`
Returns 204