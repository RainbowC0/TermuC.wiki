To enable all features supported by [Termux](github.com/termux/termux-app), please follow the setup instruction.

## Install Termux

You can install Termux in 3 approaches:
- [Github Release](https://github.com/termux/termux-app/releases)
- [F-Droid](https://f-droid.org/packages/com.termux)
- [Play Store](https://play.google.com/store/apps/details?id=com.termux)

Then please grant the following permissions for TermuC.

- Draw overlay
- Back pop-up
- Ignore battery optimization

Run `termux-setup-storage` to grant storage permission for Termux.

And allow external apps to execute command in Termux. Edit `~/.termux/termux.properties`, add one line with `allow-external-apps=true`.

 *Or you can go to settings and click the "Initialize Termux" to make it semi-automatically.*

## Install Clang Compiler

Run the following command in Termux:

```
pkg i clang
```

If succeeded, run `clang -v` and you will get version information.

The `clangd` language server is also included in `clang` package. Run `clangd --version` to check if it's available.

## Install TermuC

You can install TermuC via F-Droid or Github Action or Github Releases. Once done, please grant the "Run commands in Termux" permission to it.
