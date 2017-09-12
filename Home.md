Welcome to the DataScience wiki!
12/09/2017:  Today I have learnt numpy.array in python and matrix function in R programming.
NUMPY.ARRAY:
NumPy main object is the homogenous multi-dimensional array.
In NumPy, dimensions are called axes, and no. of axes are called Rank
for ex.
import numpy as np
a=np.array(1,2,3,4,5,6)
In the above ex, the array contains only 1 dimension so it has only one axes and the rank is 1. But the axes has a length of 6.
Consider another ex.
import numpy as np
a=np.array([1,2,3],[4,5,6],[7,8,9])
In the above example, the array consists of 3 dimensions i.e., axes= 3, so the rank of the array is = 3.

NDARRAY.SHAPE:
   ndarray.shape represents the rows and columns of the given array. For ex.
import numpy as np
a=np.array([1,2,3],[4,5,6])
np.shape(a) // This line will gives you (2,3).

NDARRAY.SIZE:
   ndarray.size will gives you the no. of elements present in the given array. It is also known by the product of elements of the ndarray.shape. For ex.
import numpy as np
a=np.array([1,2,3],[4,5,6],[7,8,9])
np.shape(a)// This will give you (3,3)
np.size(a)// This will give you 9 (3*3)

NDARRAY.DTYPE:
   ndarray.dtype will gives you the output the type of the element present in the array. For ex.
import numpy as np
a=np.array([1,2],[3,4],[5,6])
a.dtype// THis will gives you dtype('int32')

NDARRAY.ITEMSIZE
   ndarray.itemsize will gives you the bit size of the elements