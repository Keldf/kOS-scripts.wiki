This demonstrates how I get real time telemetry graphs using kOS.

***
`CD("0:/LOGS").`
`LIST FILES IN filelist.`
`FOR logfile IN filelist{`
  `IF logfile:NAME = "testlog.csv" {`
    `IF filelist:LENGTH > 99 {`
      `COPYPATH("0:/logs/testlog.csv", ("0:/logs/testlog_backup_" + (filelist:LENGTH) + ".csv")).`
    `}`
    `ELSE IF filelist:LENGTH <= 99 AND filelist:LENGTH > 9 {`
      `COPYPATH("0:/logs/testlog.csv", ("0:/logs/testlog_backup_0" + (filelist:LENGTH) + ".csv")).`
    `}`
    `ELSE IF filelist:LENGTH <= 9 {`
      `COPYPATH("0:/logs/testlog.csv", ("0:/logs/testlog_backup_00" + (filelist:LENGTH) + ".csv")).`
    `}`
    `logfile:CLEAR().}`
`}`