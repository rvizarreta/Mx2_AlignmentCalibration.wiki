Data source: https://cdcvs.fnal.gov/redmine/projects/argoncube-2x2-demonstrator/wiki/Wiki

The vnc servers are always running and automatically starts when the computer boots. When connecting for the first time your browser will display a security warning. You are tunneling through ssh so the connection is secure. To access acdaq account in MINOS we need to connect to srv03 through a double SSH tunnel: 

```bash
ssh -L 31443:acd-srv03.fnal.gov:443 acdemo@acd-gw03.fnal.gov
```

Once we do this, we can connect to the VNC server here: https://localhost:31443/