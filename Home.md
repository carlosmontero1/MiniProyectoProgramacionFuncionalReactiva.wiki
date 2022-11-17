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
| _I_ = ∫<sub>3</sub><sup>5</sup> $\{(-x^2+8x-12)}$ _dx_ | 0.0033333333333329662 | 0.0033333333333329662 | 0.0033333333333329662 | 7,33 |
| _I_ = ∫<sub>0</sub><sup>2</sup> $\{3x^2}$ _dx_ | 0.0 | 0.0 | 0.0 | 8 |
| _I_ = ∫<sub>-1</sub><sup>1</sup> $\{(x+2x^2-x^3+5x^4)}$ _dx_ | 1.3336666666666668 | 3.3333335466778635E-4 | 0.08366666666666633 | 3,333 |
| _I_ = ∫<sub>1</sub><sup>2</sup> $\{2x+1\over x^2+x }$ _dx_ | 0.0013899999999997803 | 2.2886681425582367E-6 | 0.0013899999999997803 | 1,09861 |
| _I_ = ∫<sub>0</sub><sup>1</sup> $\{e^x}$ _dx_  | 5.811518765928003E-4 | 1.8284590552752888E-6 | 5.811518765928003E-4 | 1,71828 |
| _I_ = ∫<sub>2</sub><sup>3</sup> $1\over\sqrt{x-1}$ _dx_  | 4.2185081624213083E-4 | 1.2474619992541847E-7 | 4.2185081624213083E-4 | 0,828427 |
| _I_ = ∫<sub>0</sub><sup>1</sup> $1\over\{1+x^2}$ _dx_  | 0.0020646666666667146 | 1.6339744868254513E-7 | 0.0020646666666667146 | 0,785398 |


## Resultados

### Simpson 1/3

***

- val res0: Double = 7.333333333333333 &nbsp;&nbsp;  _funcion1_
- val res1: Double = 8.0 &nbsp;&nbsp;  _funcion2_
- val res2: Double = 4.666666666666667 &nbsp;&nbsp;  _funcion3_
- val res3: Double = 1.0999999999999999 &nbsp;&nbsp;  _funcion4_
- val res4: Double = 1.7188611518765928 &nbsp;&nbsp;  _funcion5_
- val res5: Double = 0.8288488508162422 &nbsp;&nbsp;  _funcion6_
- val res6: Double = 0.7833333333333333 &nbsp;&nbsp;  _funcion7_

### Simpson 1/3 compuesta

***

Probado con valores de n = 2, 4, 40, 100, 1000

Se ha utilizado n = 1000 para el calculo de error. Estos valores son los señalados

Funcion 1:
- val res7: Double = 7.333333333333333
- val res8: Double = 7.333333333333333
- val res9: Double = 7.333333333333333
- val res10: Double = 7.333333333333335
- val res11: Double = **7.333333333333333**

Funcion 2:
- val res12: Double = 8.0
- val res13: Double = 8.0
- val res14: Double = 8.0
- val res15: Double = 8.0
- val res16: Double = **8.0**

Funcion 3:
- val res17: Double = 4.666666666666667
- val res18: Double = 3.4166666666666665
- val res19: Double = 3.3333416666666675
- val res20: Double = 3.333333546666667
- val res21: Double = **3.333333333354668**

Funcion 4:
- val res22: Double = 1.0999999999999999
- val res23: Double = 1.0987253487253488
- val res24: Double = 1.0986123015088956
- val res25: Double = 1.098612288997249
- val res26: Double = **1.0986122886681426**

Funcion 5:
- val res27: Double = 1.7188611518765928
- val res28: Double = 1.7183188419217472
- val res29: Double = 1.718281832187678
- val res30: Double = 1.7182818285545043
- val res31: Double = **1.7182818284590553**

Funcion 6:
- val res32: Double = 0.8288488508162422
- val res33: Double = 0.8284603742596234
- val res34: Double = 0.8284271284508956
- val res35: Double = 0.8284271248411307
- val res36: Double = **0.8284271247462**

Funcion 7:
- val res37: Double = 0.7833333333333333
- val res38: Double = 0.7853921568627452
- val res39: Double = 0.7853981633950263
- val res40: Double = 0.7853981633974384
- val res41: Double = **0.7853981633974487**

VALORES (CON N = 1000) UTILIZADOS EN EL CALCULO DE ERROR:

- Funcion 1: **7.333333333333333**
- Funcion 2: **8.0**
- Funcion 3: **3.333333333354668**
- Funcion 4: **1.0986122886681426**
- Funcion 5: **1.7182818284590553**
- Funcion 6: **0.8284271247462**
- Funcion 7: **0.7853981633974487**

### Simpson 1/3 extendida

***

- val res42: Double = 7.333333333333333 &nbsp;&nbsp;  _funcion1_
- val res43: Double = 8.0 &nbsp;&nbsp;  _funcion2_
- val res44: Double = 3.4166666666666665 &nbsp;&nbsp;  _funcion3_
- val res45: Double = 1.0999999999999999 &nbsp;&nbsp;  _funcion4_
- val res46: Double = 1.7188611518765928 &nbsp;&nbsp;  _funcion5_
- val res47: Double = 0.8288488508162422 &nbsp;&nbsp;  _funcion6_
- val res48: Double = 0.7833333333333333 &nbsp;&nbsp;  _funcion7_

