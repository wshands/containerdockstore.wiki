Patch cwltool in container and host

Copy cwltool job.py to job_new.py, edit job_new.py and make changes 
```
vim job_new.py
```
Patch cwltool in container via Dockerfile:
```
diff -u job.py job_new.py > job.patch
```
Patch cwltool on the host:
```
patch -d <python location>/lib/python2.7/site-packages/cwltool < job.patch
```
