The **[tutorial](tutorial)** in this wiki presents the basics of Prusti and some of the supported specifications.

[Prusti Assistant](https://marketplace.visualstudio.com/items?itemName=viper-admin.prusti-assistant) is a useful extension to quickly try Prusti in VS Code. Mind the few installation steps listed on the webpage of the extension.

## Prusti from the command line

To try Prusti from the command line, we provide the following precompiled binaries:
* [Prusti for Linux](http://viper.ethz.ch/downloads/PrustiToolsLinux.zip)
* [Prusti for Windows](http://viper.ethz.ch/downloads/PrustiToolsWin.zip)
* [Prusti for macOS](http://viper.ethz.ch/downloads/PrustiToolsMac.zip)

To use these binaries:
1. Install the requirements listed in the [webpage of Prusti Assistant](https://marketplace.visualstudio.com/items?itemName=viper-admin.prusti-assistant).
2. Extract the zip and mark all the programs as executable. On Linux: `chmod +x cargo-prusti prusti-rustc prusti-driver z3/z3`.
3. Set the `RUST_TOOLCHAIN`, `Z3_EXE` and `VIPER_HOME` environment variables:
    * `RUST_TOOLCHAIN` should contain `nightly-2018-06-27`.
    * `Z3_EXE` should contain the absolute path to the `z3/z3` (or `z3/z3.exe`) program.
    * `VIPER_HOME` should contain the absolute path to the `viper` folder.

    Note that using `~` in `Z3_EXE` or `VIPER_HOME` will not work. You need to write the full path (e.g. `/home/...`).

`prusti-rustc` and `cargo-prusti` can be used similarly to `rustc` and `cargo check`.

## Zulip chat

Do you have more questions? Contact us on https://prusti.zulipchat.com/