Categorical crossentropy math
The categorical crossentropy loss function calculates the loss of an example by computing the following sum:

\mathrm{Loss} = -\sum_{i=1}^{\mathrm{output \atop size}} y_i \cdot \mathrm{log}\; {\hat{y}}_i
Loss=− 
i=1
∑
size
output
​
 y 
i
​	
 ⋅log 
y
^
​	
  
i
​	
 
where \hat{y}_i 
y
^
​	
  
i
​	
  is the ii-th scalar value in the model output, y_iy 
i
​	
  is the corresponding target value, and output size is the number of scalar values in the model output.