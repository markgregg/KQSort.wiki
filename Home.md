# The why?
This started out as challenge to see if I could write a sort routine comparable to the algorithm in the JDK. As I was using Kotlin, I wanted to complicate the task and take a functional approach.

If you’ve familiar with sorting, you’d know there are a few standard methods. If you aren’t familiar, I have listed a few of the most well-known below.

## Bubble sort
In a bubble sort you loop through the elements of the array from 1 to Max-1. In each you run a nested loop (N to Max) in which you compare the current elements to the current element in the outer loop and swap them, if the outer loop element is greater than the inner loop element. The algorithm's performance is O(n2), so it isn’t efficient.

## Insertion Sort
The primary difference between an insertion and bubble sort is in an insertion sort creates a new list and inserts the array elements into the list in the correct order. It is typically a great deal faster than a bubble sort.

## Quick Sort
The quick sort is an approach that involves dividing the array into smaller more manageable chucks. It achieves this by picking an element to pivot around (the closest to mathematical mean the better) and then move the higher elements to one side of the pivot and all the lower elements to the other. The process is repeated on the two halves and the two halves of those arrays and so on and so on, until the array is sorted.

# My sort
I started my attempt using a quick sort - the divide and conquer approach is generally pretty fast and so it seemed a good place to begin. 

## The quick sort algorithm

My quicksort began with an extension function that would allow me to pass the start and end points of the array to the sort function.
`fun IntArray.quickSort() {`
    `divideAndConquer(this, 0, size-1)`
 `}`
Extension functions are a very cool Kotlin offering. They allow you to decorate classes, and in my opinion are a very elegant way of delivery new functionality to sealed or third-party classes.

## Divide and Conquer
In order to divide and conquer the array, the first thing I needed to do was find an array element to pivot around. For me that initially was the element at the mid-point. It didn’t have to be and, I could have chosen the first or last elements. I later changed the pivot to be a random element, because larger arrays can have many identical values and so if a pivot results in the same section of the array being sorted multiple times, the random pivot gives a chance the results will be different.

`fun divideAndConquer(a: IntArray, start: Int, end: Int) {`
    `val pivot = a[Random.Default.nextInt(end-start) + start]`
`}`

## Pivoting the array around the pivot element
The next thing to do was to move the lower and higher values to the opposite ends of the array. To do this, I planned to move from the start and end of the array towards the centre, until I reached a point where the values had to be swapped.
As I the intention was to take a functional approach, I used functions to perform the iterations. To avoid a stack overflow, I marked the function with tailrec. If you are unfamiliar with Tailrec, it marks a function as tail-recursive and ironically, enables the compiler to replace the recursion with an iteration.

`tailrec fun advanceLeft(a: IntArray, pivot: Int, left: Int, right: Int ): Int =`
    `if( left < right && pivot > a[left]) {`
        `advanceLeft(a, pivot, left+1, right)`
    `} else {`
        `left`
    `}`

`tailrec fun advanceRight(a: IntArray, pivot: Int, left: Int, right: Int): Int =`
    `if( left < right && pivot <= a[right]) {`
        `advanceRight(a, pivot, left, right-1)`
    `} else {`
        `right`
    `}`
`
I created a function to perform the pivoting. The function calls the advance functions and when they returned it swaps the numbers. The pivot function is also recursive and while we have not reached the centre of the array, it will call itself to continue the sort.

`tailrec fun pivot(a: IntArray, pivot: Int, oldLeft: Int, oldRight: Int): Int {`
    `val left = advanceLeft(a, pivot, oldLeft, oldRight)`
    `val t = a[left]`
    `val right = advanceRight(a, pivot, left, oldRight)`
    `if( left < right ) {`
        `a[left] = a[right]`
        `a[right] = t`
        `return pivot(a, pivot, left, right)`
    `}`
    `return left`
`}`

When the pivot function has finished moving the low and high values to the two sides of the array, it returns the point at which the array is divided. This gives us two arrays, one with the higher numbers and one with the lower numbers. The divide and conquer function, then repeats the pivoting on both halves of the array, by calling itself with the start and end of each half.

`fun divideAndConquer(a: IntArray, start: Int, end: Int) {`
    `val pivot = a[Random.Default.nextInt(end-start) + start]`
    `val pivotPoint = pivot(a, pivot, start, end)`
    `divideAndConquer(a, start, pivotPoint)`
    `divideAndConquer(a, pivotPoint, end)`
`}`

What I had at this point was a quick sort, which although fast, still has a ton of edges to handle. For example, what happens if the same number appears multiple times or, what happens if the numbers are already in order? There are loads more possible edge cases and a lot more to change.
This got me thinking, what if I combined the quick sort with an insertion sort? My idea was to use the quick sort to get the array into a reasonably ordered state and then to use an insertion sort on the smaller chunks. To do achieve that I introduced a new function, divide or sort.

## Divide or sort
The idea behind divide or sort, was to check whether the elements in the current array block are smaller than a threshold. If they are, then the array chunk will be sorted, otherwise it will be divided and pivoted.

`fun divideOrSort(a: IntArray, start: Int, end: Int, threadThreshold: Int, scope: CoroutineScope?) {`
    `if( end - start > chunkSize) {`
        `divideAndConquer(buff, a, start, end)`
    `} else {`
        `sort(`
            `buff,`
            `a,`
            `start,`
            `end,`
            `start,`
            `0,`
            `start,`
            `findPivot(a, start, end),`
            `(end - start) / 3,`
            `false,`
        `)`
    `}`
`}`
I then modified divide and conquer to call the divide or sort function.

`fun divideAndConquer(buff: IntArray, a: IntArray, start: Int, end: Int) {`
    `val pivot = a[Random.Default.nextInt(end-start) + start]`
    `val split = pivot(a, pivot, start, end-1)`
    `divideOrSort(buff, a, start, split)`
    `divideOrSort(buff, a, split, end)`

`}`
## Insertion sort
While adding the insertion sort it occurred to me that I needed a temporary buffer. Rather than creating one on the fly, I created one when the sort starts. This was then passed down the call stacks. At the sort isn’t multithreaded there was no risk.

`tailrec fun sort(`
    `buff: IntArray,`
    `a: IntArray,`
    `start: Int,`
    `end: Int,`
    `oldLeft: Int,`
    `oldRight: Int,`
    `pos: Int,`
    `pivot: Int,`
    `pivotSwitch: Int,`
    `switched: Boolean`

`) {`
    `var left = oldLeft`
    `var right = oldRight`
    `val element = a[pos]`
    `if( element < pivot ) {`
        `if( !switched && left > pivotSwitch + right && element > a[left-1] ) {`
            `return sort(buff, a, start, end, left, right, pos, element, pivotSwitch, true)`
        `}`
        `insertIntoArray(a, start, left, element)`
        `left++`
    `} else {`
        `if( !switched && left > pivotSwitch + right && element < buff[0] ) {`
            `return sort(buff, a, start, end, left, right, pos, element, pivotSwitch, true)`
        `}`
        `insertIntoArray(buff, 0, right, element)`
        `right++`
    `}`
    `if( pos < end-1 ) {`
        `sort(buff, a, start, end, left, right, pos + 1, pivot, pivotSwitch, switched)`
    `} else {`
        `copyArray(buff, a, 0, left, right)`
     `}`

`}`

## The results
The results vary slightly depending on the contents of the array, but generally the performance is comparable to the JDK sort.
Over 1000  KQ sort took 45553ns, java took 68946ns, difference: 34% faster
Over 10000  KQ sort took 749741ns, java took 639391ns, difference: -17% slower
Over 100000  KQ sort took 7856354ns, java took 8142127ns, difference: 4% faster
Over 1000000  KQ sort took 115038010ns, java took 121443580ns, difference: 5% faster
Over 10000000  KQ sort took 1588734140ns, java took 1461060060ns, difference: -9% slower

## The next stage
I was pretty happy with that, but I had one last idea. Kotlin has another very cool offering, coroutines. Coroutines are lightweight virtual threads. They are similar to tasks and a lot like the new JDK threading model Project Loom
I figured I could use coroutines to parallelise the sort. My idea was to allow a threshold to be supplied that would trigger the sort to be parallelised. 

`fun divideAndConquer(buff: IntArray, a: IntArray, start: Int, end: Int, threadThreshold: Int, scope: CoroutineScope? = null) {`
    `val split = pivot(a, findPivot(a, start, end-1), start, end-1)`
    `if( split == start || split == end) {`
        `sort(`
            `if( end - start > bufferSize) IntArray(end - start) else buff,`
            `a,`
            `start,`
            `end,`
            `start,`
            `0,`
            `start,`
            `findPivot(a, start, end),`
            `(end - start) / 3,`
            `false`
        `)`
    `} else {`
        `if( threadThreshold > 0 && end - start > threadThreshold ) {`
            `if( scope == null ) {`
                `runBlocking {`
                    `runParallel(a, start, split, end, threadThreshold, this)`
                `}`
            `} else {`
                `scope.launch { runParallel(a, start, split, end, threadThreshold, scope) }`
            `}`
        `} else {`
            `divideOrSort(buff, a, start, split, threadThreshold, scope)`
            `divideOrSort(buff, a, split, end, threadThreshold, scope)`
        `}`
    `}`
`}`

## The final result
As the array gets bigger, the ability to sort blocks in separate threads gives a marked improvement. It has to be said the tests were performed on my laptop, so different spec machines may yield different results. Still, at around 2.7 times quick than the JDK sort over 10 million records, it was a pleasing outcome.
Over 1000000 threaded KQ sort took 68608250ns, java took 124744750ns, difference: 45% faster
Over 10000000 threaded KQ sort took 536554220ns, java took 1484105280ns, difference: 64% faster
