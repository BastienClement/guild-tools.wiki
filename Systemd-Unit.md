/etc/systemd/system/tools.service

```[Unit]
Description=FromScratch Tools
After=network.target
 
[Service]
Type=simple
User=fs
PIDFile=/home/fs/guild-tools/target/universal/stage/RUNNING_PID
 
ExecStartPre=/bin/sh -c 'cd /home/fs/guild-tools/target/universal/stage ; /bin/rm -f RUNNING_PID'
ExecStart=/bin/sh -c 'cd /home/fs/guild-tools/target/universal/stage/bin ; /home/fs/guild-tools/target/universal/stage/bin/guild-tools'
ExecStop=/bin/kill $MAINPID
ExecStopPost=/bin/rm -f /home/fs/guild-tools/target/universal/stage/RUNNING_PID
ExecRestart=/bin/kill $MAINPID
Restart=always
 
[Install]
WantedBy=multi-user.target
```