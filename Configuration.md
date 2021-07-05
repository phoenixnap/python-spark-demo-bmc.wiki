Define BMC resources you want to deploy in the `server-settings.conf` file. This file must contain the following configurations:

- `ssh-key` - your SSH key because password login is disabled by default
- `servers_quantity` - number of servers you want to deploy
- `type` - server instance name
- `hostname` - hostname for the servers
- `description` - up to 250 characters (optional)
- `public` - (boolean) if TRUE, your servers will be assigned 5 public IP addresses
- `location` - data center location for the servers
- `os` - operating system name

## Example configuration

This configuration will deploy three `s1.c1.small` servers with the Ubuntu operating system in the Phoenix data center. 

```
{
"ssh-key" : "ssh-rsa xxxxxx== username",
"servers_quantity" : 3,
"type" : "s1.c1.small",
"hostname" : "spark",
"description" : "spark",
"public" : True,
"location" : "PHX",
"os" : "ubuntu/bionic"
}
```
For a detailed list of API resources, server instance names, locations, and available operating systems, visit the [API resources](https://github.com/phoenixnap/python-spark-demo-bmc/wiki/API-resources) wiki page. 