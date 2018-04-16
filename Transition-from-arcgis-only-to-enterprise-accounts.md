* For each arcgis-only, non-admin account, create enterprise account 
* _Create mapping between arcgis and enterprise accounts. Were arcgis accounts created for users based on their enterprise usernames? Was it a free-for-all? Are there usernames with underscores involved which will be problematic?_
* Reassign group ownership
* _Order is important, as you don’t want to lose sharing settings! (Add new to group, remove old from group…)_
* Reassign content ownership
* Disable arcgis-only account 
_* Deleting accounts is more complex, as you have to _
_* revoke entitlement [bug in Python API right now…]_
_* disable Esri access_
* Implementation strategy
_* Transition takes time_
_* Do it all at once (in combination with scheduled system downtime)_
_* Communicate to user: downtime, switch in login workflow/credentials_
