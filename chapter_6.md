# Chapter 6 The Memory Hierarchy

1. [6.1 Storage Technologies](#61-storage-technologies)
    1. [Pages 631-632, Practice Problem 6.4](#pages-631-632-practice-problem-64)
    2. [Pages 637-638, Practice Problem 6.5](#pages-637-638-practice-problem-65)

1. [6.5 Writing Cache-Friendly Code Section](#65-writing-cache-friendly-code-section)
    1. [Pages 673-675, Practice Problems 6.18, 6.19, 6.20](#pages-673-675-practice-problems-618-619-620)

## 6.1 Storage Technologies

### Pages 631-632, Practice Problem 6.4

The answer assumes that the file consists of 10000 512-byte logical blocks,
whereas it actually consists of 2048 512-byte logical blocks (1 MB).

Actual answers:

- A. 6 + 2.3 + (2048 / 5000) * 4.61 = 10.19 ms
- B. 2048 * (6 + 2.3) = 16998.4 ms

### Pages 637-638, Practice Problem 6.5

The answers are calculated with incorrect write rates.

Actual answers:

- A. 8.64 years
- B. 13.4 years
- C. 17534.25 years

## 6.5 Writing Cache-Friendly Code Section

### Pages 673-675, Practice Problems 6.18, 6.19, 6.20

All three solutions are written for these definitions of `algae_position` and
`grid`, where `sizeof(long)` is 16:

```c
struct algae_position {
  long x;
  long y;
};
struct algae_position grid[32][32];
```

My copy of the global edition has these definitions, where `sizeof(int)` is 4:

```c
struct algae_position {
  int x;
  int y;
};
struct algae_position grid[32][32];
```

The method for finding the solutions is similar either way.

The correct answers for the second definition are:

- **6.18**
	- A. 2048
	- B. 512
	- C. 25%
- **6.19**
	- A. 2048
	- B. 1024
	- C. 50%
	- D. 50%
- **6.20**
	- A. 2048
	- B. 1792
	- C. 87.5%
	- D. 87.5%
