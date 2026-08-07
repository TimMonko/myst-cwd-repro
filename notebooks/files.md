---
kernelspec:
  display_name: Python 3 (ipykernel)
  language: python
  name: python3
---

# File paths

```{code-cell} ipython3
import os
from pathlib import Path
print("os.getcwd(): ", os.getcwd())
print("Path().resolve(): ", Path().resolve())
print("Does notebooks/data exist? ", (Path() / 'notebooks' / 'data').exists())
print("Does data exist? ", (Path() / 'data').exists())
```
