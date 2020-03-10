Solution
There are three typical ways to keep the process running:

Using service command and append non-end command after that like tail -F

CMD service mysql start && tail -F /var/log/mysql/error.log
This is often preferred when you have a single service running as it makes the outputted log accessible to docker.

Or use foreground command to do this

CMD /usr/bin/mysqld_safe
This works only if there is a script like mysqld_safe.

Or wrap your scripts into start.sh and put this in end

CMD /start.sh
This is best if the command must perform a series of steps, again, /start.sh should stay running.