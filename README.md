## RBA2X-SPK-Ver

Credits to _xROS for creating RBA2X and the initial xdelta patch builds.

- The original patch adds multiple QoL adjustments for the training room, including Frame Meter, enables hitboxes etc, their change log is at the bottom.
- It also adds balance changes and the ability to disable auto-block
- This modification of the patch is focused on retaining the games vanilla playstyle with these enhancements, along with the option of disabling auto-block, which enables standard fighter left-right blocking in VS mode.


<img width="1707" height="1075" alt="image" src="https://github.com/user-attachments/assets/b70efa56-0802-45b7-a01e-6f07ba3e6483" />





This can be changed in Option > Game Rules
- NOTE: All other Game Rules options no longer change anything and can be left stock. Only the Autoblock feature can be adjusted.

- Accuracy has been validated between the stock and patched iso ran simultaneously, and this version is confirmed working on hardware. Multiple bugs/states that commonly break between emulation and PSP were also tested to check accuracy.

## To use 
- Patch your game with xdelta UI and this patch. More instructions on this below.
- This is an xdelta patch. It does not contain the game; you need your own dump
of the Japanese PSP release.

Required original ISO
  Kateikyoushi Hitman Reborn! Battle Arena 2 (JPN, PSP)
  Size : 964,591,616 bytes
  MD5  : 8d153546934a94df9019cf54589cbd19
  CRC32: 25D07046

How to apply
  Windows: Delta Patcher (or xdelta UI) - pick the original ISO as source,
           RBA2X_v0.6a.xdelta as the patch, then Apply.
  Browser: Rom Patcher JS (marcrobledo.com/RomPatcher.js) - load the ISO and the patch.
  Command line: xdelta3 -d -s original.iso RBA2X_v0.6a.xdelta patched.iso

Patched ISO should be
  MD5  : 8a193ea1b1cd0748f8c2d7526a03bc0c
  CRC32: 324A5982



OPTIONS:
To turn auto-guard back on for training or single player: Toggle in Option > Game Rules > Set Auto-Guard to Vanilla


## Known bugs:

-Training: Hitbox viewer and Frame Bar can't be active at the same time, freezes game on console. Works in PPSSPP.

-Training: Display Settings can disappear with certain variables selected

-Training: Some visual glitches/artifacts with overlay in use on hardware (PSP)

-Training: switching Game Rules in training room can cause Dummy block settings to break


## Patch Notes 

Changes in v0.5e SPK Ver 
(0.5e console menu fixes and no balance changes + 0.5a balance, removal of RBA2X balance)

(10/15/26) Ver2

  - REMOVED: Tsuna 2C: knockdown. Back to it's original value
  - Reverted game icon back to stock

(10/16/26) Ver3

  - Reverted game balance to 0.5a, while retaining the Game Rules updates and training menu stability on console of 0.5e 
  - Multiple throws still had the hitstun of 0.5b. All gameplay variables should be completely stock now, as 0.5a has been tested extensively and matches the vanilla balance performance. 
  - Original Title Screen restored
  - RBA2X version stripped > Having this set in the game rules should do nothing now. (Gamma has the vanilla balance regardless)
  - Secret (a signature)

(10/20/26) Ver4

- Hitstop and Slowdown now stay vanilla in every mode — single player and Ad-hoc VS (host and client verified symmetric on hardware). All toggles in Game Rules besides Auto-Guard do nothing.
- Auto-block stays disabled by default everywhere, including Ad-hoc: manual hold-back blocking works correctly on both host and client PSPs.
- Training room dummy settings confirmed working.

(12/7/26) Ver5

Fixed Frame Bar on console: v0.6a broke compatibility with PSP/PSTV. Modified this extra block code change to restore compatibility, by embedding it directly and reworking. The PSP can execute now.

- Armor frame data is now calculated on the frame bar. Modified appearance from 0.6 for clarity. (RBA2X_RC34_rc43_advfix.xdelta)
- Updated Frame Data to compensate for neutral frames: Reborn has a forced 1f recovery window after every recovery state, besides jumps. (RBA2X_RC34_rc44_adv_minus1.xdelta)
-Known bug: Hitbox Viewer cannot be enabled on hardware at the same time, the game will freeze. Turn off frame bar before turning on hitboxes.

-Validated on PSP, PSTV, and PPSSPP.




Original Author's readme below:


RBA2X v0.6a - Hitman Reborn! Battle Arena 2 QOL update
=======================================================

RBA2X is a quality-of-life update for Kateikyoushi Hitman Reborn! Battle Arena 2
(JPN, PSP) that tweaks the game to play better as a fighting game. It also
includes a machine translation of the menus into English.

This is an xdelta patch. It does not contain the game; you need your own dump
of the Japanese PSP release.

Required original ISO
  Kateikyoushi Hitman Reborn! Battle Arena 2 (JPN, PSP)
  Size : 964,591,616 bytes
  MD5  : 8d153546934a94df9019cf54589cbd19
  CRC32: 25D07046

How to apply
  Windows: Delta Patcher (or xdelta UI) - pick the original ISO as source,
           RBA2X_v0.6a.xdelta as the patch, then Apply.
  Browser: Rom Patcher JS (marcrobledo.com/RomPatcher.js) - load the ISO and the patch.
  Command line: xdelta3 -d -s original.iso RBA2X_v0.6a.xdelta patched.iso

Patched ISO should be
  MD5  : 8a193ea1b1cd0748f8c2d7526a03bc0c
  CRC32: 324A5982

Real PSP / PS TV: v0.6a is the first version that loads an extra block of code next to
the game. It has been tested in PPSSPP; please report if it does not boot or freezes on
real hardware.

Ad hoc VS: both PSPs must use v0.6a.

Changes in v0.6a
  (Gameplay changes are off with Options > Game Rules > Version = Vanilla; the hitstop
   values follow the Hitstop rule.)
  - Throw tech: when you are grabbed by a ground throw, the fight holds for 8 frames;
      press X (Cross) during the hold to escape. Both players go into guard and slide apart,
      "T.ESCAPE" shows on the escaping player's side with a blue burst between them.
      Getting grabbed while your own grab is starting up escapes automatically.
      The throw camera zoom starts only after the 8-frame window.
      Works in ad hoc VS from both sides.
  - Pre-jump can't be thrown (every character).
  - Blockstun: you can no longer attack or cancel out of blockstun early.
  - Blockstun buffer: an attack pressed in the last 10 frames of blockstun comes out on
      the first frame after it.
  - Trip guard: empty jumps, and jump-ins that hit or were blocked, can block / act on the
      first frame of the landing. A jump-in attack that whiffs loses control for the whole
      landing. Some air specials keep their original landing (Dino / Gingerbread / Byakuran /
      Squalo j2B, Bel / Genkishi j2C).
  - Hitstop set to 5A's value (8 frames):
      Hibari: actions 142-144 / 10yr Hibari: 5C (and 142-144, same move)
      Squalo: 22A/B/C / Ryohei: 4B, actions 116, 117, 133
      10yr Ryohei: actions 109-111, 236A/B/C
    Genkishi: 22B/C now use 22A's hitstop (2 frames) - also with Hitstop = Vanilla.
  - Title screen shows ver0.6a

Changes in v0.5.1e
  - Fixed (real PSP / PS TV only, since v0.5b): after a few uses, special moves (22x etc.)
      stopped coming out and went back to neutral after about 2 frames. Emulators were
      not affected.
  - Fixed: throw hits froze with the RBA2X hitstop (same as the Belphegor fix in v0.5d),
      now for every character: all throw and air-throw hits are back to the original
      game's behaviour (no freeze). Most noticeable on Xanxus and 10yr Xanxus.
  - Title screen shows ver0.5.1e

Changes in v0.5e
  - Fixed: real PSP / PS TV froze on a black screen when a Training match started
      (PS TV showed error C1-2858-3). Emulators were not affected.
  - Tsuna 2C: now a low knockdown (like Gamma's 4B)
  - Title screen shows ver0.5e

Changes in v0.5d
  - Belphegor: throw knife hits no longer use the RBA2X hitstop (no freeze, like the original game)
  - Title screen shows the RBA2X version

Changes in v0.5c
  - Gamma: Guard Cancel
      Forward + A+B while in blockstun, with a full meter (spends the whole meter).
      Invincible counterattack; white flash, blue burst and a GUARD CANCEL banner.
      The press is buffered, so you can input it during the hit freeze.
  - Gamma 4B: now hits low, and every hit trips / knocks down
  - Options > Game Rules (new page): Auto-Guard, Slowdown, Hitstop and Version,
      each RBA2X or Vanilla. They apply to every mode and reset to RBA2X on boot.
      Version = Vanilla gives the original characters (Gamma's 2B, 4B, 6B and
      Guard Cancel back to the original game).
  - Training > Training Settings > Game Rules: Auto-Guard, Slowdown, Hitstop for
      Training only, with "Use Global Rules" (Yes = use the Options rules).
      Version is set in Options only.
  - Ad hoc VS: both players use the host's Game Rules
  - Menu text alignment fixes (Option screen, Training Settings Back prompt)

Changes in v0.5b
  - Fixed: crash with hitboxes on during Gokudera's 22A/B/C
  - Training: Dummy Guard options are now None / 1-Hit / All
      1-Hit = the first hit lands, then the dummy blocks anything that isn't a true combo
  - Gamma:
      2B: startup 12F (only the wind-up is faster; Colpo Drive unchanged), special/super cancellable
      4B: special/super cancellable, knocks down on Colpo Drive
      6B: hits high (overhead)

Changes in v0.5a
  - English menus (machine translation)
  - Training mode HUD and Training Settings menu
  - X goes Back in the Training Settings menus, with Back/OK prompts
  - Slowdown removed
  - Hitstop added
  - No auto-guard: hold back (standing or crouching) to block
  - Ad hoc VS: blocking is synced between both PSPs
