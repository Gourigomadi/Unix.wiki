# UNIX AND SHELL PROGRAMMING

# # ** OPTIONS:**
-T, --ctime
              Print human-readable timestamps.

              Be aware that the timestamp could be inaccurate!  The time
              source used for the logs is not updated after system
              SUSPEND/RESUME.
![dmesg T](https://github.com/Gourigomadi/Unix/blob/master/dmesg%20-T.PNG)

       -t, --notime
              Do not print kernel's timestamps.
![dmesg -t](https://github.com/Gourigomadi/Unix/blob/master/dmesg%20-t%202.PNG)

       --time-format format
              Print timestamps using the given format, which can be ctime,
              reltime, delta or iso.  The first three formats are aliases of
              the time-format-specific options.  The iso format is a dmesg
              implementation of the ISO-8601 timestamp format.  The purpose
              of this format is to make the comparing of timestamps between
              two systems, and any other parsing, easy.  The definition of
              the iso timestamp is: YYYY-MM-
              DD<T>HH:MM:SS,<microseconds><-+><timezone offset from UTC>.

              The iso format has the same issue as ctime: the time may be
              inaccurate when a system is suspended and resumed.
![dmesg -timeformat](https://github.com/Gourigomadi/Unix/blob/master/dmesg%20-timeformat.PNG)

       -u, --userspace
              Print userspace messages.
![dmesg u](https://github.com/Gourigomadi/Unix/blob/master/dmesg%20u.PNG)

       -w, --follow
              Wait for new messages.  This feature is supported only on
              systems with a readable /dev/kmsg (since kernel 3.5.0).
![dmesg w](https://github.com/Gourigomadi/Unix/blob/master/dmesg%20w.PNG)