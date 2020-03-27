* When using GX1, at the time of writing, the GPU numbers in python don't match the GPU numbers as viewable in `nvidia-smi`. To work around this, you can just write;
```
import os
os.environ["CUDA_DEVICE_ORDER"]='PCI_BUS_ID'
```
at the top of your python script to run on GX1.

* You can install and use `gpustat` on the racks to get better information about who's using each GPU. To do so use `pip install gpustat --user`.