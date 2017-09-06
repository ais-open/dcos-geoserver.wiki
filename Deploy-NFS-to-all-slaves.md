List agents: `dcos node --json | jq '.[] | select(.type=="agent") | .id'`

Run commands on agents:
```
cat << EOF > commands.txt
sudo mkdir /shared
sudo mkdir /var/lib/nfs
sudo systemctl enable rpc-statd.service
sudo systemctl restart rpc-statd.service
sudo mount -t nfs master.mesos:/shared /shared
EOF

for node in `dcos node --json | jq '.[] | select(.type=="agent") | .hostname'`
do cat commands.txt | while read line
do dcos node ssh '$line' --master-proxy --private-ip=$node
done
done
```