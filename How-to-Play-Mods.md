## Modding
https://github.com/fgsfdsfgs/perfect_dark/wiki/Modding

## Mod List
Artifacts link changes with each update and I would delete the old version.  
Download expires in 90 days by GitHub. If it has expired, you will need to build it yourself.

- Carrington Institute Multi Mod
  - [Artifacts (port)](https://github.com/jonaeru/perfect_dark/actions/runs/9263620852)
/ [Artifacts (port-net)](https://github.com/jonaeru/perfect_dark/actions/runs/9263649719)
/ [Source Code](https://github.com/jonaeru/perfect_dark/pull/9/files)
- Perfect Dark Plus Mod
  - [Artifacts (port)](https://github.com/jonaeru/perfect_dark/actions/runs/11106643120)
/ [Artifacts (port-net)](https://github.com/jonaeru/perfect_dark/actions/runs/11106745798)
/ [Source Code](https://github.com/jonaeru/perfect_dark/pull/1/files)
- GoldenEye X 5e Multi Mod
  - [Artifacts (port)](https://github.com/jonaeru/perfect_dark/actions/runs/12014819013)
/ [Artifacts (port-net)](https://github.com/jonaeru/perfect_dark/actions/runs/11093562862)
/ [Source Code](https://github.com/jonaeru/perfect_dark/pull/22/files)
- Kakariko Village Mod
  - [Artifacts (port)](https://github.com/jonaeru/perfect_dark/actions/runs/10299802233)
/ ~Artifacts (port-net)~
/ [Source Code](https://github.com/jonaeru/perfect_dark/pull/13/files)
- All Solos in Multi Mod
  - ~Artifacts (port)~
/ ~Artifacts (port-net)~
/ [Source Code](https://github.com/jonaeru/perfect_dark/pull/14/files)
- Perfect Dark Plus + All Solos in Multi Mod
  - [Artifacts (port)](https://github.com/jonaeru/perfect_dark/actions/runs/11109365323)
/ [Artifacts (port-net)](https://github.com/jonaeru/perfect_dark/actions/runs/11109548809)
/ [Source Code](https://github.com/jonaeru/perfect_dark/pull/15/files)
- **All in One Mod** (PD Plus, All Solos in Multi, GEX Multi, etc)
  - [Release](https://github.com/jonaeru/perfect_dark/releases/tag/allinone-latest)
/ [Source Code](https://github.com/jonaeru/perfect_dark/pull/24/files)

## How to Play All in One Mod

Last Updated: October 3, 2026

1. **Before continuing, it's recommended that you make a backup of your existing save files, and store them separate from your AIO installation directory.**  
   Such save files may include:  
   `eeprom.bin`: Single Player Agent Save File  
   `mpsetups.bin`: Combat Simulator Settings Save File   
   `mpplayers.bin`: Combat Simulator Player Save File   
   `pd.ini`: PC Port Settings File

2. Download the latest release files  
   https://github.com/jonaeru/perfect_dark/releases/tag/allinone-latest
   ![image](https://github.com/user-attachments/assets/64b3e09f-ca96-4486-b4c7-361f1de0d2c6)

3. Put Perfect Dark ROM in the "data" folder (ROM must be in .z64 format)  
   US: `Perfect Dark (U) (V1.1) [!].z64`  
   EU: `Perfect Dark (E) (M5) [!].z64`  
   JP: `Perfect Dark (J) [!].z64`

4. Rename the Perfect Dark ROM  
   US: `pd.ntsc-final.z64`  
   EU: `pd.pal-final.z64`  
   JP: `pd.jpn-final.z64`  
   ![image](https://github.com/user-attachments/assets/47a0d3ba-b2d1-4692-a05b-adb64f28d492)

5. Download the mod folders  
   Please download mod folders created by Atari-Dude.  
   This mod files are updated frequently, so it is recommended to check back periodically.  
   https://drive.google.com/file/d/1aO7p_6FIX2x686qkPdm_xXPOr5m_HkkZ/view?usp=sharing

6. Unzip the zip file and place the "mods" folder as is  
   ![image](https://github.com/user-attachments/assets/4d294f49-eba4-444b-b2c3-ab377cdcb69e)

7. If you intend to copy your existing save files to your AIO directory, please do so now prior to launching the game (or otherwise delete all save files produced in the AIO directory before copying your backed up saves over).

8. Run the bat file  
   Note: The 32-bit version is not currently included  
   ![image](https://github.com/user-attachments/assets/68daf750-139c-4ff2-9465-5251805987ff)

9. No problem if the following are output to `pd.log`  
   ```
    mod dir: ./mods/mod_allinone
    gex mod dir: ./mods/mod_gex
    kakariko mod dir: ./mods/mod_kakariko
    darknoon mod dir: ./mods/mod_dark_noon
   ```