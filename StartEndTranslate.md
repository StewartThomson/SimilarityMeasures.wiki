### [Matrix\<double\>](https://numerics.mathdotnet.com/api/MathNet.Numerics.LinearAlgebra/Matrix%601.htm) StartEndTranslate([Matrix\<double\>](https://numerics.mathdotnet.com/api/MathNet.Numerics.LinearAlgebra/Matrix%601.htm) trajectory1, [Matrix\<double\>](https://numerics.mathdotnet.com/api/MathNet.Numerics.LinearAlgebra/Matrix%601.htm) trajectory2)

Calculates a variation of trajectory2 by aligning its start and end points with those of trajectory1

#### Parameters
> [Matrix\<double\>](https://numerics.mathdotnet.com/api/MathNet.Numerics.LinearAlgebra/Matrix%601.htm) trajectory1 | The first trajectory

> [Matrix\<double\>](https://numerics.mathdotnet.com/api/MathNet.Numerics.LinearAlgebra/Matrix%601.htm) trajectory2 | The second trajectory

>The two trajectories must have the same dimensions, but can have a different number of points

#### Example
```C#
double[,] arr1 = {{0,1,2,3},{0,1,2,3}};
path1 = Matrix.Build.DenseOfColumns(arr1);
double[,] arr2 = {{0,1,2,3},{4,5,6,7}};
path2 = Matrix.Build.DenseOfColumns(arr2);
Matrix<double> newPath2 = StartEndTranslate(path1, path2);
```