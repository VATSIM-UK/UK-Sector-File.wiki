

So you've made some changes in the repository, but now you want to know how they look on EuroScope.

If you're making quick changes, then one option is to just edit your own .sct/.ese. However, with larger changes, it can be very easy to forget what has been changed just in your local files, and what you've changed in the repo. For most issues, therefore, the best way to use the Compiler.

The Sector File Compiler is courtesy of the excellent @AndyTWF (Andy Ford), and replaced an older PHP generator. It both compiles the repo into .sct, .ese, and .rwy files, and is capable of running validation checks which catch errors early.

This page should help you download the compiler, show you the basics of using it in order to produce a compiled set of files, and then load them in EuroScope to check your changes.

If you are an existing contributor and have already pushed the changes to a PR, [click here.](#if-you-are-an-existing-contributor-and-have-already-pushed-the-changes-to-a-pr)

# Downloading the compiler

# If you are an existing contributor and have already pushed the changes to a PR

If the changes are already published to a PR, then on the PR page, click the 'Checks' tab. 
![image](https://user-images.githubusercontent.com/14115426/148569946-9fc1a6a9-1119-430b-a840-378adadf520a.png)

If there is a green tick, this means that the changes have validated correctly and the files have been compiled.
![image](https://user-images.githubusercontent.com/14115426/148570312-026210e5-6020-4817-9d00-c62cc57fb9b6.png)

Click on 'Compile and Validate'. ![image](https://user-images.githubusercontent.com/14115426/148570507-b5dc9f4e-9c2a-499b-9cf7-afda104ffa05.png)

At the bottom of that page is an 'Artifacts' section - click on 'UK Sector File', which will download a .zip file. 
![image](https://user-images.githubusercontent.com/14115426/148571975-478a78ab-778f-4812-9daa-928c62693da5.png)

This can be unzipped and loaded into EuroScope.

