# Cryogen

A calm place to write R on Windows and Linux, in English and Romanian. There is also a [version for Mac](https://masolutions-cryogen.pages.dev/). Free, with no account.

**This is a beta.** Expect a rough edge here and there, and [tell us](https://masolutions-store.pages.dev/#feedback) when you find one.

## Download

Get the files from [Releases](https://github.com/masolutions-apps/cryogen-windows-linux/releases).

| System | File |
|---|---|
| Windows 10 and 11, 64-bit | `Cryogen-Setup.zip` |
| Ubuntu 22.04 or newer, 64-bit | `Cryogen.deb` |
| Other 64-bit Linux | `Cryogen.AppImage` |

1. Install [R](https://cran.r-project.org/) first. It isn't included, but on Ubuntu the `.deb` brings it along.
2. Install Cryogen. On Windows, open the `.zip` and run the setup program inside. If Windows says it protected your PC, choose **More info**, then **Run anyway**: the app isn't signed.
3. Open the folder with your scripts and data.

On Linux, install the `.deb` with `sudo apt install ./Cryogen.deb`, or make the AppImage executable and open it.

## Good to know

- The first beta was called BreezeCross. The Windows setup and the `.deb` replace it and keep your settings; an old AppImage you delete yourself.
- Your scripts and data stay on your computer. RStudio's settings and projects are never changed.
- The assistant needs [Ollama](https://ollama.com/), installed separately.
- There are no automatic updates yet: new versions appear here.

Made by [MA Solutions](https://masolutions.pages.dev/), an independent project. Not connected with the R Foundation, Posit or Microsoft.
