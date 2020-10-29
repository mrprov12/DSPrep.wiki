# Numpy
### numpy arrays<br>
  CAN ONLY INCLUDE A SINGLE DATA TYPE<br>
  when + doesnt concatenate, adds each instance to its respecive pair<br>
  ie. [1,2,3] + [1,2,3] = [2,4,6]<br>
  np.array()<br>
  ie. np_height_in = np.array(height_in)<br>
  can multiply, etc each entry by an operator<br>
  ie. np_height_m = np.array(height_in) * 0.0254<br>
      bmi = np_weight_kg/(np_height_m**2)<br>
  can create array of bools and subset it within another array, and itll only return the values that match the True values<br>
  ie. light = np.array(bmi<21). #creates bool array of true false for those that are <21<br>
      print(bmi[light])         #subsets in bmi array to only return bmis that fit the True values<br>
  can also subset like normal lists<br>
  ** subsetting ([xyz])<br>
  ie. array([100:111]) returns enteries from index 100 to 110 inclusive<br>
  
### 2D numpy arrays<br>
  .shape => returns (rows, cols); not a method, is an attribute<br>
  array[0][2] == array[0,2]<br>
  calling just cols or rows is easy -> array[r:c] with slicing telling python to include all<br>
  ie. np_baseball[:,1] select just the 2nd column<br>
      print(np_baseball[123,0]) print the 124th player's height<br>
  Can create an array of conversions by row/col and multiply<br>
    ie. array with 3 cols, new array with conversion factors in 3 cols, multiply to convert whole array<br>

### basic statistics<br>
  np.mean(array[:,0])<br>
  np.median(array[:])<br>
  np.corrcoef(array1, array2). see if 2 array rows/cols are correlaed<br>
  np.std(array) std dev<br>
  np.sum()<br>
  np.sort()<br>
  Very fast calculations because all 1 data type<br>