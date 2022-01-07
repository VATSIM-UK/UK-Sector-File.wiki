

So you've made some changes in the repository, but now you want to know how they look on EuroScope.

If you're making quick changes, then one option is to just edit your own .sct/.ese. However, with larger changes, it can be very easy to forget what has been changed just in your local files, and what you've changed in the repo. For most issues, therefore, the best way to use the Compiler.

The Sector File Compiler is courtesy of the excellent @AndyTWF (Andy Ford), and replaced an older PHP generator. It both compiles the repo into .sct, .ese, and .rwy files, and is capable of running validation checks which catch errors early.

This page should help you download the compiler, show you the basics of using it in order to produce a compiled set of files, and then load them in EuroScope to check your changes.

If you are an existing contributor and have already pushed the changes to a PR, [click here.](#if-you-are-an-existing-contributor-and-have-already-pushed-the-changes-to-a-pr)

# Downloading the compiler

The Compiler repo can be found at [https://github.com/VATSIM-UK/sector-file-compiler](https://github.com/VATSIM-UK/sector-file-compiler). The README contains plenty of useful information on advanced configuration, etc., but that's outside the scope of this how-to.
We want to download the latest version of the Compiler. Go to [https://github.com/VATSIM-UK/sector-file-compiler/releases](https://github.com/VATSIM-UK/sector-file-compiler/releases). The top one is the latest, and each release has a set of 'Assets' attached:
![image](https://user-images.githubusercontent.com/14115426/148574297-5d36273d-4517-48d4-8a7b-305e4592e4a5.png)

You will need to download the one relevant for your operating system (for most users, this will be the Windows one - cli-windows-x64). Just click it to download.

The following instructions will be mostly Windows-specific - if you are a Linux or a Mac user, and you are unsure of how to proceed, just put a message in the #sector_file_development channel on the VATSIM UK Discord and we'd be happy to help.

# Preparing the compiler

The Compiler will have saved into your Downloads folder. We need to move it into the folder containing your repo. It will then look something like this:
![image](https://user-images.githubusercontent.com/14115426/148580923-5d7aec94-38a0-4f45-83c1-c8d188fc5ab9.png)

To run it on Windows, we need to add .exe to the end of the filename to be able to run it. E.g. `cli-windows-x64` becomes `cli-windows-x64.exe`

Git is configured so that it should ignore the new .exe, and so shouldn't ask you if you want to commit the file.

# If you are an existing contributor and have already pushed the changes to a PR

If the changes are already published to a PR, then on the PR page, click the 'Checks' tab. 
![image](https://user-images.githubusercontent.com/14115426/148569946-9fc1a6a9-1119-430b-a840-378adadf520a.png)

If there is a green tick, this means that the changes have validated correctly and the files have been compiled.
![image](https://user-images.githubusercontent.com/14115426/148570312-026210e5-6020-4817-9d00-c62cc57fb9b6.png)

Click on 'Compile and Validate'. ![image](https://user-images.githubusercontent.com/14115426/148570507-b5dc9f4e-9c2a-499b-9cf7-afda104ffa05.png)

At the bottom of that page is an 'Artifacts' section - click on 'UK Sector File', which will download a .zip file. 
![image](https://user-images.githubusercontent.com/14115426/148571975-478a78ab-778f-4812-9daa-928c62693da5.png)

This can be unzipped and loaded into EuroScope.

