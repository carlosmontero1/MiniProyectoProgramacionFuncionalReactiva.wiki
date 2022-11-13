Welcome to the MiniProyectoProgramacionFuncionalReactiva wiki!

# Programación Funcional y Reactiva

## Mini-Proyecto Primer Bimestre

### Tabla comparativa de error calculado

Error calculado entre los métodos 
- Simpson 1/3 
- Simpson 1/3 compuesta
- Simpson 1/3 extendida


| f(x)                                                        | Simpson 1/3 | Simpson 1/3 compuesta | Simpson 1/3 extendida | Valor Esperado |
| ----------------------------------------------------------------------                     | :-------------: | :-------------: | :-------------: | -------------: |
| _I_ = ∫<sub>3</sub><sup>5</sup> $\{-x^2+8x-12}$ _dx_ | 0.0033333333333329662 | 0.0033333333333329662 | 0.3366666666666669 | 7,33 |
| _I_ = ∫<sub>0</sub><sup>2</sup> $\{3x^2}$ _dx_              | 0.0 | 0.0 | 4.333333333333334 | 8 |
| _I_ = ∫<sub>-1</sub><sup>1</sup> $\{x+2x^2-x^3+5x^4}$ _dx_  | 1.3336666666666668 | 3.3333335466778635E-4 | 0.9996666666666667 | 3,333 |
| _I_ = ∫<sub>1</sub><sup>2</sup> $\{2x+1\over x^2+x }$ _dx_  | 0.0013899999999997803 | 2.2886681425582367E-6 | 0.290278888888889 | 1,09861 |
| _I_ = ∫<sub>0</sub><sup>1</sup> $\{e^x}$ _dx_  | 5.811518765928003E-4 | 1.8284590552752888E-6 | 0.7652330285901593 | 1,71828 |
| _I_ = ∫<sub>2</sub><sup>3</sup> $1\over\sqrt{x-1}$ _dx_  | 4.2185081624213083E-4 | 1.2474619992541847E-7 | 1.1227574635310913 | 0,828427 |
| _I_ = ∫<sub>0</sub><sup>1</sup> $1\over\{1+x^2}$ _dx_  | 0.0020646666666667146 | 1.6339744868254513E-7 | 0.20206466666666667 | 0,785398 |
