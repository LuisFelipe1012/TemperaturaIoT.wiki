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
![](https://github.com/LuisFelipe1012/TemperaturaIoT/blob/master/flowred.PNG)

Para la elaboración de la página se implementó el siguiente código, sin embargo, no se logró obtener el resultado esperado, obteniendo al final solo algo de interfaz:
`<!DOCTYPE HTML>
<html>

<head>
<title>Simple Display</title>
<meta name="viewport" content="width=device-width, initial-scale=1″>

<script src="https://ajax.googleapis.com/ajax/libs/jquery/2.1.3/jquery.min.js"></script>
<script src="https://ajax.googleapis.com/ajax/libs/jquerymobile/1.4.5/jquery.mobile.min.js"></script>
</head>


<body onload="wsConnectC();" onunload="ws.disconnect;">
<div data-role="page" id="one">
<div data-role="header">
<h1  align="center"><b>TEMPERATURE CONTROL</b></h1>
<form>


</form>
</div>
<hr/><hr/>
<div role="main" class="ui-content">
<h1><i>Histórico de datos</i></h1>

<script type="text/javascript">
         M = JSON.parse(msg.payload);
if(M.mensaje=='0'){
    msg.payload=M.mensaje;
    return msg;  
}   
</script>

<hr/><hr/>
<button name="DETENER!!!!" type="button">
 <h1  align="center"> <svg aria-hidden="true" viewBox="0 0 10 10"><path d="m7.4 8.8-2.4-1.3-2.4 1.3.46-2.7-2-1.9 2.7-.39 1.2-2.5 1.2 2.5 2.7.39-1.9 1.9z"/></svg></h1>
  DETENER!!!
</button>

<div id=”part2″>0</div>

<hr/>

<hr/>

<input type=”button” value=”Update” onClick=”sendMessage()” />
</div>
</div>
</body>

</html>`