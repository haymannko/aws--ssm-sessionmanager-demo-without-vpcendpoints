### Install SessionManager Plugin
```
https://docs.aws.amazon.com/systems-manager/latest/userguide/install-plugin-macos-overview.html
```
```
curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/mac_arm64/session-manager-plugin.pkg" -o "session-manager-plugin.pkg"
```
```
sudo installer -pkg session-manager-plugin.pkg -target /

sudo ln -s /usr/local/sessionmanagerplugin/bin/session-manager-plugin /usr/local/bin/session-manager-plugin
```
```
rm -rf session-manager-plugin.pkg 
```
### Drawing
![alt text](images/image-1.png)

```
terraform ini
terraform fmt
terraform validate
terraform plan
terraform apply --auto-approve
terraform output
terraform state list
```

### Terraform Outputs
```
Outputs:

instance_ids = {
  "instance01" = "i-070bd9e9715963788"
  "instance02" = "i-0c190448541dcc0d9"
  "instance03" = "i-0f1527b3adb2267c0"
}
session_manager_commands = {
  "instance01" = "aws ssm start-session --target i-070bd9e9715963788"
  "instance02" = "aws ssm start-session --target i-0c190448541dcc0d9"
  "instance03" = "aws ssm start-session --target i-0f1527b3adb2267c0"
}
session_manager_role_arn = "arn:aws:iam::730335566159:role/frontend-session-manager-role"
```

## To Connect to your private EC2 instances
### To connect to private instance 01
```
$ aws ssm start-session --target i-070bd9e9715963788

Starting session with SessionId: dev-user-dktloer544pfpoy9dqrlupfr24
$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enX0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc fq_codel state UP group default qlen 1000
    link/ether 06:ff:e2:14:9a:c9 brd ff:ff:ff:ff:ff:ff
    inet 10.0.253.148/24 metric 100 brd 10.0.253.255 scope global dynamic enX0
       valid_lft 2965sec preferred_lft 2965sec
    inet6 fe80::4ff:e2ff:fe14:9ac9/64 scope link 
       valid_lft forever preferred_lft forever
$ hostname
ip-10-0-253-148
```
### To connect to private instance 02
```
$ aws ssm start-session --target i-0c190448541dcc0d9

Starting session with SessionId: dev-user-8f8s4i4dbt5cvfiuxagz6ly4eu
$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enX0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc fq_codel state UP group default qlen 1000
    link/ether 02:ff:c1:6e:57:65 brd ff:ff:ff:ff:ff:ff
    inet 10.0.254.63/24 metric 100 brd 10.0.254.255 scope global dynamic enX0
       valid_lft 2827sec preferred_lft 2827sec
    inet6 fe80::ff:c1ff:fe6e:5765/64 scope link 
       valid_lft forever preferred_lft forever
$ hostname
ip-10-0-254-63
```

### To connect to private instance 03
```
$ aws ssm start-session --target i-0f1527b3adb2267c0

Starting session with SessionId: dev-user-8a33h75nhjy86soucl6t2pyzse
$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enX0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc fq_codel state UP group default qlen 1000
    link/ether 0a:ff:cc:95:28:c1 brd ff:ff:ff:ff:ff:ff
    inet 10.0.255.66/24 metric 100 brd 10.0.255.255 scope global dynamic enX0
       valid_lft 2514sec preferred_lft 2514sec
    inet6 fe80::8ff:ccff:fe95:28c1/64 scope link 
       valid_lft forever preferred_lft forever
$ hostname
ip-10-0-255-66
```

### ![alt text](images/image.png)

### Donot forget to destroy resources
```
terraform destroy --auto-approve
```
