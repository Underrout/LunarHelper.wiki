**Note: This section assumes you have previously performed the steps in [Setting up Lunar Helper (new project)](Setting-up-Lunar-Helper-(new-project)) as well as the steps in [Setting up Lunar Monitor](Setting-up-Lunar-Monitor)**

# Building

If you've followed all the steps so far, you should now be fully ready to create a fresh output ROM using Lunar Helper which you can then edit!

Navigate to your `LunarHelper` folder, in the ongoing example, this would be `MyHack/LunarHelper`. As a reminder, this is what the project looks like in this example (your project's structure can look slightly different, just make sure your configuration is accurate):

```
MyHack/
├── LunarHelper/
│   ├── LunarHelper.exe
│   ├── config_project.txt
│   ├── config_user.txt
│   └── asar.dll
├── Other/
├── Tools/
├── Levels/
└── Build/
```

Open `LunarHelper/LunarHelper.exe`, you should be greeted by a screen like this:

![LunarHelper_toU82mTfQ0](https://user-images.githubusercontent.com/8695490/200616506-edaa1b47-fcaf-428b-9ab0-18099cf43af6.png)

Pressing `H` will explain each of the available functions, but for now we will focus only on the `B - (Re)Build` function. All (remaining) functions will later be explained in [Using Lunar Helper](Using-Lunar-Helper).

Go ahead and press `B` to start the build now!

![LunarHelper_hj6A68Yfsv](https://user-images.githubusercontent.com/8695490/200617729-79a07377-ee38-4c21-a971-645c6e060165.png)

If you've followed the instructions so far, you should see something similar to this. If you get any errors, ensure that your configuration variables are all correctly set up.

As you can see, Lunar Helper was about to insert our hack's graphics, but couldn't find them, since we haven't exported them yet!

Trying to import graphics without exporting them first would lead to an error, so Lunar Helper is offering to create a vanilla graphics folder for us by exporting them from the temporary ROM that has been patched with the `initial_patch.bps` file. Go ahead and press `Y` to make Lunar Helper do this:

![LunarHelper_GtQcKpSvJI](https://user-images.githubusercontent.com/8695490/200618697-5a820835-c198-4b2b-be72-f4c3e242602c.png)

Go ahead and press `Y` for any remaining prompts like this that come up as well.

![LunarHelper_3ta2qkB6zr](https://user-images.githubusercontent.com/8695490/200620887-b73bf532-0811-42d1-83c9-b29df31e6178.png)

Once you see this, the build has succeeded and you have built your first ROM, congratulations!

(Note that all of the `Y` pressing was only necessary because this was our first build, you won't have to do it every time, I promise!)

# Finishing up

Feel free to move on to [Using Lunar Helper](Using-Lunar-Helper) now.