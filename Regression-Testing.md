# What is regression testing

Regression testing determines at which revision certain [[bugs]] or features were introduced.

# How to do a regression test

Find a revision from which the bug was absent. Then find a revision in which the bug was present. Pick a revision in the middle, and test that. Now you know which suspect block of revision to test next. Divide and conquer. [[Bugs]] in a block of 1024 revisions should only take about 10 tests.

The most efficient approach is the 'power of 2 approach.' In other words, take a revision, move to another version that is a power of 2 away (4, 8, 16, 32, 64, 128, 256, 512, etc.).

For example: Let's say you've done that, and got your distance between a working and non-working version from r2027 to r2283, respectively. Keep going back and forth by decreasing powers of 2. Subtract 128 from r2283; go from r2283 to r2155. If r2155 is still bugged, then subtract 64 and go to r2091. If r2155 works, then add 64 to it and go to r2219. Keep doing this until you narrow it down to one version.