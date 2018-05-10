### double Frechet([Matrix\<double\>](https://numerics.mathdotnet.com/api/MathNet.Numerics.LinearAlgebra/Matrix%601.htm) trajectory1, [Matrix\<double\>](https://numerics.mathdotnet.com/api/MathNet.Numerics.LinearAlgebra/Matrix%601.htm) trajectory2, double testLeash = -1.0)

Calculates the Frechet distance between two trajectories

#### Parameters
> [Matrix\<double\>](https://numerics.mathdotnet.com/api/MathNet.Numerics.LinearAlgebra/Matrix%601.htm) trajectory1 | The first trajectory

> [Matrix\<double\>](https://numerics.mathdotnet.com/api/MathNet.Numerics.LinearAlgebra/Matrix%601.htm) trajectory2 | The second trajectory

>The two trajectories must have the same dimensions, but can have a different number of points

> double testLeash | Numeric leash value, if positive checks if the leash can be used between these two trajectories. If the value is negative, then it isn't used and the smallest Frechet leash is returned

#### Example
```C#
double[,] arr1 = {{0,1,2,3},{0,1,2,3}};
path1 = Matrix.Build.DenseOfColumns(arr1);
double[,] arr2 = {{0,1,2,3},{4,5,6,7}};
path2 = Matrix.Build.DenseOfColumns(arr2);
double leash = Frechet(path1, path2);
```