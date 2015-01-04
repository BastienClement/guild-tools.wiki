```bash
#!/bin/bash
cd /home/fs/guild-tools/
PID=$(cat /home/fs/guild-tools/target/universal/stage/RUNNING_PID)
git pull --rebase
sbt clean compile stage && kill -TERM $PID
```