As you have disabled 'issues' for this repo, I am adding the issues that I find ... in here:

---

[README.md](https://github.com/prashmohan/GUPT/blob/ac6298c02035263772c8d7c3d0e33e8b3c05ff35/README.md)  

"... is deferred to the SIGMOD '12 paper."  

    Resource not found  
    The server has encountered a problem because the resource was not found.  
    Your request was :  https://people.eecs.berkeley.edu/~prmohan/papers/gupt.pdf  

When citing the project, please use this bib file   

    Resource not found
    The server has encountered a problem because the resource was not found.
    Your request was : https://people.eecs.berkeley.edu/~prmohan/papers/gupt.bib

---
[/samples/SensorDB/mean.py](https://github.com/prashmohan/GUPT/blob/ac6298c02035263772c8d7c3d0e33e8b3c05ff35/samples/SensorDB/mean.py)

```
python mean.py  
 ERROR gupt: 'module' object has no attribute 'SCADATrace'
...
  File ".../prashmohan_GUPT/datadriver/sensedb.py", line 47, in __init__
    self.trace = sensordb.SCADATrace()
AttributeError: 'module' object has no attribute 'SCADATrace'
```
see [datadriver/sensedb.py#L47](https://github.com/prashmohan/GUPT/blob/ac6298c02035263772c8d7c3d0e33e8b3c05ff35/datadriver/sensedb.py#L47)

---