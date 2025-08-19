Download the Quick start from the latest release. <br>
Copy the `dynamicopmodeloader.aar` file into the project root and the `lua` directory to `TeamCode/src/main/java`.

Open build.gradle for the teamcode module.
Add this line to the dependencies block
```gradle
implementation files(getProjectDir().parent + "/opmodeloader.aar")
```

Then do a gradle sync and everything should be installed.