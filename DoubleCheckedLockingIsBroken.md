# Double Checked Locking is Broken 

Please read [the "Double-Checked Locking is Broken" declaration](http://www.cs.umd.edu/~pugh/java/memoryModel/DoubleCheckedLocking.html)  to find out why mutexes are not doing what you expect them to. At least not exactly, not in C/C++. As a result, the "Double Checked Locking" pattern is not thread-safe.

Because it is very difficult to make double checked locking work in C++, we're not using it.

