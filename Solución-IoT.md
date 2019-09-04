SOLUCIÓN

para dar solución al laboratorio, se implementó la siguiente red en el NODE-RED:

* Se hizo un trabajo paso a paso, donde primero se estableció una red para la lectura del sensor de temperatura y el control del led para generar las alertas, junto con la implementación de in pulsador para apagar la alerta, con una red de la siguiente forma:

![](https://github.com/LuisFelipe1012/TemperaturaIoT/blob/master/primerared.PNG)

En esta parte algunas funciones como la de la parte superior son solo para guardar las variables leidas del msg.payload en una variable nueva, mas fácil de manejar

//global.set("temp",msg.payload)

Hasta ese momento no se había añadido bien la parte del pulsador, esta se aplicó posteriormente para el apagado de la alerta, con el siguiente código en el nodo "function":

`var temp = global.get("temp");
`var Pul = global.get("pulsador");`
`if(temp>26){`
    `var banderita;`
    `banderita = '1';`
    `msg.payload='1';`
`}else{`
    `msg.payload='0';`
`}`
`if(banderita=='1'){`
        `msg.payload='1';`
    `}`
    `if(Pul==1){`
               `msg.payload='0';`
   `}`
`return msg;`

* Después de esto, se procedió a hacer la página web para la visualización de los datos, para ello se agregó el siguiente flow:

