# Group presence
* We have group accounts across 2 clusters - Ginsburg & Insomnia. 
* Ginsburg has more resources but also more users and very slow disk read/write, Insomnia is newer and faster but has less resources.
* You will have to use the corresponding account name below for submitting jobs to the cluster working nodes when the time comes. 
* Ginsburg account name: **morphogenomics-lab**
* Insomnia account name: **morpheus**


# Connecting to the cluster
* You will need to create an account, contact at3708@columbia.edu to get set up.
* After you have an account, use ssh from your terminal to connect to the cluster:

```
ssh <UNI>@burg.rcs.columbia.edu // For Ginsburg
ssh <UNI>@insomnia.rcs.columbia.edu // For Insomnia
```

* You will connect to a login node, **DO NOT RUN ANYTHING INTENSIVE HERE YET!**
* You can use the login node for moving files around, basic scripts etc. but nothing intensive. Proceed to the [job tutorials](about:blank). (add link here later!) 