# Arrays — Phase 1

## Complete Array Foundations

---

## 1. ARRAY TRAVERSAL

### What is traversal?

Traversal simply means:

> **Visit every element of the array one by one.**

Example:

```java
int[] arr = {10, 20, 30, 40, 50};
```

To print every element:

```java
for(int i = 0; i < arr.length; i++) {
    System.out.println(arr[i]);
}
```

### How does it work?

Indices:

```text
Array:   10   20   30   40   50
Index:    0    1    2    3    4
```

The loop does:

```text
i = 0 → arr[0] → 10
i = 1 → arr[1] → 20
i = 2 → arr[2] → 30
i = 3 → arr[3] → 40
i = 4 → arr[4] → 50
```

### Time Complexity

There are `n` elements and we visit every element once.

```text
Time: O(n)
Space: O(1)
```

### When do you use traversal?

Almost **every array problem** begins with traversal.

Examples:

- Find maximum
- Find minimum
- Count elements
- Calculate sum
- Search an element
- Count frequency
- Modify elements
- Check a condition

So think:

> **"I need to inspect every element" → traversal.**

---

# 2. FIND MAXIMUM ELEMENT

Suppose:

```java
int[] arr = {5, 2, 9, 1, 7};
```

We want:

```text
9
```

### Approach

Keep a variable called `max`.

Initially:

```java
int max = arr[0];
```

Then compare every element.

```java
for(int i = 1; i < arr.length; i++) {

    if(arr[i] > max) {
        max = arr[i];
    }

}
```

### Dry run

```text
Array = [5, 2, 9, 1, 7]
```

Initially:

```text
max = 5
```

Compare:

```text
2 > 5 ? No
```

Then:

```text
9 > 5 ? Yes
max = 9
```

Then:

```text
1 > 9 ? No
```

Then:

```text
7 > 9 ? No
```

Answer:

```text
9
```

### Why not sort?

You could sort:

```text
[5,2,9,1,7]
        ↓
[1,2,5,7,9]
```

Then take the last element.

But sorting costs:

```text
O(n log n)
```

Whereas simply scanning costs:

```text
O(n)
```

Therefore:

> **Never sort just to find maximum/minimum unless sorting is needed for something else.**

---

# 3. FIND MINIMUM ELEMENT

Exactly the same idea.

```java
int min = arr[0];

for(int i = 1; i < arr.length; i++) {

    if(arr[i] < min) {
        min = arr[i];
    }

}
```

Example:

```text
[8, 3, 10, 2, 6]
```

Dry run:

```text
min = 8

3 < 8 → min = 3

10 < 3 → No

2 < 3 → min = 2

6 < 2 → No
```

Answer:

```text
2
```

Complexity:

```text
Time: O(n)
Space: O(1)
```

---

# 4. LINEAR SEARCH

Suppose:

```text
arr = [10, 20, 30, 40, 50]
target = 30
```

We don't know where `30` is.

So we check one by one.

```java
for(int i = 0; i < arr.length; i++) {

    if(arr[i] == target) {
        return i;
    }

}

return -1;
```

### Dry run

```text
10 == 30 → No
20 == 30 → No
30 == 30 → Yes
```

Return:

```text
index = 2
```

### Why is it called Linear Search?

Because we move linearly:

```text
0 → 1 → 2 → 3 → 4
```

### Complexity

Worst case:

```text
target is at the last position
```

Therefore:

```text
Time = O(n)
Space = O(1)
```

### When should you use Linear Search?

Use it when:

- array isn't sorted
- array is small
- you simply need to find something
- binary search isn't applicable

---

# 5. INSERTION IN AN ARRAY

This is important because it teaches you how elements shift.

Suppose:

```text
[10, 20, 30, 40]
```

We want to insert:

```text
25
```

at index `2`.

Expected:

```text
[10, 20, 25, 30, 40]
```

The problem:

`30` and `40` need to move right.

```text
Before:

10  20  30  40
        ↑
       insert
```

Shift from **right to left**:

```text
10 20 30 40
      ↓
10 20 30 40 40

10 20 30 30 40

10 20 25 30 40
```

### Java implementation

For a fixed-size raw array, you need enough capacity:

```java
int[] arr = new int[10];

int size = 4;

arr[0] = 10;
arr[1] = 20;
arr[2] = 30;
arr[3] = 40;

int index = 2;
int value = 25;

for(int i = size; i > index; i--) {
    arr[i] = arr[i - 1];
}

arr[index] = value;
size++;
```

### VERY IMPORTANT

Notice:

```java
i = size
```

and:

```java
i--
```

Why?

Because we're shifting elements **toward the right**.

If you shift from left to right, you'll overwrite data.

### Complexity

Worst case:

```text
Insertion at beginning
```

Every element must shift.

```text
Time = O(n)
Space = O(1)
```

---

# 6. DELETION FROM ARRAY

Suppose:

```text
[10, 20, 30, 40, 50]
```

Delete element at index `2`.

We want:

```text
[10, 20, 40, 50]
```

We shift everything **after it to the left**.

```text
10 20 30 40 50
      X

10 20 40 40 50

10 20 40 50 50
```

Then reduce the logical size.

```java
int index = 2;

for(int i = index; i < size - 1; i++) {
    arr[i] = arr[i + 1];
}

size--;
```

### Why left to right?

Because elements need to move:

```text
right → left
```

So:

```text
i++
```

### Complexity

```text
Time = O(n)
Space = O(1)
```

---

# 7. REVERSE AN ARRAY

This is one of the **most important basic array algorithms**.

Given:

```text
[1, 2, 3, 4, 5]
```

Output:

```text
[5, 4, 3, 2, 1]
```

The best approach is:

> **Two pointers.**

One pointer starts at the beginning.

One starts at the end.

```text
left                right
 ↓                     ↓
[1, 2, 3, 4, 5]
```

Swap them:

```text
[5, 2, 3, 4, 1]
```

Move:

```text
left++
right--
```

Now:

```text
[5, 2, 3, 4, 1]
    ↑       ↑
```

Swap:

```text
[5, 4, 3, 2, 1]
```

Done.

### Java

```java
int left = 0;
int right = arr.length - 1;

while(left < right) {

    int temp = arr[left];
    arr[left] = arr[right];
    arr[right] = temp;

    left++;
    right--;
}
```

### Complexity

Every element is effectively handled once:

```text
Time = O(n)
Space = O(1)
```

### Pattern to remember

Whenever you see:

> **Reverse / compare from both ends / process from both sides**

Think:

```text
TWO POINTERS
```

---

# 8. SUM OF ARRAY

Given:

```text
[1, 2, 3, 4, 5]
```

Answer:

```text
15
```

Algorithm:

```java
int sum = 0;

for(int i = 0; i < arr.length; i++) {
    sum += arr[i];
}
```

Complexity:

```text
Time = O(n)
Space = O(1)
```

Very basic, but it becomes important later for:

- Prefix Sum
- Subarray Sum
- Sliding Window
- Kadane's Algorithm
- Mathematical array problems

---

# 9. COUNT EVEN / ODD ELEMENTS

Example:

```text
[1, 2, 4, 7, 8, 9]
```

Even numbers:

```text
2, 4, 8
```

Count:

```text
3
```

Use:

```java
int count = 0;

for(int num : arr) {

    if(num % 2 == 0) {
        count++;
    }

}
```

Remember:

```text
num % 2 == 0 → even
num % 2 != 0 → odd
```

This generalizes to:

> **Count elements satisfying a condition.**

For example:

```java
if(arr[i] > 10)
```

or:

```java
if(arr[i] < 0)
```

or:

```java
if(arr[i] % 3 == 0)
```

The structure remains the same.

---

# 10. CHECK IF ARRAY IS SORTED

This is a very common interview question.

Given:

```text
[1, 2, 3, 4, 5]
```

Answer:

```text
true
```

Given:

```text
[1, 2, 5, 3, 4]
```

Answer:

```text
false
```

### Key observation

For an ascending sorted array:

```text
arr[i] <= arr[i + 1]
```

must always be true.

Therefore:

```java
for(int i = 0; i < arr.length - 1; i++) {

    if(arr[i] > arr[i + 1]) {
        return false;
    }

}

return true;
```

### Dry run

```text
[1, 2, 3, 4, 5]

1 > 2 → No
2 > 3 → No
3 > 4 → No
4 > 5 → No

true
```

But:

```text
[1, 2, 5, 3, 4]

1 > 2 → No
2 > 5 → No
5 > 3 → YES
```

Immediately:

```text
false
```

### Important pattern

You don't need to compare every element with every other element.

Only compare:

```text
neighbor ↔ neighbor
```

This gives:

```text
O(n)
```

---

# 11. SECOND LARGEST ELEMENT

This is a **very important interview problem**.

Given:

```text
[10, 5, 8, 20, 15]
```

Answer:

```text
15
```

A beginner might sort:

```text
[5, 8, 10, 15, 20]
```

and take:

```text
second last
```

But that's:

```text
O(n log n)
```

We can do it in:

```text
O(n)
```

### Maintain two variables

```text
largest
secondLargest
```

Initially:

```text
largest = -∞
secondLargest = -∞
```

For every number:

If:

```text
num > largest
```

then:

```text
secondLargest = largest
largest = num
```

Otherwise, if:

```text
num > secondLargest && num != largest
```

then:

```text
secondLargest = num
```

### Java

```java
int largest = Integer.MIN_VALUE;
int secondLargest = Integer.MIN_VALUE;

for(int num : arr) {

    if(num > largest) {
        secondLargest = largest;
        largest = num;
    }
    else if(num > secondLargest && num != largest) {
        secondLargest = num;
    }
}
```

### Dry run

Array:

```text
[10, 5, 8, 20, 15]
```

Start:

```text
largest = -∞
second = -∞
```

10:

```text
largest = 10
second = -∞
```

5:

```text
largest = 10
second = 5
```

8:

```text
largest = 10
second = 8
```

20:

```text
second = 10
largest = 20
```

15:

```text
second = 15
largest = 20
```

Answer:

```text
15
```

---

# 12. SECOND SMALLEST

Exactly the same concept.

Maintain:

```text
smallest
secondSmallest
```

```java
int smallest = Integer.MAX_VALUE;
int secondSmallest = Integer.MAX_VALUE;

for(int num : arr) {

    if(num < smallest) {
        secondSmallest = smallest;
        smallest = num;
    }
    else if(num < secondSmallest && num != smallest) {
        secondSmallest = num;
    }
}
```

---

# 13. FREQUENCY COUNTING

Suppose:

```text
[1, 2, 2, 3, 1, 2]
```

We want:

```text
1 → 2 times
2 → 3 times
3 → 1 time
```

This introduces one of the most important DSA tools:

> **HashMap**

Java:

```java
HashMap<Integer, Integer> map = new HashMap<>();

for(int num : arr) {

    map.put(num, map.getOrDefault(num, 0) + 1);

}
```

Result conceptually:

```text
1 → 2
2 → 3
3 → 1
```

### Why is this important?

Because many array problems secretly ask:

> "How many times does each value occur?"

Examples:

- Find duplicates
- Find unique element
- Majority element
- Most frequent element
- Check anagrams
- Count pairs
- Subarray problems

So whenever you see:

> **frequency / count / occurrence**

Think:

```text
HASHMAP
```

---

# 14. FIND DUPLICATES

Given:

```text
[1, 2, 3, 2, 4, 1]
```

Duplicates:

```text
1
2
```

Using HashSet:

```java
HashSet<Integer> set = new HashSet<>();

for(int num : arr) {

    if(set.contains(num)) {
        System.out.println("Duplicate: " + num);
    }

    set.add(num);
}
```

### Why HashSet?

A Set stores unique values.

When we see:

```text
2
```

first time:

```text
set = {1,2,3}
```

Second time:

```text
2 already exists
```

Therefore:

```text
duplicate found
```

Average complexity:

```text
Time = O(n)
Space = O(n)
```

---

# 15. REMOVE DUPLICATES FROM SORTED ARRAY

This is where **Two Pointers** becomes important.

Given:

```text
[1,1,2,2,3,3,4]
```

We want:

```text
[1,2,3,4]
```

Because the array is sorted, duplicates are next to each other.

Use:

```text
i = position of last unique element
j = scanner
```

Initially:

```text
i = 0
j = 1
```

Whenever:

```text
arr[j] != arr[i]
```

we found a new unique value.

Then:

```text
i++
arr[i] = arr[j]
```

### Java

```java
int i = 0;

for(int j = 1; j < arr.length; j++) {

    if(arr[j] != arr[i]) {

        i++;
        arr[i] = arr[j];

    }
}

int uniqueCount = i + 1;
```

### Dry run

```text
[1,1,2,2,3,3,4]
 ↑
 i
    ↑
    j
```

`1 == 1`

Ignore second `1`.

Then:

```text
i → 1
j → 2
```

`2 != 1`

Move `2` forward.

Continue.

Eventually:

```text
[1,2,3,4, ...]
```

The first:

```text
4
```

positions contain unique elements.

### Complexity

```text
Time = O(n)
Space = O(1)
```

### HUGE PATTERN

Whenever the problem says:

> **sorted array + remove duplicates**

Think:

```text
TWO POINTERS
```

---

# 16. LEFT ROTATE ARRAY BY ONE

Given:

```text
[1,2,3,4,5]
```

Left rotate once:

```text
[2,3,4,5,1]
```

Take the first element:

```text
temp = arr[0]
```

Shift everything left:

```text
1 2 3 4 5
  ↓ ↓ ↓ ↓
1 2 3 4 5
```

Then put `1` at the end.

```java
int temp = arr[0];

for(int i = 1; i < arr.length; i++) {
    arr[i - 1] = arr[i];
}

arr[arr.length - 1] = temp;
```

Complexity:

```text
O(n)
```

---

# 17. RIGHT ROTATE ARRAY BY ONE

Given:

```text
[1,2,3,4,5]
```

Output:

```text
[5,1,2,3,4]
```

Save last:

```java
int temp = arr[arr.length - 1];
```

Shift from **right to left**:

```java
for(int i = arr.length - 1; i > 0; i--) {
    arr[i] = arr[i - 1];
}
```

Then:

```java
arr[0] = temp;
```

Again:

> When shifting elements right, iterate from right to left.

---

# 18. ROTATE ARRAY BY K POSITIONS

This is an extremely important problem.

Example:

```text
arr = [1,2,3,4,5,6,7]
k = 3
```

Right rotation:

```text
[5,6,7,1,2,3,4]
```

A naïve method rotates one position `k` times.

That can become:

```text
O(n × k)
```

We can do:

```text
O(n)
```

using the **Reversal Algorithm**.

### Step 1

Reverse the entire array:

```text
[1,2,3,4,5,6,7]

↓

[7,6,5,4,3,2,1]
```

### Step 2

Reverse first `k` elements:

```text
[7,6,5,4,3,2,1]

first 3:

[5,6,7,4,3,2,1]
```

### Step 3

Reverse remaining elements:

```text
[5,6,7,1,2,3,4]
```

Done.

### Code

```java
k = k % arr.length;

reverse(arr, 0, arr.length - 1);

reverse(arr, 0, k - 1);

reverse(arr, k, arr.length - 1);
```

Helper:

```java
void reverse(int[] arr, int left, int right) {

    while(left < right) {

        int temp = arr[left];
        arr[left] = arr[right];
        arr[right] = temp;

        left++;
        right--;
    }
}
```

### Why `k % n`?

Suppose:

```text
n = 5
k = 7
```

Rotating 7 times is equivalent to rotating:

```text
7 % 5 = 2
```

times.

Because after 5 rotations, the array returns to its original state.

So always remember:

```text
k = k % n
```

---

# 19. POSITIVE / NEGATIVE CHECK

Basic but useful pattern.

```java
if(num > 0) {
    // positive
}
else if(num < 0) {
    // negative
}
else {
    // zero
}
```

This becomes useful in problems involving:

- rearranging signs
- counting positives
- counting negatives
- maximum product
- subarrays

---

# 20. BASIC ARRAY PATTERN YOU SHOULD MEMORIZE

At this stage, don't memorize 20 separate solutions.

Memorize these **patterns**.

### Pattern 1 — Visit everything

```java
for(int i = 0; i < n; i++) {
    // process arr[i]
}
```

Think:

> Traversal.

---

### Pattern 2 — Compare neighbors

```java
for(int i = 0; i < n - 1; i++) {

    if(arr[i] > arr[i + 1]) {
        // condition
    }
}
```

Think:

> Sorted? Adjacent relationship?

---

### Pattern 3 — Two pointers

```java
int left = 0;
int right = n - 1;

while(left < right) {

    // process

    left++;
    right--;
}
```

Think:

> Reverse? Pair? Two ends?

---

### Pattern 4 — HashMap

```java
HashMap<Integer, Integer> map = new HashMap<>();

for(int num : arr) {
    map.put(num, map.getOrDefault(num, 0) + 1);
}
```

Think:

> Frequency / occurrence / count.

---

### Pattern 5 — HashSet

```java
HashSet<Integer> set = new HashSet<>();

for(int num : arr) {

    if(set.contains(num)) {
        // duplicate
    }

    set.add(num);
}
```

Think:

> Unique / duplicate / already seen?

---

### Pattern 6 — Maintain best answer

```java
int max = Integer.MIN_VALUE;

for(int num : arr) {

    max = Math.max(max, num);

}
```

Think:

> Maximum/minimum/best element.

---

### Pattern 7 — Shift right

```java
for(int i = n; i > index; i--) {
    arr[i] = arr[i - 1];
}
```

Think:

> Insertion.

---

### Pattern 8 — Shift left

```java
for(int i = index; i < n - 1; i++) {
    arr[i] = arr[i + 1];
}
```

Think:

> Deletion.

---

# YOUR ARRAY FOUNDATION CHECKLIST

Before moving to the harder algorithms, you should be able to solve these **without looking at the solution**:

```text
□ Find maximum
□ Find minimum
□ Find second largest
□ Find second smallest
□ Linear search
□ Reverse array
□ Check sorted array
□ Sum of array
□ Count even/odd
□ Count positives/negatives
□ Frequency of elements
□ Find duplicates
□ Remove duplicates from sorted array
□ Left rotate by 1
□ Right rotate by 1
□ Rotate by K
```

Once these are comfortable, **Part 2** will move into the genuinely important interview patterns:

> **Two Pointers → Two Sum → Three Sum → Pair problems → Merge arrays → Union/Intersection → Move Zeroes → Dutch National Flag**

