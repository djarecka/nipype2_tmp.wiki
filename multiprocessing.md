**Feb 13th**
diff between process and pool (looks like memory can be an issue when using process - puts all tasks to memory)
https://www.ellicium.com/python-multiprocessing-pool-process/
https://stackoverflow.com/questions/31711378/python-multiprocessing-how-to-know-to-use-pool-or-process

**Tutorials:**
http://sebastianraschka.com/Articles/2014_multiprocessing.html
 - theory
 - benchmark

https://pymotw.com/2/multiprocessing/basics.html
 - terminating processes 
 - exit status
 - daemon

https://www.blog.pythonlibrary.org/2016/08/02/python-201-a-multiprocessing-tutorial/

https://pymotw.com/2/multiprocessing/communication.html
 - more advanced about communication- TOREAD

**To learn**
* I think I should use JoinableQueue to connect interface and reduce:
https://pymotw.com/2/multiprocessing/communication.html
* does queue.get has to be before process.join() ? My current code works with join first
    - it works, but can't be sure that processes have been terminated, see Joining part... [here](https://docs.python.org/3.6/library/multiprocessing.html#all-start-methods)
* hoe many `Process()` I should be creating?? as many as number of tasks or processors?? [ex](https://www.blog.pythonlibrary.org/2016/08/02/python-201-a-multiprocessing-tutorial/) vs [last ex from doc](https://www.blog.pythonlibrary.org/2016/08/02/python-201-a-multiprocessing-tutorial/) 

**Other to read**
* Interesting presentation about problems with GIL:
http://www.dabeaz.com/python/GIL.pdf

* related to mapreduce
https://pymotw.com/2/multiprocessing/mapreduce.html
https://p16.praetorian.com/blog/multi-core-and-distributed-programming-in-python