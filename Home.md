## GOALS
As far as possible automate the following processes:
* Compare newly downloaded media files against a friend’s Trakt.tv watchlist
* If a match is found, add file to Handbrake watch folder (using symlinks if possible, to reduce file duplication)
* Schedule Handbrake to process the watch folder overnight, using a custom preset
* Remove files from watch folder after successful processing
* When friend’s USB stick is plugged in to unRAID server:
  * Move all files in root of USB to unRAID temp folder
  * Move all files in HandBrake output folder to USB folder “from handbrake”
  * Eject USB stick and send email notification

## BACKGROUND AND STRATEGIC FIT
This project is aiming to automate an existing manual workflow to convert and distribute new media files from an unRAID server to a friend’s USB stick. This is currently a primarily manual process, this project should make it as hands-off as possible. Because I'm lazy and dislike repetitive admin tasks.

## REQUIREMENTS
|#|User story title|User story description|Priority|Notes|Trello card|
|-|----------------|------------------------------------------------------|--------|----------|-----|
|1|Check download against trakt|As a user, I want the system to check newly downloaded media files against my friend's trakt watchlist, so mathces can be automatically identified|Must have| |https://trello.com/c/P7Nd0wzd|
|2|Add to Handbrake watch folder|As a user, I want matching trakt media files to be added to the HandBrake watch folder, so they can be converted to a smaller files size automatically.|Must have|Use symlinks with docker folder mapping considerations|https://trello.com/c/tEChy5ez|
|3|Scheduled HandBrake processing|As a user, I want HandBrake to convert all files in the watch folder overnight using settings to suit my friends requirements, so I don't have to manually start the processing.|Must have|Use custom preset: Mathias_MKV_720p30.json|https://trello.com/c/15QuU7DI|
|4|Auto-move to USB drive|As a user, I want to plug my USB drive into the server and automatically have all converted media files moved to it, so I don't have to manually manage files.|Should have|Move files to "from unRAID" folder|https://trello.com/c/dE6RdEoi|
|5|Auto-move from USB drive|As a user, I want all existing media files on the USB drive to be moved to a dedicated folder on the server when it's plugged in, so I don't have to manually manage files.|Should have|Exclude folder "from unRAID"|https://trello.com/c/obSj8GLG|
|6|File move notification|As a user, I want the system to unmount the USB drive and notify me when all files in the HandBrake output folder have been moved.|Should have| |https://trello.com/c/LoOjV8F1|

## ASSUMPTIONS
The automated workflow will run on a server using unRAID OS. Various dockers and plug-ins will be used and needs to be installed:
* NZBget docker (media downloader)
* NZBGet, CouchPotato or Sonarr scripts (to trigger script on successful download)
* HandBrake docker (media conversion)
* CA User Scripts plug-in (to run scripts on a schedule)
* UnAssigned devices plug-in (to mount storage devices outside the unRAID array and trigger scripts on mount events)
## In scope
* Configuration of CA User Scripts to schedule automatic HandBrake start/stop. This includes developing the scripts to run.
* Configuration of media download event trigger, including development of script to check items against trakt.tv and copy the file to the HandBrake watch folder
* Configuration of unAssigned Devices, including development of scripts to trigger file moves, notifications and unmounting of devices
* Documentation of system and processes

## Out of scope
* Installation and configuration of unRAID
* Installation and configuration of HandBrake, including presets and watch folder workflow
* Installation and configuration of NZBget or other media downloader, including automation using couchpotato etc.
* Installation of CA User Scripts
* Installation unAssigned Devices
