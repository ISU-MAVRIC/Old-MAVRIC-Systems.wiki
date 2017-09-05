# Definitions:
 - Real-Time System: A system with deadlines for tasks. Tasks must be completed before their deadline.
 - Task: A task is a thing the system does, in our case it will be a thread or process.

# General setup
Linux has a deadline-based scheduler that is viable for real-time systems.
Each real-time task (control systems) has a runtime (estimated/max time) a period (how often it becomes ready to run) and a deadline 9when it has to finish by within each period)

For a servo with a 20 ms PWM period, the maximum refresh rate is 50 Hz. To assign this, use
 - Runtime = ?
 - Period = 20,000,000 ns (or 0, which will cause the period to be the same as the deadline)
 - Deadline = 20,000,000 ns

# Details
http://man7.org/linux/man-pages/man7/sched.7.html
 - Talks about setting threads as real time (has EDF algorithm)
 - Real-time threads always have higher priority than non-real-time.

Use [sched_setattr](http://man7.org/linux/man-pages/man2/sched_setattr.2.html) to actually set the EDF scheduler
 - Also takes in parameters
 - Does not interfere with other threads' schedulers
	
## User-friendly version (less detail)
https://www.linuxfoundation.org/blog/intro-to-real-time-linux-for-embedded-developers/

## Deadline miss detection
http://elinux.org/images/b/b6/ELC2013-Kobayashi.pdf
