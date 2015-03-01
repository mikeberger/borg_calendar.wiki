While investigating a user question, I discovered a flaw in the ical4j-connector that Borg uses to talk to a caldav server. This resulted in a major bug fix that involves changes to the ical4j-connector API, the Borg appointment database, and lots of the caldav code.

Each caldav object has a unique id - UID - to identify itself. ical4j-connector assumes that the URL for a caldav object will always be of the form: `<server base path>/<uid>.ics`

However, the client calendar apps can create objects with unrelated UIDs and URLs. Most don't, but when you encounter one that does, it breaks ical4j-connector (and Borg) badly.

Some examples:

* BORG `UID=3@BORGA-1425232956056 URL=3@BORGA-1425232956056.ics`
* Thunderbird/Lightning `UID=8321f9d7-5850-42c6-8568-b94a3f27dbae URL=8321f9d7-5850-42c6-8568-b94a3f27dbae.ics`
* Caldav-Sync (Android) `UID=ce16b1ab-5260-4120-9c16-01da49be2d62 URL=ce16b1ab-5260-4120-9c16-01da49be2d62.ics`
* owncloud 7.0 UI `UID=21a5f5a0dd URL=owncloud-79d5972b268e23190eec54a1f7db788a.ics` **(uh-oh)**

Borg has been changed to save the URL for each appointment. Borg is now incompatible with the official versions of ical4j-connector and now requires a custom version that treats the caldav URL separately from UID.

If you check out Borg from git, it will not build. You will need to first check out ical4j-connector from https://github.com/mikeberger/ical4j-connector.git and to a maven clean install with it.
