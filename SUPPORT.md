# Drive Atlas Support

Need help, found a bug, or have an idea? [Open an issue](https://github.com/vnikie1/DriveAtlas/issues/new) and describe what happened, which version of Drive Atlas and of macOS or Windows you use, and, if you can, a screenshot. You'll get a reply there.

## Common questions on a Mac

**Why does Drive Atlas ask me to “Allow Access”?**
Apps from the Mac App Store can only read the places you choose. When Drive Atlas asks, select your startup disk (or the drive or folder you want to scan) and click Allow Access. It remembers your choice, so you only do this once per drive.

**What is Full Disk Access, and do I need it?**
macOS protects some folders, such as Mail, Messages and Safari data, even from apps you've allowed. Without Full Disk Access, Drive Atlas can't measure those folders, so they count as unknown space. To turn it on, open System Settings › Privacy & Security › Full Disk Access and switch on Drive Atlas. It's optional.

**Is it safe to remove what Smart Cleanup finds?**
Items under “Safe to Remove” are caches and logs that apps and macOS recreate when they need them, so most are deleted for good. Items under “Review First” are yours to decide on, and go to the Trash so you can put them back until you empty it. Before you remove anything, Drive Atlas shows which items go to the Trash and which are deleted for good.

**Why doesn't the Mac App Store version list Time Machine snapshots?**
macOS doesn't let App Store apps list them. Drive Atlas shows a Terminal command you can copy to see them yourself.

**How do I uninstall Drive Atlas?**
Quit it and move it from Applications to the Trash.

## Common questions on Windows

**Why does Drive Atlas say some folders couldn't be read?**
Windows keeps some folders private, such as other people's user folders and System Volume Information. Drive Atlas never asks for administrator rights, so it can't measure them. Everything else on the drive is measured as usual.

**Why is my drive fuller than its folders add up to?**
Some space isn't in any folder you can open: the page file, hibernation, restore points, reserved storage and Windows itself. What Windows Keeps, in the sidebar, explains each one and how to make it smaller where you can. Windows doesn't let apps measure restore points or reserved storage; Settings › System › Storage › System & reserved shows their size.

**Is it safe to remove what Smart Cleanup finds?**
Items under “Safe to Remove” are caches, logs and temporary files that apps and Windows recreate when they need them, so most are deleted for good. Items under “Review First” are yours to decide on, and go to the Recycle Bin so you can put them back until you empty it. Before you remove anything, Drive Atlas shows which items go to the Recycle Bin and which are deleted for good, such as files on a drive that has no Recycle Bin.

**What happens when I uninstall an app from Drive Atlas?**
The app's own uninstaller removes it, and may ask for permission. Drive Atlas then shows what it left behind, such as its folder, shortcuts and data, and moves what you choose to the Recycle Bin. Files shared by everyone on the PC are only listed, because removing them needs administrator rights.

**Why are some OneDrive files shown as “Online only”?**
They're stored in the cloud and take no space on your PC. Drive Atlas never opens them, because opening one downloads it.

**How do I get alerts when a drive is almost full?**
Turn on “Notify me when a drive is almost full” in Drive Atlas's Settings. Drive Atlas checks your drives while it's running; turn on “Start Drive Atlas when I sign in” too, and it starts in the system tray so alerts keep working after a restart.

**How do I uninstall Drive Atlas?**
Right-click Drive Atlas in the Start menu and choose Uninstall, or use Settings › Apps › Installed apps. Its settings and saved scans are removed with it.

## Privacy

Drive Atlas collects no data. See the [privacy policy](PRIVACY.md).
