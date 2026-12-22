## 1. What is SSH?
   Answer: SSH stands for Secure Shell. It is a network protocol used to securely connect to and manage remote servers over an encrypted connection.
## 2. What is the default SSH port number?
   Answer: The default SSH port number is 22.
## 3. Which service is responsible for SSH in Linux?
   Answer: The SSH service is managed by sshd (SSH daemon).
   ```
   systemctl status sshd
   ```
## 4. What is the difference between SSH and Telnet?
   Answer:</br>
- SSH provides encrypted communication.
- Telnet sends data in plain text.
- SSH is more secure than Telnet.
## 5. What is the SSH client?
   Answer: An SSH client is a tool used to connect to a remote server securely.</br>
Example:</br>
```
ssh username@server-ip
```
## 6. What is an SSH server?
   Answer: An SSH server runs the SSH daemon (sshd) and accepts secure remote connections from SSH clients.
## 7. Where is the SSH server configuration file located?
   Answer:
   ```
   /etc/ssh/sshd_config
   ```
## 8. How do you check whether SSH is running?
   Answer:
   ```
   systemctl status sshd
   ```
## 9. How do you restart the SSH service?
   Answer:
   ```
   systemctl restart sshd
   ```
## 10. How do you connect to a remote Linux server?
    Answer
    ```
    ssh username@192.168.1.100
    ```


## 2. SSH authentication questions
## 11. What are the types of SSH authentication?
Answer: There are two commonly used methods:
1. Password-based authentication.
2. Public key-based authentication.
## 12. What is SSH key-based authentication?
Answer: SSH key-based authentication allows users to connect to remote servers using a public and private key pair instead of entering a password.
## 13. What is the difference between a public key and a private key?
Answer:
- Public key: Stored on the remote server.
- Private key: Kept securely on the client machine.
## 14. Where are SSH keys stored?
Answer: SSH keys are generally stored in the .ssh directory inside the user's home directory.
   ```
    ~/.ssh/
   ```
## 15. What is the authorized_keys file?
Answer: It stores the public keys of users who are allowed to connect to an account using SSH key-based authentication.<br>

Location:
```
~/.ssh/authorized_keys
```
## 16. What is the known_hosts file?
Answer: It stores the fingerprints of remote SSH servers that a client has previously connected to. It helps verify server identity.
## 17. How do you generate an SSH key?
Answer:
```
ssh-keygen
```
## 18. How do you copy a public key to a remote server?
Answer:
```
ssh-copy-id username@server-ip
```


## 3. SSH configuration questions
## 19. How do you change the default SSH port?
Answer: Edit the SSH configuration file:
```
vi /etc/ssh/sshd_config
```
Change:
```
Port 22
```
To another port, for example:
```
Port 2222
```
Then validate the configuration and restart SSH after allowing the new port through the firewall.
## 20. What is PermitRootLogin?
Answer: It is an SSH configuration parameter that controls whether the root user can log in remotely through SSH.
## 21. How do you disable root login through SSH?
Answer: Edit:
```
vi /etc/ssh/sshd_config
```
Set:
```
PermitRootLogin no
```
Validate and restart the SSH service.
## 22. How do you allow SSH access only to a specific user?
Answer: Use the AllowUsers directive.
```
AllowUsers bijay
```
## 23. How do you check which port SSH is listening on?
Answer:
```
ss -tulnp | grep ssh
```


## 4. Scenario-based SSH interview questions
## 24. You are unable to connect to a Linux server through SSH. How will you troubleshoot?
Answer:
1. Check network connectivity using ping.
2. Check whether the SSH service is running.
3. Verify the SSH port.
4. Check firewall rules.
5. Check security group rules if using AWS.
6. Check SSH configuration and authentication.
## 25. What does Connection Refused mean?
Answer: It generally means the remote server is reachable, but the connection is not being accepted on the requested port. SSH service may be stopped or the port may not be listening.
## 26. What does Permission Denied mean?
Answer: It means SSH authentication failed. Possible reasons include an incorrect password, wrong username, incorrect private key, or improper file permissions.
## 27. What is the use of ssh -v?
Answer: It is used to enable verbose output and troubleshoot SSH connection and authentication problems.
```
ssh -v username@server-ip
```
## 28. What happens if port 22 is blocked by the firewall?
Answer: SSH connections using the default port 22 will fail until the port is allowed through the firewall.
## 29. How do you check SSH logs in RHEL?
Answer:
```
journalctl -u sshd
```
Or:
```
tail -f /var/log/secure
```
## 30. What is the purpose of SSH?
Answer: SSH is used for:
- Remote server administration.
- Secure file transfer.
- Remote command execution.
- Secure communication between systems.