# Dijikstra
El uso que se le da a este algoritmo es determinar la ruta más corta, desde el nodo origen, hasta cualquier nodo del recorrido entre la posición inicial del conductor y la sede central del TEC



## Registro en redes sociales 
Se configura el sdk de facebook
Se implementa el componente login button en activity_Registration.xml y luego se referencia a RegistrationActivity.java
Para detectar las acciones del login button se utiliza la clase CallbackManager en el método onCreate() y en el método onActivityResult() recibe las acciones ejecutadas

## Uso de scanner
En "build.grandle"; en dependencias se usa el codigo  "implementation 'me.dm7.barcodescanner:zxing:1.9.8'". Luego en la clase BarcodeScanner se implementa la interface "ZXingScannerView.ResultHandler" con sus respectivos métodos.
Se crea un objeto de tipo ZXingScannerView, en activity_Registration.xml se crea un textView en el que se mostrará el carnet escaneado 

## Uso de mapas
Se requiere usar Google maps Android API, Google maps Geocoding API, Google maps Geolocation API, Google Places API for Android.
Para ubicar los lugares que se quieren mostrar en el mapa se necesita su latitud y longitud.
En el Activity que implementa la interface OnMapReadyCallback se crea un objeto de tipo GoogleMap que será el parametro para el método que se debe sobreescribir llamado onMapReady(), es en este método se crea un objeto de tipo LatLng el cual recibe en su constructor como parametros la latitud y la longitud del lugar. En este mismo método onMapReady() al objeto de tipo GoogleMap se le aplican los métodos addMarker() y moveCamara() para personalizar el lugar visto en el mapa de la aplicación