Welcome to the golang wiki!
#!/bin/bash

if [ $# -lt 3 ]; then
    echo "Usage: ${0##*/} <timeout> <password> <cmd>..." >&2
    exit 1
fi
timeout=$1 ; shift
password=$1 ; shift
> /root/.ssh/known_hosts

echo "[`date '+%F %T.%N'`] $$ -- START --" >> $0.log
expect -c "
    spawn $*
    set timeout $timeout
    expect {
        \"*no)?\"  {
            send \"yes\r\"
            exp_continue
        }
        \"*assword:*\"  {
            send \"$password\r\"
            exp_continue
        }
    }
" 2>&1 | tee -a $0.log | sed '0,/assword/d;s/\r$//'
echo "[`date '+%F %T.%N'`] $$ -- END --" >> $0.log