# Day 8 To Become an DevOps Engineer
1. Create intence ubuntu machine with SSH and also Create a key pare.
2. open Git Bash and Locate the folder that has key.
3. Run Command: chmod 400 "key-name" => to make the key not visible in public
4. Now Run Command: ssh -i "key-name" ubuntu@public_DNS

## You See
![Connection_Image](./images/SSH_Conection.png)
```text
Your Local Machine to clould Connection in establish.
```
5. Go To Your intence Security
![Instence_Security](./images/instence_security.png)

6. GO Security Group
![Instence_Security_Group](./images/securty_group.png)

7. Go TO edit inbound rule
![Inbound_Rule](./images/inbound_rule.png)

8. Create New RUle with port number 80
![New_Rule](./images/new_rule_port_80.png)

9. Save it

10. Copy public ip and run this on browser with http:publicip
![public_ip](./images/public_ip.png)

11. Welcome to Nginx 
![Welcome_page_nginx](./images/nginx_welcome_page.png)

## Logs For Nginx Server

```text
TO See the Logs For Nginx Run Command: sudo journalctl -u nginx
```
![Nginx_Logs](./images/nginx_log.png)

