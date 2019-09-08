## _This page is a work in progress_

All MDM commands are represented by associative arrays in this plugin with the following schema:

* MDMCommandName - Name as specified in the Apple MDM Specification (EX: DeviceLock, EnableLostMode, DisableLostMode)
    * name (string) - Display name of the command
    * confirm (bool) - Force the user to confirm sending the command. Used for dangerous or disruptive commands like restarting or wiping a device.
    * params (array) - Extra parameters for the command
    * requirements (array) - Global requirements to be able to run the command