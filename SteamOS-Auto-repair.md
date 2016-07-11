# About 

If these system has too much trouble starting, or experiences abrupt shutdowns, this script will likely fire off upon starting your system. If the greeter (lightdm) or a service fails to start, this script is invoked. This script also will attempt to rebuild dkms modules (such as nvidia drivers). 

# What triggers this

```
steamos-autorepair.service                 static  

/lib/systemd/system/lightdm/service.d/steamos-autorecover.conf
```

# The script itself

The current contents (as of 20160711), can be found in this [GitHub Gist](https://gist.github.com/ProfessorKaos64/4e53f81c82b69f5562eae510f65c85bc).
