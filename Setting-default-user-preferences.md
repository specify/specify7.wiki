Specify 7.7.0 added user preferences menu.

Each preference item has some default value.

It may become desirable to set custom defaults for new and existing users.

Instructions:

1. Set desired preferences for your user
2. Open the App Resources page
3. Find a resource called `UserPreferences` under your user in the current collection.
4. Copy the content of the file.
5. Create a new app resource called `DefaultUserPreferences`. You can create it at any level (Institution, Collection, User, ...) which would influence its scope.
6. Paste the content copied in step 4 into the resource file created in step 5.
7. Save changes.
8. Reload the page.

Default value only influences what preference value is used if user did not explicitly set a different value.

If you would like to change preferences for a specific user, either sign in as that user and go into their "User Preferences" panel, or edit the `UserPreferences` app resource file that is associated with that user.



