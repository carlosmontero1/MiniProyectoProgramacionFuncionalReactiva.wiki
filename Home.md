Welcome to the MiniProyectoProgramacionFuncionalReactiva wiki!

# Programación Funcional y Reactiva

## Mini-Proyecto Primer Bimestre

### Tabla comparativa de error calculado

Error calculado entre los métodos 
- Simpson 1/3 
- Simpson 1/3 compuesta
- Simpson 1/3 extendida


| f(x)............................................... | Simpson 1/3 | Simpson 1/3 compuesta | Simpson 1/3 extendida | Valor Esperado |
| ------------- | :-------------: | :-------------: | :-------------: | -------------: |
| _I_ = ∫<sub>3</sub><sup>5</sup> $\{(-x^2+8x-12)}$ _dx_ | 0.0033333333333329662 | 0.0033333333333329662 | 0.3366666666666669 | 7,33 |
| _I_ = ∫<sub>0</sub><sup>2</sup> $\{3x^2}$ _dx_ | 0.0 | 0.0 | 4.333333333333334 | 8 |
| _I_ = ∫<sub>-1</sub><sup>1</sup> $\{(x+2x^2-x^3+5x^4)}$ _dx_ | 1.3336666666666668 | 3.3333335466778635E-4 | 0.9996666666666667 | 3,333 |
| _I_ = ∫<sub>1</sub><sup>2</sup> $\{2x+1\over x^2+x }$ _dx_ | 0.0013899999999997803 | 2.2886681425582367E-6 | 0.290278888888889 | 1,09861 |
| _I_ = ∫<sub>0</sub><sup>1</sup> $\{e^x}$ _dx_  | 5.811518765928003E-4 | 1.8284590552752888E-6 | 0.7652330285901593 | 1,71828 |
| _I_ = ∫<sub>2</sub><sup>3</sup> $1\over\sqrt{x-1}$ _dx_  | 4.2185081624213083E-4 | 1.2474619992541847E-7 | 1.1227574635310913 | 0,828427 |
| _I_ = ∫<sub>0</sub><sup>1</sup> $1\over\{1+x^2}$ _dx_  | 0.0020646666666667146 | 1.6339744868254513E-7 | 0.20206466666666667 | 0,785398 |


## Resultados

### Simpson 1/3

val res0: Double = 7.333333333333333
val res1: Double = 8.0
val res2: Double = 4.666666666666667
val res3: Double = 1.0999999999999999
val res4: Double = 1.7188611518765928
val res5: Double = 0.8288488508162422
val res6: Double = 0.7833333333333333

### Simpson 1/3 compuesta

Probado con valores de n = 2, 4, 40, 100, 1000

Funcion 1:
- val res7: Double = 7.333333333333333
- val res8: Double = 7.333333333333333
- val res9: Double = 7.333333333333333
- val res10: Double = 7.333333333333335
- val res11: Double = 7.333333333333333

Funcion 2:
- val res12: Double = 8.0
- val res13: Double = 8.0
- val res14: Double = 8.0
- val res15: Double = 8.0
- val res16: Double = 8.0

Funcion 3:
- val res17: Double = 4.666666666666667
- val res18: Double = 3.4166666666666665
- val res19: Double = 3.3333416666666675
- val res20: Double = 3.333333546666667
- val res21: Double = 3.333333333354668

Funcion 4:
- val res22: Double = 1.0999999999999999
- val res23: Double = 1.0987253487253488
- val res24: Double = 1.0986123015088956
- val res25: Double = 1.098612288997249
- val res26: Double = 1.0986122886681426

Funcion 5:
Funcion 6:
Funcion 7:



### Simpson 1/3 extendida

