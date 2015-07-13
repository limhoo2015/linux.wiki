====== Why do you need ./ (dot-slash) before script name to run it in bash? ======

\\

When running scripts in bash, I have to write ./ in the beginning:

<code bash> \$ ./manage.py syncdb </code>

If I don't, I get an error message:

<code bash> \$ manage.py syncdb -bash: manage.py: command not found </code>

What is the reason for this? I thought . is an alias for current folder, and therefore these two calls should be equivalent.

I also don't understand why I don't need ./ when running applications, such as:

<code bash> user:/home/user\$ cd /usr/bin user:/usr/bin\$ git </code>

(which runs without ./)

<note>
<wrap hi>Because on Unix, usually, the current directory is not in \$PATH.</wrap>

When you type a command the shell looks up a list of directories, as specified by the PATH variable. The current directory is not in that list.

The reason for not having the current directory on that list is security.

Let's say you're root and go into another user's directory and type sl instead of ls. If the current directory is in PATH, the shell will try to execute the sl program in that directory (since there is no other sl program). That sl program might be malicious.
</note>












{{tag\>linux}}