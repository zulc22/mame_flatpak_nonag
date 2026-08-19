### don't report bugs to MAMEdev while using this

the purpose of this patch is to remove the warning screen that appears when a system is imperfectly
emulated;

this patch doesn't intentionally modify MAME outside of that, but i want anyone who would consider
using this build and ones similar to it to know that MAMEdev has chosen not to provide an option
to disable this popup by design.

the screen is there specifically so you're less likely to report known bugs in the software to
MAME's maintainers; if you decide to be lazy and _not_ reproduce anything you experience on actual
unmodified MAME you're wasting their time.

### resource usage (compiling MAME generally, not just this)

Compiling this yourself should take like half a day.

I use an Arch Linux desktop running KDE Plasma with 16GB of RAM and 16GB of swap,
with a second-gen Ryzen 5 (2600X).

On my system, the build directory reached 1.6 GiB in size and the compilation took about 8 hours.

I ran into out-of-memory issues during compilation when I passed anything past `--jobs=3`.

### prep

- Install flatpak-builder

  the package name that contains the tool is `flatpak-builder` (on basically everything)

  use apt or pacman or whatever

- Add flathub to user (from https://docs.flatpak.org/en/latest/first-build.html)

  ```sh
  flatpak remote-add --if-not-exists --user flathub https://dl.flathub.org/repo/flathub.flatpakrepo
  ```

  if it's a desktop system you might want to actually remove this remote after you are done compiling stuff
  because if you have flathub as a remote for your system as well you'll get a few 'dumb questions' from
  flatpak asking if you want to install something from flathub (system) or flathub (user)

- Clone mame flatpak source and this repo for the patch file

  ```sh
  git clone "https://github.com/flathub/org.mamedev.MAME" mame_flatpak
  git clone "https://github.com/zulc22/mame_flatpak_nonag" nonag_patch
  ```

- Read the patch 

  ```shell
  less nonag_patch/mame_flatpak_nonag.patch
  ```

### patch application and compilation

- Apply the patch

  ```sh
  cd mame_flatpak
  git apply ../nonag_patch/mame_flatpak_nonag.patch
  ```

- Compile modified MAME

  ```sh
  flatpak-builder --force-clean --user --install-deps-from=flathub --repo=repo builddir org.mamedev.MAME.nonag.yml
  ```
  (from https://docs.flatpak.org/en/latest/first-build.html)

  add any additional options before the .yml path

  you can specify `--install` if you want to install it in your user account after it finishes

  you can specify `--jobs=` for parallel build

  i learned a useful flag for this command is `--disable-updates`, which stops it from
  re-downloading any source git repos but it doesn't have an effect here since the downside
  is extra network requests and possibly throwing away already finished compilation work,
  but MAME in particular shoves all the compilation into basically one step so there's never
  any checkpoint to restore to if anything fails

- Make .flatpak bundle

  ```sh
  flatpak build-bundle repo mame-nonag.flatpak org.mamedev.MAME.nonag --runtime-repo=https://dl.flathub.org/repo/flathub.flatpakrepo
  ```

  `repo` - repo directory
  
  `mame-nonag.flatpak` - output path
  
  `org.mamedev.MAME.nonag` - source app name
  
  `--runtime-repo=...` - where the runtimes were retrieved from (flathub)
