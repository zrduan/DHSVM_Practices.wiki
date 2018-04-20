The [new create stream network module](https://github.com/pnnl/DHSVM-PNNL/tree/master/CreateStreamNetwork_PythonV) was written in Python with ArcPy packages. It was the update version of the original AML scripts to pre-process the stream related files required to run DHSVM. 

***
The module consists of the following scripts and functions:

`createstreamnetwork.py ` - main script for the module, edits and settings are here.  
`channelclass.py` - function for channel classification.  
`soildepthscript.py` - function for generating soil depth raster.  
`wshdslope.py` - function for watershed slope.  
`roadaspect.py`  
`rowcolmap.py`  
`streammapfile.py`

***
# FAQs
* **Do I need to run every script in the module?**  
No. You only need to run the main script `createstreamnetwork.py`.  

* **What are the edits/changes needed before running the module?**  
Change the inputs in the "WorkSpace" and "Setup Input" section in `createstreamnetwork.py`.
Modify the channel classification criteria in `channelclass.py` based on local topo and channel characteristics.
You're also recommend to modify the threshold values in `soildepthscript.py`.

* **What if I encounter error message when running the scripts?**  
If it's an error message from the script, read the message and follow the instruction of the message. 
If it's an error message with an error code, search ArcGIS with the error code and follow the explanations. 

***







 