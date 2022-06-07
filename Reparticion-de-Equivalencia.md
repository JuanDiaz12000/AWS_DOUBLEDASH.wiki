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

# Pantalla Supervisor Information

![Pantalla de Supervisor Information](https://github.com/JuanDiaz12000/AWS_DOUBLEDASH/blob/main/PantallaSupervisorInformation.png)

## Clases de Equivalencia

| Condición de entrada  | Clases de equivalencia válidas                      | Clases de equivalencia inválidas     |
|-----------------------|-----------------------------------------------------|--------------------------------------|
| ID del                | 1. Número de 4 mayor a 0000 y menor o igual a 9999  | 2. Número menor a 4 dígitos          |
| supervisor            |                                                     | 3. Número mayor a 9999               |
|                       |                                                     | 4. Número 0000                       |
|                       |                                                     | 5. Número negativo                   |
|                       |                                                     | 6. No es número                      |
|                       |                                                     | 7. Cadena nula                       |
| Nombre del supervisor | 8. Cadena de 20 caracteres                          | 9. Cadena mayor a 20 caracteres      |
|                       |                                                     | 10. Cadena menor a 5 caracteres      |
|                       |                                                     | 11. (7)                              |
|                       |                                                     | 12. Cadena con caracteres especiales |
|                       |                                                     | 13. Cadena con números               |
| Número de llamadas    | 14. (1)                                             | 15. (2), (3), (4), (5), (6), (7)     |
| Email                 | 16. Cadena alfanumérica de 25 caracteres            | 17. Cadena mayor a 25 caracteres     |
|                       |                                                     | 18. Contener @ y dominio             |
|                       |                                                     | 19. (7)                              |
| Status                | 20. Seleccionar una opción “activo” o “inactivo”    | 21. No seleccionar ninguna opción    |
| Supervisor            | 22. Seleccionar un supervisor                       | 23. (21)                             |
| salvar                | 24. Guardar los cambios                             | 25. No tener completo el formulario  |
| delete                | 26. Borrar los cambios                              | 27. El formulario este vacío         |
| add                   | 28. Agregar agentes                                 | 29. (25), (27)                       |

## Casos de Prueba

| Caso de prueba                                                             | Clases válidas       | Clases inválidas  | Salida |
|----------------------------------------------------------------------------|----------------------|-------------------|--------|
| (100, Héctor Noyola, 500, hector.noyola@gmail.com, activo, Juan Díaz)      | 1, 8, 14, 16, 20, 22 | ---               | P1     |
| (117, Anny Verduzco, 200, anny.vzco@gmail.com, inactivo, Leonardo Morales) | 1, 8, 14, 16, 20, 22 | ---               | P2     |
| (null, Juan Díaz, null, juan.diaz@gmail.com, null, Yusdivia Molina)        | 8, 16, 22            | 7, 21             | Error  |
| (null, null, null, null, null, null)                                       | ---                  | 7, 11, 18, 21, 23 | Error  |
| (1, Marcia Lechuga, 300, marcia.lechuga, activo, Juan Díaz)                | 1, 8, 14, 20, 22     | 18                | Error  |
| (1524, Paola Díaz, 640, paola.diaz@gmail.com, activo, Yusdivia Molina)     | 1, 8, 14, 16, 20, 22 | ---               | P3     |
| (500, Adriana López, null, adriana.lopez@gmail, null, null)                | 1, 8, 16             | 18, 21, 23        | Error  |

# Pantalla Add user 

![Pantalla de Add User](https://github.com/JuanDiaz12000/AWS_DOUBLEDASH/blob/main/PantallaAddUser.png)

## Clases de Equivalencia

| Condición de entrada | Clases de equivalencia válidas                           | Clases de equivalencia inválidas                                |
|----------------------|----------------------------------------------------------|-----------------------------------------------------------------|
| Nombre               | 1. Cadena alfanumérica de máximo 40 caracteres           | 2. Cadena de más de 25 caracteres                               |
|                      |                                                          | 3. Cadena de caracteres especiales                              |
|                      |                                                          | 4. Cadena de solo dígitos                                       |
|                      |                                                          | 5. Cadena de menos de 15 caracteres                             |
|                      |                                                          | 6. Cadena nula                                                  |
| Correo electrónico   | 7. Cadena alfanumérica de máximo 64 caracteres           | 8. Cadena de más de 64 caracteres                               |
|                      |                                                          | 9. Cadena de menos de 12 caracteres                             |
|                      |                                                          | 10. (3)                                                         |
|                      |                                                          | 11. (4)                                                         |
|                      |                                                          | 12. (5)                                                         |
|                      |                                                          | 13. Cadena sin dominio                                          |
|                      |                                                          | 14. Cadena de solo letras                                       |
| Contraseña           | 15. Cadena alfanumérica de máximo 15 caracteres          | 16.Cadena de menos de 15 caracteres                             |
|                      | 17. Incluye números                                      | 18. Cadena de más de 15 caracteres                              |
|                      | 19. Incluye combinación de letras mayúscula y minúsculas | 20. (3)                                                         |
|                      | 21. Contiene caracteres especiales                       | 22. (4)                                                         |
|                      |                                                          | 23. (5)                                                         |
|                      |                                                          | 24. (13)                                                        |
|                      |                                                          | 25. Contiene signos de interrogación o dos puntos               |
|                      |                                                          | 26. Contiene espacios                                           |
|                      |                                                          |                                                                 |
| Confirmar contraseña | 27. La contraseña es la misma que la antes descrita      | 28.No contiene los mismos caracteres que la contraseña descrita |
| Rol                  | 29. Selecciona un rol                                    | 30. No existe selección                                         |
| Supervisor           | 31. Selecciona supervisor                                | 32. No selecciona ningún supervisor                             |
| Enviar               | 33. Todos los campos se encuentran contestados           | 34. Faltan campos por contestar                                 |

## Casos de Prueba

| Caso de prueba                                                                                                                                | Clases válidas               | Clases inválidas  | Salida |
|-----------------------------------------------------------------------------------------------------------------------------------------------|------------------------------|-------------------|--------|
| (“Héctor Noyola”, “Tote”, 20, “totenoyola@hotmail.com”, “pa$$w0rd_2022”, “pa$$w0rd_2022”,“agente”, “Juan Díaz”)                               | 1, 6, 11, 18, 23, 19, 36, 41 | ---               | P1     |   |
| (“Annya Verduzco”, “annyvzco”, 23, “annyvzco@hotmail.com”, “Fresita_99”, “Fresita_99”, “manager”, “Daniel Lara”)                              | 1, 6, 11, 18, 23, 19, 36, 41 | ---               | P2     |   |
| (“Daniel Yamamoto, “danieloyamamoto” 24, “danlarayama@hotmail.com”,  “l1monesAzules_97”, “l1monesAzules_97”,“supervisor”, “Leonardo Morales”) | 1, 6, 11, 18, 23, 19, 36, 41 | ---               | P3     |   |
| (“Daniel Yamamoto“, danieloyamamoto”, 24, “danlarayama@hotmail.com”, “l1monesAzules_97”, “Fresita_99”, “supervisor”, “Leonardo Morales”)      | ---                          | 34                | Error  |   |   |
| (“Annya Verduzco”, “annyvzco”, 23, “annyvzcohotmail.com”, “Fresita99”, “Fresita99”, “manager”, “Daniel Lara”)                                 | ---                          | 3, 19, 27         | Error  |
| (“Héctor Arturo Noyola Mondragón”, “”, 101, “totenoyola@hotmailcom”, “pa$$w0rd_2022”, “pa$$w0rd2022”, “”, “Juan Díaz”)                      | ---                          | 2, 10, 20, 34, 40 | Error  |

# Pantalla Video Search 

![Pantalla de Video Search](https://github.com/JuanDiaz12000/AWS_DOUBLEDASH/blob/main/PantallaVideoSearch.png)

## Clases de Equivalencia

| Condición de entrada | Clases de equivalencia válidas                 | Clases de equivalencia inválidas                         |
|----------------------|------------------------------------------------|----------------------------------------------------------|
| Fecha inicial        | 1. Selecciona una fecha                        | 2. No selecciona una fecha                               |
|                      |                                                | 3. Selecciona una fecha futura a la fecha final          |
| Fecha    final       | 4. (1)                                         | 5. (2)                                                   |
|                      |                                                | 6. Selecciona una fecha más antigua que la fecha inicial |
| Usuario              | 7. Selecciona un usuario                       | 8. No selecciona ningún usuario                          |
| Categoría del tag    | 9. Selecciona al menos una categoría           | 10. No selecciona ninguna categoría                      |
| Tag                  | 11. Selecciona al menos un tag                 | 12. No selecciona ningún tag                             |
| Search               | 13. Todos los campos se encuentran contestados | 14. Faltan campos por contestar                          |
| Order by             | 15. Selecciona un ordenamiento                 | 16. No selecciona ningún tipo de ordenamiento            |

## Casos de Prueba

| Caso de prueba                                                                      | Clases válidas         | Clases inválidas        | Salida |
|-------------------------------------------------------------------------------------|------------------------|-------------------------|--------|
| (23/06/2022, 30/06/2022, Daniel, Ventas, Devolución, Default)                       | 1, 4, 7, 9, 11, 13, 15 | ---                     | P1     |
| (null, null, null, null, null, null)                                                | ---                    | 2, 5, 8, 10, 12, 14, 16 | Error  |
| (30/06/2022, 23/06/2022, Annya, Ventas, Devolución, Default)                        | 7, 9, 11, 15           | 3, 6                    | Error  |
| (23/06/2022, 30/06/2022, Héctor, Ventas, null, Default)                             | 1, 4, 7, 9, 13         | 12, 14                  | Error  |
| (23/06/2022, 30/06/2022, Juan, Servicio al cliente, Producto dañado, Menor a mayor) | 1, 4, 7, 9, 11, 13, 15 | ---                     | P2     |
| (23/06/2022, 30/06/2022, Paola, Paquetería, Mal embalaje, Default)                  | 1, 4, 7, 9, 11, 13, 15 | ---                     | P3     |
| (23/06/2022, 30/06/2022, null, Servicio al cliente, null, Mayor a menor)            | 1, 4, 9, 15            | 8, 12, 14               | Error  |
