# The Header


This Makefile is designed to build a library reliably on almost any platform using special features
of GNU make.


**Makefile:1** These are the usual CFLAGS that you set in all of your projects, along with a few
others that may be needed to build libraries. You may need to adjust these for different
platforms. Notice the OPTFLAGS variable at the end that lets people augment the build
options as needed.


**Makefile:2** These options are used when linking a library. Someone else can then augment the
linking options using the OPTLIBS variable.


**Makefile:3** This code sets an optional variable called PREFIX that will only have this value if
the person running the Makefile didn’t already give a PREFIX setting. That’s what the ?=
does.


**Makefile:5** This fancy line of awesomeness dynamically creates the SOURCES variable by doing a
wildcard search for all *.c files in the src/ directory. You have to give both src/**/*.c
and src/*.c so that GNU make will include the files in src and the files below it.


**Makefile:6** Once you have the list of source files, you can then use the patsubst to take the
SOURCES list of *.c files and make a new list of all the object files. You do this by telling
patsubst to change all %.c extensions to %.o, and then those extensions are assigned to
OBJECTS.


**Makefile:8** We’re using the wildcard again to find all of the test source files for the unit tests.
These are separate from the library’s source files.


**Makefile:9** Then, we’re using the same patsubst trick to dynamically get all the TEST targets.
In this case, I’m stripping away the .c extension so that a full program will be made with
the same name. Previously, I had replaced the .c with {.o} so an object file is created.


**Makefile:11** Finally, we say the ultimate target is build/libYOUR_LIBRARY.a, which you will
change to be whatever library you’re actually trying to build.


# The Target Build


**Makefile:14** Remember that the first target is what make runs by default when no target is
given. In this , it’s called all: and it gives $(TARGET) tests as the targets to build.
Look up at the TARGET variable and you see that’s the library, so all: will first build the
library. The tests target is further down in the Makefile and builds the unit tests.


**Makefile:16** Here’s another target for making ”developer builds” that introduces a technique
for changing options for just one target. If I do a ”dev build” I want the CFLAGS to include
options like -Wextra that are useful for finding bugs. If you place them on the target line
as options like this, then give another line that says the original target (in this case all),
then it will change the options you set. I use this for setting different flags on different
platforms that need it.


**Makefile:19** This builds the TARGET library, whatever that is. It also uses the same trick from
line 15, giving a target with just options and ways to alter them for this run. In this case,
I’m adding -fPIC just for the library build, using the += syntax to add it on.


**Makefile:20** Now we see the real target, where I say first make the build directory, and then
compile all of the OBJECTS.


**Makefile:21** This runs the ar command that actually makes the TARGET. The syntax $@
$(OBJECTS) is a way of saying, ”put the target for this Makefile source here and all
the OBJECTS after that.” In this case, the $@ maps back to the $(TARGET) on line 19,
which maps to build/libYOUR_LIBRARY.a. It seems like a lot to keep track of in this
indirection, and it can be, but once you get it working, you just change TARGET at the top
and build a whole new library.


**Makefile:22** Finally, to make the library, you run ranlib on the TARGET and it’s built.


**Makefile:24-24** This just makes the build/ or bin/ directories if they don’t exist. This is
then referenced from line 19 when it gives the build target to make sure the build/
directory is made.


# The Unit Tests


**Makefile:29** If you have a target that’s not real, but there is a directory or file with that name,
then you need to tag the target with .PHONY: so make will ignore the file and always run.


**Makefile:30** I use the same trick for modifying the CFLAGS variable to add the TARGET to the
build so that each of the test programs will be linked with the TARGET library. In this
case, it will add build/libYOUR_LIBRARY.a to the linking.


**Makefile:31** Then I have the actual tests: target, which depends on all of the programs
listed in the TESTS variable that we created in the header. This one line actually says,
”Make, use what you know about building programs and the current CFLAGS settings
to build each program in TESTS.”


**Makefile:32** Finally, when all of the TESTS are built, there’s a simple shell script I’ll create
later that knows how to run them all and report their output. This line actually runs it
so you can see the test results.


# The Cleaner


**Makefile:38** The clean: target starts things off when we need to clean up the project.


**Makefile:39-42** This cleans out most of the junk that various compilers and tools leave behind.
It also gets rid of the build/ directory and uses a trick at the end to cleanly erase the
weird *.dSYM directories that Apple’s XCode leaves behind for debugging purposes.


# The Install


**Makefile:45** This makes install: depend on the all: target, so that when you run make
install, it will be sure to build everything.


**Makefile:46** I then use the program install to create the target lib directory if it doesn’t
exist. In this case, I’m trying to make the install as flexible as possible by using two
variables that are conventions for installers. DESTDIR is handed to make by installers,
which do their builds in secure or odd locations, to build packages. PREFIX is used when
people want the project to be installed in someplace other than /usr/local.


**Makefile:47** After that, I’m just using install to actually install the library where it needs
to go.


# The Checker


**Makefile:50** This sets a variable that’s a big regex looking for bad functions like strcpy.


**Makefile:51** The check: target allows you to run a check whenever you need to.


**Makefile:52** This is just a way to print a message, but doing @echo tells make to not print the
command, just its output.


**Makefile:53** Run the egrep command on the source files to look for any bad patterns. The
|| true at the end is a way to prevent make from thinking that egrep failed if it doesn’t
find errors..

***

CREDITS TO Zed A. Shaw, BUY HIS BOOK IF YOU WANT TO KNOW MORE!

https://shop.learncodethehardway.org/access/buy/3/