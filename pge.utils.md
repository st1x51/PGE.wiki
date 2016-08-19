# pge.utils
***

References:  
samples/utils/browser, samples/utils/netdialog, samples/utils/msgdialog, samples/utils/osk, samples/utils/savedata.  

# pge.utils.netinit()  
Initialise the net dialog.  
boolean = pge.utils.netinit()  

Parameters:  
None.  

Returns:  
true on success, otherwise false.  

Example:  
result = pge.utils.netinit()  

Notes:  
None.  

# pge.utils.netupdate()  
Update the net dialog.  

number = pge.utils.netupdate()  

Parameters:  
None.  

Returns:  
The current state of the dialog. 0 if the dialog connected, 1 if not, PGE_UTILS_DIALOG_RUNNING if the dialog is still running, else an error code.  

Example:  
state = pge.utils.netupdate()  

Notes:  
pge.utils.netupdate() should be called after pge.gfx.enddrawing() but before pge.gfx.swapbuffers().  

# pge.utils.browserinit()  
Initialise the browser.  

boolean = pge.utils.browserinit(url)  

Parameters:  
url – URL to be opened when the browser loads.  

Returns:  
true on success, otherwise false.  

Example:  
result = pge.utils.browserinit(“http://www.google.com/”)  

Notes:  
None.  

# pge.utils.browserupdate()  
Update the browser.  

number = pge.utils.browserupdate()  

Parameters:  
None.  

Returns:  
The current state of the browser. 0 if the browser exited successfully, 1 if the user cancelled, PGE_UTILS_DIALOG_RUNNING if the browser is still running, else an error code.  

Example:  
state = pge.utils.browserupdate()  

Notes:  
pge.utils.browserupdate() should be called after pge.gfx.enddrawing() but before pge.gfx.swapbuffers().  

# pge.utils.adhocinit()  
Initialise the adhoc dialog.  

boolean = pge.utils.adhocinit(type, name)  

Parameters:  
type – One of PGE_UTILS_ADHOC_CONNECT, PGE_UTILS_ADHOC_CREATE or PGE_UTILS_ADHOC_JOIN.  
name – The name of the connection. Maximum 8 characters.  

Returns:  
The width of the text that is printed, in pixels.  

Example:  
result = pge.utils.adhocinit(PGE_UTILS_ADHOC_CREATE, “gamename”)  

Notes:  
None.  

# pge.utils.adhocupdate()  
Update the adhoc dialog.  

number = pge.utils.adhocupdate()  

Parameters:  
None.  

Returns:  
The current state of the dialog. 0 if the dialog connected successfully, 1 if not, PGE_UTILS_DIALOG_RUNNING if the dialog is still running, else an error code.  

Example:  
state = pge.utils.adhocupdate()  

Notes:  
pge.utils.adhocupdate() should be called after pge.gfx.enddrawing() but before pge.gfx.swapbuffers().  

# pge.utils.msginit()  
Initialise the message dialog.  

boolean = pge.utils.msginit(text, [options])  

Parameters:  
text – The text to display in the dialog.  
options – Optional argument. One or both of PGE_UTILS_MSG_DIALOG_YESNO_BUTTONS and PGE_UTILS_MSG_DIALOG_DEFAULT_BUTTON_NO.  
The default for the message dialog with no options set is to display a cancel button only.  
PGE_UTILS_MSG_DIALOG_YESNO_BUTTONS as the options will give yes, no and cancel buttons. ‘Yes’ being the highlighted button.  
PGE_UTILS_MSG_DIALOG_YESNO_BUTTONS + PGE_UTILS_MSG_DIALOG_DEFAULT_BUTTON_NO as the options will give yes, no and cancel buttons. ‘No’ being the highlighted button.  

Returns:  
true on success, otherwise false.  

Example:  
result = pge.utils.msginit(“This is my message.”, PGE_UTILS_MSG_DIALOG_YESNO_BUTTONS + PGE_UTILS_MSG_DIALOG_DEFAULT_BUTTON_NO)  
  
Notes:  
None.  

# pge.utils.errormsginit()  
Initialise the error message dialog.  

boolean = pge.utils.errormsginit(error)  

Parameters:  
error – A valid error number.  
Returns:  
true on success, otherwise false.  

Example:  
result = pge.utils.errormsginit(0×80002013)  

Notes:  
None.  

# pge.utils.msgupdate()  
Update the message dialog.  

number = pge.utils.msgupdate()  

Parameters:  
None.  

Returns:  
The current state of the dialog. PGE_UTILS_DIALOG_RUNNING if the dialog is still running, PGE_UTILS_MSG_DIALOG_RESULT_YES if the user selected yes, PGE_UTILS_MSG_DIALOG_RESULT_NO if the user selected no, PGE_UTILS_MSG_DIALOG_RESULT_BACK if the user cancelled, else an error code.  

Example:  
state = pge.utils.msgupdate()  

Notes:  
pge.utils.msgupdate() should be called after pge.gfx.enddrawing() but before pge.gfx.swapbuffers().  

# pge.utils.oskinit()  
Initialise the on-screen keyboard.  

boolean = pge.utils.oskinit([description], [initialtext])  

Parameters:  
description – Optional argument. The description that is displayed to the user within the OSK.  
initialtext – Optional argument. The initial text that is displayed to the user in the edit field.  
Returns:  
true on success, otherwise false.  

Example:  
result = pge.utils.oskinit(“Enter name.”, “John Doe”)  

Notes:  
None.  

# pge.utils.oskupdate()  
Update the on-screen keyboard.  

boolean, string = pge.utils.oskupdate()  

Parameters:  
None.  
  
Returns:  
A boolean representing if the OSK has finished and the text that the user entered.  

Example:  
done, text = pge.utils.oskupdate()  

Notes:  
pge.utils.oskupdate() should be called after pge.gfx.enddrawing() but before pge.gfx.swapbuffers().  

# pge.utils.saveinit()  
Initialise the savedata dialog for saving.  

boolean = pge.utils.saveinit(data, name, title, subtitle, detail)  

Parameters:  
data – The data to save, as a string.  
name – 8 character string for the name of the save.  
title – The title that is displayed in the savedata dialog.  
subtitle – The subtitle that is displayed in the savedata dialog.  
detail – The save detail that is displayed in the savedata dialog.  

Returns:  
true on success, otherwise false.  

Example:  
result = pge.utils.saveinit(“score = 10″, “GAME00000″, “Title”, “Sub Title”, “Detail”)  

Notes:  
See the savedata sample for further information.  

# pge.utils.autosaveinit()  
Initialise the savedata dialog for auto saving.  

boolean = pge.utils.saveinit(data, name, title, subtitle, detail)  

Parameters:  
data – The data to save, as a string.  
name – 8 character string for the name of the save.  
title – The title that is displayed in the savedata dialog.  
subtitle – The subtitle that is displayed in the savedata dialog.  
detail – The save detail that is displayed in the savedata dialog.  

Returns:  
true on success, otherwise false.  

Example:  
result = pge.utils.saveinit(“score = 10″, “GAME00000″, “Title”, “Sub Title”, “Detail”)  

Notes:  
See the savedata sample for further information.  

# pge.utils.loadinit()  
Initialise the savedata dialog for loading.  

boolean = pge.utils.loadinit(datasize, name)  

Parameters:  
datasize – The maximum size of the data to load.  
name – 8 character string for the name of the save.  

Returns:  
true on success, otherwise false.  

Example:    
result = pge.utils.loadinit(10, “GAME00000″)  

Notes:  
See the savedata sample for further information.  
  
# pge.utils.autoloadinit()  
Initialise the savedata dialog for auto loading.  

boolean = pge.utils.autoloadinit(datasize, name)  

Parameters:  
datasize – The maximum size of the data to load.  
name – 8 character string for the name of the save.  
Returns:  
true on success, otherwise false.  

Example:  
result = pge.utils.autoloadinit(10, “GAME00000″)  

Notes:  
See the savedata sample for further information.  

# pge.utils.deleteinit()  
Initialise the savedata dialog for deleting.  
  
boolean = pge.utils.deleteinit(name)  

Parameters:  
name – 8 character string for the name of the save.  
Returns:  
true on success, otherwise false.  

Example:  
result = pge.utils.deleteinit(“GAME00000″)  

Notes:  
See the savedata sample for further information.  

# pge.utils.savedataupdate()  
Update any of the savedata dialogs.  

number, [string] = pge.utils.savedataupdate()  

Parameters:  
None.  
Returns:  
The current state of the dialog. PGE_UTILS_DIALOG_RUNNING if the dialog is still running, 0 on success or 1 if the user cancelled. For loading events the string return value will contain the data loaded, on success.  
Example:  
state, data = pge.utils.savedataupdate()  

Notes:  
See the savedata sample for further information.  

# pge.utils.nickname()  
Retrieve the system nickname.  

string = pge.utils.nickname()  

Parameters:  
None.  

Returns:  
The nickname as a string.  

Example:  
nickname = pge.utils.nickname()  

Notes:  
None.  
  
# pge.utils.psid()  
Retrieve the PSID.  

string = pge.utils.psid()  

Parameters:  
None.  

Returns:  
The PSID as a string.  

Example:  
psid = pge.utils.psid()  

Notes:  
None.  

# pge.utils.language()  
Retrieve the system language.  

number = pge.utils.language()  

Parameters:  
None.  

Returns:  
The system language. One of PGE_UTILS_LANGUAGE_JAPANESE, PGE_UTILS_LANGUAGE_ENGLISH, PGE_UTILS_LANGUAGE_FRENCH, PGE_UTILS_LANGUAGE_SPANISH, PGE_UTILS_LANGUAGE_GERMAN, PGE_UTILS_LANGUAGE_ITALIAN, PGE_UTILS_LANGUAGE_DUTCH, PGE_UTILS_LANGUAGE_PORTUGUESE, PGE_UTILS_LANGUAGE_RUSSIAN, PGE_UTILS_LANGUAGE_KOREAN, PGE_UTILS_LANGUAGE_CHINESE_TRADITIONAL or PGE_UTILS_LANGUAGE_CHINESE_SIMPLIFIED.  

Example:  
language = pge.utils.language()  

Notes:  
None.  

# pge.utils.mac()  
Retrieve the MAC.  

string = pge.utils.mac()  

Parameters:  
None.  

Returns:  
The MAC as a string.  

Example:  
mac = pge.utils.mac()  

Notes:  
None.  

# pge.utils.mssize()  
Retrieve the memory stick size.  

number = pge.utils.mssize()  

Parameters:  
None.  

Returns:  
The size of the memory stick, in megabytes.  

Example:  
mssize = pge.utils.mssize()  

Notes:  
None.  

# pge.utils.msfreesize()  
Retrieve the free space on the memory stick.  

number = pge.utils.msfreesize()  

Parameters:  
None.  

Returns:  
The free space on the memory stick, in megabytes.  

Example:  
msfreesize = pge.utils.msfreesize()  

Notes:  
None.  

# pge.utils.freeram()  
Retrieve the free RAM space.  

number = pge.utils.freeram()  

Parameters:  
None.  

Returns:    
The free RAM available in bytes, accurate to 512kb.  

Example:  
freeram = pge.utils.freeram()  

Notes:  
None.  

# pge.utils.freevram()  
Retrieve the free VRAM space.  

number = pge.utils.freevram()  

Parameters:  
None.  
  
Returns:  
The free VRAM available in bytes.  

Example:  
freevram = pge.utils.freevram()  

Notes:  
None.  
