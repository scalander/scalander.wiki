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
    isAbsolute: Bool,
}
```

## `Meeting` Model
```javascript
{
    name: String,
    start: Date,
    end: Date,
    subscribedUsers: [UserMeetingSubscription],
    lockInDate: Date,
}
```

## `UserMeetingSubscription` Model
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