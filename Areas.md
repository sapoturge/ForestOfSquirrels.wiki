Areas are the basic block of the game. Currently, the town is the only area.

Areas are stored in `forestofsquirrels/world/areas` in AREA files.
They are formatted as:
> *\<WIDTH>*,*\<HEIGHT>*  
> TREES:  
> *\<TREE>*,*\<X>*,*\<Y>*   
> *\<TREE>*,*\<X>*,*\<Y>*  
> CONNECTIONS:  
> *\<AREA>*,left  
> *\<AREA>*,right

*WIDTH* and *HEIGHT* are the width and height of the area in pixels.  
Each *TREE* is a reference to a tree file, with it's position in the area.  
Each *AREA* is a reference to an area file, and which side it connects to.