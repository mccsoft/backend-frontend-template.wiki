# Overview
1. Backend sends all data in UTC, and accepts data in LOCAL client timezones.
1. The frontend MUST send dates in local client timezone (i.e. no conversion to UTC should be made on the frontend). Timezone should be specified (e.g. '2021-01-23T17:30:00+07:00' - OK; '2021-01-23T17:30:00' - WRONG). To do that you need to override Date serialization on the client. See details below.
1. Database - all values are in UTC.
1. Backend - all values are in UTC.
1. Client - all values are in LOCAL timezone (converted from UTC automatically on deserialization, when serializing - no conversion to UTC is made).
1. **Only use DateTime class on backend (never use DateTimeOffset).**

This aligns with recommendations https://github.com/npgsql/npgsql/issues/2209#issuecomment-434823765
>Working with timezone-aware databases is a headache. Whenever possible, we recommend that users go ~~turtles~~ UTC all the way down. That is, only convert from/to local time when displaying to a human user.

# Starting from .NET 6

In .NET 6 everything is simple. Use `DateOnly` if you want to store only the dates (independent of the TimeZone). Use `DateTime` if you want to store Date with Time. It will be always in UTC on backend.

Everything below doesn't matter :)


# Handling DateTimeOffset
We do NOT use DateTimeOffset at all. ONLY use `DateTime` or `DateOnly`.

# Handling DateTime (with time)

- Client need to send the datetime using local timezone, i.e. `2021-01-23T17:30:00+07:00` should be sent over http.
  - To do that you need to override Date serialization on the client:
    ```js
    Date.prototype.toISOString = function () {
      // to send dates with Timezone (2021-01-13T02:04:31+07:00)
      const result = formatISO(this);
      return result;
    };
    ```
- Backend upon deserialization will convert the date to UTC. I.e. on backend it will be `2021-01-23T10:30:00`. Since we use `DateTime` (not `DateTimeOffset`) no timezone is specified. All values on backend are in UTC.
- In RESPONSES the server sends values in UTC, i.e. the following will be sent: `2021-01-23T10:30:00+00:00`. Client will know it's UTC (by the trailing `+00:00`) and will convert it to local time, `2021-01-23T17:30:00+07:00`.

# Handling Date (without time)
If certain property contains only Date (without time), e.g. `BirthDate`, the following needs to be done:
- Decorate the property of all DTOs with `[JsonConverter(typeof(TimezoneIndependentDateTimeConverter))]` on backend (for BOTH request DTO and response DTO)
- This will make server respond with date in the following format: `yyyy-MM-ddT00:00:00` (no timezone will be sent)
- The client will convert it to local timezone upon deserialization automatically (i.e. in Tomsk it will be `2021-01-23T00:00:00+07:00`).
- That way all date controls will show correct date (no matter what timezone the client has).
- Client need to send the date using local timezone (the same way as with _dates with time_), i.e. `2021-01-23T00:00:00+07:00` should be sent over http.

