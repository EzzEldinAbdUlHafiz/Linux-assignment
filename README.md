# Create a system user (no login shell, no home directory) named webapp_user. This user will own the application files.
```bash
sudo useradd -r -M -s /sbin/nologin webapp_user
```

# Create a system group named webapp_support.
```bash
sudo groupadd -r webapp_support
```

# Create a regular user named support1. Ensure this user is added to the webapp_support group as a secondary group.
```bash
sudo useradd -m -G webapp_support support1
```

# Create the following directory tree under /opt/webapp/:
```bash
sudo mkdir -p /opt/webapp/
cd /opt/webapp
sudo mkdir bin
sudo mkdir config
sudo mkdir logs
tree /opt/webapp/
```


# Change the ownership of the entire /opt/webapp/ directory and all its contents to be owned by the user webapp_user and the group webapp_support
```bash
sudo chown -R webapp_user:webapp_support /opt/webapp/
```


# Set directory permissions so that:
### webapp_user has full read, write, and execute access to everything.
### Members of the webapp_support group can:
#### ▪ Read and list contents of the config/ and logs/ directories.

#### ▪ Read files inside config/ and logs/.

#### ▪ Have no access (cannot list, read, or write) to the bin/ directory.

### All other users on the system (others) must have no access to any part of /opt/webapp/
```bash
sudo chmod 750 /opt/webapp
sudo chmod -R 700 /opt/webapp/bin
sudo chmod 750 /opt/webapp/config
sudo chmod 750 /opt/webapp/logs
sudo chmod -R 740 /opt/webapp/config/*
sudo chmod -R 740 /opt/webapp/logs/*
```

