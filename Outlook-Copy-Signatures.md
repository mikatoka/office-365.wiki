How Do I Export/Import Outlook Signatures?
Your Outlook signature is saved locally on your computer and won't be carried over to another computer with the rest of your mailbox content. In this article, you'll find steps to export your signature from your first computer and import it onto your second computer.

This article is for Outlook users with Hosted Exchange and POP/IMAP mailboxes. Microsoft 365 users with Outlook 365 have the advantage of a [roaming signature](https://support.microsoft.com/en-us/office/outlook-roaming-signatures-420c2995-1f57-4291-9004-8f6f97c54d15).

[Export Signatures](https://support.intermedia.com/app/articles/detail/a_id/10081/~/how-do-i-export%2Fimport-outlook-signatures%3F#EXS).
[Import Signatures](https://support.intermedia.com/app/articles/detail/a_id/10081/~/how-do-i-export%2Fimport-outlook-signatures%3F#IMPS).
Note: This process is only available for Outlook for Windows. If you're having trouble copying your Outlook signature, you may want to try an alternative solution. You can find step-by-step instructions for adding an email signature in Outlook for both Windows and Mac in the [Workaround section](https://support.intermedia.com/app/articles/detail/a_id/10081/~/how-do-i-export%2Fimport-outlook-signatures%3F#WORND) below.

Export Signatures
Suppose you have created customized signatures that you want to replicate on another computer using Outlook. In that case, you may want to back up all custom signature files in the default Outlook directory. 

To open the default folder for Outlook files:

Go to Start > Run.
Insert the following path: %USERPROFILE%\AppData\Roaming\Microsoft\Signatures.
Click Enter to open the folder. 
Each signature has its file and uses the name that you gave the signature when you created it. For example, if you created a signature named ExampleSignature, the following files are created in the Signatures folder:

ExampleSignature.htm — Hypertext Markup Language (HTML) auto signature.
ExampleSignature.rtf — Microsoft Outlook Rich Text Format (RTF) auto signature.
ExampleSignature.txt — Plain text format auto signature.

To back up the signatures, the mentioned three files can be copied and pasted to the necessary locations.

Import Signatures
To import the Outlook signatures to the new PC, navigate to C:\Users\%USERNAME%\AppData\Roaming\Microsoft\Signatures, and paste the signatures you backed up before.



To use the exported signatures in Outlook, Compose a New email > navigate to Insert tab > and then Signature. Your imported signatures should be available here.


Workaround
This instruction provides a step-by-step guide on setting up your signature on a new computer by extracting it from a message sent earlier from a different computer.

Windows:

Launch Outlook and go to the Sent Items folder.
Locate an email that contains the signature you want to copy.
Highlight the signature text by selecting it with your mouse or keyboard.
Right-click on the highlighted text and select Copy from the context menu, or use the keyboard shortcut Ctrl+C.
Open the signature menu and follow the steps on  [How To Create An Email Signature](https://support.intermedia.com/app/articles/detail/a_id/19015).
Right-click on the text box and select Paste from the context menu, or use the keyboard shortcut Ctrl+V.
Click OK to save your new signature.
Mac:

Open Outlook on your Mac and go to the Sent Items folder.
Find an email that includes the signature you want to copy.
Select the signature's text and copy it by pressing ⌘+C or right-clicking and selecting Copy from the context menu.
Open the signature menu and follow the steps on  [How To Create An Email Signature](https://support.intermedia.com/app/articles/detail/a_id/19015).
Click on the text box below the Signature name field and paste the signature text you copied earlier by pressing ⌘+V or right-clicking and selecting Paste from the context menu.
Click OK to save your new signature.