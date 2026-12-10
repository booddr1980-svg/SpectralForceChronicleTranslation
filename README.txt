SPECTRAL FORCE CHRONICLE - ENGLISH LANGUAGE PACK + DISC PATCH SCRIPT
=====================================================================
Built 2026-12-09. Private copy: it contains game files rebuilt from the disc, so do not share it publicly.

WHAT IS IN THIS ZIP
-------------------
  lang/en/build/          The built English pack: the game's text archives, the font and LAYOUT.INI.
                          The PC port reads these files before the disc. make_en_iso.py puts them into a disc image.
  lang/en/*.po            The translation catalogs this pack was built from (edit these to change the text).
  lang/en/images.json     Menu words that are pictures (buttons, status labels), redrawn in English.
  lang/en/language.ini    The language's name.
  tools/make_en_iso.py    The disc patch script (makes an English .iso for a real PS2 or PCSX2).
  tools/lang/codepatch.py Needed by make_en_iso.py (the small code changes for the English layout).
  launcher/data/slpm_65967.sha1   List of the original disc's files, used to check your .iso.
  screenshots/            A few English scenes from the PC port.

Keep the folders exactly as they are: the script finds lang/en/build and the other files by these paths.


A) PLAY IN ENGLISH ON A PS2 OR IN PCSX2 (make a patched .iso)
------------------------------------------------------------
You need:
  - Python 3.8 or newer (only the standard library, nothing to install with pip).
      Windows: https://www.python.org/downloads/  (tick "Add python.exe to PATH" in the installer)
  - Your own image of the Japanese disc: Spectral Force Chronicle, SLPM-65967.
    The script checks it: SHA-1 bcfc52dcab92e9093f381c5009bfe3146e526714, 3,138,781,184 bytes.
  - About 3.5 GB of free space for the new image.

Steps:
  1. Unzip this folder somewhere (for example your Desktop).
  2. Open a terminal in the SFC-English-Pack folder
       Windows: open the folder in Explorer, click the address bar, type  cmd  and press Enter.
       Linux/macOS: right-click the folder > Open in Terminal.
  3. Run (put your own .iso path in the quotes):

       python3 tools/make_en_iso.py "C:\Games\Spectral Force Chronicle (Japan).iso"

     On Windows type  python  or  py  instead of  python3  if python3 is not found.

  4. Wait about a minute. The script copies the image, swaps in the English files, then reads the new image back and
     checks every file. When it prints "Done", the new image is next to the original:

       Spectral Force Chronicle (Japan) [en].iso

     The original image is never changed.

  5. Load the [en].iso in PCSX2, or burn it to a DVD-R for a modded PS2 / load it with OPL.
     The image grows to about 3.31 GB: still fits on a single-layer DVD.

Useful options:
  --out "D:\sfc-english.iso"      choose where the new image goes
  --bps sfc-en.bps                also write a small BPS patch (original -> English) to share with others instead
                                  of the image. Only the changed bytes are in it: people apply it to their own disc.
  --force                         build from an image with a different checksum (other dump of the same game).
                                  No patch is written in that case.

Applying a BPS patch (for someone who got only the .bps):
       python3 tools/make_en_iso.py --apply sfc-en.bps "original.iso" "english.iso"
  Floating IPS (Flips) or any other BPS patcher works too.

If the script says the image does not match: your dump is a different version or is damaged.
Try --force (it still checks each file), or make a fresh dump of the disc.


B) PLAY IN ENGLISH IN THE PC PORT (SFC-Recomp)
---------------------------------------------
  1. Copy the lang/en folder from this zip into the launcher's language folder, replacing the old one:
       Linux:   ~/.local/share/sfc-recomp/lang/en
       Windows: %LOCALAPPDATA%\sfc-recomp\lang\en
     (or the repository's lang/en if you run from the source tree)
  2. In the launcher choose English as the language, then Play.
     Or set   language = en   in lang/settings.ini.
  3. Browser version: in the launcher press Play in browser (it sends the language along), or on the page use
     "Import language folder..." and pick the lang/en folder.

Note on save states: a save state keeps the pictures the game had loaded when it was saved. A state made in
Japanese can still show some Japanese labels until the game loads that screen again. Saves on the memory card are
not affected.


C) CHANGE THE TRANSLATION
-------------------------
Edit lang/en/*.po (Poedit, or any text editor), then rebuild the pack from the SFC-Recomp repository/release:
       python3 tools/lang/build.py en
and run make_en_iso.py again. The script always uses whatever is in lang/en/build at that moment.


SCREENSHOTS
-----------
  1-unit-status.png         unit status / level-up screen
  2-victory-conditions.png  stage victory and defeat conditions
  3-dialogue.png            training plan dialogue (the INFO labels at the top are still Japanese in this shot:
                            the save state it came from was made before those pictures were translated)
  4-battle.png              battle HUD with an English unit name
  5-spoils.png              battle spoils with English item names
  6-ability-name.png        ability name during a battle animation
