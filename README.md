<img title="" src="assets/icon/vivianite.png" alt="" width="187">

Development state: ~2%
One plugin renders 6 second spinning rectangle, everything hardoded.

# Build steps
Vivianite uses automake and a custom shell script that allows to manage a number build profiles.
```bash
git clone https://github.com/hupikus/vivianite
cd vivianite
./build.sh
```
Pick vivianite-release, accept everything that's needed from build.sh and wait for the compilation.

# Run
Opening Vivianite at this state will bring you to an empty welcoming screen, because right now Vivianite is empty.  
But you can load the module as your rendering root by running it with arguments:
```
vivianite --root modules/quick-render
```
It is possible to pass arguments into build.sh and run:
```
./build.sh --noconfirm --run -- --root modules/quick-render
```
