# Data Models

## `User` Model
```javascript
{
    name: String,
    commitments: [Commitments],
    meetingSubscriptions: [UserMeetingSubscription],
}
```

## `Commitment` Model
```javascript
{
    start: Date,
    end: Date,
    weight: Int,
}
```

## `Meeting` Model
```javascript
{
    name: String,
    start: Date,
    end: Date,
    subscribedUsers: [UserMeetingSubscriptions],
}
```

## `UserMeetingSubscriptions` Model
```javascript
{
    // Only included if parent is Meeting
    user: User,
    // Only included if parent is User
    meeting: Meeting,
    isCritical: Bool,
    weight: Int,
}
```