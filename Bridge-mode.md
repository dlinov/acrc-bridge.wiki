# Assetto Corsa
Bridge mode is the default mode the application works.
- Just run the binary in terminal, run Assetto Corsa, go to the track and make sure the app is connected to the game. **NB:** makes sense to run the game in window mode first to make sure connection works. When confirmed, can go full screen.
- Inspect `appsettings.json` and find `"BridgePort"`. Also find your IP address in your LAN. Remember the values
- Run RaceChrono on your device, Go to "Settings", scroll to "Other devices" and click "Add other device". Choose "RaceChrono DIY" - "TCP/IP", then check "NMEA 0183", "RC2/RC3", provide IP address and port number (default value from config is 19996)
- After the new device is added, enable it in settings, so RaceChrono will read the values from it
- Start new RaceChrono session. If everything is done correctly, RaceChrono should automatically suggest you the track you are driving
- Adjust track reference points in config, if trajectory is not precise enough
- Compare sessions and improve your times 🥇 