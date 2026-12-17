# Parallel computing in Python: 3× faster image processing

A hands-on guide to **parallel computing** with Python's `multiprocessing` module, ending with a mini project that detects edges in 3,841 photos (6.9 GB) using every CPU core.

**Result:** processing time fell from 70.7 to 23.1 seconds, about **3.1× faster**.

Read the [notebook](multiprocessing_and_edge_detection.ipynb), which includes all explanations and saved outputs.

## The idea

Standard Python runs only one thread of Python code at a time, because of its Global Interpreter Lock (GIL). Threads therefore take turns, which does not speed up heavy calculations:

<img src="images/concurrency2.png" alt="Two threads taking turns on one CPU" width="560">

Separate processes each have their own Python interpreter, so they can run at the same time on different CPU cores:

<img src="images/parallelism2.png" alt="Two threads running at the same time on two CPUs" width="560">

## What the notebook covers

| Topic | Example |
|---|---|
| Creating processes | Running several calculations at once and tracking process IDs |
| Sharing data | Shared memory, managers, queues and pipes, including a restaurant order queue |
| Race conditions | Two processes updating one balance: without a lock, 4 of 5 runs gave the wrong total; with a lock, all 5 were correct |
| Process pools | Spreading a list of tasks across all CPU cores |
| Mini project | Edge detection on thousands of photos |

## Mini project: edge detection

Each photo is converted to grayscale, smoothed with a Gaussian blur to reduce noise, then passed through OpenCV's Canny edge detector.

| Method | Time | Speed |
|---|---:|---:|
| One process | 70.70 s | 1× |
| Pool of 8 processes | 23.13 s | 3.1× |

Eight processes did not make it eight times faster. The laptop's Intel i7-8565U has 4 physical cores, each handling two threads, and all processes share the same disk and memory. Starting processes also takes time.

Each method was timed once, with the single-process version first. The second run may have benefited from photos already held in memory, so the exact speed-up could vary.

## Running it

```bash
git clone https://github.com/josephforson285/parrallelism_sci_computing.git
cd parrallelism_sci_computing
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook multiprocessing_and_edge_detection.ipynb
```

For the mini project, put your own `.jpg` or `.png` photos in a folder called `Img2/`. The results are saved in `outim/`. The original photos are not included.

The notebook was written on Linux. On Windows and macOS, functions defined in a notebook may not work with `multiprocessing`; moving them into a separate `.py` file and importing them fixes this.

## Author

Joseph Forson. Created for the PyPro-SCiDaS course taught by Dr. Yae Olatoundji Gaba at AIMS Rwanda, September 2025.
