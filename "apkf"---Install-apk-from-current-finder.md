In this adb workflow, keyword `apk` is very useful to search and list apk files, then dump package info or trigger installation flow.

While there are some situations that:
- the desired apk files are not indexed by mac,
- or there are ambiguous filenames, like those `app-release.apk` scattered everywhere,
- or you just want open the apk file in the Finder folder right in front of you.

On these cases, keyword `adbf` would be helpful.

1. Navigate Finder to `~/Downloads` and type `apkf` to list apks files under it.

<img width="600" alt="keyword apkf to list apk files under Downloads folder" src="https://user-images.githubusercontent.com/6925920/58305877-27a07a00-7e2c-11e9-8ddc-70463a798993.png">


2. Filter result with input "goo" to find the desired apk files.

<img width="600" alt="filter with arguments to refine results" src="https://user-images.githubusercontent.com/6925920/58306085-e9f02100-7e2c-11e9-96d8-ce46d55281ce.png">

3. Select one item will trigger the apk info and installer flow.

<img width="600" alt="select one item to show apk info and install option" src="https://user-images.githubusercontent.com/6925920/58306433-0e98c880-7e2e-11e9-8a03-4f54a2efc93a.png">
