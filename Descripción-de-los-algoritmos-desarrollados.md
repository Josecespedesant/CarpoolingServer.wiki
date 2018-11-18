## Registro en redes sociales 
Se configura el sdk de facebook
Se implementa el componente login button en activity_Registration.xml y luego se referencia a RegistrationActivity.java
Para detectar las acciones del login button se utiliza la clase CallbackManager en el método onCreate() y en el método onActivityResult() recibe las acciones ejecutadas

## Uso de scanner
En "build.grandle"; en dependencias se usa el codigo  "implementation 'me.dm7.barcodescanner:zxing:1.9.8'". Luego en la clase BarcodeScanner se implementa la interface "ZXingScannerView.ResultHandler" con sus respectivos métodos.
Se crea un objeto de tipo ZXingScannerView, en activity_Registration.xml se crea un textView en el que se mostrará el carnet escaneado 

## Uso de mapas
