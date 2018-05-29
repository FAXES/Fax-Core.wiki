Welcome to the setup guide for Fax Core. Please follow these carefully as there is vital information.

**1.**
Download the Fax-Core zip or rar file from here, the FiveM forums or my scripts site.

**2.**
Place the Fax-Core folder inside your resources folder as if it's a normal resource.

**3** place the perms.cfg into your server-data folder where your `server.cfg` is contained. This file has all the ace permissions for the script to function. In your **server.cfg** add the following line into it; `exec perms.cfg`
**DO NOT** add `start Fax-Core` into your server.cfg, it's in the perms.cfg.

**4** 
Start your server. If you get any errors in the server console please READ IT and follow your steps.

## Configuring:

**5**
To add users to your permissions place the Steam Hex ID in the perms.cfg replacing the fake ID's that are there.
`add_principal identifier.steam:1100001142BFEB2 Fax.owner` - This adds someone to the owner rank.


**6**To add blacklisted vehicles, peds and weapons in the resource itself view config.lua. In there is a commented out section read it! and add whatever into your area, make sure it's formatted correctly. There is no need to ever edit any files in the resource except the config.lua!


**7**

More documentation coming out. Highlight and setup videos can be found in the FiveM forums post.
