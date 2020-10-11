Basic logic checks for adding triangles were implemented, as well as checks for response codes. But not all cases were covered by tests. During testing, several defects were found.

### 1 Creating a triangle with a side of negative length

Add a triangle with sides: -3, 4, 5.
Expected result: Unprocessable Entity, StatusCode 422.
Actual result: triangle was added, StatusCode 200.
<br>
[tests.AddTrianglesTest#checkNegativeLengthSideTriangle](https://github.com/Ssomkov/nateraDemo/blob/56f3c72a088a460ab14f123df570789e74b29b02/src/test/java/tests/AddTrianglesTest.java#L49) 
***

### 2 Exceeding the allowed number of triangles

Add 11 triangles.
Expected result: limit error after 10th triangle.
Actual result: limit error after 11th triangle.
<br>
[tests.LimitTest#checkAddTrianglesOverLimit ](https://github.com/Ssomkov/nateraDemo/blob/56f3c72a088a460ab14f123df570789e74b29b02/src/test/java/tests/LimitTest.java#L26)
***

### 3 Creating a triangle with zero length sides

Add a triangle with sides: 0, 0, 0.
Expected result: Unprocessable Entity, StatusCode 422.
Actual result: triangle was added, StatusCode 200.
<br>
[tests.AddTrianglesTest#checkFullZeroTriangle](https://github.com/Ssomkov/nateraDemo/blob/56f3c72a088a460ab14f123df570789e74b29b02/src/test/java/tests/AddTrianglesTest.java#L59)
***

### 4 Creating a triangle similar to line
Add a triangle with sides: 2, 3, 5.
Expected result: Unprocessable Entity, StatusCode 422.
Actual result: triangle was added, StatusCode 200.
<br>
[tests.AddTrianglesTest#checkFormLineTriangle](https://github.com/Ssomkov/nateraDemo/blob/56f3c72a088a460ab14f123df570789e74b29b02/src/test/java/tests/AddTrianglesTest.java#L79)
