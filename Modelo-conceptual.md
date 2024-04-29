#DIAGRAMA 1


![38c37de4-d926-4f89-aaac-f84b040347b4](https://github.com/SebastianBueno12/proyecto-ingenieriasoftwere/assets/159496403/397f7a2c-31b4-44d2-9d56-847287364410)


#DIAGRAMA 2

![Copia de Clase UML (2)](https://github.com/SebastianBueno12/proyecto-ingenieriasoftwere/assets/159496403/0e1c66c6-1c3f-4534-94f4-a4150a3136dd)




*CLASES

Concepto | Descripción | Observaciones
-- | -- | --
SistemaAlquiler | Representa el sistema de alquiler de viviendas por días. |  
Inmueble | Representa las propiedades disponibles para alquiler por días. |  
Cliente | Representa los usuarios del sistema que pueden hacer reservas. |  
Reserva | Representa la reserva de un inmueble por parte de un cliente. |  
Pago | Representa un pago realizado por un cliente para una reserva.|  

*RELACIONES

Relación | Descripción
-- | --
SistemaAlquiler - Inmueble | Relaciona el sistema de alquiler con las propiedades disponibles para alquiler.
Cliente - Reserva | Relaciona los clientes con las reservas que han realizado.
Reserva - Inmueble | Relaciona las reservas con los inmuebles que han sido reservados.
Reserva - Pago | Relaciona las reservas con los pagos realizados por los clientes para esas reservas.
