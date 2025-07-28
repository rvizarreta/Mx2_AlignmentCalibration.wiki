## Copy file from GPVM to my local environment

Sometimes we need to work in our local environment rather than in the gpvm because, well, it is more efficient, especially when working with ROOT files. To copy a file from our GPVM to our local we just need to run:

```bash
scp {host_name}:{source_file_path} {local_path}
```

You can also do the opposite process, this means sending files from your local path to the GPVM:

```bash
scp {local_path} {host_name}:{GPVM_path} 
```

However, depending on how you configured your `ssh_config` (`/private/etc/ssh/ssh_config`) you may face authentication errors (as I did). My suggestion for this is to update your `ssh_config` file with:

```bash
Host host_name
  Hostname hostname.fnal.gov # In my case this would be minervagpvm05.fnal.gov
  User username
  ForwardX11 yes
  ForwardX11Trusted yes
  GSSAPIAuthentication yes
  GSSAPIDelegateCredentials yes
  # GSSAPITrustDns yes
  # GSSAPIKeyExchange yes
  StrictHostKeyChecking no
  UserKnownHostsFile=/dev/null
  PreferredAuthentications gssapi,gssapi-with-mic
```

If you recall from the instructions about how to configure your local computer with kerberos and ssh-ing to MINERvA or DUNE ([here](https://wiki.dunescience.org/wiki/DUNE_Computing/Getting_Started_Tutorial#Getting_Accounts_and_Logging_In_at_Fermilab)), you can notice that there we used host *.fnal.gov, which will host any hostname of IP address. However, with the code above we are using our own host configuration. Now each time we want to ssh we just need to:

```bash
ssh host_name
```

Otherwise don't worry about it and just made the usual configuration on your ssh_config file:

```bash
Host *.fnal.gov
  ForwardX11 yes
  ForwardX11Trusted yes
  GSSAPIAuthentication yes
  GSSAPIDelegateCredentials yes
  # GSSAPITrustDns yes
  # GSSAPIKeyExchange yes
  StrictHostKeyChecking no
  UserKnownHostsFile=/dev/null
  PreferredAuthentications gssapi,gssapi-with-mic
```

Also, for the newest MAC software: The Kerberos ticket was initially stored using macOS’s default KCM credential cache, which some tools (like SSH with GSSAPI) and FNAL systems don’t recognize. By unsetting KRB5CCNAME and explicitly setting it to a file-based path (/tmp/krb5cc_$(id -u)), you redirected Kerberos to use a ticket format compatible with those tools. Running kinit rvizarr@FNAL.GOV then correctly placed the ticket in that file, allowing SSH to authenticate successfully.

```bash
launchctl unsetenv KRB5CCNAME
export KRB5CCNAME=/tmp/krb5cc_$(id -u)
kinit rvizarr@FNAL.GOV
```

## Using SCREEN as a Terminal Multiplexer

This will allow us to create and manage multiple terminal session within a single ssh. The concept behind it relies on detach/attach instances such that they keep running in the background. For example, let's create an instance were the backend will run:

```bash
screen -S backend 
```

Once in there, you can work as normal and everything will stay in that instance. Do not forget to detach once you are done to keep it running on background by the shortcut: `ctrl+a d`.

To reattach to our detached session just do:

```bash
screen -r backend
```

To see all open sessions just do: 

```bash
screen -ls
```

Sometimes, because of the AL9 new security process management the "killUserProcesses" property is set to "yes" by default, killing all user processes running in the background after the login session terminates. To make it work, the loginctl command should be used to configure the login manager and then to enable lingering such that the user manager is spawned at boot and kept after logouts.

```bash
loginctl enable-linger <username>
```



