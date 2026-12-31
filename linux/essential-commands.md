Linux Essential Commands

Personal reference notes for terminal navigation, file permissions, services, and network checks.

File & Directory Navigation

• ls -la : List all files (including hidden ones) with permissions and ownership
• pwd : Print current working directory path
• find / -name "filename" 2>/dev/null : Search for a file across the system while hiding permission errors
• grep -rn "keyword" /path/ : Search recursively for a specific word inside files
• cat file.txt | less : Read long configuration or log files page by page

Permissions & Users

• chmod +x script.sh : Make a script executable
• chmod 600 ~/.ssh/id_rsa : Restrict private SSH key permissions to owner only
• chown user:group filename : Change file owner and group
• sudo -l : List commands the current user is allowed to run with sudo
• whoami && id : Check current username, UID, and group memberships

System & Service Management

• systemctl status ssh : Check whether a service is active or failed
• systemctl restart nginx : Restart a service after editing its configuration
• journalctl -u ssh -n 50 : View the last 50 log entries for a specific service
• htop or top : Monitor running processes, CPU, and RAM usage
• df -h : Check disk space usage in human-readable format

Networking & Firewall

• ip a : Show network interfaces and assigned IP addresses
• ss -tulnp : List active listening ports (TCP/UDP) and the processes using them
• ufw status verbose : Check Ubuntu firewall rules and status
• curl -I https://example.com : Fetch HTTP response headers from a web server
• dig domain.com +short : Quick DNS lookup for a domain
