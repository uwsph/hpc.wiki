# Problem

We discovered that there were issues building custom Apptainer containers. After some investigation, it was determined that the problem had two parts. The first, the host operating system was newer than many containers, and thus had issues running "fakeroot" within them. Most of our containers use Debian or Ubuntu, and according to Apptainer the workaround of installing fakeroot into them, requires root access. The second issue was, while we had a AppArmor profile to place Apptainer into an unconfined state, one of the processes was still ending up in the "unprivileged_userns" profile, which broke things.

# Solution