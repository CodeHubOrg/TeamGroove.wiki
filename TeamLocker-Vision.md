TeamLocker is an invitation-based, data-hosting service for sharing your structured data with friends.

```
% teamlocker 
Thanks for installing TeamLocker, the online structured data hosting service. Create new lockers
with the --new-locker option, upload files with the --upload-file option, and invite friends to
share lockers with the --invite option. If you want a summary of commands please use the --help
option. 

P.S. Your locker keys are stored in the folder ~/.config/teamlocker. Your data is only as secure 
as your keys, so never share them; they won't work on other machines anyway!

% teamlocker --new-locker 'Awesome Mix Tape (2)'
Locker "Awesome Mix Tape (2)" created. Nice!

% teamlocker --mkdir 'Drafts' --locker 'Awesome Mix Tape (2)'
Folder 'Drafts' created in locker "Awesome Mix Tape (2)". Lookin' good!

% teamlocker --upload mixtape.sqlite3 --to Drafts/MixTape1 --locker 'Awesome Mix Tape (2)'
New SQLITE3 file 'MixTape1' added to folder 'Drafts' in locker "Awesome Mix Tape (2)". Good job!

% teamlocker --invite funkhound@mail.com --valid-hours 48 --locker 'Awesome Mix Tape (2)' --verbose
Sending email to funkhound@mail.com ... sent. This invitation code is valid for 48 hours:
################################################################################
# TeamLocker invitation 
# 7B2274797065223A225465616D4C6F636B6572496E7669746174696F6E222C202256616C696455
# 6E74696C223A22323032322D30332D30313A31333A32343A3433222C22436F6465223A226B7375
# 636E686B62636B7574346236657436773733786977796269797577777579696777786777796720
# 72773634363737363435373634747572796734337274373467727975333767227D
################################################################################
```












