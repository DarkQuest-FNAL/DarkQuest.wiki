Follow:

```
ssh -KXY username@spinquestgpvm01.fnal.gov
```

or if you need a jupyter notebook to run plotting code interactively (is better to just do this locally), one can connect to the cluster via

```
ssh -KXY -L localhost:9999:localhost:9999 username@spinquestgpvm01.fnal.gov
```
where 9999 can be replaced with other port number.

---
Here is a specific example to run the notebook, suppose that my username is "johndoe":

From the terminal of your computer:

```
ssh -L 127.0.0.1:8823:127.0.0.1:8823 johndoe@spinquestgpvm01.fnal.gov
```

And then, in the remote machine, assuming that you have Jupiter notebook setup:

```
jupyter notebook --no-browser --port 8823 --ip 127.0.0.1
```

Note that for window users the steps for running remote notebooks might be different.