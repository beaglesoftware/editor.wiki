# How to install on Mac?
You have 2 ways!

## Download from GitHub
Go to [Releases](https://github.com/beaglesoftware/editor/releases) and download the latest version of BeagleEditor for Mac. Note that the file name must end with **.dmg**

<img width="772" alt="Screenshot 1403-10-07 at 2 33 49 PM" src="https://github.com/user-attachments/assets/20e67838-5647-4770-a39b-a6837e44b503" />

Drag 'n drop **BeagleEditor** to **Applications**

### Download with Homebrew
![Frame 1-4](https://github.com/user-attachments/assets/2ba6fcff-607b-4b9d-a15c-ea03a355857f)

Just run:
```shell
brew install beaglesoftware/cask/beagleeditor
```

### Allow BeagleEditor to run
Unfortunately, BeagleEditor doesn't have signature and if you run it, you get this warning (**NOTE:** This is a false positive. You can read the source code if you can't trust this app):

<img width="372" alt="Screenshot 1403-10-07 at 1 21 21 PM" src="https://github.com/user-attachments/assets/871ccfe6-9db3-4612-abbd-4bc500d336c6" />

By default, Gatekeeper doesn't allow unsigned apps to run on Mac. You must allow it manually.

First, open BeagleEditor to show that warning, **but click on "Done" not "Move to Trash"**

Go to System Settings, Scroll down and click on "Privacy and Security", then scroll down again and click on "Open anyway":

<img width="827" alt="Screenshot 1403-10-07 at 1 22 08 PM" src="https://github.com/user-attachments/assets/2b1b7e33-1c6e-42cf-aece-bf518899a205" />

Congratulations! You have successfully installed BeagleEditor on your Mac.
