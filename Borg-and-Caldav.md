Here's what's working and how to set it up....

I have it working with the free Baikal CALDAV server. I have not tried it with any others.

_**UPDATE 11/27/14 - I am now using OwnCloud as the Caldav server. Owncloud contains a SabreDAV server. My webhosting provides an automatic install of Owncloud - which is much easier than manually installing Baikal. **_


1. Install Baikal on your web server. (http://baikal-server.com/). The "flat" package installs easily - even on shared hosting! 

1. Add a user in Baikal via the Baikal admin UI.

1. Get BORG 1.8.1 or later

1. Backup any data you have before proceeding. 

1. In the BORG Ical Options, set:

    * Years to export - to limit the amount of data synced to CALDAV. I sync 2 years (out of the 14 I have in BORG)
    * Check the option to Export Todos as VTODO Objects
    * Fill in all CALDAV options.
    * Server is just your server name, not a URL.
    * Base Path is the root path for Baikal - wherever you installed it. So, if you installed Baikal under /baikal, then the path is /baikal.
    * User is from step 2.
    * CALDAV Calendar should be "default".
    * The second calendar for Todos can be anything or blank if you don't want this.
    * Principal path is the path to query principals. For Baikal this is /cal.php/principals.
    * User path is the path to find calendars. For Baikal it is /cal.php/calendars.
    * The Principal and User paths vary for other CALDAV server types. If you need these paths for a particular server, then email me and I can try to find them.

1. Set the Proxy on the Misc options tab if you are behind a proxy (unlikely)

1. Choose Ical->CALDAV->CALDAV Overwrite to send all appointments and todos to CALDAV. This creat8s the default and todo calendars on CALDAV.

1. As appointments change on either BORG or in CALDAV - do Ical->CALDAV->CALDAV Sync to sync with CALDAV. I do not have a periodic sync. You need to sync manually.

And now the point of all this - sync other calendars:

For Thunderbird with the Lightning Add-On:

Add a new network calendar in Lightning with type CALDAV and location: Example: http://<your server>/baikal/cal.php/calendars/<your username>/default

To see todos on the calendar, from the menu, set View->Calendar->Current View->Tasks in View.

For Android:

You'll need an app to sync the default android calendar with CALDAV. I use CALDAV sync: https://play.google.com/store/apps/details?id=org.dmfs.caldav.lib&hl=en

In CALDAV sync, add a new sync account with URL  http://<your server>/baikal/cal.php/calendars/<your username>. (example) CALDAV sync should find both the default and todos calendars. Sync both of them.

Android does not understand TODOS!!!! It cannot see the todos on your default calendar. If you sync both calendars, then both appointments (from the default calendar) and todos (these are actually appointments on the todos calendar) will show up on your Android Calendar. However, the todos cannot be edited from the Android calendar. CALDAV Sync comes with a Task app. The Task app is primitive, but it can edit the todos/tasks from Android and sync the changes.

For a web client:

I installed caldavzap (http://www.inf-it.com/open-source/clients/caldavzap/) on my web server. It is allows you to see/edit your appointments and todos. Some configuration is required. Email me for info (i_flem@users.sourceforge.net).

You can sync all of the above calendars 2-ways with Borg!!

Actually, if you don't need all of features in Borg, you can get along just fine with Lightning, Caldavzap, and Android.

_**11/27 - Owncloud comes with calendar and task apps, so caldavzap is not needed. The unique settings for owncloud are:**_

Principal Path: remote.php/caldav/principals

User Path: remote.php/caldav/calendars