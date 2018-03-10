This demonstrates how I get real time telemetry graphs using kOS.
I put an extra processor on my ship. It will be dedicated to logging whatever data I want.
For this example, the "sensor processor" is going run sensors.ks.
Sensors.ks starts by making a backup of the existing testlog.csv, then deletes the content of testlog.csv. Then, it goes into an endless loop adding data to the file until I either revert... or crash, and then revert.
> //BOOT 0.0.2
WAIT 1.
CORE:PART:GETMODULE("kOSProcessor"):DOEVENT("Open Terminal").
COPYPATH("0:/SENSORS.KS", "1:/SENSORS.KS").
PRINT "BOOT COMPLETE".

WAIT 2.
SET RESET_LOG TO LIST("0:/LOGS/TESTLOG.CSV").
RESET_LOG:CLEAR().


WAIT 2.
RUN SENSORS.KS.
> 