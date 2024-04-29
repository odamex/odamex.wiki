# Why bother?

* This helps improve Odamex by making it more robust ;
* This will help improve your bug-finding and testing skills ;
* You will get mentioned in the credits/contributors list if your report was very helpful (i.e. fixed a major problem).

# Bug Tester's Guide

You can contribute to Odamex by finding new bugs and testing to see if existing bugs have been resolved.

## Resources

There are several resources open to you: 
* **[The Issues board](https://github.com/odamex/odamex/issues)**,
* Your **[[debugger]]**,
* A guide to **[[regression testing]]**,
* Our **[GitHub](https://github.com/odamex/odamex)** repository.

## Things to do

If you are involved in testing, you should generally start by [[Compiling Odamex]] in "Debug" mode (Odamex can be compiled as None, Debug, Release, RelWithDebInfo, or MinSizeRel) and run it from within a [[debugger]] to obtain helpful information.

## Known bugs

If stuck for things to do, please browse through our bug list to see if any bug needs testing. This will usually become obvious if you read the bug comments. Test for the bug and post your own comments. Make sure you are running the latest Odamex code, from our [GitHub](https://github.com/odamex/odamex) repository.

## New bugs

Read and search the bug list before you post new bugs. Chances are, the bug has already been noticed by someone else. Bugs you should report commonly include an [incompatibility](https://github.com/odamex/odamex/wiki/Bugs#Incompatibility), a [[vulnerability]], and a [crash](https://github.com/odamex/odamex/wiki/Bugs#Crash). Also report any major annoyances, nonintuitive, malfunctioning and missing features. Be reasonable in your assessment and always include exact instructions needed to reproduce the bug.

# How to report a bug

The [Odamex Issues board](https://github.com/odamex/odamex/issues) is an active list of issues. Look through the bugs to see if the bug you want to report is already listed. Please only post reproducible bugs, with steps to reproduce them.

# What to include

For a [crash](https://github.com/odamex/odamex/wiki/Bugs#Crash), the following information should be included in your report (or as much as you can):
* [[Debugger]] information including the callstack
* Steps to reproduce the crash (what you did to make it happen)
* Other information including WAD files, map, operating system, compiler used and configuration (being server config, etc)

If the bug appears to be new and did not appear in a previous [[GitHub]] revision, it would also be helpful to determine which revision caused the bug. You may need to do [[regression testing]] to work this out and include the revision at which the bug was introduced.

# Major Bug Types

## [[Vulnerability]]

## Crash

Some crashes happen due to a [[vulnerability]], others due to an [incompatibility](https://github.com/odamex/odamex/wiki/Bugs#Incompatibility). Either way, we aim to catch every crash and find a fix for it. This is why you should always test Odamex within a [[debugger]] (though it is not necessarily recommended to always play this way).

## Incompatibility

[TO DO]

# Good examples

[TO DO]