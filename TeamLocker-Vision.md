TeamLocker is an invitation-based, data-hosting service for sharing your structured data with friends.

```
% teamlocker 
Thanks for installing TeamLocker, the online structured data hosting service. Create new lockers
with the --new-locker option, upload files with the --upload-file option, and invite friends to
share lockers with the --invite option. If you want a summary of commands please use the --help
option. 

P.S. Your locker keys are stored in the folder ~/.config/teamlocker. Your data is only as secure 
as your keys, so never share them; they won't work on other machines anyway!

% teamlocker --new-locker 'Awesome Mix Tape (Vol 1)'
Locker "Awesome Mix Tape (Vol 1)" created. Nice!

% teamlocker --mkdir 'Drafts' --locker 'Awesome Mix Tape (Vol 1)'
Folder 'Drafts' created in locker "Awesome Mix Tape (Vol 1)". Lookin' good!

% teamlocker --upload mixtape.sqlite3 --to Drafts/MixTape1 --locker 'Awesome Mix Tape (Vol 1)'
New SQLITE3 file 'MixTape1' added to folder 'Drafts' in locker "Awesome Mix Tape (Vol 1)". Good job!

% teamlocker --invite funkhound@mail.com --valid-hours 48 --locker 'Awesome Mix Tape (Vol 1)' --verbose
Sending email to funkhound@mail.com ... sent. This invitation code is valid for 48 hours:
################################################################################
# TeamLocker invitation 
# 7B2274797065223A225465616D4C6F636B6572496E7669746174696F6E222C202256616C696455
# 6E74696C223A22323032322D30332D30313A31333A32343A3433222C22436F6465223A226B7375
# 636E686B62636B7574346236657436773733786977796269797577777579696777786777796720
# 72773634363737363435373634747572796734337274373467727975333767227D
################################################################################

% teamlocker --method=execute --argument='SELECT * FROM playlist' --file='Drafts/MixTape1' --locker='Awesome Mix Tape (Vol 1)'
[
    { "title": "Come and get your love", "at": "00:00" },
    { "title": "I want you back", "at": "03:31" },
    { "title": "Spirit in the sky", "at": "06:29" },
    { "title": "Hooked on a feeling", "at": "10:31" },
    { "title": "Escape (The Pina Colada Song)", "at": "13:25" },
    { "title": "O-o-h Child", "at": "17:37" },
    { "title": "Ain't No Mountain High Enough", "at": "20:51" },
    { "title": "I'm Not In Love", "at": "23:18" },
    { "title": "Fooled Around And Fell In Love", "at": "29:17" },
    { "title": "Go All the Way", "at": "32:17" },
    { "title": "Moonage Daydream", "at": "35:19" },
    { "title": "Cherry bomb", "at": "40:19" },
    { "title": "Wham Bam Shang-A-Lang", "at": "42:39" },
    { "title": "Fox on the run", "at": "46:13" },
    { "title": "Mr. Blue Sky", "at": "49:38" }
]
```
