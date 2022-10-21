The internal library is exposed to the entire Django backend to perform specific subtasks. This is *not* going to be useful outside of it. For examples of where it is used, check out [the implementation of the internal API](https://github.com/scalander/scalander/blob/e76f7a02eda9ac23e70f16ac79ba9616c1d947ae/backend/api_app/views.py#L5) which calls the library profusely.

Except for `api_app`, which is the REST implementation, every other folder in [`/backend`](https://github.com/scalander/scalander/tree/main/backend) is a module in this internal library. Usually, a folder will contain Python files, which each (officially) expose a single function which is called to perform specific tasks. They are documented below.

# `google_api.get_freebusy.get_freebusy`
Gets the freebusy status of a user's calendars.

## Arguments
- `query_min`: `datetime.date` - the start date to begin search from
- `query_max`: `datetime.date` - the end date to end search from
- `auth_code`: `str` - a live, authenticated OAuth2 consent code 

## Returns
TODO

# `scheduling.scheduling`(needs to be updated - there were a lot of changes)


## `scheduling.scheduling.schedule`
Reformats each chunk in the list gotten from scheduling.scheduling.reduce_chunks to a dictionary.

### Parameters
* `blocks`: `[Block]` - a list of blocks to generate potential meetings within
    * `Block`: `{start: datetime.date, end: datetime.date}` - a simple class with a start and an end time
* `meetingLength`: `int` - length of the meeting in minutes
* `meetingLockInDate`: `datetime.date` - the date the meeting is locked in and emails are sent to participants
* `attendees`: `[MeetingAttendee]` - list of meeting attendees
* `minChunks`: `int` - maximum separate result ranges
* `timeIncrement`: `int` - time increment between generated time tests in minutes (5 recommended)
* `meetingName`: `str` - name of the meeting (defaults to " ")

### Outputs
* `[{"start": datetime.date, "end": datetime.date, "can": [int], "cannot": [int]}]` - a list of dictionaries where "start" and "end" are the start and end time of the proposed time range, and "can" is a list of indexes of the `MeetingAttendee`(s) in `attendees` who are able to attend the meeting in the proposed time range ("cannot" being the opposite)

## `scheduling.scheduling.reduce_chunks`
Reduces the amount of 'chunks' or proposed time ranges based on which ones had the greatest amount of weight (based on the weight of those attending) by firstly removing all options which did not have all critical attendees, then repeatedly removing the time with the lowest weight.

### Parameters
* `blocks`: `[Block]` - a list of blocks to generate potential meetings within
    * `Block`: `{start: datetime.date, end: datetime.date}` - a simple class with a start and an end time
* `meetingLength`: `int` - length of the meeting in minutes
* `meetingLockInDate`: `datetime.date` - the date the meeting is locked in and emails are sent to participants
* `attendees`: `[MeetingAttendee]` - list of meeting attendees
* `minChunks`: `int` - maximum separate result ranges
* `timeIncrement`: `int` - time increment between generated time tests in minutes (5 recommended)
* `meetingName`: `str` - name of the meeting (defaults to " ")

### Outputs
* `[[datetime.date, datetime.date, [int], [int]]]` - a list of 'chunks' (arrays with index 0 corresponding to the start date of the proposed time range, index 1 corresponding to the end date, index 2 corresponding to a list of indexes of the `MeetingAttendee`(s) in `attendees` who are able to attend the meeting, and index 3 being the opposite: those who are not able to attend)