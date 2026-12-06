# Sentinel-File-Inegrity-Monitor

![Home Page](</docs/sentinel.png>)
Constantly watches specified folders for any changes and reports them to the user.

# How to Launch

You will need a JDK installed on your local machine for this application to run. You can grab builds from [www.oracle.com/java/technologies/downloads](https://www.oracle.com/java/technologies/downloads/).

Before launching, you must set your current working directory to `sentinel`.

```Shell
git clone https://github.com/bmattblake/Sentinel-File-Inegrity-Monitor.git
cd Sentinel-File-Inegrity-Monitor/sentinel
```

If you have Python installed, run `launch.py`.

```Shell
python3 launch.py
```

Otherwise, you must compile and run the program manually.

```Shell
javac Main.java
java Main
```

## Use

1. Select the "Add Folder" button to select the folder(s) that you would like to monitor.
2. Select the "Start" button to begin monitoring for file changes inside of the folders specified in the previous step. File changes will be rocorded in the output table below the watchlist.
3. Press "Stop" whenever you would like to stop watching for changes.

## Planned Updates

* Display the program name that made each file event
* Export button (CSV, TXT)
