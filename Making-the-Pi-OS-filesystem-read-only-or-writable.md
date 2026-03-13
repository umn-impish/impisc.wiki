In flight, we will want to keep as many things read-only as possible. We can enforce this using the `raspi-config` utility.

## Background
We should almost always have the `boot` partition of the Pi marked as read-only. This can be achieved by running
```bash
# Make the boot filesystem read-only
sudo raspi-config nonint enable_bootro
```
This is only possible when the overlay filesystem is not enabled.

The **overlay filesystem** mimics the real Pi filesystem by storing any file modifications in RAM.
The disk is only accessed for reads.
This is good in space and near-space environments to help prevent latch-up or other errors.

You can enable an overlay filesystem using `raspi-config` as well
```bash
raspi-config nonint enable_overlayfs
```

## Updating files in flight
Here is an outline for updating a file while IMPISH is in the air:
1. Test it out on the ground
2. Upload the file with the overlay filesystem enabled.
This will put the file into the Pi RAM,
    so a reboot restores the original version.
    - Test the version in RAM.
    - If the update fails, power cycle the system and go back to step 1.
    - If the update looks like it worked, continue.
3. Disable the overlayfs
```bash
raspi-config nonint disable_overlayfs
```
4. Reboot the Pi.
5. Copy the old version to a `.bak` file.
6. Transfer the file to the Pi disk to the original file location.
7. Test the new version
    - If it works, enable the overlayfs and reboot. The file is updated.
    - If it does not work, restore the old file, enable the overlayfs, and reboot. Go back to step 1.

## Notes
The data SD disk will always be writable.
An alternative approach would be to add new files to that disk.

We're assuming that StarSpec can just `scp` files onto IMPISH somehow.
We can also use shell commands to update files,
    although that would be difficult to do for compiled binaries.