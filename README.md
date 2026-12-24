# oneshot-analog-fix
A .gptk configuration for OneShot World Machine Edition (PortMaster) that toggles the dpad with a button combination to emulate a mouse.
(Might also work for other devices and ports with similar issues idk.)

## Installation
1. Copy `oneshot.gptk` into your port folder (.../ports/oneshotwme) (or wherever you like if you want to mess with the .sh)
2. Open `OneShot World Machine Edition.sh` and edit the `$GPTOKEYB` line
3. Use the `-c` parameter and paste the path of the `oneshot.gptk`
```bash
   $GPTOKEYB "mono" -c "$GAMEDIR/oneshot.gptk" &
```

## Usage
Toggle between modes with `L2+R2+A` combination.
