# Chapter 6 The Memory Hierarchy

1. [6.5 Writing Cache-Friendly Code Section](#65-writing-cache-friendly-code-section)
    1. [Pages 673-675, Practical Problems 6.18, 6.19, 6.20](#pages-673-675-practical-problems-618-619-620)

## 6.5 Writing Cache-Friendly Code Section

### Pages 673-675, Practical Problems 6.18, 6.19, 6.20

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
