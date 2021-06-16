# **Listamos todas las ordenes del cliente**


    WebData data = new WebData(); //Creamos la data
    data.Data.Add(Globals.User.Token); //Token de cliente
    data.Data.Add(page); //Numero de paginacion
    Globals.Socket.SendMessage(WebType.GetAllOrders, data); //Enviamos la peticion al servidor


# **Obtener Informacion**



![](https://github.com/LycaiosDEV/AmiDomicilioDocs/blob/7162644a80edc1c9dcbeb08d936dbc1aa6c18d4f/images/img_list_orders.png)





