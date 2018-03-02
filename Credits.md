[The best practices here are dependent on Esri providing a sufficient number of credits to organizations. What can Esri say here on record?]
Set it high enough that you do not have to worry about managing it for most users.
Set it the same for all users so that you do not have to worry about managing it specifically
Exception, maybe you have some extreme use-case where someone has to purchase their own credits. Hard to avoid manual management there, however, you may still want to use quotas to keep them from accidently using up their purchase credits.
Set it in combination with automatically provisioning new users using Enterprise logins
Each semester, reset all users to the credit quota value en masse. Can do this via AGOL interface (Organization → Credits → Manage Budget → Roles → Publisher → 5000
Handling Quota Exceeded Notifications
User gets email with admin contact info
Admins get email
[Verify details of what happens…]
Do some detective work to see what they were up to, Organization → View Status → User
Some examples
Next, proactively contact user to offer assistance in finding a better way to do things, or maybe alternatives, or, if they might have a realistic need, to enter in to a discussion on how to get them more credits. For example:
Geocode using slightly older, US/Canada-only, Business Analyst data, rather than Esri World Geocoder from AGOL.
Perform analysis using non-AGOL resources, i.e., your own Portal/ArcGIS Enterprise infrastructure
