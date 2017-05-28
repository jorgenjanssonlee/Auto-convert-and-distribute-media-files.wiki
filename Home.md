## GOALS
* Compare newly downloaded media files against a friend’s Trakt.tv watchlist
* If a match is found, add file to Handbrake watch folder (using symlinks if possible, to reduce file duplication)
* Schedule Handbrake to process the watch folder overnight, using a custom preset
* Remove files from watch folder after successful processing
* When friend’s USB stick is plugged in to unRAID server:
  * Move all files in root of USB to unRAID temp folder
  * Move all files in HandBrake output folder to USB folder “from handbrake”
  * Eject USB stick and send email notification

## BACKGROUND AND STRATEGIC FIT
This project is aiming to automate an existing manual workflow to convert and distribute new media files from an unRAID server to a friend’s USB stick. This is currently a primarily manual process, this project should make it as hands-off as possible. Because I'm lazy.

## REQUIREMENTS
|#|User story title|User story description|Priority|Notes|
|-|----------------|----------------------|--------|-----|
|1|Check trakt and add to HandBrake|As a user, I want newly downloaded movies that are also on my friend's trakt wathclist to be added to the HandBrake watch folder, so they can be converted to a smaller file size|Must have| |
|2|Scheduled HandBrake processing|As a user, I want HandBrake to convert all files in the watch folder overnight using settings to suit my friends requirements.|Must have|Use custom preset: Mathias_MKV_720p30.json |



## ASSUMPTIONS
The automated workflow will run on a server using unRAID OS. Various dockers and plug-ins will be used and needs to be installed:
* NZBget docker (media downloader)
* PostProcess scripts (to trigger script on successful download)
* HandBrake docker (media conversion)
* CA User Scripts plug-in (to run scripts on a schedule)
* UnAssigned devices plug-in (to mount storage devices outside the unRAID array and trigger scripts on mount events)
# In scope
* Configuration of CA User Scripts to schedule automatic HandBrake start/stop. This includes developing the scripts to run.
* Configuration of NZBget post process event, including development of script to check items against trakt.tv and copy the file to the HandBrake watch folder
* Configuration of unAssigned Devices, including development of scripts to trigger file copies and unmounting of devices
* Documentation of system and processes

## Out of scope
* Installation and configuration of unRAID
* Installation and configuration of HandBrake, including presets and watch folder workflow
* Installation and configuration of NZBget or other media downloader, including automation using couchpotato etc.
* Installation of CA User Scripts
* Installation unAssigned Devices
