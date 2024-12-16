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

`CS_ALLOC_TRACKING` Faster than valgrind (Not as useful, but take your performance wins when you can). Also warns you about locality of your allocations/frees. (Well, if you have the warning logs turned on...)

We also offer several allocators. Slab allocators for pooled allocations. Linear allocators for pooling small allocations into bigger ones (Another 'allocate and forget' type where all the memory goes away when you destroy the allocator. No keeping track of the individual bits.)  And a growable stack allocator. (Pushing and pulling blocks out of a larger allocation, adding more slabs on if you exceed the initial sizes) All of which are used internally to the engine, and are robust.

## Testing and repeatable tests.
The default main.cpp includes `--test` which will run all the tests in the test folder. `make test` will compile it all into the app and run it. Add `--seed` to set the random number seed so any tests that only fail occasionally will at least fail occasionally *repeatably*.

## Built in chaos.
Want to be sure things don't die when you're running low on memory? You can demand that all memory allocations over a certain size, or just a random assortment of memory allocations will fail. `CS_setFailAlloc` and `CS_setMaxAlloc` are chaos in a box. Figure things are good enough and just want to raw dog malloc? Add `CS_ALLOC_USE_MALLOC` to your CFLAGS. I won't tell. They are locked in with the test system seed as well, so odd behavior during testing is repeatable.

Running `scripts/gentest` will generate test/autogen-test.cpp which will call all the tests in the test folder. `scripts/stubtest` will generate a suitable test in the test folder if you need more. Or if you really only need one or two tests run....`scripts/gentest test/test-http.c` will only generate the test scaffolding for that one file. Not running any of the others. (Some like the storage tests can take a while.)

## Storage
Included is a basic key value storage system with a built in check and set bit. Built in backends are a memory hash table and sqlite. You want a different backend? Write the required functions. There is a test suite for any backend out there that should get you to 'working'.

## Push Pull buffers.
For most IO there are Push/Pull buffers for convenience. Push data in, pull it out to a socket or file (or another buffer). Does all the io math.

## Web serving
`HTTP1.1` supported. Maybe HTTP2 later. Basic routing available. And your C code gets the socket and ssl connection in hand. Websocket is planned. Each connection gets its own thread. Requests come in fully parsed, including form data and uri search parameters and a set of dedicated push/pull buffers.

## Outboud HTTP requests
More HTTP1.1 built to support oauth authentication against remote endpoints.

## JSON parsing
Fast json parsing, non-recursive, and can be done in place should you have...a whole lot. Good navigation tools including basic searching. `CS_jsonNodeByPath` Takes a comma separated list of indices/key names or a |key=value pair for searching...

Given:
`{"name":"rolesdb","db":[{"name":"Arnold","role":"Boss"},{"name":"Barry","role":"Author"},{"name","Chuck","role","Musician"}]}`

You can ask `db,|name=Barry,role` and get the value of "Author" out. Or `db,1,role` will do the same.

## googleservices
Not functioning yet. We're getting there. Setup as a model for oauth support.
