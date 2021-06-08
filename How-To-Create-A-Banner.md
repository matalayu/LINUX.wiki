
How To Create Banner :-

1. Edit issue.net file
# vi /etc/issue.net

 ###############################################################
 #                                                             #
 #                         ALERT!                              #
 #           You are entering into a secured area              #
 #        All connections are monitored and recorded           #
 #  Disconnect IMMEDIATELY if you are not an authorized user!  #
 #                                                             #
 ###############################################################

2. Edit SSHD config file
# vi /etc/ssh/sshd_config

#Banner none
Banner /etc/issue.net

--> uncomment Banner

2. Restart SSH service
# systemctl restart sshd

4. Re-login to the system, you should see banner as configured



~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



** banner
ALERT! You are entering into a secured area! Your IP, Login Time, Username has been noted and has been sent to the server administrator!
This service is restricted to authorized users only. All activities on this system are logged.
Unauthorized access will be fully investigated and reported to the appropriate law enforcement agencies.

\b – Baudrate.
\d – Current date.
\s – System name, and name of the operating system.
\l – Current tty line.
\m – Machine architecture type
\n – Host name.
\o – Domain name.
\r – Kernel version
\t – Current time.
\u or \U – Number of users logged in.
\v – Operating system version


###############################################################
#                                                             #
#                         ALERT!                              #
#           You are entering into a secured area              #
#        All connections are monitored and recorded           #
#  Disconnect IMMEDIATELY if you are not an authorized user!  #
#                                                             #
###############################################################
[root@infra-pxy etc]#