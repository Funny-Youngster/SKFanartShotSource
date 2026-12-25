# SKFanartShotSource

This archive brings together the artwork, prompts, and video takes for a series of Soul Knight fan projects. Use the model sheets to compare character designs, then follow a scene from its opening frame to the final shot. In the tea room, for example, you can track Swordmaster's hair clip, the position of her cup, and the direction of the afternoon light as the camera moves.

## Browse the demo

Open `main.html` in your browser with all eight asset folders beside it. The page reads the artwork, videos, and prompts directly from those folders. You can browse offline without installing anything or starting a server. When you have an internet connection, the page can also load typefaces from Google Fonts. [Open the demo](main.html)

- Select an image to see it at full size and read its filename. Use the arrow keys to move through the gallery and Escape to close it.
- In the cast section, choose the Knight Gang, the Tao Gang, or the group pictures. The Pantheon sheets appear beside their red carpet scene.
- Play the two takes in the tea room section to compare the wide view with the closer shot of Swordmaster. The dialogue link beside the comic opens the script.
- The prompt reader has four excerpts. **Copy** copies the selected excerpt, and **Full source** opens the complete file.

To get a local copy, download and extract the repository from GitHub, or run these commands and open `main.html` from the resulting folder.

```sh
git clone https://github.com/Funny-Youngster/SKFanartShotSource.git
cd SKFanartShotSource
```

## Current collection

The eight asset folders contain **78 files**.

- **42 character model sheets** include 27 for the Knight Gang, 10 for the Tao Gang, and 5 for the Pantheon of Three.
- **14 scene images** include three comic plates, seven frames from the tea room sequence, two Pantheon renders, the founding four selfie, and the confrontation among the ruins.
- **19 prompts and specifications** cover the scenes, characters, and group pictures. This count includes the guide to reading a scene and the JSON instructions for rebuilding its setting.
- **2 video takes** show alternate views of the tea room conversation.
- **1 dialogue transcript** contains Swordmaster and Lancer's conversation about Rogue.

The demo opens 63 files directly. You can browse all 56 images, play both videos, read the dialogue, and open four featured prompts. The other 15 prompts and specifications are in the folders below.

## Find the files

### Characters and the red carpet scene

- **Knight Gang.** The 27 sheets include the founding four, Trapmaster, Special Forces, and Astromancer. The Beheaded holds a frying pan in one hand and a ball of blue light in the other. [Knight Gang sheets](KnightGangRefs/) · [Rogue](KnightGangRefs/rogue_model_sheet.png) · [Trapmaster](KnightGangRefs/trapmaster_model_sheet.jpg) · [Special Forces](KnightGangRefs/special_forces_model_sheet.jpeg) · [The Beheaded](KnightGangRefs/the_beheaded_model_sheet.jpeg)

  Astromancer has long silver hair and wears a red coat with gold trim. The four standing views show a green star at the tip of the staff. Three portraits show the same motif on the blindfold. [Astromancer](KnightGangRefs/astromancer_model_sheet.jpg)

  Wizard wears a pointed brown hat and an ochre cape. Necromancer has curved horns and carries a staff topped with a skull. Both sheets show four standing views and three portraits. [Wizard](KnightGangRefs/wizard_model_sheet.jpg) · [Necromancer](KnightGangRefs/necromancer_model_sheet.jpg)

  Physicist wears glasses and a white lab coat. Arcane Knight wears dark armor and a purple cape, with gold wings on the helmet and a gold cobra on the staff. [Physicist](KnightGangRefs/physicist_model_sheet.jpg) · [Arcane Knight](KnightGangRefs/arcane_knight_model_sheet.jpg)

  Miner carries her pickaxe across one shoulder. Element Envoy's sheet shows the gold mask and pale hood from four angles. [Miner](KnightGangRefs/miner_model_sheet.jpeg) · [Element Envoy](KnightGangRefs/element_envoy_model_sheet.jpeg)

- **Tao Gang.** The 10 sheets include two versions each of Swordmaster, Lancer, and Yin Yang Adept. On her revised sheet, Swordmaster stands with her arms folded and her sword in a purple scabbard. Three portraits show her high ponytail from different angles. [Tao Gang sheets](TaoGang_ModelSheets/) · [Swordmaster](TaoGang_ModelSheets/sword_master_model_sheet.jpeg) · [Unarmed Swordmaster](TaoGang_ModelSheets/sword_master_model_sheet_unarmed.jpeg)

  Both Yin Yang Adept sheets show her Yang form. In the first, she stands with her arms at her sides. In the second, she raises a hand beside a floating paper charm. [Yang form](TaoGang_ModelSheets/yin_yang_adept_yang_version_model_sheet.jpeg) · [Yang form with charm](TaoGang_ModelSheets/yin_yang_adept_yang_version_model_sheet_2.jpg)

- **The Pantheon of Three.** The 11 files include five model sheets, four prompts, and two views of the hall. Costume Prince and Trickster have two sheets each, and Warliege has one. [Pantheon collection](the_pantheon_of_three/) · [Second Costume Prince sheet](the_pantheon_of_three/the_pantheon_of_three_model_sheets/costume_prince_model_sheet_2.jpeg)

  Trickster has blue eyes on the first sheet. On the second, one eye is gold and the other is blue, with a small star under each. The second sheet also shows her sword and scabbard separately. [First Trickster sheet](the_pantheon_of_three/the_pantheon_of_three_model_sheets/trickster_model_sheet.jpg) · [Second Trickster sheet](the_pantheon_of_three/the_pantheon_of_three_model_sheets/trickster_model_sheet_2.jpg)

  Each character has an XML reference prompt. A fourth prompt describes the spotlight walk in plain text. The entrance artwork shows Costume Prince in his frog suit walking between Warliege and Trickster. The other image shows the empty hall. [Spotlight walk prompt](the_pantheon_of_three/the_pantheon_of_three_prompt_library/the_pantheon_of_three_spotlight_walk_prompt_file.txt) · [Entrance artwork](the_pantheon_of_three/the_pantheon_of_three_scene_renders/the_pantheon_of_three_spotlight_entrance.jpeg)

### Comics and video

- **The Tao Gang meetup.** Three comic plates and three prompts follow the conversation over tea through Rogue's arrival with Airbender. The prompts specify the dialogue, who appears in each panel, and where the props belong. [Meetup comic files](tao_gang_meetup_comic_assets/)
- **Talk About the Rogue.** The 18 files include four opening frames, two transition frames, one closing frame, and two unused video takes. Six prompts cover the three segments. The transcript gives the dialogue, and two files explain how to read the setting from an image and rebuild it without the characters. [Tea room scene](scene_introduce_rogue_to_tao_gang/) · [Segment prompts](scene_introduce_rogue_to_tao_gang/scene_prompt_modules/) · [Dialogue](scene_introduce_rogue_to_tao_gang/scene_dialogue_text/dialogue.txt)

  Take 1A shows Swordmaster and Lancer across the tea table. Take 1B, previously labeled 1C, follows Swordmaster as she lifts her cup. Both run about ten seconds. [Take 1A](scene_introduce_rogue_to_tao_gang/scene_video_materials/conversation_about_rogue_unused_v1a.mp4) · [Take 1B](scene_introduce_rogue_to_tao_gang/scene_video_materials/conversation_about_rogue_unused_v1b.mp4)

- **No Discord, No Concord.** The two files are a setting image and a prompt for a sequence lasting seven to eight seconds. It stages Rogue and Airbender among the pyramids and gives camera directions for each shot. [Ruins scene files](no_discord_no_concord_assets/)

### Group pictures

- **The founding four.** Knight, Rogue, Wizard, and Assassin stand shoulder to shoulder in that order from left to right. The XML prompt asks one of them to take the picture at arm's length in a bare room. [Founding four files](knight-gang-selfie-assets/) · [Group portrait](knight-gang-selfie-assets/knight-gang-selfie-images/knight-gang-founding-four-selfie.jpg) · [Selfie prompt](knight-gang-selfie-assets/knight-gang-selfie-prompts/knight-gang-founding-four-selfie-prompt.xml)
- **The Tao Gang selfie.** Two files give the same group selfie instructions in XML and JSON. They call for seven character sheets and describe how to arrange the group and keep the camera outside the frame. [Tao Gang selfie prompts](selfie_prompt_modules/)

## Make or contribute a shot

1. Choose a model sheet for each character and attach it to the prompt. If a character has two sheets, pick the version you want to use throughout the sequence.
2. Choose a prompt from the scene folder. For the tea room conversation, start with the opening frame and use the prompt for the segment you want to make.
3. When you continue a scene, use the preceding frame to match the camera angle, light, costumes, and props. For example, Swordmaster keeps the cup in the same hand while her sword rests against the bench.
4. When adding a character, include a sheet that shows the design from several angles. Keep related files together, name the folder for the cast or scene, and describe the change in your commit. If you rename a file, update its links in the README and the demo, including the thumbnail, full image, and filename shown in the gallery.

## Credits

Funny Youngster and LostInHustle maintain the archive. [Funny Youngster on GitHub](https://github.com/Funny-Youngster) · [LostInHustle on GitHub](https://github.com/LostInHustle)

Soul Knight is a trademark of ChillyRoom. Fans maintain this project independently of the studio.
