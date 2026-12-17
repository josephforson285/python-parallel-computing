# Parallel computing in Python: 3× faster image processing

A hands-on guide to **parallel computing** with Python's `multiprocessing` module, ending with a mini project that detects edges in 3,841 photos (6.9 GB) using every CPU core.

**Result:** processing time fell from 70.7 to 23.1 seconds, about **3.1× faster**.

Read the [notebook](multiprocessing_and_edge_detection.ipynb), which includes all explanations and saved outputs.

## The idea

Standard Python runs only one thread of Python code at a time, because of its Global Interpreter Lock (GIL). Threads therefore take turns, which does not speed up heavy calculations:

<img src="images/concurrency2.png" alt="Two threads taking turns on one CPU" width="560">

Separate processes each have their own Python interpreter, so they can run at the same time on different CPU cores:

<img src="images/parallelism2.png" alt="Two threads running at the same time on two CPUs" width="560">
