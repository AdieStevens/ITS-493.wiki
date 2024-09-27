# Single Port Tunneling

**In some cases, for some reason, you cannot communicate directly with a service that is running on a target.  This can occur when**

* The service is bound to an interface you cannot communicate with (like 127.0.0.1)

* The service is inaccessible due to firewalls (firewalld) or other filtering devices (a vyos or pfsense firewall).  It is possible that you have access to another target that can access the intended victim.

* You just don't happen to have access to msfconsole or some of the kali built in tunneling and proxy tools.


## Scenario 1: Forward Tunnel

**Our first scenario involves a target based web server listening only to localhost.  We do have SSH access as a limited user to that host but cannot browse directly to the vulnerable web service.

We will use an SSH forward tunnel to make this happen.**

**Step 1:**

* Create traditional SSH session with rocky using our known credentials
* Create some very basic html content
* Run python web server on high port, 8000 - 9000
* Attempt to access webpage (This will fail beacuse rocky default fw config) 

![{12E0B048-8C1B-4D92-A812-FBF39597E7AC}](https://github.com/user-attachments/assets/12e23959-4276-4dab-9cc6-793e264653b7)

**Step 2: Forward Tunnel**

Our job now is to get around that pesky firewalld running on Rocky.  We will create a tunnel through our ssh session such that we can bind to a local port on kali, have the communications traverse the ssh tunnel and be redirected to the port of our choice on the other end.  The other end of the tunnel can be a local address as in this example or could be another IP address and port altogether. This is known as pivoting in Red team parlance. 

![{98957B4E-B988-4908-9079-1315A1B60E45}](https://github.com/user-attachments/assets/02782e58-dfc5-4cf4-bd41-f43d99463130)

* N means don't execute a remote command

* L binds kali local address 0.0.0.0 port 9111 to remote address 10.0.17.200 port 6789 (change this to yours)
 
The ssh server does not have to be the same system as the target but could be an intermediary between attacker and target.

![{A5C89D25-6D46-4A9B-BDA8-8EF3B7886327}](https://github.com/user-attachments/assets/b3f0e982-da54-4f35-8f2b-5f16cc8a1cc2)

## Scenario 2: 

Let's say you don't have direct SSH access to the target but rather you have an interactive console like a reverse shell that you acquired during the process of landing a foothold on the target. Furthermore, maybe the target does not have SSH services running at all. 

We can still use the SSH client on the target to create a tunnel. In this case Kali would be the SSH server. 

Great care needs to be taken so that your target doesn't actually reach over and exploit you.

**Step 1:**

* Determine IP on Kali: 

![{3BDB9474-2C3F-43DA-BD1F-95BC44F80700}](https://github.com/user-attachments/assets/67ee776e-906b-4fcf-aadb-58625aa2eac8)


* Create a netcat listener on kali:

![{8D2ACD91-F6D7-42DB-92C6-9668F6ED9573}](https://github.com/user-attachments/assets/6d07ac2a-1d33-4835-b3e5-eb363ab7d128)


* invoke a bash reverse shell on rocky:

![{C8618F23-F70C-45E5-A631-11B4314650DC}](https://github.com/user-attachments/assets/1bdc8a9a-1df1-4086-8f74-fdc626162e7b)

* catch the shell on kali: 

![{30965BFE-1DAE-44B3-97D4-AFEFEEEEAB8B}](https://github.com/user-attachments/assets/025d5d78-0cfb-42e7-9958-34f99893dd53)


**Step 2:**

* Create limited user on Kali. The only way to SSH will be via public key.

![{68EE3C72-D2BE-4F09-A606-3E0F35311C72}](https://github.com/user-attachments/assets/732d0944-a13e-4042-b7d8-dfab9137a7a9)

* Create passwd for user

**Step 3:**

* Create a keypair on the target without interactive prompts: 

```
cd adie_throwaway
ssh-keygen -N "" -C adie_throwaway -f adie_throwaway
cat adie_throwaway
# Copy the key 
```

**Step 4: **


* Transfer the public key to the throwaway user's authorized_keys file. You will need to apply permissions to the .ssh folder and the authorized_keys file.


```
mkdir .ssh
nano authorized_keys
# paste ket into file
cat authroized_keys
chmod 700. 
chmod 600 authorized_keys
```

* Start sshd on kali (this implies you turn sshd off when you are done with the exercise)

Now, on rocky, you are going to connect back to kali with the following syntax. Change the python listening port to your own.

![{3F6F0F69-86F3-4AC9-B994-3D9EBA339BF1}](https://github.com/user-attachments/assets/dc36c8b1-8992-4fae-9b69-bda3753c5214)

**NOTE:** Single port forwarding is very useful but it is not appropriate if you need to attack or scan multiple ports.  Later in the semester we will address the problem by looking at SOCKS proxies such as Redsocks, ProxyChains and mfsconsole's built in SOCKS proxy.
