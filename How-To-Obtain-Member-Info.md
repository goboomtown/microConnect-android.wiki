For chat to work, microConnect-android requires you specify the member information of the Boomtown Customer providing your app.  Specifically you'll need to set the membersId/membersLocationId/membersUserId values in your Android application.  These values are predetermined and can be obtained from the [Boomtown Relay website](http://relay.goboomtown.com).  To obtain the membersId/membersLocationId/membersUserId:

1. Log onto the Boomtown Relay website ([https://relay.goboomtown.com](https://relay.goboomtown.com)).
1. Click "Orgs" in the left menu.
1. Find your organization in the list.<br>![search for Org in Relay website](https://github.com/goboomtown/microConnect-android/raw/master/dist/images/Relay%20Orgs%20Profiles%20Search.png)
1. Double-click your org. to show the "Edit Partner" panel.
1. Click Customers along the top of the Edit Partner window.<br>![view Customers related to an Org](https://github.com/goboomtown/microConnect-android/raw/master/dist/images/Relay%20Orgs%20Profiles%20Customers.png)
1. Find and double-click the appropriate Customer from the list.  The "Edit Customer" panel will appear.
1. In the Edit Customer panel, the Id field of the Member Info section contains the value to use for BTConnectHelpButton#membersId.<br>![](https://github.com/goboomtown/microConnect-android/raw/master/dist/images/Relay%20Orgs%20Profiles%20Customers%20Profile.png)
1. Click Locations along the top of the Edit Customer panel.<br>![customer locations list in Relay](https://github.com/goboomtown/microConnect-android/raw/master/dist/images/Relay%20Orgs%20Profiles%20Customers%20Locations.png)
1. Find and double-click the appropriate location for the user of your app.  The "Edit Customer Location" panel will appear.
1. In the Edit Customer Location panel, the Id field of the Location Information section contains the value to use for BTConnectHelpButton#membersLocationId.<br>![edit customer location in Relay](https://github.com/goboomtown/microConnect-android/raw/master/dist/images/Relay%20Orgs%20Profiles%20Customers%20Locations%20Edit.png)
1. Click Discard & Close in the lower right to return to the Edit Customer panel.
1. Click Users along the top of the Edit Customer window.<br>![](https://github.com/goboomtown/microConnect-android/raw/master/dist/images/Relay%20Orgs%20Profiles%20Customers%20Users.png)
1. Find and double-click the user of your app.  The "Edit Customer User" panel will appear.
1. In the Edit Customer User panel, the Id field of the Customer User Info section contains the value to use for BTConnectHelpButton#membersUsersId.<br>![](https://github.com/goboomtown/microConnect-android/raw/master/dist/images/Relay%20Orgs%20Profiles%20Customers%20Users%20Edit.png)
