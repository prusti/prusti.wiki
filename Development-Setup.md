> :warning: **WARNING**: this document is outdated. Please refer to the [developer guide](https://viperproject.github.io/prusti-dev/dev-guide/).

There are several ways to improve your development experience when working on Prusti.

## Running tests

Run `make test` to run all tests.

### Filtering tests

If you set environment variable `TESTNAME`, only the tests containing this string in its name are filtered.
Run make `test-examples` to run those tests, e.g. `TESTNAME=tree make test-examples` runs only tests containing `tree` in its name.

## Warnings as Errors

The project uses some rather strict code style settings, producing errors for unnecessary code like unused imports. While this is nice to have (especially since incremental builds can hide warnings that still apply), it's often obstructive while you're actively working on the codebase. You can tell the compiler to treat these linter errors as just warnings by providing a compiler flag, which in cargo you do via an environment variable: `RUSTFLAGS='--cap-lints warn'`.

If your IDE plugin doesn't allow you to set environment variables, you can e.g. override its check command with a script that sets that environment variable before running the necessary cargo command.

## IntelliJ Rust

If you're using the [Rust Plugin for IntelliJ](https://intellij-rust.github.io), you may notice a lot of spurious errors in the code. This is because we're using a custom toolchain (set in the rust-toolchain file), which makes the plugin fail to load the [prelude definitions](https://doc.rust-lang.org/std/prelude/). There is a simple workaround/fix, though (taken from [this comment](https://github.com/intellij-rust/intellij-rust/issues/4930#issuecomment-632677777) on the GitHub issue): under Preferences > Languages & Frameworks > Rust, manually enter your standard library location to the appropriate toolchain's subfolder, something like "/Users/julian/.rustup/toolchains/nightly-2018-06-27-x86_64-apple-darwin/lib/rustlib/src/rust/src":

[[images/intellij rust settings.png]]
