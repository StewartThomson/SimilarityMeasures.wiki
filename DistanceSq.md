### double DistanceSq([Vector\<double\>](https://numerics.mathdotnet.com/api/MathNet.Numerics.LinearAlgebra/Vector%601.htm) point1, [Vector\<double\>](https://numerics.mathdotnet.com/api/MathNet.Numerics.LinearAlgebra/Vector%601.htm) point2)

Calculates the square of the distance between two points with the same dimensions

#### Parameters
> [Vector\<double\>](https://numerics.mathdotnet.com/api/MathNet.Numerics.LinearAlgebra/Vector%601.htm) point1 | The first n dimensional point

> [Vector\<double\>](https://numerics.mathdotnet.com/api/MathNet.Numerics.LinearAlgebra/Vector%601.htm) point2 | The second n dimensional point

#### Example
```C#
double[] varr1 = {0,2,4,6};
Vector<double> point1 = Vector.Build.DenseOfArray(varr1);
double[] varr2 = {0,1,2,3};
Vector<double> point2 = Vector.Build.DenseOfArray(varr2);
double squareDist = DistanceSq(point1, point2);
```