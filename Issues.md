# Missing Required Source Folder
Due to how Eclipse works, it does not automatically register some folders from the listed packages above. Eclipse will throw error messages even though the projects exist. Follow these steps to fix this problem.
1. Open the **Problems** window (Opened by default, but you can open it from *Window >> Show View >> Problems* if you can't find it)
2. You'll see a list of errors, only look at the ones related to the src and xtend-gen folders (the others will resolve themselves)

The errors will look like the following:
| Error                                                                                   | Path                           | Type
| --------------------------------------------------------------------------------------- | ------------------------------ | ------
| `Project 'mde.iot.ucm4iot.dsl.ide' is missing required source folder: 'xtend-gen'`      | `mde.iot.ucm4iot.dsl.ide`      | **Build Path Problem**
| `Project 'mde.iot.ucm4iot.dsl.ui.tests' is missing required source folder: 'src'`       | `mde.iot.ucm4iot.dsl.ui.tests` | **Build Path Problem**
| `Project 'mde.iot.ucm4iot.dsl.ui.tests' is missing required source folder: 'xtend-gen'` | `mde.iot.ucm4iot.dsl.ui.tests` | **Build Path Problem**
| `Project 'mde.iot.ucm4iot.dsl.ui' is missing required source folder: 'xtend-gen'`       | `mde.iot.ucm4iot.dsl.ui`       | **Build Path Problem**

3. Right-click on one of those error messages. 
4. Select **Quick Fix**
5. In the window that pops up, select **Configure Build Path**
6. Select **Finish**
7. In the window that pops up, select **Apply and Close**
8. Repeat steps 3-7 for each error message.

**Note:** _in case you're still not able to run the Eclipse Application_
* Make sure the plugins are installed correctly
* Make sure that the packages have been added into your Eclipse workspace correctly

# Error in .xtend files
