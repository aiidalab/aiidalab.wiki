## Set AIIDA_WARN_v3=1 on notebook

AiiDA provides an environment variable `AiiDA_WARN_v3` for pop up the deprecation warnings for where the old APIs are used in your package. 
To have this variable set in the notebook and display the warnings, please first put following code in the very beginning of you notebook.

```python
import os
os.environ["AIIDA_WARN_v3"] = "1"
```

Open the notebook using "Edit App" mode instead of the Appmode which will hide the warnings during the running.

## 