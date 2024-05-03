## Code Smells
### 1. Codigo Comentado
En varios puntos del proyecto se puede encontrar codigo comentado que no aporta nada el proyecto, no aporta una
funcionalidad nueva o algo por el estilo. A continuacion se veran algunos de estos **Code Smells** identificados.

#### 1.1. Clase `DAOAddBalance`
![image](https://github.com/CSDT-ECI/nearby-shops-api-diego-murcia-project/assets/59943610/2f80bde8-2d9d-43dc-a855-972750656cd4)

![image](https://github.com/CSDT-ECI/nearby-shops-api-diego-murcia-project/assets/59943610/a5119005-d59d-486e-b1a4-fcaa01ae86be)

#### 1.2. Clase `CartItemService`
![image](https://github.com/CSDT-ECI/nearby-shops-api-diego-murcia-project/assets/59943610/dc55836e-f81b-4f47-af73-c17986a71693)

![image](https://github.com/CSDT-ECI/nearby-shops-api-diego-murcia-project/assets/59943610/df2e3272-d4d8-4cd2-b817-cdb9323c2b71)

#### 1.3. Clase `CartStatsDAO`
![image](https://github.com/CSDT-ECI/nearby-shops-api-diego-murcia-project/assets/59943610/9fbc6e29-0cc5-408e-b7c4-f83339787fa7)

#### 1.4. Clase `DeliveryAddressService`
![image](https://github.com/CSDT-ECI/nearby-shops-api-diego-murcia-project/assets/59943610/71a13b95-620c-441b-ad0e-6469953b6808)

### 2. Funciones largas y Funciones con muchos parametros/funciones
A lo largo del proyecto se evidencian multiples metodos/funciones que son muy largas, o poseen muchos metodos o tienen
mas de una sola funcion que va en contra de algunos de los principios *SOLID* y *OOP*.

#### 2.1 Clase `DeliveryAddressService`
![image](https://github.com/CSDT-ECI/nearby-shops-api-diego-murcia-project/assets/59943610/7e4a9b8f-67aa-4a44-99ed-a32d77802d11)

#### 2.2 Clase `FavouriteShopResource`
![image](https://github.com/CSDT-ECI/nearby-shops-api-diego-murcia-project/assets/59943610/7e28d099-8f7c-49de-b165-3a721f910314)

#### 2.4 Clase `ShopItemByShopDAO`
![image](https://github.com/CSDT-ECI/nearby-shops-api-diego-murcia-project/assets/59943610/a04463ba-4133-4e40-9b49-dd074ab916e3)

## Tecnicas de Refactoring
### 1. Clean Architecture
Se propone la implementacion de una arquitectura limpia para una mejor organizacion de paquetes y entendimiento del 
proyecto.

![Refactoring 01](images/refactoring/refactoring-01.png)

Se propone re-organizar todo en la siguiente estructura siguiendo los principios de *Arquitectura Hexagonal*:
``` shell
.
|- src
   |- main
        |- java
             |- org.nearbyshops
                |- adapters
                   |- in
                   |- out
                |- application
                   |- services
                   |- ports
                      |- in
                      |- out
                |- domain
                |- Main.java
```

### 2. Eliminar elementos no usados
Los siguientes metodos y funciones son aquellos que no aperantan tener un uso deprecado:

#### 2.1 Clases
- `ItemBrand`

#### 2.2 Metodos
- `MetodogetTimestampHDDelivered`
- `getDeliveryGuyData`
- `getReasonCancelledByShop`
- `getReasonForOrderReturned`
- `getRt_delivery_guy_profile`

### 3. Separacion de responsabilidades
Se propone la separacion de responsabilidades en todos los paquetes *DAO* ya que estos cuentan tanto con logica como
con logica de acceso a datos, que siguiendo un esquema de *Clean Architecture*, para temas relacionados con escalabilidad
y mantenibilidad estos accesos deben estar separados y conectados mediante interfaces.