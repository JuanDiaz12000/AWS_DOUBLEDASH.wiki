# Pantalla Log In 

![Pantalla de Log In](https://github.com/JuanDiaz12000/AWS_DOUBLEDASH/blob/main/PantallaLogIn.png)

## Clases de Equivalencia

 Condición de entrada | Clases de equivalencia válidas       | Clases de equivalencia inválidas                                |
|----------------------|--------------------------------------|-----------------------------------------------------------------|
| Username / correo    | Cadena alfanumérica de 25 caracteres | Cadena con más de 25 caracteres                                 |
|                      |                                      | Cadena de menos de 5 caracteres                                 |
|                      |                                      | Cadena con solo números                                         |
|                      |                                      | Cadena nula                                                     |
|                      |                                      | Cadena con caracteres especiales, a excepción de “-”, “_” y “.” |
|                      |                                      | Contener @ y dominio                                            |
| Password             | Cadena alfanumérica de 8 caracteres  | Cadena con menos de 8 caracteres                                |
|                      |                                      | Cadena que no contenga un carácter especial                     |
|                      |                                      | Cadena que no contenga por lo menos un número                   |
|                      |                                      | Cadena que no contenga por lo menos un carácter en mayúscula    |
|                      |                                      | Cadena que no contenga por lo menos un carácter en minúscula    |
|                      |                                      | (4), (5)                                                        |
| Log In               | Dar clic en el botón                 | No dar clic                                                     |
