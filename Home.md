# Crankshaft
Building a web server in C because I can. With a bunch of thoughts I've been having.
## Logging
Many levels of logging...from CS_LOG_LOUD to CS_LOG_TRACE and everything in between.
- CS_LOG_LOUD
- CS_LOG
- CS_LOG_WARN
- CS_LOG_ERROR
- CS_LOG_VERBOSE
- CS_LOG_INFO
- CS_LOG_TRACE

Also, compiles all the way out by compile flags:
- CRANKSHAFT_NO_LOGS
- CRANKSHAFT_ERROR_LOGS_ONLY
- CRANKSHAFT_NO_VERBOSE_LOGS
- CRANKSHAFT_NO_TRACE_LOGS 

## Memory Allocation
This is not normally a problem, unless it is. Underpinning most of the whole thing is a temporary buffer system. Effectively just big pools of memory that you can allocate and forget about. Provided you're quick about it.

We've got it sectioned off into 32, 64..etc blocks up to 16k. There's a meg of each so lots to go around.

Just ask for one! Returns in O1 time. Cannot fail! And you don't have to free it later. Someone else will eventually get that memory. Is it safe? Hell no! Possibly leaking of important data? Sure! But it's not *meant* for things that are important. Temporary strings, scratch buffers, whatever catches your fancy. Don't throw it on the stack, grab a temp buffer.

`CS_ALLOC_TRACKING` Faster than valgrind. Also warns you about locality of your allocations/frees. (Well, if you have the warning logs turned on...)

## Built in chaos.
Want to be sure things don't die when you're running low on memory? You can demand that all memory allocations over a certain size, or just a random assortment of memory allocations will fail. `CS_setFailAlloc` and `CS_setMaxAlloc` are chaos in a box. Figure things are good enough and just want to raw dog malloc? Add `CS_ALLOC_USE_MALLOC` to your CFLAGS. I won't tell.

## Testing and repeatable tests.
The default main.cpp includes `--test` which will run all the tests in the test folder. `make test` will compile it all into the app and run it. Add `--seed` to set the random number seed so any tests that only fail occasionally will at least fail occasionally *repeatably*.

Running `scripts/gentest` will generate test/autogen-test.cpp which will call all the tests in the test folder. `scripts/stubtest` will generate a suitable test in the test folder if you need more. Or if you really only need one or two tests run....`scripts/gentest test/test-http.c` will only generate the test scaffolding for that one file. Not running any of the others. (Some like the storage tests can take a while.)

##Storage
Included is a basic key value storage system with a built in check and set bit. Built in backends are a memory hash table and sqlite. You want a different backend? Write the requried functions. There is a test suite for any backend out there that should get you to 'working'.

#Web serving
`HTTP1.1` supported. Maybe HTTP2 later. Basic routing available. And your C code gets the socket and ssl connection in hand. Websocket is planned. Each connection gets its own thread. So you can play fast and loose with blocking and file access or whatever.