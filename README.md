# Driver identity check on ID reader .NET

A small ID reader .NET project (C#) for this. Confirms the driver who starts a rideshare shift.

The driver takes a selfie at shift start, matched to the account photo, with liveness on.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Build and run

1. Start the document service on port 8082.
2. Run `dotnet run` and open the address the console shows.
3. Use flat, evenly lit photos of documents when you test.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

The document service returns raw JSON, not a wrapper. Check `errorCode` first.

## Full pipeline

I trimmed this down from the FaceOnLive [idv-agent](https://github.com/faceonlive/idv-agent); grab that if you want the complete version.

Happy to take fixes — open an issue if something looks off.
