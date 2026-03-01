# Document your edge case here
- To get marks for this section you will need to explain to your tutor:
1) The edge case you identified
2) How you have accounted for this in your implementation

## Edge Case Chosen

`POST /students` receives an invalid `mark` value (for example `"abc"`, `-1`, or `101`), or no `mark` at all.

## How I Handle It

In `backend/app.py`:

1. Cause `mark` is optional, if `mark` is missing, the student is still created successfully and `mark` is stored as `null`.

2. If `mark` is provided, it must be a valid integer in the range `0 to 100`. Non-numeric values return an error; Out-of-range values return an error.

3. Error status code is returned as `404` (follow the spec)

## Why I Chose This

The spec says `mark` is optional, and real requests may bypass frontend validation.  
Without backend validation, invalid marks could be saved to the database or cause runtime errors.
