# SKFanartShotSource

This is a collection of model sheets, comic panels, scene references, video takes, and prompts for Soul Knight fan productions. The sheets show how each character looks. The scene files show how the artists carry details such as Swordmaster's hair clip, the position of a teacup, or the direction of the afternoon light from one shot to the next.

## Browse the demo

Open `main.html` in your browser with all eight asset folders beside it. The page reads the artwork, videos, and prompts directly from those folders. You can browse offline without installing anything or starting a server. When you have an internet connection, the page can also load typefaces from Google Fonts. [Open the demo](main.html)

- Select an image to see it at full size and read its filename. Use the arrow keys to move through the gallery and Escape to close it.
- In the cast section, choose the Knight Gang, the Tao Gang, or the group pictures. The Pantheon sheets appear beside their red carpet scene.
- The tea room section has four playable takes. The dialogue link beside the comic opens the script.
- The prompt reader has four excerpts. **Copy** copies the selected excerpt, and **Full source** opens the complete file.

To get a local copy, download and extract the repository from GitHub, or run these commands and open `main.html` from the resulting folder.

```sh
git clone https://github.com/Funny-Youngster/SKFanartShotSource.git
cd SKFanartShotSource
```

## Current collection

The eight asset folders contain **77 files**.

- **39 character model sheets** cover the Knight Gang, the Tao Gang, and the Pantheon of Three.
- **14 scene images** include three comic plates, seven frames from the tea room sequence, two Pantheon renders, the founding four selfie, and the confrontation among the ruins.
- **19 prompts and specifications** cover the scenes, characters, and group pictures. This count includes the guide to reading a scene and the JSON instructions for rebuilding its setting.
- **4 video takes** show alternate versions of the tea room conversation.
- **1 dialogue transcript** contains Swordmaster and Lancer's conversation about Rogue.

The demo opens 62 of these files directly. That covers all 53 images, all four videos, the transcript, and four featured prompt files. The other 15 prompts and specifications are in the folders below.

## Find the files

### Characters and the red carpet scene

- **Knight Gang.** The 24 sheets include the founding four, Trapmaster, Special Forces, and The Beheaded. Rogue's current sheet is in this collection. [Knight Gang sheets](KnightGangRefs/) · [Rogue](KnightGangRefs/rogue_model_sheet.png) · [Trapmaster](KnightGangRefs/trapmaster_model_sheet.jpg) · [Special Forces](KnightGangRefs/special_forces_model_sheet.jpeg) · [The Beheaded](KnightGangRefs/the_beheaded_model_sheet.jpeg)

  Miner now carries her pickaxe across one shoulder. Element Envoy's revised sheet shows the gold mask and pale hood from four angles. [Miner](KnightGangRefs/miner_model_sheet.jpeg) · [Element Envoy](KnightGangRefs/element_envoy_model_sheet.jpeg)

- **Tao Gang.** The 10 sheets include Swordmaster with and without her sword, two versions of Lancer, and two sheets for Yin Yang Adept's Yang form. In the first Yang sheet she stands with her arms at her sides. In the second she raises a hand beside a floating paper charm. [Tao Gang sheets](TaoGang_ModelSheets/) · [Swordmaster](TaoGang_ModelSheets/sword_master_model_sheet.jpeg) · [Yang form](TaoGang_ModelSheets/yin_yang_adept_yang_version_model_sheet.jpeg) · [Yang form with charm](TaoGang_ModelSheets/yin_yang_adept_yang_version_model_sheet_2.jpg)
- **The Pantheon of Three.** This folder holds 11 files. Costume Prince and Trickster have two sheets each, and Warliege has one. Each character has an XML reference prompt. The fourth prompt describes the spotlight walk in plain text. The two renders show the trio entering the hall and the hall on its own. [Pantheon collection](the_pantheon_of_three/) · [Second Costume Prince sheet](the_pantheon_of_three/the_pantheon_of_three_model_sheets/costume_prince_model_sheet_2.jpeg) · [Spotlight walk prompt](the_pantheon_of_three/the_pantheon_of_three_prompt_library/the_pantheon_of_three_spotlight_walk_prompt_file.txt) · [Entrance artwork](the_pantheon_of_three/the_pantheon_of_three_scene_renders/the_pantheon_of_three_spotlight_entrance.jpeg)

### Comics and video

- **The Tao Gang meetup.** Three comic plates and three prompts follow the conversation over tea through Rogue's arrival with Airbender. The prompts specify the dialogue, who appears in each panel, and where the props belong. [Meetup comic files](tao_gang_meetup_comic_assets/)
- **Talk About the Rogue.** The 20 files include four opening frames, two transition frames, one closing frame, six prompts for three segments, four unused video takes, and the dialogue transcript. The remaining two files describe how to read the setting from an image and rebuild it without the characters. [Tea room scene](scene_introduce_rogue_to_tao_gang/) · [Segment prompts](scene_introduce_rogue_to_tao_gang/scene_prompt_modules/) · [Dialogue](scene_introduce_rogue_to_tao_gang/scene_dialogue_text/dialogue.txt)
- **No Discord, No Concord.** The two files are a setting image and a prompt for a sequence lasting seven to eight seconds. It stages Rogue and Airbender among the pyramids and gives camera directions for each shot. [Ruins scene files](no_discord_no_concord_assets/)

### Group pictures

- **The founding four.** The two files are a group portrait of Knight, Rogue, Wizard, and Assassin and the XML prompt for their selfie. [Founding four files](knight-gang-selfie-assets/)
- **The Tao Gang selfie.** Two files give the same group selfie instructions in XML and JSON. They call for seven character sheets and describe how to arrange the group and keep the camera outside the frame. [Tao Gang selfie prompts](selfie_prompt_modules/)

## Make or contribute a shot

1. Choose a model sheet for each character and attach it to the prompt. If a character has two sheets, pick the version you want to use throughout the sequence.
2. Choose a prompt from the scene folder. For the tea room conversation, start with the opening frame and use the prompt for the segment you want to make.
3. When you continue a scene, use the preceding frame to match the camera angle, light, costumes, and props. For example, Swordmaster keeps the cup in the same hand while her sword rests against the bench.
4. When adding a character, include a sheet that shows the design from several angles. Keep related files together, name the folder for the cast or scene, and describe the change in your commit. If a filename changes, update its references in the demo.

## Credits

Funny Youngster and LostInHustle maintain the archive. [Funny Youngster on GitHub](https://github.com/Funny-Youngster) · [LostInHustle on GitHub](https://github.com/LostInHustle)

Soul Knight is a trademark of ChillyRoom. Fans maintain this project independently of the studio.
