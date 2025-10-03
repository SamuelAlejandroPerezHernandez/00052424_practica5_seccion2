# 00052424_practica5_seccion2

¿Por qué se comporta exactamente igual que si lo hubiera cambiado por HTML puro?
Se comporta igual porque React utiliza el Virtual DOM. El JSX que escribimos se convierte en funciones que React maneja internamente. Al final, el Virtual DOM se sincroniza con el DOM real del navegador, lo que hace que el comportamiento sea el mismo que si se estuviera usando HTML tradicional.


¿Qué significa className en React? ¿Las props tienen un límite? ¿Quién define las props?
En React, className se usa para asignar clases CSS a los elementos porque class es una palabra reservada en JavaScript.
No hay un límite estricto para las props, pero se recomienda no pasar demasiadas a un componente para evitar problemas de rendimiento y mantenimiento.
Las props son definidas por el componente padre y se pasan al componente hijo para permitir la comunicación y la personalización de los componentes.