The SDK requires several permissions to work properly. Here is the list of all permission and why it needs them:

#### android.permission.INTERNET
To access the SchedJoules API and to download the calendar data.

#### com.android.vending.BILLING
To make in-app purchases and get the list of products that have been purchased by the user.

#### android.permission.GET_ACCOUNTS
To get the list of existing accounts. The app needs to check if the app account already exists. If that's not the case it will be created.

#### android.permission.USE_CREDENTIALS
To request an auth-token from our own authenticator. At present we only receive an anonymous auth-token (an auth-token that doesn't carry any authorization details) from the authenticator because there is no authentication required, but that might change in future.
We don't request auth-tokens from other accounts.

#### android.permission.MANAGE_ACCOUNTS
To create an account for the app. The app needs to create an account to assign it to the calendars, otherwise the calendars would be removed.

#### android.permission.AUTHENTICATE_ACCOUNTS
To act as an authenticator. This is required if an app needs to maintain its own account type (which we do, since we create calendars).

#### android.permission.WRITE_SETTINGS
TBD, we probably can drop this one, needs testing. It was added, because the Sample Sync Adapter provided by Google has it.

#### android.permission.READ_CALENDAR
To read the events that have been synced yet. This is required to not sync any event twice or more often.

#### android.permission.WRITE_CALENDAR
To create, update and remove calendar events.

#### android.permission.READ_SYNC_STATS
To retrieve information about currently running syncs. At present we don't make use of it, but that might change in future releases.

#### android.permission.READ_SYNC_SETTINGS
To check if sync is enabled for the app account.

#### android.permission.WRITE_SYNC_SETTINGS
To enable calendar sync for the app account (that's done when the account is created).

#### android.permission.RECEIVE_BOOT_COMPLETED
To check if the account is still present after booting and recreate it if necessary. This is a workaround for [Android Issue 34880](http://code.google.com/p/android/issues/detail?id=34880).

#### android.permission.ACCESS_NETWORK_STATE
To check if a network connection is available before trying to sync.