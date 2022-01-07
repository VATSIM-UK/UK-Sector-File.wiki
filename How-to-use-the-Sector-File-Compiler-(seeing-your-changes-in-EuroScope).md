

So you've made some changes in the repository, but now you want to know how they look on EuroScope.

If you're making quick changes, then one option is to just edit your own .sct/.ese. However, with larger changes, it can be very easy to forget what has been changed just in your local files, and what you've changed in the repo. For most issues, therefore, the best way is to use the Compiler.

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

The Compiler will have saved into your Downloads folder. We need to move it into the root of the folder containing your repo. It will then look something like this:
![image](https://user-images.githubusercontent.com/14115426/148580923-5d7aec94-38a0-4f45-83c1-c8d188fc5ab9.png)

To run it on Windows, we need to add .exe to the end of the filename to be able to run it. E.g. `cli-windows-x64` becomes `cli-windows-x64.exe`

Git is configured so that it should ignore the new .exe, and so shouldn't ask you if you want to commit the file.

We also need to create a new folder - call this `.bin`.

Your repo folder should now look like this:

![image](https://user-images.githubusercontent.com/14115426/148583854-0f6b8951-5094-491c-84eb-554b220ee9db.png)


# Running the compiler

We can now run the compiler. In the top bar, where the filepath is, replace this with `powershell` and click enter:
![image](https://user-images.githubusercontent.com/14115426/148582168-6301f5d3-f3c8-4527-8de5-583f5ae81d21.png)

This will open a Powershell window. This is where we will run the command for the compiler.

For the purposes of this how-to, the command you want to run is:
`./cli-windows-x64.exe --config-file compiler.config.json --no-wait`

> What do this mean? \
> `./` allows us to run the command \
> `cli-windows-x64.exe` is the name of the file \
> `--config-file` sets the config file we want to use - that's the one included with the repo, compiler.config.json \
> `--no-wait` means that the compiler doesn't require a keypress to exit

The compiler will then run, if everything is setup correctly, and the output should look like this (if your changes pass the validation):
![image](https://user-images.githubusercontent.com/14115426/148585902-fa0ac82d-f9b1-4a5e-92fe-d9c6da38ceaf.png)

If your changes did not pass the validation, the compiler will output a list of errors, which must be fixed in order to compile. These are usually fairly self-explanatory (check formatting, etc.), but if you run into trouble #sector_file_development on the VATSIM UK Discord is your friend.

Inside the .bin folder we made earlier, the compiled files can be found:

![image](https://user-images.githubusercontent.com/14115426/148587176-72a67cff-4349-42c9-a9fa-6bc49a4c33f9.png)

# Checking them in EuroScope

These can then be loaded in EuroScope under Open SCT -> Load Sector File. You will then need to reload the ASR you wish to check.
# If you are an existing contributor and have already pushed the changes to a PR

If the changes are already published to a PR, then on the PR page, click the 'Checks' tab. 
![image](https://user-images.githubusercontent.com/14115426/148569946-9fc1a6a9-1119-430b-a840-378adadf520a.png)

If there is a green tick, this means that the changes have validated correctly and the files have been compiled.
![image](https://user-images.githubusercontent.com/14115426/148570312-026210e5-6020-4817-9d00-c62cc57fb9b6.png)

Click on 'Compile and Validate'. ![image](https://user-images.githubusercontent.com/14115426/148570507-b5dc9f4e-9c2a-499b-9cf7-afda104ffa05.png)

At the bottom of that page is an 'Artifacts' section - click on 'UK Sector File', which will download a .zip file. 
![image](https://user-images.githubusercontent.com/14115426/148571975-478a78ab-778f-4812-9daa-928c62693da5.png)

This can be unzipped and loaded into EuroScope.

