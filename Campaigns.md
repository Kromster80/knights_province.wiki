### How to create a campaign that appears in the campaigns list

#### Basic steps

 * Browse to the folder "campaigns" under your Knights Province folder
 * Create a new folder with the name of your campaign, for example `Knights Province\campaigns\My Cool Campaign`
 * Run `CampaignBuilder.exe` from the main Knights Province folder

* * *
Below text needs updating ..

 * Enter a 3 letter short name for your campaign
 * Click Load Picture and select an image for the map background on the briefing screen
 * Set the map count
 * Select each mission and drag the flag to the correct location on the map. You can also add nodes which are shown as dots on the map, choose briefing text position.
 * Click Save and save it as info.cmp under your campaign folder, for example `campaigns\My Cool Campaign\info.cmp`. This will also save images.rxx which contains the map background image.
 * Create a file text.eng.libx under your campaign folder, for example `campaigns\My Cool Campaign\text.eng.libx`. Open it in a text editor and enter the required text (look at the original campaigns for the file format, 0 is the title, 1 is the mission shortcode, 10 and onwards is mission briefings)
 * For each mission of your campaign, create a folder under your campaign folder using your 3 letter short code and 2 digit mission number, for example `campaigns\My Cool Campaign\MYC01`.
 * In each mission folder put the .map and .dat files for your mission, for example `campaigns\My Cool Campaign\MYC01\MYC01.map`

If you are unsure look at the original campaigns and make sure you have the same folder structure.

#### Optional steps

##### Translations 
Run `TranslationManager.exe` from the main Knights Province folder and select your campaign text file, for example `campaigns\My Cool Campaign\text.eng.libx`. Enter translations for your campaign in the appropriate boxes and click save. Languages which do not have a translation will use English instead.
##### Audio
Place the mission briefing audio as MP3 files in each mission folder, for example `campaigns\My Cool Campaign\MYC01\MYC01.eng.mp3`. You can provide the audio in any language by using the appropriate language code instead of eng.