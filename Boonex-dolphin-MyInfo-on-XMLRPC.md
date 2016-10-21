#New feature development
As you are aware not all functionalities are already implemented.
Today I will start with the My Info screens skinning and code on Kodi
The MyInfo template is used for My personal Info and the Info of Friends
***
HOME --> Friends --> Friendslist --> Friends (Member Detail)<BR>
HOME --> My Info --> MemberDetail

As in the picture below

![](https://github.com/KodiFun/KodiFun/blob/master/Screenshots/script.demoboonex.com/Friends_Selectionscreen.JPG?raw=true)

## Possible XMLRPC Calls
### DolphinGetMethods dolphin.getUserInfo($sUser, $sPwd, $sNick, $sLang)<BR>(We will need this for MyInfo)
returns:
11:37:12 T:24652  NOTICE: KodiFun MyInfo{'status': '', 'city': 'Hobart', 'thumb': 'http://demo.boonex.com/m/photos/get_image/thumb/f002147b440a613ed3a54ea77d046cb3.jpg', 'title': 'Platypus', 'country': 'Australia', 'age': '25', 'user_location': 'Hobart, Australia ', 'user_friend': '1', 'user_info': ' ', 'countPhotos': '21', 'countFriends': '1', 'sex': 'male', 'user_title': 'Platypus', 'countVideos': '0', 'countSounds': '0'}



### DolphinGetMethods dolphin.getUserInfo2($sUser, $sPwd, $sNick, $sLang)
returns:
13:22:45 T:15776  NOTICE: KodiFun MyInfo{'info': {'status': '', 'city': 'Hobart', 'thumb': 'http://demo.boonex.com/m/photos/get_image/thumb/f002147b440a613ed3a54ea77d046cb3.jpg', 'title': 'Platypus', 'country': 'Australia', 'age': '25', 'user_location': 'Hobart, Australia ', 'user_friend': '1', 'user_info': ' ', 'sex': 'male', 'user_title': 'Platypus'}, 'menu': [{'title': 'Profile Info', 'bubble': '', 'page': 'profile', 'active': '1', 'action_data': '', 'action': '5', 'order': '1', 'type': 'system', 'id': '6', 'icon': ''}, {'title': 'Contact', 'bubble': '', 'page': 'profile', 'active': '1', 'action_data': '', 'action': '3', 'order': '2', 'type': 'system', 'id': '7', 'icon': ''}, {'title': 'Friends', 'bubble': '1', 'page': 'profile', 'active': '1', 'action_data': '', 'action': '4', 'order': '3', 'type': 'system', 'id': '8', 'icon': ''}, {'title': 'Photos', 'bubble': '21', 'page': 'profile', 'active': '1', 'action_data': '', 'action': '7', 'order': '4', 'type': 'bx_photos', 'id': '10', 'icon': ''}, {'title': 'Sounds', 'bubble': '0', 'page': 'profile', 'active': '1', 'action_data': '', 'action': '9', 'order': '5', 'type': 'bx_sounds', 'id': '13', 'icon': ''}, {'title': 'Videos', 'bubble': '0', 'page': 'profile', 'active': '1', 'action_data': '', 'action': '8', 'order': '7', 'type': 'bx_videos', 'id': '17', 'icon': ''}, {'title': 'Blog', 'bubble': '0', 'page': 'profile', 'active': '1', 'action_data': 'http://demo.boonex.com/xmlrpc/r.php?url=modules%2Fboonex%2Fblogs%2Fblogs.php%3Faction%3Dmobile%26mode%3Duser%26id%3D23&user=Kangaroo&pwd=ac2f195b1969c34c7389b60569a74f1ed2ea98d8', 'action': '100', 'order': '8', 'type': 'bx_blogs', 'id': '21', 'icon': ''}, {'title': 'Location', 'bubble': '', 'page': 'profile', 'active': '1', 'action_data': '', 'action': '2', 'order': '9', 'type': 'bx_wmap', 'id': '24', 'icon': ''}]}



### DolphinGetMethods dolphin.getUserInfoExtra($sUser, $sPwd, $sNick, $sLang)<BR>(We will need this for MyInfo)
returns:
14:16:04 T:26024  NOTICE: KodiFun DolphinGetMyInfo[{'Info': [{'Caption': 'Full Name', 'Type': 'text', 'Value1': 'Lumholtz Tree Kangaroo'}, {'Caption': 'Gender', 'Type': 'select_one', 'Value1': 'Man'}, {'Caption': 'Age', 'Type': 'system', 'Value1': '35'}, {'Caption': 'Country', 'Type': 'select_one', 'Value1': ' Australia'}, {'Caption': 'City', 'Type': 'text', 'Value1': 'Mareeba'}, {'Caption': 'Looking For', 'Type': 'select_set', 'Value1': 'Man, Woman'}], 'Title': 'General Info'}, {'Info': [{'Caption': 'Relationship Status', 'Type': 'select_one', 'Value1': 'Single'}], 'Title': 'Additional information'}, {'Info': [{'Caption': 'E-mail', 'Type': 'text', 'Value1': 'kangaroo@rain.forest'}, {'Caption': 'Membership', 'Type': 'text', 'Value1': 'Standard'}, {'Caption': 'Status', 'Type': 'text', 'Value1': 'Active'}], 'Title': 'Account Info'}]




## Final result from skinning and coding

![](https://github.com/KodiFun/KodiFun/blob/master/Screenshots/script.demoboonex.com/MyInfo.jpg?raw=true)