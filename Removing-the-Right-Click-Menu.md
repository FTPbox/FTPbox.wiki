The context menu should be automatically removed when FTPbox exits. However, if FTPbox does not exit normally, the registry entries may not be removed properly.

Here's how to remove them:

__Case 1:__ if FTPbox is still installed

Simply try to use any option from the FTPbox menu. FTPbox will inform you that ``FTPbox must be running to use the context menu`` and will then remove the registry entries.

__Case 2:__ if you have un-installed FTPbox

Open Registry Editor (``C:\Windows\regedit.exe``). From the panel to the left navigate to ``HKEY_CURRENT_USER\Software\Classes\*\Shell`` and delete the ``FTPbox`` key and all of its sub-keys.