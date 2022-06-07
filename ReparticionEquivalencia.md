# Pantalla Log In 

![Pantalla de Log In](https://github.com/JuanDiaz12000/AWS_DOUBLEDASH/blob/main/PantallaLogIn.png)

## Clases de Equivalencia

| Condición de entrada | Clases de equivalencia válidas          | Clases de equivalencia inválidas                                   |
|----------------------|-----------------------------------------|--------------------------------------------------------------------|
| Username / correo    | 1. Cadena alfanumérica de 25 caracteres | 2. Cadena con más de 25 caracteres                                 |
|                      |                                         | 3. Cadena de menos de 5 caracteres                                 |
|                      |                                         | 4. Cadena con solo números                                         |
|                      |                                         | 5. Cadena nula                                                     |
|                      |                                         | 6. Cadena con caracteres especiales, a excepción de “-”, “_” y “.” |
|                      |                                         | 7. Contener @ y dominio                                            |
| Password             | 8. Cadena alfanumérica de 8 caracteres  | 9. Cadena con menos de 8 caracteres                                |
|                      |                                         | 10. Cadena que no contenga un carácter especial                    |
|                      |                                         | 11. Cadena que no contenga por lo menos un número                  |
|                      |                                         | 12. Cadena que no contenga por lo menos un carácter en mayúscula   |
|                      |                                         | 13. Cadena que no contenga por lo menos un carácter en minúscula   |
|                      |                                         | 14. (4), (5)                                                       |
| Log In               | 15. Dar clic en el botón                | 16. No dar clic                                                    |

## Casos de Prueba

| Caso de prueba                           | Clases válidas | Clases inválidas | Salida |
|------------------------------------------|----------------|------------------|--------|
| (daniel.yamamoto@aws.com, Helloworld1!)  | 1, 8           | ---              | P1     |
| (hector.noyola@aws.com, Holamundo1234%)  | 1, 8           | ---              | P2     |
| (juan_diaz, HiEveryone0)                 | ---            | 7, 10            | Error  |
| (leonardo.morales, h0laMund0*)           | 8              | 7                | Error  |
| (annya.verduzco@aws.com, Hellomundo123.) | 1, 8           | ---              | P3     |
| (null, null)                             | ---            | 5, 14            | Error  |
| (paola.diaz@aws.com, null)               | 1              | 14               | Error  |
| (null, holaMund0@)                       | 8              | 5                | Error  |
