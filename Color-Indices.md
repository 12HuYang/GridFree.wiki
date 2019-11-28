# Grain Kernel Use
### LabOstu (Default)
* LabOstu converts original RGB images into Lab colorspaces, then applies Ostu's thresholding to it. 
![screenshot](https://raw.githubusercontent.com/12HuYang/GridFree/master/wikiimgs/OstuLab.png)
![screenshot](https://raw.githubusercontent.com/12HuYang/GridFree/master/wikiimgs/OstuLab-02.png)
###  NDI (Normalized Difference Index)  
![screenshot](https://raw.githubusercontent.com/12HuYang/GridFree/master/wikiimgs/NDI.png)
* ![equation](http://www.sciweavers.org/tex2img.php?eq=NDI%3D%20128%5Ctimes%20%5Cfrac%7B%28G-R%29%7D%7BG%2BR%2B1%7D%20&bc=White&fc=Black&im=png&fs=12&ff=arev&edit=), G = Green Channel, R = Red Channel
# Crop Plots Use
### Greeness, VEG, CIVE, MExG, NDVI, NGRDI -- extract green color for crops
### Band1 -- the Red channel
###  Band2 -- the Green channel
###  Band3 -- the Blue channel
![screenshot](https://raw.githubusercontent.com/12HuYang/GridFree/master/wikiimgs/greenindices.png)